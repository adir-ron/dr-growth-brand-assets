# Dr. Growth Design Guidelines

> Reference file for Claude Code skills generating images, videos, and visual assets for Dr. Growth.
> Load this at the start of any visual generation task.
>
> All asset URLs in this document are absolute and point to the public brand repo at https://github.com/adir-ron/dr-growth-brand-assets. Skills can fetch any asset by URL with no configuration.

## 1. Purpose

This document defines the visual system for Dr. Growth, a fractional CMO practice positioned as the "attending physician for growth." All generated visuals must reinforce the brand metaphor: marketing as medicine, where pipeline problems are operating system problems.

When a skill generates an image, video frame, illustration, or graphic for Dr. Growth, it MUST:

- Use only colors from this document
- Use Poppins typography (or system fallback) when text is rendered
- Match the visual tone described in Section 5
- Map content to the correct body-zone palette when the content is body-zone specific
- Reference existing assets at the URLs in Section 6 before generating new ones
- Avoid the anti-patterns listed in Section 9

## 2. Brand foundation

**Core metaphor:** Marketing as medicine. Adir is the doctor who diagnoses pipeline circulation problems and prescribes systemic fixes.

**Tone north star:** Clinical precision with a wink. Modern clinic meets satirical New Yorker cartoon. Clean layouts, witty labels, real rigor.

**Voice verbs (for captions, subtitles, on-screen labels):** Diagnose, Decipher, Prescribe, Operate, Stabilize, Scale.

**Anchor motif:** Stethoscope-to-funnel. Use as logo, watermark, or recurring visual element.

**What this means for visuals:**

- Vintage medical diagrams blended with flat modern shapes
- 2px line iconography with rounded joins
- Witty callouts as labels ("Attribution Amnesia", "Funnel Fracture", "CRM Fog")
- Body-map metaphor as the structural anchor for content

## 3. Color system

### 3.1 Main palette

Use for general brand content, hero imagery, primary surfaces, and any visual that does not map to a specific body zone.

| Token | Hex | Usage |
|---|---|---|
| Deep Pine | `#00382e` | Darkest brand color. Backgrounds, deep accents. |
| Forest | `#004d40` | Primary dark. Headings on light, dark surfaces. |
| Brick | `#bd4a40` | Warm accent. Sub-elements, secondary CTAs. |
| Coral Deep | `#d95445` | Mid accent. Hover states, mid-tones. |
| Coral | `#f05c4d` | Primary warm. CTAs, key emphasis. |
| Coral Light | `#ff7061` | Brand light warm. Highlights, callouts. |
| Off-White | `#f5f5f5` | Primary light surface. Backgrounds, paper. |

### 3.2 Gradients

Use sparingly for hero blocks, focal CTAs, or atmospheric backgrounds.

- **Forest depth:** `#004d41` to `#00382f`
- **Brick to coral:** `#be4b41` to `#ff7061`
- **Coral wash:** `#ff7061` to `#f05c4d`
- **Coral triple:** `#ff7061` to `#f05c4d` to `#da5446`
- **Coral soft:** `#ff7061` to `#f05c4d`

### 3.3 Secondary palette

Use for tinted backgrounds, status indicators, and supporting graphics.

| Token | Hex | Usage |
|---|---|---|
| Blush | `#fde6e0` | Soft warm tint. Background washes. |
| Mint | `#e8f6f0` | Soft cool tint. Background washes, "healthy" states. |
| Hot Orange | `#fe5101` | High-saturation accent. Alerts, urgent indicators. |
| Deep Teal | `#024d44` | Cool dark. Alt text color on light backgrounds. |

### 3.4 Body-zone palettes (GTM domain mapping)

When generating a visual that is specific to a Dr. Growth body zone or its corresponding GTM domain, use the matching palette. Each palette has three shades: light (backgrounds, tints), mid (primary), dark (deep accents, text on light).

