# Video Prompt Builder — Claude Skill for Seedance 2.0

A Claude skill that generates detailed, shot-by-shot AI video prompts from any creative brief. Built for short-form educational content.

## What it does

Give it a script, topic, or scene description → get a complete, generation-ready prompt with:

- **Shot-by-shot effects timeline** — every shot with camera work, effects, transitions, and timing
- **Master effects inventory** — full list of every technique used across the video
- **Effects density map** — visual pacing breakdown showing intensity across the timeline
- **Energy arc** — narrative structure of the video's visual energy

## Who it's for

Creators using AI video generation tools (Seedance 2.0, Higgsfield, Grok Imagine) who need precise, cinematic prompts — not vague one-liners.

## How to use as a Claude skill

1. Clone this repo
2. Add the skill to your Claude project or Claude Code setup
3. Provide a creative brief and the skill handles the rest

### Example input

> "A dramatic brand film for a trail running shoe. Mountain setting, golden hour, single runner. 15 seconds."

### What you get back

A full four-section prompt with 8-12 shots, each specifying exact camera moves, effects, speed ramps, transitions, and timing — ready to paste into Seedance 2.0.

## File structure

```
video-prompt-builder/
├── SKILL.md                                  # Skill definition and instructions
├── README.md                                 # This file
└── references/
    └── effects-breakdown-reference.txt       # Reference prompt (Hoka brand film)
```

## Creative principles

- Contrast drives impact — alternate high and low density moments
- Every video needs a signature visual effect
- Transitions are creative moments, not throwaway cuts
- Specificity over vagueness — "20-25% speed" not "slow motion"
- Energy must resolve — the ending should feel intentional

## License

MIT
