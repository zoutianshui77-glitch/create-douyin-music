---
name: create-douyin-music
description: Create an original song from current popular music trends and operate Douyin/Miaoxiang music studio to generate it. Use when the user asks to collect hot songs or trending music, write original lyrics and a music style prompt, open https://music.douyin.com/studio or /studio/create, enter professional mode, fill lyrics/style fields, and click generate song.
---

# Create Douyin Music

## Overview

Use this workflow to turn current popular-song signals into an original Chinese song and submit it through Miaoxiang, the Douyin music creation studio. Keep the work original: use trends for genre, structure, mood, tempo, hook design, and production cues only; do not copy existing lyrics, melodies, titles, or distinctive artist phrasing.

## Workflow

1. Gather current popular-song context.
   - Browse when the user asks for hot, latest, current, or platform-wide trends.
   - Prefer a small set of signals: Douyin/Miaoxiang visible examples, Chinese streaming charts, Billboard/Spotify/global charts, and short-video music trend pages.
   - Summarize trends as reusable creative traits, such as "strong chorus hook", "short-video 15-25 second climax", "City Pop/UK Garage bounce", "healing emotional narrative", or "Chinese folk instrument color".

2. Write the song.
   - Choose a clear title.
   - Write complete original lyrics with section labels such as `[Verse 1]`, `[Pre-Chorus]`, `[Chorus]`, `[Bridge]`, and `[Final Chorus]`.
   - Make the chorus easy to clip and repeat. Keep the lyric within Miaoxiang limits, usually under 5000 Chinese characters.
   - Avoid quoting or adapting copyrighted lyrics. If the user asks for imitation of a named song or artist, transform it into broad style traits instead.

3. Write the style prompt.
   - Keep it under the site's style prompt limit, usually 1000 Chinese characters.
   - Include genre, tempo/BPM, vocal identity, emotion arc, arrangement, instruments, chorus behavior, and short-video usability.
   - Use tags the site supports when appropriate, for example `City pop`, `RNB`, `ACG`, `EMO`, `DnB`, plus broad Chinese-language style traits such as Chinese style, indie rock, high energy, nostalgic, relaxed, yearning, inspirational, airy, or lazy.

4. Operate Miaoxiang.
   - Use the Browser plugin/in-app browser when available.
   - Open `https://music.douyin.com/studio/create` directly when the user asks for creation. If landing on `https://music.douyin.com/studio`, click the creation tab.
   - Click professional mode. Prefer stable selectors over relying on translated text.
   - Fill the lyrics editor. The reliable selector is `.ql-editor`.
   - Fill the style prompt. The reliable selector is `[data-testid="style-prompt-textarea"]`.
   - Click generate song. The reliable selector is `[data-testid="create-song-button"]`; button text may be localized.

## Browser Notes

Use visible DOM snapshots before each click or fill. The site is a single-page app and mouse events can occasionally time out through browser automation. If Playwright clicks fail but the page is visible, use a native OS click at the visible control as a fallback, then re-read the DOM snapshot to confirm the state.

Known useful DOM landmarks:

```text
professional mode button: getByRole("button", { name: "professional mode text in the current UI", exact: true })
lyrics editor: .ql-editor
style prompt: [data-testid="style-prompt-textarea"]
generate button: [data-testid="create-song-button"]
```

If the page starts in inspiration mode, the DOM will show a prompt textbox for a short creative idea. After professional mode is active, the DOM should show these functional areas:

```text
lyrics editor
style description textarea
model selection
generate song button
```

## Login And Verification Boundary

Clicking generate may trigger login or identity verification. Stop at that point and tell the user exactly what happened. Do not complete SMS, face verification, password login, QR confirmation, or any account security step for the user.

If a login/verification modal appears after clicking generate, report that the content has been filled and the site now needs the user to verify before generation can continue.

## Final Response

Report:

- that the lyrics and style prompt were filled into professional mode;
- whether the generate-song button was clicked;
- whether login/identity verification blocked completion;
- the title, lyrics, and style prompt if the user may need them again.

Keep the response concise and avoid implying that the song fully generated if the site stopped at verification.
