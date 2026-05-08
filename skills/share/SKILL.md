# /share — Developer Content Creation & Publishing

Triggered when the user runs `/share "description of what was built"`.

Orchestrates: project context read → media capture → script-based editing → per-platform draft → review → optional post.

---

## Step 1 — Load context

Read the following in the current working directory:
1. `CLAUDE.md` — project name, stack, hard rules
2. `README.md` (if exists) — project overview
3. `git log --oneline -10` — recent commits for context
4. `.claude/skills/share-config.md` (if exists) — per-project tone/URLs/hashtags. If absent, use `~/.claude/rules/share-defaults.md`.

Extract:
- **Project name** from CLAUDE.md title
- **Tech stack** summary (1 line)
- **Recent work** from git log (what changed lately)

---

## Step 2 — Analyze the user's description

Parse what the user wrote to determine:
- **What was built**: feature name, component, fix, or flow
- **Key highlights**: up to 3 things worth calling out (Y, Z from "built X featuring Y and Z")
- **Capture needed**: does the description mention a URL, page, command, or video?

Derive a **slug**: `YYYY-MM-DD-[kebab-case-topic]` (use today's date).

Set output path: `[cwd]/content/[slug]/`

---

## Step 3 — Plan media capture

Use this decision tree:

```
Mention of URL / page / "app" / "UI" / "dashboard"?
  → Playwright MCP: screenshot the URL(s)
  → If no URL given, check share-config.md for "Dev URL", ask if not found

Mention of command / terminal / "output" / "CLI" / "logs"?
  → Ask: "What command should I run to show this?" 
  → Use mcp-screenshot-server to capture terminal output

Mention of "video" / "recording" / "demo" / "walkthrough"?
  → Ask: "Do you have a recording ready? Provide the file path."
  → If no: "I'll record the browser flow — tell me the steps to perform."
    Then use Playwright recording mode.

Mention of code snippet?
  → Ask for the code block (or extract from description)
  → Call image/code-screenshot.sh with the file path

Nothing specific mentioned?
  → Ask: "What should I capture? (URL / terminal command / video file / code snippet)"
```

Tell the user what you're about to capture before doing it.

---

## Step 4 — Capture media

Execute capture using the appropriate MCP tool or ask the user to provide media.

Save all captured files to: `[output-path]/media/raw/`

Name files clearly: `screenshot-01.png`, `screenshot-02.png`, `demo-raw.mp4`, `code-snippet.png`

---

## Step 5 — Process media via scripts

**Do not use LLM reasoning to edit media. Call the scripts directly via Bash.**

# Set [media-scripts-path] to your media-scripts directory location
Scripts live at: `[media-scripts-path]/`

### Images (for each screenshot):
```bash
# Resize for each platform
bash [media-scripts-path]/image/resize-platform.sh linkedin [input] [output-path]/media/processed/linkedin-hero.png
bash [media-scripts-path]/image/resize-platform.sh instagram [input] [output-path]/media/processed/instagram-hero.png
bash [media-scripts-path]/image/resize-platform.sh twitter [input] [output-path]/media/processed/twitter-hero.png
```

### Videos (if provided or captured):
Default processing — trim to max 60s for Instagram, max 2:20 for Twitter, no limit for LinkedIn:
```bash
bash [media-scripts-path]/video/trim.sh 00:00:00 00:01:00 [raw-video] [output-path]/media/processed/demo-instagram.mp4
```

If user requests specific edits ("remove the part from 0:15 to 0:45", "mute from 0:10 to 0:30", "speed up 1.5x", "add captions"):
→ Map to the appropriate script and run it. See script reference below.

### Code screenshots:
```bash
bash [media-scripts-path]/image/code-screenshot.sh [file] [language] [theme] [output]
```

---

## Step 6 — Write draft.md

Create `[output-path]/draft.md` with this structure:

```markdown
# Post: [Feature/Topic Name]
**Date**: YYYY-MM-DD  
**Project**: [project name]  
**Slug**: [slug]
**Status**: Draft

---

## LinkedIn

[LinkedIn post — professional, story-arc, 150-300 words, 3-5 hashtags]

---

## Instagram

[Instagram caption — punchy hook, 50-100 words, 10-15 hashtags after line break]

---

## Twitter / X Thread

1/ [Hook tweet — standalone, max 240 chars]

2/ [Key point or context]

3/ [Technical detail or tradeoff]

4/ [CTA + 1-2 hashtags]

---

## GitHub

[Markdown — release note, discussion post, or README section as appropriate]

---

## Media

| File | Platform | Status |
|------|---------|--------|
| processed/linkedin-hero.png | LinkedIn | Ready |
| processed/instagram-hero.png | Instagram | Ready |
| processed/twitter-hero.png | Twitter/X | Ready |
| processed/demo-instagram.mp4 | Instagram | Ready |

## Post Status
| Platform | Status |
|---------|--------|
| LinkedIn | ⬜ Not posted |
| Instagram | ⬜ Not posted |
| Twitter/X | ⬜ Not posted |
| GitHub | ⬜ Not posted |
```

Apply tone from share-config.md (or share-defaults.md). Weave in project context from Step 1.

---

## Step 7 — Review

Tell the user:

> Draft ready at `content/[slug]/draft.md`
> Media processed in `content/[slug]/media/processed/`
>
> Review the draft. When ready, say "post" to publish, or tell me any edits needed.

Show a short summary:
- 3-bullet highlight of what's in the LinkedIn post
- List of processed media files

---

## Step 8 — Post (on user approval)

Post per platform based on what's actually automatable:

| Platform | Method | Notes |
|----------|--------|-------|
| **GitHub** | `gh` CLI | Works immediately — `gh release create` or `gh discussion create` |
| **Twitter/X** | `twurl` or API script | Needs `TWITTER_API_KEY` etc. in env; free tier = 1,500 posts/month |
| **LinkedIn** | Manual | API requires approved LinkedIn App (often rejected for personal use) |
| **Instagram** | Manual | Requires Business account + Meta App (very restrictive) |

For LinkedIn and Instagram: tell the user the draft is ready to copy-paste. Do NOT pretend to auto-post if credentials aren't configured.

For GitHub, use `gh`:
```bash
# Release note
gh release create v1.0.0 --notes "$(cat content/[slug]/draft.md | grep -A50 '## GitHub' | tail -n+2)"
# Or discussion post (if repo has discussions enabled)
```

After posting (or skipping), update `meta.json`:
```json
{
  "slug": "[slug]",
  "posted": {
    "linkedin": null,
    "instagram": null,
    "twitter": "2026-04-20T14:30:00Z",
    "github": "2026-04-20T14:31:00Z"
  }
}
```

Update the `## Post Status` table in `draft.md` with ✅ for posted, 📋 for "copy-paste ready".

---

## Script reference (video editing commands)

When the user asks for video edits, map to these scripts:

| User says | Script to run |
|-----------|--------------|
| "trim to X–Y" / "keep from X to Y" | `video/trim.sh start end input output` |
| "remove the part from X to Y" | `video/cut-segment.sh remove=X-Y input output` |
| "mute from X to Y" | `video/mute-section.sh start end input output` |
| "replace audio with [file]" | `video/replace-audio.sh video audio output` |
| "add captions from [srt]" | `video/add-captions.sh srt input output` |
| "speed up X times" / "slow down" | `video/speed.sh factor input output` |
| "resize for [platform]" | `video/resize-video.sh platform input output` |
| "add logo overlay" | `video/add-overlay.sh logo position input output` |
| "extract audio" | `video/extract-audio.sh input output.mp3` |
| join multiple clips | `video/concat.sh file1 file2 ... output` |

All scripts write to `media/processed/` by default unless user specifies otherwise.

---

## Folder output structure
```
[project]/content/
└── [slug]/
    ├── draft.md
    ├── meta.json
    └── media/
        ├── raw/
        │   ├── screenshot-01.png
        │   └── demo-raw.mp4
        └── processed/
            ├── linkedin-hero.png       (1200×627)
            ├── instagram-hero.png      (1080×1080)
            ├── twitter-hero.png        (1200×675)
            └── demo-instagram.mp4      (≤60s)
```
