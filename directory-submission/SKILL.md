---
name: directory-submission
description: Audits a product homepage for launch readiness, filters 1,600+ startup and AI directories by Ahrefs Domain Rating, link type, and pricing via SaaSCity's keyless MCP server, prepares a listing kit, and checks live directory backlinks. Use when launching a SaaS, AI tool, or developer product across directories.
---

# Directory Submission & Launch Readiness

Helps founders and developers prepare a SaaS, AI tool, or developer product for directory launches, pick directories by Domain Rating and link attributes, and check whether published listings pass a followed backlink.

## When to Use This Skill

- Auditing a product homepage for missing meta tags, broken `og:image`, `noindex`, or JS-only rendering before submitting to launch platforms.
- Selecting startup, SaaS, and AI directories filtered by Ahrefs Domain Rating (DR), `dofollow` vs `nofollow`, free vs paid routes, and badge-exchange requirements.
- Vetting an unfamiliar directory domain before paying for a listing.
- Creating a structured two-week launch submission checklist and reusable listing kit.
- Checking live directory listing pages for direct links, `rel="nofollow"`, redirect wrappers, or `noindex`.

## What This Skill Does

1. **Pre-Launch Homepage Audit**: Calls `check_launch_readiness` on `https://saascity.io/api/mcp` (keyless Streamable HTTP MCP) to run 16 static HTML checks and return a 0–100 score with fixes for every failing check.
2. **Curated & Filtered Directory Discovery**: Calls `recommend_launch_directories`, `find_launch_directories`, and `get_launch_directory` to surface launch-day platforms and evergreen directories with Ahrefs DR, link type, pricing, and badge terms.
3. **Human-Confirmed Draft Submission**: Optionally drafts a SaaSCity listing with `submit_project`, returning a claim URL so the founder reviews, chooses a plan, and submits manually.
4. **Live Backlink Check**: Calls `check_backlink` against live listing URLs to report `dofollow`, `nofollow`, `redirect_only`, or `not_found` verdicts from static HTML.

## How to Use

Connect the keyless remote MCP server (no API key required):

```bash
claude mcp add --transport http saascity https://saascity.io/api/mcp
```

### Basic Usage

```text
Audit https://myproduct.com for launch readiness and list any FAIL items to fix before submitting to directories.
```

### Advanced Usage

```text
Build a two-week directory submission plan for my developer tool (https://myproduct.com): start with curated devtools launchpads, then add top free or freemium dofollow directories with DR >= 40 and no badge exchange.
```

## Example

**User**: "Check if https://myproduct.com is ready to launch and give me the top 10 free dofollow directories for an AI tool without badge swaps."

**Output**:
```text
1. Launch Readiness (check_launch_readiness):
   Verdict: almost_ready (88/100)
   - [WARN] JSON-LD: Add SoftwareApplication schema to the homepage.
   - [PASS] HTTPS, title, meta description, live og:image, canonical, sitemap.

2. Selected Directories (recommend_launch_directories + find_launch_directories):
   Wave 1 (Launch Week): curated AI launchpads with submit URLs and editorial notes.
   Wave 2 (Days 4-10): top 10 free/freemium dofollow AI & SaaS directories (DR >= 40, exclude_badge_exchange: true), with DR check dates.

3. Next Step:
   Prepare the canonical listing kit (tagline, 280-char summary, square logo, 1200x630 OG image) and run check_backlink once listings go live.
```

**Source & full kit:** Open-source Lite skill at [best-directories/directory-submission-skill](https://github.com/best-directories/directory-submission-skill). MCP docs at [saascity.io/mcp](https://saascity.io/mcp), free dofollow list at [saascity.io/free-dofollow-directories](https://saascity.io/free-dofollow-directories), and full multi-directory kit at [saascity.io/agent-directory-submission-skill](https://saascity.io/agent-directory-submission-skill).

## Tips

- Fix every `FAIL` from `check_launch_readiness` before submitting; directories review pages once and rarely re-check after rejection.
- Treat `"unknown"` link type or pricing as unconfirmed, not as free or dofollow.
- Never bypass CAPTCHAs or submit paid listings without explicit user confirmation.

## Common Use Cases

- Post-build launch prep directly inside Claude Code after deploying a new landing page
- Vetting paid directory offers against Domain Rating and link attributes before spending budget
- Auditing published directory backlinks two weeks after launch to confirm which links are followed
