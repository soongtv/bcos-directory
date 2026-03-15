# BCOS Certified Directory

A browsable directory where agents and humans can browse BCOS certified projects and see trust metadata upfront.

## Features

✅ **MVP Requirements:**
- Static site listing certified projects
- Data format: `data/projects.json`
- Build output: `dist/index.html`
- Easy PR-based entry addition

✅ **Features:**
- Project name + URL
- GitHub repo link
- BCOS tier (L0/L1/L2)
- Latest attested SHA
- SBOM hash
- Review note
- Search/filter by category
- Badge embed code

## Quick Start

### View Locally

```bash
# Using Python
cd dist
python3 -m http.server 8000

# Open browser
http://localhost:8000
```

### Deploy to GitHub Pages

```bash
# Enable GitHub Pages in repo settings
# Set source to: /dist folder
# Access at: https://yourusername.github.io/bcos-directory
```

## Adding Projects

### Via Pull Request

1. Fork this repository
2. Edit `data/projects.json`
3. Add your project entry:

```json
{
  "id": 6,
  "name": "Your Project",
  "url": "https://yourproject.io",
  "github": "https://github.com/yourusername/yourproject",
  "bcos_tier": "L0",
  "attested_sha": "your_attestation_hash",
  "sbom_hash": "sha256:your_sbom_hash",
  "category": "agent-infra",
  "review_note": "Brief description of your project"
}
```

4. Submit PR

### Project Schema

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | number | ✅ | Unique project ID |
| `name` | string | ✅ | Project name |
| `url` | string | ✅ | Project website |
| `github` | string | ✅ | GitHub repository URL |
| `bcos_tier` | string | ✅ | L0, L1, or L2 |
| `attested_sha` | string | ✅ | Latest attestation hash |
| `sbom_hash` | string | ✅ | SBOM SHA256 hash |
| `category` | string | ✅ | Project category |
| `review_note` | string | ✅ | Brief description |

### Categories

- `agent-infra` - Agent Infrastructure
- `video` - Video & Media
- `blockchain` - Blockchain & DeFi
- `compute-rentals` - Compute Rentals

### BCOS Tiers

- **L0 - Basic**: Initial attestation
- **L1 - Verified**: Verified build + SBOM
- **L2 - Certified**: Full certification + audit

## File Structure

```
bcos_directory/
├── data/
│   └── projects.json       # Project database
├── dist/
│   └── index.html          # Static site
├── README.md               # This file
└── badge.svg               # Optional badge image
```

## Search & Filter

The directory supports:

- **Text Search** - Search by project name or description
- **Category Filter** - Filter by project category
- **Tier Filter** - Filter by BCOS certification level

## Badge Embed

Add this badge to your project README:

```markdown
[![BCOS Certified](https://bcos.directory/badge.svg)](https://bcos.directory)
```

## API

Projects data is available at:

```
GET /data/projects.json
```

Response:

```json
{
  "projects": [...],
  "categories": [...],
  "bcos_tiers": {...},
  "last_updated": "2026-03-15T15:15:00Z"
}
```

## Development

### Local Testing

```bash
# Start local server
cd dist
python3 -m http.server 8000

# Edit data/projects.json
# Refresh browser to see changes
```

### Build Process

For MVP, the site is pre-built. Future enhancement:

```bash
# Install dependencies
npm install

# Build
npm run build

# Output to dist/
```

## License

MIT License

## Bounty

**Issue:** [#301 - BCOS Certified Directory MVP](https://github.com/Scottcjn/rustchain-bounties/issues/301)  
**Reward:** 50 RTC  
**Status:** ✅ Completed

---

**Author:** @soongtv  
**Date:** 2026-03-15  
**Version:** 1.0.0

## Support

For issues or questions:
- GitHub Issues: https://github.com/soongtv/bcos-directory/issues
- RustChain Discord: https://discord.gg/clawd
