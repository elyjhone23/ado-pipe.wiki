```csharp
using System.Text.Json;
using System.Text.Json.Serialization;
using MailCategory.Addin.Web.Models.Entities;
using MailCategory.Addin.Web.Models.Faq;
using MailCategory.Addin.Web.Models.Releases;
using MailCategory.Addin.Web.Models.Roadmap;
using Microsoft.EntityFrameworkCore;

namespace MailCategory.Addin.Web.Data;

/// <summary>
/// Seeds the database from JSON data files on first run (when tables are empty).
/// </summary>
public sealed class DatabaseSeeder
{
    private readonly ApplicationDbContext _db;
    private readonly IWebHostEnvironment _env;
    private readonly ILogger<DatabaseSeeder> _logger;

    private static readonly JsonSerializerOptions JsonOpts = new()
    {
        PropertyNameCaseInsensitive = true,
        Converters = { new JsonStringEnumConverter() }
    };

    public DatabaseSeeder(ApplicationDbContext db, IWebHostEnvironment env, ILogger<DatabaseSeeder> logger)
    {
        _db = db;
        _env = env;
        _logger = logger;
    }

    public async Task SeedAsync()
    {
        await SeedFaqAsync();
        await SeedReleasesAsync();
        await SeedRoadmapAsync();
    }

    // ── FAQ ──────────────────────────────────────────────────────
    private async Task SeedFaqAsync()
    {
        if (await _db.FaqEntries.AnyAsync()) return;

        var path = DataPath("faq.json");
        if (!File.Exists(path)) { _logger.LogWarning("Seed file not found: {Path}", path); return; }

        var data = JsonSerializer.Deserialize<Models.Faq.FaqData>(await File.ReadAllTextAsync(path), JsonOpts);
        if (data is null) return;

        int order = 0;
        foreach (var e in data.Entries)
        {
            _db.FaqEntries.Add(new FaqEntryEntity
            {
                Slug = e.Id,
                Category = e.Category,
                Featured = e.Featured,
                QuestionFr = e.Question.Fr,
                QuestionNl = e.Question.Nl,
                AnswerFr = e.Answer.Fr,
                AnswerNl = e.Answer.Nl,
                Tags = string.Join(",", e.Tags),
                SortOrder = order++
            });
        }

        order = 0;
        foreach (var i in data.KnownIssues)
        {
            _db.KnownIssues.Add(new KnownIssueEntity
            {
                Slug = i.Id,
                TitleFr = i.Title.Fr,
                TitleNl = i.Title.Nl,
                DescriptionFr = i.Description.Fr,
                DescriptionNl = i.Description.Nl,
                WorkaroundFr = i.Workaround.Fr,
                WorkaroundNl = i.Workaround.Nl,
                Status = i.Status,
                FixedInVersion = i.FixedInVersion,
                SortOrder = order++
            });
        }

        order = 0;
        foreach (var imp in data.Improvements)
        {
            _db.Improvements.Add(new ImprovementEntity
            {
                Slug = imp.Id,
                TitleFr = imp.Title.Fr,
                TitleNl = imp.Title.Nl,
                DescriptionFr = imp.Description.Fr,
                DescriptionNl = imp.Description.Nl,
                Status = imp.Status,
                SortOrder = order++
            });
        }

        await _db.SaveChangesAsync();
        _logger.LogInformation("Seeded FAQ data.");
    }

    // ── Releases ─────────────────────────────────────────────────
    private async Task SeedReleasesAsync()
    {
        if (await _db.ReleaseEntries.AnyAsync()) return;

        var path = DataPath("releases.json");
        if (!File.Exists(path)) { _logger.LogWarning("Seed file not found: {Path}", path); return; }

        var list = JsonSerializer.Deserialize<List<ReleaseEntry>>(await File.ReadAllTextAsync(path), JsonOpts);
        if (list is null) return;

        foreach (var r in list)
        {
            var entry = new ReleaseEntryEntity
            {
                Version = r.Version,
                ReleaseDate = r.ReleaseDate,
                Type = r.Type.ToString()
            };

            int order = 0;
            foreach (var h in r.Highlights)
                entry.Items.Add(new ReleaseChangeItemEntity { ChangeType = "Highlight", ContentFr = h.Fr, ContentNl = h.Nl, SortOrder = order++ });
            foreach (var a in r.Added)
                entry.Items.Add(new ReleaseChangeItemEntity { ChangeType = "Added", ContentFr = a.Fr, ContentNl = a.Nl, SortOrder = order++ });
            foreach (var f in r.Fixed)
                entry.Items.Add(new ReleaseChangeItemEntity { ChangeType = "Fixed", ContentFr = f.Fr, ContentNl = f.Nl, SortOrder = order++ });
            foreach (var c in r.Changed)
                entry.Items.Add(new ReleaseChangeItemEntity { ChangeType = "Changed", ContentFr = c.Fr, ContentNl = c.Nl, SortOrder = order++ });
            foreach (var kl in r.KnownLimitations)
                entry.Items.Add(new ReleaseChangeItemEntity { ChangeType = "KnownLimitation", ContentFr = kl.Fr, ContentNl = kl.Nl, SortOrder = order++ });

            _db.ReleaseEntries.Add(entry);
        }

        await _db.SaveChangesAsync();
        _logger.LogInformation("Seeded releases data.");
    }

    // ── Roadmap ───────────────────────────────────────────────────
    private async Task SeedRoadmapAsync()
    {
        if (await _db.RoadmapItems.AnyAsync()) return;

        var path = DataPath("roadmap.json");
        if (!File.Exists(path)) { _logger.LogWarning("Seed file not found: {Path}", path); return; }

        var list = JsonSerializer.Deserialize<List<Models.Roadmap.FeatureRequest>>(await File.ReadAllTextAsync(path), JsonOpts);
        if (list is null) return;

        int order = 0;
        foreach (var f in list)
        {
            _db.RoadmapItems.Add(new RoadmapItemEntity
            {
                Slug = f.Id,
                TitleFr = f.Title.Fr,
                TitleNl = f.Title.Nl,
                DescriptionFr = f.Description.Fr,
                DescriptionNl = f.Description.Nl,
                RationaleFr = f.Rationale?.Fr,
                RationaleNl = f.Rationale?.Nl,
                Category = f.Category,
                Status = f.Status.ToString(),
                StakeholderValidationRequired = f.StakeholderValidationRequired,
                PlannedDate = f.PlannedDate,
                TargetDate = f.TargetDate,
                CompletedDate = f.CompletedDate,
                SortOrder = order++
            });
        }

        await _db.SaveChangesAsync();
        _logger.LogInformation("Seeded roadmap data.");
    }

    private string DataPath(string fileName) =>
        System.IO.Path.Combine(_env.ContentRootPath, "Data", fileName);
}

```