| Body zone | GTM domain | Light | Mid | Dark |
|---|---|---|---|---|
| Head/Brain | Strategy & Positioning | `#a493ff` | `#7257ff` | `#29129d` |
| Eyes | Market Vision | `#64c2ed` | `#2399ce` | `#04455e` |
| Hands/Arms | Execution & ABM | `#dcf3ea` | `#33bfb8` | `#068a86` |
| Lungs | Rhythm & Planning | `#b5e2a3` | `#37c707` | `#247b02` |
| Spine | Funnel & RevOps | `#ededed` | `#bfbfbf` | `#666666` |
| Mouth/Throat | Messaging & Enablement | `#ffaba8` | `#dc2119` | `#740903` |
| Legs/Feet | Scale & Velocity | `#ffe484` | `#ffc70a` | `#f5ab06` |
| Heart | Content Resonance | `#f195ba` | `#e64e8a` | `#b91257` |
| Immune | Narrative Defense | `#f366eb` | `#920789` | `#4e0b4b` |
| Digestive | Adoption/Expansion | `#ffb387` | `#de601a` | `#ad4001` |

**Selection rules:**

- Content about a specific body zone or its GTM domain: use that zone's palette as the dominant color story
- General brand content, mixed content, hero imagery: use the main palette
- Status, alerts, soft tinted blocks: use the secondary palette
- Never mix two zone palettes in the same visual unless the visual is explicitly comparing or connecting two zones

**Symptom-to-zone routing cheat sheet** (use to pick a palette from a brief, not a label):

| If the content is about ... | Use this zone |
|---|---|
| ICP, positioning, GTM strategy, "we don't know who we are" | Brain |
| Competitive landscape, market research, conversion path visibility | Eyes |
| Outbound execution, ABM, campaign delivery | Hands/Arms |
| Quarterly planning, cadence, sprint rhythm, weekly scorecards | Lungs |
| Funnel structure, RevOps, CRM, lifecycle stages, attribution | Spine |
| Messaging, sales enablement, narrative clarity, sales-marketing alignment | Mouth/Throat |
| PLG, demand generation velocity, paid scale | Legs/Feet |
| Content strategy, brand resonance, organic engagement | Heart |
| Investor narrative, PR, board communication | Immune |
| Onboarding, expansion revenue, retention, upsell | Digestive |

## 4. Typography

**Font family:** Poppins (Google Fonts).
**Fallback stack:** Inter, system-ui, sans-serif.

**Size scale:**

| Role | Size (px) | Weight |
|---|---|---|
| Title | 42 | 700 |
| Subtitle | 36 | 600 |
| Heading | 32 | 600 |
| Subheading | 24 | 600 |
| Section header | 20 | 600 |
| Body | 16 | 400 |
| Quote | 16 | 400 italic |

**Rules:**

- Tight kerning on titles, subtitles, headings
- Generous line-height (1.5) on body
- Quotes always italic, never bolded
- Never mix Poppins with another typeface in the same visual
- All-caps allowed only for small section labels (12 to 14px tracked +5%)

## 5. Visual style

### 5.1 Illustration

- Vintage medical diagram aesthetic (etching, anatomical linework) blended with flat modern shapes and bold labels
- 2px line weight as the default
- Corner radii 2 to 4px on geometric shapes
- Limited fills, let linework and labels do the work
- Use witty callouts as labels on diagrams ("Pipeline Leakage", "Attribution Amnesia", "Funnel Fracture", "CRM Fog", "Random Acts of Marketing")
- Body-map metaphor is a recurring structural device

### 5.2 Iconography

- Thin, geometric line icons with rounded joins
- 2px stroke standard
- Existing icon set is PNG (transparent background). Use as raster overlays. For programmatic recolor or scale-invariant rendering, SVG versions are recommended in future iterations.
- Available zone icons listed in Section 6.2
- Decoration line variants listed in Section 6.3

### 5.3 Composition

- Clean grid, generous whitespace
- Diagram callouts with bracket lines or dotted leaders
- ECG-style line variants as recurring pattern elements (see Section 6.3 for variant selection)
- Asymmetric layouts are fine, avoid centered-everything
- Limit to 2 to 3 colors per composition plus neutrals

### 5.4 Photography

- Use existing Adir headshots and body shots (see Section 6.4)
- Do not generate AI portraits of Adir
- Backdrop: clean, well-lit, professional but not corporate stock
- If a photo composition needs a backdrop fill, use Off-White or one of the soft tints from the secondary palette
- Transparent-background versions are available for compositing into branded visuals
- White-background versions are available for direct use

## 6. Asset inventory

All assets live in the public GitHub repo `adir-ron/dr-growth-brand-assets` on the `main` branch, currently in a flat structure (all files in root).

