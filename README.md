# Vivid Package Index

Official package catalog for [Vivid](https://github.com/vivid-project/vivid).

This repository hosts `packages.json`, which is fetched by the in-app package browser and MCP tools.

## Adding a Package

Submit a PR adding your package to the `packages` array in `packages.json`:

```json
{
  "name": "vivid-your-package",
  "description": "Short description of what it does",
  "version": "1.0.0",
  "author": "Your Name",
  "url": "https://github.com/your-org/vivid-your-package",
  "category": "audio",
  "tags": ["tag1", "tag2"]
}
```

### Requirements

- Package must have a valid `vivid-package.json` manifest
- All operators must compile with PackageCompiler (`clang++ -shared`)
- Category must be one of: `audio`, `gpu`, `control`

## Schema

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `schema_version` | int | yes | Always `1` |
| `packages` | array | yes | List of package entries |
| `packages[].name` | string | yes | Package name (must match `vivid-package.json`) |
| `packages[].description` | string | yes | Short description |
| `packages[].version` | string | yes | Semver version |
| `packages[].author` | string | yes | Author name |
| `packages[].url` | string | yes | Git clone URL |
| `packages[].category` | string | no | `audio`, `gpu`, or `control` |
| `packages[].tags` | string[] | no | Search tags |
