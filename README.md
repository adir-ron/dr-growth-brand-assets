# Dr. Growth Brand Assets

Public brand assets for **Dr. Growth**, a fractional CMO practice by Adir Ron. This repo is the single source of truth for the logo system, body-zone icons, decoration art, and photography used across Dr. Growth visuals.

The canonical reference for colors, typography, and usage rules is [`design-guidelines.md`](./design-guidelines.md). Skills generating images or videos for Dr. Growth should read that file first.

## What's in this repo

Currently flat structure (all files in root). Will likely move to folders as the asset library grows.

### Logo system

| File | Use |
|---|---|
| `Main_Logo.png` | Default lockup (icon + wordmark) on light backgrounds |
| `Main_Logo_Negative.png` | Same lockup on dark backgrounds |
| `Main_Icon.png` | Icon only (stethoscope-to-funnel) for avatars and watermarks |
| `Main_Icon_Negative.png` | Same icon on dark backgrounds |

### Body-zone icons (PNG, transparent background)

| File | Maps to | GTM domain |
|---|---|---|
| `brain.png` | Brain | Strategy & Positioning |
| `eyes.png` | Eyes | Market Vision |
| `arms.png` | Hands/Arms | Execution & ABM |
| `lungs.png` | Lungs | Rhythm & Planning |
| `spine.png` | Spine | Funnel & RevOps |
| `mouth.png` | Mouth/Throat | Messaging & Enablement |
| `feet.png` | Legs/Feet | Scale & Velocity |
| `heart.png` | Heart | Content Resonance |
| `immunity.png` | Immune | Narrative Defense |
| `digestion.png` | Digestive | Adoption/Expansion |

### Decoration (line variants)

ECG-style lines used as transitions, dividers, or background texture. One per composition.

| File | Color | Shape | Connotation |
|---|---|---|---|
| `line.png` | Default | Standard ECG | Neutral |
| `line-coral-ascending.png` | Coral | Upward-trending | Growth, momentum |
| `line-coral-gentle.png` | Coral | Soft wave | Calm, stability |
| `line-coral-hollow.png` | Coral | Outlined | Background texture |
| `line-green-ascending.png` | Green | Upward-trending | Growth, momentum |
| `line-green-scurve.png` | Green | S-curve | Transition, inflection |

### Photography (Adir)

**Headshots:**
- `headshot_green_transparent-background.png`
- `headshot_green_white-background.jpg`
- `headshot_orange_transparent-background.png`
- `headshot_orange_white-background.jpg`

**Half-body shots:**
- `half_body_shot_transparent-background.png` (standard pose)
- `doctor_half_body_shot_transparent-background.png` (clinical/authority pose)
- `zoom_doctor_half_body_shot_transparent-background.png` (tighter crop)

**Full-body:**
- `full_body_shot_transparent-background.png`

## How to use assets

Every file is accessible via stable absolute URL:

```
https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/{filename}
```

Example:
```
https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/Main_Logo.png
https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/brain.png
https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/line-coral-ascending.png
```

Note: filenames are case-sensitive. `Main_Logo.png` and `main_logo.png` resolve to different URLs.

To discover all files programmatically, query the GitHub API:

```
https://api.github.com/repos/adir-ron/dr-growth-brand-assets/contents
```

## Pending assets

These are referenced in the design guidelines but not yet in the repo:

- Utility icons (funnel, shield, loop)

## Updating assets

To update an existing asset: replace the file in place with the same filename. Every existing reference instantly picks up the new version.

To add a new asset: drop it in the repo and commit. Update `design-guidelines.md` if the new asset deserves a named reference.

To remove an asset: check who references it first. Search this repo's commit history and any Claude Code projects that consume these URLs before deleting.

## Naming conventions

The repo currently mixes two naming styles:

- Logo files: PascalCase with underscores (`Main_Logo.png`)
- Everything else: lowercase with hyphens or underscores (`brain.png`, `line-coral-ascending.png`)

For new files, prefer lowercase with hyphens (`line-green-pulse.png`). Avoid spaces and special characters. Pick names that won't need to change later.

## License

Dr. Growth brand assets, copyright Ron Digital Solutions B.V. Use limited to Dr. Growth contexts only.