**Base URL (used to construct any asset path):**

```
https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/
```

**Browse the repo to see all available files:** https://github.com/adir-ron/dr-growth-brand-assets

### 6.1 Logo system

Four logo variants are available. URLs preserve original casing (case-sensitive).

| Variant | Use case | URL |
|---|---|---|
| Main logo | Default lockup (icon + wordmark) on light backgrounds | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/Main_Logo.png |
| Main logo negative | Same lockup, inverted for dark backgrounds | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/Main_Logo_Negative.png |
| Main icon | Stethoscope-to-funnel mark only (no wordmark). Use for avatars, favicons, watermarks, social stamps | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/Main_Icon.png |
| Main icon negative | Same icon, inverted for dark backgrounds | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/Main_Icon_Negative.png |

**Selection rules:**

- Default to **Main logo** on any light-background composition where space allows
- Use **Main icon** when space is tight (under ~120px wide), as an avatar, or as a stamp/watermark
- Use **Negative variants** whenever the composition background is Deep Pine, Forest, or any dark color where the standard logo would have insufficient contrast
- Do not generate substitute logos. If a layout calls for a logo treatment not covered by these variants (e.g. a stacked badge), use the icon and render the "Dr. Growth" wordmark in Poppins 700 Coral

### 6.2 Body-zone icons (PNG, transparent background)

Use the icon that matches the zone. All icons are PNG at the URLs below.

| Zone | URL |
|---|---|
| Brain | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/brain.png |
| Eyes | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/eyes.png |
| Hands/Arms | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/arms.png |
| Lungs | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/lungs.png |
| Spine | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/spine.png |
| Mouth | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/mouth.png |
| Legs/Feet | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/feet.png |
| Heart | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/heart.png |
| Immune | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/immunity.png |
| Digestive | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/digestion.png |

### 6.3 Decoration (line variants)

Six line elements are available. These serve as ECG-style decoration, transitions, dividers, and background texture.

| Variant | Color | Shape | URL |
|---|---|---|---|
| Line basic | Default | Standard ECG | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/line.png |
| Line coral ascending | Coral | Upward-trending | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/line-coral-ascending.png |
| Line coral gentle | Coral | Soft wave | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/line-coral-gentle.png |
| Line coral hollow | Coral | Outlined / hollow stroke | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/line-coral-hollow.png |
| Line green ascending | Green | Upward-trending | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/line-green-ascending.png |
| Line green scurve | Green | S-curve | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/line-green-scurve.png |

**Selection rules:**

- **Color match:** coral lines pair with coral-dominant compositions (CTA blocks, warm content, alert-adjacent contexts). Green lines pair with forest-dominant compositions (calm content, healthy/stable narrative, Lungs/Hands zone visuals).
- **Shape match:**
  - *Ascending* = growth, momentum, "results going up". Use for positive narrative beats, hero blocks, win-state callouts.
  - *Gentle* = calm, stability, ongoing rhythm. Use for stewardship or operating-cadence content.
  - *Hollow* = quieter accent. Use when the line should be felt but not loud (background texture, dividers).
  - *S-curve* = inflection, change, transition. Use for before/after narratives or transformation moments.
  - *Basic* = neutral default, when no specific connotation is needed.
- **One line per composition** as a rule. Don't stack multiple ECG variants in the same visual.

### 6.4 Photography

All shots are of Adir. Both transparent-background and white-background variants are available where listed.

**Headshots (shoulders and up):**

| Variant | URL |
|---|---|
| Green wardrobe, transparent background | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/headshot_green_transparent-background.png |
| Green wardrobe, white background | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/headshot_green_white-background.jpg |
| Orange wardrobe, transparent background | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/headshot_orange_transparent-background.png |
| Orange wardrobe, white background | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/headshot_orange_white-background.jpg |

**Half-body shots:**

| Variant | URL |
|---|---|
| Standard half-body, transparent background | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/half_body_shot_transparent-background.png |
| Doctor pose half-body, transparent background | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/doctor_half_body_shot_transparent-background.png |
| Zoomed doctor pose half-body, transparent background | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/zoom_doctor_half_body_shot_transparent-background.png |

**Full-body shot:**

