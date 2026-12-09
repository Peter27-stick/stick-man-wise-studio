# Stick Man Wise Studio — Free Starter

A mobile-first, no-build web app for planning stickman story videos.

## What's included
- Story package generator (template-based, works offline)
- Viral hook, story and life lesson
- 10-second scene splitter with visual prompts
- Browser text-to-speech using voices available on the device
- Original synthesized background tones (Web Audio; not commercial songs)
- Clip organizer and preview for videos selected from the phone
- SRT subtitle generator
- PNG thumbnail generator (YouTube 16:9 and Shorts 9:16)
- Save project in browser storage and import/export JSON

## Important limitations
- The story generator is template-based, not a connected generative AI model.
- Text-to-speech reads aloud but does not export MP3.
- The music tool synthesizes simple tones; it does not produce a polished soundtrack.
- The clip organizer previews and reorders clips but does not render a final MP4.
- For final MP4 assembly on a phone, use a free mobile editor such as CapCut or VN. Check each app's current free features and export settings.
- Do not use copyrighted songs unless you have permission or a license.

## Run on a phone
1. Upload this folder to a GitHub repository.
2. In the repository, open Settings → Pages.
3. Choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site. Open the published URL in Safari/Chrome.
5. Use Share → Add to Home Screen on iPhone to make an app-like shortcut.

You can also open `index.html` locally, but some browser features may be restricted for local files.

## Improve with Claude
Use the prompt in `CLAUDE_PROMPT.txt` in Claude chat. Note: Claude Code is not included in Claude Free according to Anthropic's current plan comparison. Claude Free can still be used to discuss and generate code, but Code access requires a paid plan. See official pricing: https://claude.com/pricing
