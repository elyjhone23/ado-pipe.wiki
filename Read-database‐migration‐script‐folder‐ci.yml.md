## **real, production-style migration pipeline** in Azure DevOps that:

* asks user inputs
* targets an **environment (with approvals + self-hosted agent)**
* supports **PostgreSQL + SQL Server**
* executes SQL files from your repo (recommended best practice)

---

# 🧱 Final Architecture (what we’re building)

### Flow:

1. User clicks **Run pipeline**
2. Inputs:

   * environment (dev/test/prod)
   * database engine
   * DB name, user
3. Pipeline:

   * uses **deployment job**
   * targets **Environment resource**
   * runs migration script(s)

---

# ✅ Full YAML – Production-Ready Example

```yaml
trigger: none

parameters:
- name: environment
  displayName: "Target Environment"
  type: string
  default: dev
  values:
    - dev
    - test
    - prod

- name: dbEngine
  displayName: "Database Engine"
  type: string
  default: postgres
  values:
    - postgres
    - sqlserver

- name: dbName
  displayName: "Database Name"
  type: string

- name: dbUser
  displayName: "Database User"
  type: string

- name: sqlFile
  displayName: "SQL file to execute (from repo)"
  type: string
  default: "migrations/init.sql"

variables:
- group: db-secrets   # contains dbPassword

stages:
- stage: Deploy
  displayName: "Run DB Migration"
  jobs:

  - deployment: RunMigration
    displayName: "Execute SQL migration"
    environment: ${{ parameters.environment }}   # 👈 environment resource

    strategy:
      runOnce:
        deploy:
          steps:
          - checkout: self

          - script: |
              echo "Running migration..."
              echo "Environment: ${{ parameters.environment }}"
              echo "Engine: ${{ parameters.dbEngine }}"
              echo "DB: ${{ parameters.dbName }}"

          # PostgreSQL
          - script: |
              echo "Executing PostgreSQL script..."
              PGPASSWORD=$(dbPassword) psql \
                -h $(dbHost) \
                -U ${{ parameters.dbUser }} \
                -d ${{ parameters.dbName }} \
                -f ${{ parameters.sqlFile }}
            condition: eq('${{ parameters.dbEngine }}', 'postgres')

          # SQL Server
          - script: |
              echo "Executing SQL Server script..."
              sqlcmd \
                -S $(dbHost) \
                -U ${{ parameters.dbUser }} \
                -P $(dbPassword) \
                -d ${{ parameters.dbName }} \
                -i ${{ parameters.sqlFile }}
            condition: eq('${{ parameters.dbEngine }}', 'sqlserver')
```

---

# 🧪 Repo Structure (recommended)

```
repo/
 ├── azure-pipelines.yml
 └── migrations/
     ├── 001_init.sql
     ├── 002_add_table.sql
     └── 003_update_data.sql
```

👉 You pass `sqlFile` like:

```
migrations/001_init.sql
```

---

# 🔐 Secrets Setup (IMPORTANT)

In Azure DevOps:

### Variable Group: `db-secrets`

Store:

* `dbPassword` (secret ✅)
* `dbHost`

---

# 🌍 Environment Setup (CRITICAL for your goal)

Create environments:

* `dev`
* `test`
* `prod`

Each environment can have:

### ✅ Self-hosted agent (your future plan)

* install agent on DB-access machine
* assign it to environment

### ✅ Approvals (very useful)

* require manual approval before prod

---

# 🔥 Why this design is solid

### ✔ Uses deployment jobs

* native environment tracking
* audit history

### ✔ Engine switching

* clean conditional execution

### ✔ SQL from repo (best practice)

* version-controlled migrations
* reproducible deployments

---

# ⚠️ Important Improvements (next level)

### 1. ❌ Avoid raw SQL input parameter

Instead of:

```
sqlScript (text input)
```

Use:

```
sqlFile (path in repo)
```

👉 safer, auditable, versioned

---

### 2. Add migration ordering

Later you can evolve to:

* Flyway
* Liquibase

(very common in real DevOps setups)

---

### 3. Add environment-specific configs

Example:

```yaml
variables:
- ${{ if eq(parameters.environment, 'prod') }}:
  - group: prod-db-secrets
```

---

# 🚀 What you can test right now (cloud)

Even in Azure DevOps cloud:

* use hosted agent (`ubuntu-latest`)
* simulate DB commands with `echo`
* validate parameter UI + flow

---

# 👉 next step

Upgrade this into a **real enterprise-grade migration system** with:

* automatic execution of all pending scripts
* rollback strategy
* schema version tracking
* multi-database deployments