| Variant | URL |
|---|---|
| Full body, transparent background | https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main/full_body_shot_transparent-background.png |

**Photo selection guidance:**

- Default to headshots for thumbnails, avatars, social profile imagery, blog author boxes
- Use "doctor pose" half-body shots for clinical or authority framing (workshop announcements, diagnostic content)
- Use standard half-body for warmer or approachable framing (testimonial layouts, intro content)
- Use full-body for hero compositions or large-frame contexts
- Match wardrobe color to the dominant brand context: green pairs naturally with Forest/Mint palette, orange pairs with Coral/Brick palette
- Always prefer transparent-background variants when compositing onto branded layouts

## 7. Image generation rules

When a skill is generating an image (poster, social card, blog header, diagram, illustration):

1. Determine intent: is this body-zone specific or general brand?
2. If body-zone specific, pull the matching palette from Section 3.4
3. If general, default to main palette
4. Include the Main icon (Section 6.1) as a watermark or recurring visual element when appropriate
5. Apply the illustration style from Section 5.1
6. If text is rendered, use Poppins with the scale from Section 4
7. Add a witty diagnostic callout if the composition supports it
8. Reference existing zone icons from Section 6.2 and decoration lines from Section 6.3 instead of generating new ones
9. If a photo of Adir is needed, pull from Section 6.4 rather than generating

**Default canvas sizes:**

- Social square: 1080 x 1080
- LinkedIn banner: 1584 x 396
- Story/reel: 1080 x 1920
- Blog header: 1600 x 900
- A4 PDF: 2480 x 3508 at 300dpi

## 8. Video generation rules

When a skill is generating a video or animated asset:

1. Frame the narrative as diagnose, prescribe, install, stabilize
2. Use the same color rules as images (Section 7)
3. Motion: respect prefers-reduced-motion principles, no aggressive flashing
4. ECG line animation is on-brand. Use any variant from Section 6.3 as an opening sweep, transition device, or recurring lower-third decoration
5. Body-map transitions: zooming into a specific body zone is on-brand for content that targets one GTM domain
6. Typography: Poppins at the sizes in Section 4
7. Pacing: clinical and confident, not frenetic
8. If Adir appears on camera, use existing footage. Never generate AI video of Adir.

**Default specs:**

- Aspect ratios: 16:9 (YouTube), 9:16 (Reels/Shorts), 1:1 (LinkedIn/IG feed)
- Resolution: 1080p minimum
- Frame rate: 30fps standard, 60fps for motion-heavy work

## 9. Anti-patterns (do NOT do)

The brand is "playful, not cringe." These violate that line:

- No cheesy stethoscope stock photos
- No gore, no real surgical procedure imagery, no clinical photography
- No cartoon doctors, no clipart-style mascots
- No overbearing hospital blues, no sterile white-on-blue medical UI
- No 3D renders, no gradients on everything, no drop shadows on the logo
- No mixing Poppins with another typeface
- No body-zone palettes mixed in the same visual unless intentionally comparing zones
- No AI-generated portraits or video of Adir
- No buzzword soup in callouts ("synergize", "leverage", "unlock value")
- No emoji as decorative element in formal brand visuals
- No em-dashes in body copy. Use commas, colons, or parentheses.
- No stacking multiple ECG line variants in the same composition
- No substitute logos. Use the four logo variants in Section 6.1 or the icon-plus-wordmark fallback described there.

## 10. Quick reference for skills (YAML)

