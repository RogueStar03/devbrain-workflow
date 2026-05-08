# Share Workflow — Platform Defaults

Used by the `/share` skill when no per-project `share-config.md` exists.

## LinkedIn
- **Tone**: Professional, story-first. Open with the problem or challenge, not the solution.
- **Length**: 150–300 words. Short paragraphs (1–3 lines each). Lots of white space.
- **Structure**: Hook → Context/Problem → What you built → Key insight or tradeoff → CTA
- **Hashtags**: 3–5, appended at end. Examples: #buildinpublic #webdev #softwareengineering
- **No**: buzzwords, passive voice, "I am thrilled to announce"
- **Image size**: 1200×627px

## Instagram
- **Tone**: Punchy, visual-first. Caption supports the image — it doesn't replace it.
- **Length**: 50–100 words. Hook in first line (visible before "more"). Emoji-friendly but not excessive.
- **Structure**: Hook line → 2–3 lines of context → CTA ("save this", "follow for more")
- **Hashtags**: 10–15, placed after a line break or in first comment
- **Image size**: 1080×1080px (square) or 1080×1350px (portrait)

## Twitter / X
- **Tone**: Direct, technical, opinionated. Developer-to-developer.
- **Format**: Thread (1/n). First tweet is the hook — must work as a standalone.
- **Length per tweet**: Max 280 chars. Aim for 200–240.
- **Thread length**: 3–5 tweets unless the topic needs more
- **Hashtags**: 1–2 max, in final tweet only. Examples: #buildinpublic #100DaysOfCode
- **Image size**: 1200×675px

## GitHub
- **Tone**: Technical, factual, markdown-native. Readers are developers reviewing the code.
- **Format**: Markdown with headers, code blocks, bullet lists
- **Use for**: Release notes, discussion posts, README section, PR description
- **Length**: As long as needed — no word limit, but no padding
- **No**: Promotional language, hashtags, emojis

## General rules
- Always draft all 4 platforms in one `draft.md` pass
- Media checklist at end of draft.md — one checkbox per processed asset
- Platform post order in draft.md: LinkedIn → Instagram → Twitter/X → GitHub
- Slug format: `YYYY-MM-DD-kebab-case-topic` (e.g. `2026-04-20-jwt-auth-flow`)
