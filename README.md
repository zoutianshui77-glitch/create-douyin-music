# Miaoxiang Song Creator Skill

A Codex skill for creating original songs from current popular music trends and submitting them through Miaoxiang, the Douyin music creation studio.

## What It Does

- Collects current hot-song and short-video music signals.
- Writes original Chinese lyrics with a clear song structure.
- Writes a concise music style prompt for AI song generation.
- Opens Miaoxiang/Douyin Music Studio.
- Enters professional mode.
- Fills the lyrics and style-description fields.
- Clicks generate and stops if login or identity verification is required.

## Skill Name

`create-douyin-music`

## Install

Copy this folder into your Codex skills directory:

```text
~/.codex/skills/create-douyin-music
```

On Windows:

```text
C:\Users\<you>\.codex\skills\create-douyin-music
```

## Use

Ask Codex something like:

```text
Use $create-douyin-music to collect current popular song trends, write an original song, and generate it in Miaoxiang professional mode.
```

## Notes

The skill uses trends only as creative direction. It instructs Codex not to copy existing lyrics, melodies, titles, or distinctive artist phrasing.

If Miaoxiang asks for login, SMS, QR confirmation, or identity verification, the skill stops and asks the user to complete the account step personally.

## License

MIT