```yaml
brand: dr-growth
font_family: Poppins
font_fallback: [Inter, system-ui, sans-serif]

asset_base_url: "https://raw.githubusercontent.com/adir-ron/dr-growth-brand-assets/main"
repo_browse_url: "https://github.com/adir-ron/dr-growth-brand-assets"
repo_api_url: "https://api.github.com/repos/adir-ron/dr-growth-brand-assets/contents"

main_palette:
  deep_pine: "#00382e"
  forest: "#004d40"
  brick: "#bd4a40"
  coral_deep: "#d95445"
  coral: "#f05c4d"
  coral_light: "#ff7061"
  off_white: "#f5f5f5"

secondary_palette:
  blush: "#fde6e0"
  mint: "#e8f6f0"
  hot_orange: "#fe5101"
  deep_teal: "#024d44"

gradients:
  forest_depth: ["#004d41", "#00382f"]
  brick_to_coral: ["#be4b41", "#ff7061"]
  coral_wash: ["#ff7061", "#f05c4d"]
  coral_triple: ["#ff7061", "#f05c4d", "#da5446"]
  coral_soft: ["#ff7061", "#f05c4d"]

body_zones:
  brain:     { domain: "Strategy & Positioning",       file: "brain.png",     light: "#a493ff", mid: "#7257ff", dark: "#29129d" }
  eyes:      { domain: "Market Vision",                file: "eyes.png",      light: "#64c2ed", mid: "#2399ce", dark: "#04455e" }
  hands:     { domain: "Execution & ABM",              file: "arms.png",      light: "#dcf3ea", mid: "#33bfb8", dark: "#068a86" }
  lungs:     { domain: "Rhythm & Planning",            file: "lungs.png",     light: "#b5e2a3", mid: "#37c707", dark: "#247b02" }
  spine:     { domain: "Funnel & RevOps",              file: "spine.png",     light: "#ededed", mid: "#bfbfbf", dark: "#666666" }
  mouth:     { domain: "Messaging & Enablement",       file: "mouth.png",     light: "#ffaba8", mid: "#dc2119", dark: "#740903" }
  legs:      { domain: "Scale & Velocity",             file: "feet.png",      light: "#ffe484", mid: "#ffc70a", dark: "#f5ab06" }
  heart:     { domain: "Content Resonance",            file: "heart.png",     light: "#f195ba", mid: "#e64e8a", dark: "#b91257" }
  immune:    { domain: "Narrative Defense",            file: "immunity.png",  light: "#f366eb", mid: "#920789", dark: "#4e0b4b" }
  digestive: { domain: "Adoption/Expansion",           file: "digestion.png", light: "#ffb387", mid: "#de601a", dark: "#ad4001" }

type_scale:
  title:          { size: 42, weight: 700 }
  subtitle:       { size: 36, weight: 600 }
  heading:        { size: 32, weight: 600 }
  subheading:     { size: 24, weight: 600 }
  section_header: { size: 20, weight: 600 }
  body:           { size: 16, weight: 400 }
  quote:          { size: 16, weight: 400, italic: true }

logo:
  main:          { file: "Main_Logo.png",          use: "Default lockup on light backgrounds" }
  main_negative: { file: "Main_Logo_Negative.png", use: "Same lockup on dark backgrounds" }
  icon:          { file: "Main_Icon.png",          use: "Icon only, for avatars and watermarks on light backgrounds" }
  icon_negative: { file: "Main_Icon_Negative.png", use: "Icon only, on dark backgrounds" }

decoration:
  line_basic:           { file: "line.png",                  color: "default", shape: "standard ecg", connotation: "neutral" }
  line_coral_ascending: { file: "line-coral-ascending.png",  color: "coral",   shape: "ascending",    connotation: "growth, momentum" }
  line_coral_gentle:    { file: "line-coral-gentle.png",     color: "coral",   shape: "gentle wave",  connotation: "calm, stability" }
  line_coral_hollow:    { file: "line-coral-hollow.png",     color: "coral",   shape: "hollow",       connotation: "background texture" }
  line_green_ascending: { file: "line-green-ascending.png",  color: "green",   shape: "ascending",    connotation: "growth, momentum" }
  line_green_scurve:    { file: "line-green-scurve.png",     color: "green",   shape: "s-curve",      connotation: "transition, inflection" }

photography:
  headshots:
    green_transparent:  "headshot_green_transparent-background.png"
    green_white:        "headshot_green_white-background.jpg"
    orange_transparent: "headshot_orange_transparent-background.png"
    orange_white:       "headshot_orange_white-background.jpg"
  half_body:
    standard:           "half_body_shot_transparent-background.png"
    doctor_pose:        "doctor_half_body_shot_transparent-background.png"
    doctor_pose_zoom:   "zoom_doctor_half_body_shot_transparent-background.png"
  full_body:
    standard:           "full_body_shot_transparent-background.png"

pending_assets:
  utility_icons: "Funnel, Shield, Loop not yet in repo"
```

---

**Brand owner:** Adir Ron, Dr. Growth
**Asset repo:** https://github.com/adir-ron/dr-growth-brand-assets
**Last updated:** 2026-05-12
