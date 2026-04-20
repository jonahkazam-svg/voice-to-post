# voice-to-post

A Claude Code skill that turns a rough voice memo transcript into a polished LinkedIn post in Rob's voice.

Paste a messy transcript, say **"turn this into a post"** or **"polish this memo"**, and get back a 120-220 word post ready to paste into LinkedIn — plus a one-liner showing what was kept and cut.

## What it does

- Reads Rob's past LinkedIn posts as a voice anchor on every run
- Finds the one core insight in the transcript
- Cuts filler, keeps specifics
- Structures: hook → insight with detail → landing line
- Self-critiques against Rob's actual voice before outputting
- Never produces multiple versions, generic closers, or hashtags

## Install

You'll need [Claude Code](https://claude.com/claude-code) installed (works in both the terminal CLI and the desktop app).

In Claude Code, run these two slash commands:

```
/plugin marketplace add jonahkazam-svg/voice-to-post
```

```
/plugin install voice-to-post@voice-to-post
```

Quit and relaunch Claude Code (or type `/` and confirm the skill appears).

## Use it

Paste a voice memo transcript into Claude Code and say one of:

- `turn this into a post`
- `polish this memo`

You'll get back one LinkedIn post plus a short note showing what was kept and cut.

## Customize the voice

The skill is anchored on Rob's past LinkedIn posts, hardcoded in `skills/voice-to-post/SKILL.md` under the `VOICE REFERENCE` section. To swap in different voice samples, fork this repo and replace the posts between the `<post>` tags.

## License

MIT
