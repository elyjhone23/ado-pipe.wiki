```yml
# ─────────────────────────────────────────────────────────────────────────────
# MyDodiTech — CI Pipeline
# Azure DevOps Build Pipeline
#
# Stages:
#   1. validate_config  — Verify appsettings.prd.json section coverage (bash grep)
#   2. build_test       — Restore, build, unit tests + code coverage
#   3. playwright_e2e   — Playwright E2E tests (only when playwrightBaseUrl is set)
#   4. publish_artifact — dotnet publish + upload artifact (all trigger branches)
#
# Parameters (settable in the "Run pipeline" dialog):
#   playwrightBaseUrl  — URL of a running app instance for Playwright E2E tests.
#                        Leave empty (default) to skip the E2E stage.
#                        Example: https://staging.mydoditech.com
# ─────────────────────────────────────────────────────────────────────────────

# ── Build-time parameters (visible in the "Run pipeline" dialog) ───────────
parameters:
  - name: playwrightBaseUrl
    displayName: "Playwright Base URL (leave empty to skip E2E tests)"
    type: string
    default: ""

trigger:
  branches:
    include:
      - dev
      - feature/*
      - hotfix/*
  paths:
    exclude:
      - docs/**
      - deploy/nginx/**
      - "*.md"

pr:
  branches:
    include:
      - dev
  autoCancel: true

variables:
  solution: "src/apps/MyDodiTech/MyDodiTech.slnx"
  webProject: "src/apps/MyDodiTech/MyDodiTech.Web/MyDodiTech.Web.csproj"
  unitTestProject: "src/apps/MyDodiTech/MyDodiTech.Web.Tests/MyDodiTech.Web.Tests.csproj"
  playwrightProject: "src/apps/MyDodiTech/MyDodiTech.Web.Playwright/MyDodiTech.Web.Playwright.csproj"
  buildConfiguration: "Release"
  artifactName: "mydoditech-web"
  dotnetVersion: "10.0.x"
  appSettingsBase: "src/apps/MyDodiTech/MyDodiTech.Web/appsettings.json"
  appSettingsPrd: "src/apps/MyDodiTech/MyDodiTech.Web/appsettings.prd.json"

stages:

  # ────────────────────────────────────────────────────────────────────────────
  # Stage 1 — Validate Config Coverage
  # Checks that all production-required top-level sections from appsettings.json
  # are also present in appsettings.prd.json.
  # Update REQUIRED_SECTIONS below if a new top-level section is added.
  # ────────────────────────────────────────────────────────────────────────────
  - stage: validate_config
    displayName: "Validate Config Coverage"
    pool:
      vmImage: "ubuntu-latest"

    jobs:
      - job: config_check
        displayName: "Check appsettings.prd.json section coverage"
        timeoutInMinutes: 5

        steps:
          - checkout: self

          - script: |
              # Top-level sections that must appear in appsettings.prd.json.
              # Dev-only sections (Aspire, KeycloakAspire, Logging, BreadcrumbSettings,
              # EmailQueue, IsAspireDev) are intentionally excluded.
              REQUIRED_SECTIONS="ConnectionStrings Keycloak EmailService Multitenancy GroupInvitation PdfStorage QuotationSettings Serilog AllowedHosts"

              FAILED=0
              for section in $REQUIRED_SECTIONS; do
                if ! grep -q "\"$section\"" "$(appSettingsPrd)"; then
                  echo "##vso[task.logissue type=error]Required section missing in appsettings.prd.json: $section"
                  FAILED=1
                fi
              done

              if [ "$FAILED" = "1" ]; then
                echo "Fix: add the missing section(s) to appsettings.prd.json in the app repo"
                exit 1
              fi
              echo "Config coverage OK — all required sections present in appsettings.prd.json"
            displayName: "Validate appsettings.prd.json section coverage"

  # ────────────────────────────────────────────────────────────────────────────
  # Stage 2 — Build & Unit Tests
  # ────────────────────────────────────────────────────────────────────────────
  - stage: build_test
    displayName: "Build & Unit Tests"
    dependsOn: validate_config
    condition: succeeded('validate_config')
    pool:
      vmImage: "ubuntu-latest"

    jobs:
      - job: build_and_unit_test
        displayName: "Build + Unit Tests + Coverage"
        timeoutInMinutes: 30

        steps:
          # ── Setup .NET SDK ──────────────────────────────────────────────────
          - task: UseDotNet@2
            displayName: "Install .NET 10 SDK"
            inputs:
              packageType: sdk
              version: $(dotnetVersion)
              installationPath: $(Agent.ToolsDirectory)/dotnet

          # ── Restore ─────────────────────────────────────────────────────────
          - task: DotNetCoreCLI@2
            displayName: "Restore NuGet packages"
            inputs:
              command: restore
              projects: $(solution)
              feedsToUse: config
              nugetConfigPath: NuGet.config

          # ── Build ───────────────────────────────────────────────────────────
          - task: DotNetCoreCLI@2
            displayName: "Build solution"
            inputs:
              command: build
              projects: $(solution)
              arguments: >-
                --configuration $(buildConfiguration)
                --no-restore
                -p:TreatWarningsAsErrors=false

          # ── Unit Tests ──────────────────────────────────────────────────────
          - task: DotNetCoreCLI@2
            displayName: "Run unit tests"
            inputs:
              command: test
              projects: $(unitTestProject)
              arguments: >-
                --configuration $(buildConfiguration)
                --no-build
                --logger trx
                --results-directory $(Agent.TempDirectory)/UnitTestResults
                --collect "XPlat Code Coverage"
                --settings coverlet.runsettings
              publishTestResults: false

          # ── Publish Unit Test Results to Azure Test Plans ───────────────────
          - task: PublishTestResults@2
            displayName: "Publish unit test results"
            condition: succeededOrFailed()
            inputs:
              testResultsFormat: VSTest
              testResultsFiles: "$(Agent.TempDirectory)/UnitTestResults/**/*.trx"
              mergeTestResults: true
              failTaskOnFailedTests: true
              testRunTitle: "Unit Tests — $(Build.BuildNumber)"
              # testPlan: The_TEST_PLAN_ID_Here
              # testSuite: The_UNIT_TEST_SUITE_ID_Here

          # ── Code Coverage ────────────────────────────────────────────────────
          - task: PublishCodeCoverageResults@2
            displayName: "Publish code coverage"
            condition: succeededOrFailed()
            inputs:
              summaryFileLocation: "$(Agent.TempDirectory)/UnitTestResults/**/coverage.cobertura.xml"
              failIfCoverageEmpty: false

  # ────────────────────────────────────────────────────────────────────────────
  # Stage 3 — Playwright E2E Tests
  # Skipped by default (playwrightBaseUrl parameter is empty).
  # To run: click "Run pipeline" in Azure DevOps and set playwrightBaseUrl
  # to any live app instance (staging, preview, production).
  # ────────────────────────────────────────────────────────────────────────────
  - stage: playwright_e2e
    displayName: "Playwright E2E Tests"
    dependsOn: build_test
    # Condition uses the compile-time parameter expression ${{ }} so Azure DevOps
    # can evaluate it without waiting for runtime variable resolution.
    condition: |
      and(
        succeeded('build_test'),
        ne('${{ parameters.playwrightBaseUrl }}', '')
      )
    pool:
      vmImage: "ubuntu-latest"

    jobs:
      - job: playwright_tests
        displayName: "Run Playwright E2E Tests"
        timeoutInMinutes: 20

        steps:
          # ── Setup .NET SDK ──────────────────────────────────────────────────
          - task: UseDotNet@2
            displayName: "Install .NET 10 SDK"
            inputs:
              packageType: sdk
              version: $(dotnetVersion)
              installationPath: $(Agent.ToolsDirectory)/dotnet

          # ── Restore Playwright project ───────────────────────────────────
          - task: DotNetCoreCLI@2
            displayName: "Restore Playwright project"
            inputs:
              command: restore
              projects: $(playwrightProject)
              feedsToUse: config
              nugetConfigPath: NuGet.config

          # ── Build Playwright project ─────────────────────────────────────
          # The AfterBuild target in the .csproj already runs
          # "pwsh $(OutputPath)playwright.ps1 install chromium --with-deps"
          # so no separate install step is needed here.
          - task: DotNetCoreCLI@2
            displayName: "Build Playwright project (installs Chromium via AfterBuild)"
            inputs:
              command: build
              projects: $(playwrightProject)
              arguments: "--configuration $(buildConfiguration) --no-restore"

          # ── Run Playwright Tests ─────────────────────────────────────────
          - task: DotNetCoreCLI@2
            displayName: "Run Playwright E2E tests"
            env:
              APP_BASE_URL: "${{ parameters.playwrightBaseUrl }}"
            inputs:
              command: test
              projects: $(playwrightProject)
              arguments: >-
                --configuration $(buildConfiguration)
                --no-build
                --logger trx
                --results-directory $(Agent.TempDirectory)/PlaywrightResults

          # ── Publish Playwright Test Results to Azure Test Plans ──────────
          - task: PublishTestResults@2
            displayName: "Publish Playwright test results"
            condition: succeededOrFailed()
            inputs:
              testResultsFormat: VSTest
              testResultsFiles: "$(Agent.TempDirectory)/PlaywrightResults/**/*.trx"
              mergeTestResults: true
              failTaskOnFailedTests: false
              testRunTitle: "Playwright E2E Tests — $(Build.BuildNumber)"
              # testPlan: YOUR_TEST_PLAN_ID
              # testSuite: YOUR_E2E_TEST_SUITE_ID

  # ────────────────────────────────────────────────────────────────────────────
  # Stage 4 — Publish Artifact
  # Runs on all trigger branches (dev, feature/*, hotfix/*) when tests pass.
  # The CD pipeline applies its own branch filter (dev only) for actual deployments.
  # ────────────────────────────────────────────────────────────────────────────
  - stage: publish_artifact
    displayName: "Publish Artifact"
    dependsOn: build_test
    condition: succeeded('build_test')
    pool:
      vmImage: "ubuntu-latest"

    jobs:
      - job: publish
        displayName: "Publish & Upload Artifact"
        timeoutInMinutes: 20

        steps:
          # ── Setup .NET SDK ──────────────────────────────────────────────────
          - task: UseDotNet@2
            displayName: "Install .NET 10 SDK"
            inputs:
              packageType: sdk
              version: $(dotnetVersion)
              installationPath: $(Agent.ToolsDirectory)/dotnet

          # ── Restore ─────────────────────────────────────────────────────────
          - task: DotNetCoreCLI@2
            displayName: "Restore NuGet packages"
            inputs:
              command: restore
              projects: $(webProject)
              feedsToUse: config
              nugetConfigPath: NuGet.config

          # ── Publish Web App ─────────────────────────────────────────────────
          - task: DotNetCoreCLI@2
            displayName: "Publish web app"
            inputs:
              command: publish
              publishWebProjects: false
              projects: $(webProject)
              arguments: >-
                --configuration $(buildConfiguration)
                --no-restore
                --output $(Build.ArtifactStagingDirectory)/publish
                /p:UseAppHost=false
              zipAfterPublish: false
              modifyOutputPath: false

          # ── Include appsettings.prd.json template in artifact ───────────────
          # The file contains #{TOKEN}# placeholders. The CD pipeline will run
          # FileTransform@2 to replace them with real values from the variable group.
          - task: CopyFiles@2
            displayName: "Include appsettings.prd.json in artifact"
            inputs:
              SourceFolder: "src/apps/MyDodiTech/MyDodiTech.Web"
              Contents: "appsettings.prd.json"
              TargetFolder: "$(Build.ArtifactStagingDirectory)/publish"
              OverWrite: true

          # ── Upload Pipeline Artifact ─────────────────────────────────────────
          - task: PublishPipelineArtifact@1
            displayName: "Upload artifact: $(artifactName)"
            inputs:
              targetPath: "$(Build.ArtifactStagingDirectory)/publish"
              artifact: $(artifactName)
              publishLocation: pipeline

```