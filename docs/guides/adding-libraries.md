# Adding Your Library to Context7

Get your library's documentation indexed so AI assistants can provide accurate code examples to developers.

## Why Add Your Library?

When developers ask AI assistants about your library:
- **Without Context7:** AI uses stale training data, potentially hallucinating APIs
- **With Context7:** AI gets current, accurate documentation from your source

Being on Context7 means better developer experience for your users.

## Submission Options

### Option 1: GitHub Repository (Recommended)

Best for open-source projects with documentation in the repo.

1. Go to [context7.com/add-library](https://context7.com/add-library)
2. Enter your GitHub repository URL
3. Context7 crawls README, docs folder, and code examples
4. Your library appears within 24-48 hours

### Option 2: Documentation Website

For projects with documentation hosted elsewhere (GitBook, Docusaurus, ReadTheDocs, etc.).

1. Go to [context7.com/add-library](https://context7.com/add-library)
2. Select "Documentation Website"
3. Enter your docs URL
4. Context7 crawls and indexes the site

### Option 3: OpenAPI Specification

For REST APIs with OpenAPI/Swagger specs.

1. Submit your OpenAPI spec URL
2. Context7 parses all endpoints, parameters, and examples

---

## Optimizing with context7.json

Add a `context7.json` file to your repository root to control indexing:

```json
{
  "projectTitle": "My Library",
  "description": "A brief description with keywords developers search for",
  "folders": ["docs", "guides", "examples"],
  "excludeFolders": ["src", "tests", "node_modules", ".github"],
  "excludeFiles": ["CHANGELOG.md", "LICENSE.md"],
  "rules": [
    "Always use TypeScript for examples",
    "Import from 'my-library' not relative paths"
  ],
  "previousVersions": [
    { "tag": "v1.0.0", "title": "Version 1.0" }
  ]
}
```

### Configuration Fields

| Field | Description |
|-------|-------------|
| `projectTitle` | Display name in Context7 |
| `description` | SEO-optimized description (include keywords) |
| `folders` | Directories to index |
| `excludeFolders` | Directories to skip |
| `excludeFiles` | Files to skip |
| `rules` | Instructions for AI when using your docs |
| `previousVersions` | Git tags for version-specific docs |

---

## Maximizing Discoverability

### Write Keyword-Rich Descriptions

Include terms developers actually search for:

**Bad:**
```json
{ "description": "A library for building things" }
```

**Good:**
```json
{ "description": "React component library for building accessible UI with TypeScript support including buttons forms modals and data tables" }
```

### Maximize Code Snippets

Context7 ranks libraries partly by snippet count. Each code block = 1 snippet.

**Structure docs for maximum snippets:**
- Separate code blocks for each example
- Include examples in multiple languages (JS, TS, Python)
- Add response/output examples as separate blocks

### Use Clear Headings

Context7 uses headings for navigation context:

```markdown
## Authentication
### API Key Setup
### OAuth Flow
### Token Refresh
```

---

## Quality Metrics

Context7 assigns quality scores to libraries:

### Trust Score (0-10)

Based on source reputation:
- GitHub stars, forks, watchers
- Organization/user profile completeness
- Account age and activity

| Score | Level |
|-------|-------|
| 7-10 | High |
| 4-6.9 | Medium |
| 0-3.9 | Low |

### Benchmark Score (0-100)

Based on documentation quality:
- Completeness of coverage
- Code snippet count
- Content freshness
- Structure and formatting

---

## Verification Badge

Get a verified badge (green checkmark) for extra trust:

### Automatic Verification

Granted automatically if:
- Trust score >= 9, OR
- Top 100 most-used libraries, OR
- Top 100 installed skills

### Manual Verification

Request verification at [context7.com/verify](https://context7.com/verify):
1. Submit your docs URL
2. Provide library description
3. Explain developer value
4. Review takes 1-3 business days

---

## Claiming Your Library

After submission, claim ownership for admin access:

1. Sign in at [context7.com/dashboard](https://context7.com/dashboard)
2. Find your library
3. Click "Claim" and verify via GitHub/domain

Admin access lets you:
- View Topic Queries (what developers ask)
- See usage analytics
- Update configuration
- Request verification

---

## Keeping Docs Updated

Context7 periodically re-crawls libraries. To trigger an update:

1. Push changes to your docs
2. Go to your library's Context7 page
3. Click "Request Re-index"

Or simply update your documentation — Context7 detects changes within 24-48 hours.
