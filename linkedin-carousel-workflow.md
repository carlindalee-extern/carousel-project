# LinkedIn Carousel Workflow
## AI-Assisted Content → HTML Design → Figma Finesse → Post

This document describes a complete workflow for producing polished LinkedIn carousels
using Claude (claude.ai chat) for strategy and copywriting, Claude Code for HTML
production, Figma for final polish, and a Figma HTML plugin for export.

Feed this file into Claude Code (or a fresh Claude chat) as project context.

---

## Overview

```
Audience + Topic
     ↓
Design Language Doc (locked once)
     ↓
Post Strategy + Slide Map (per post)
     ↓
Slide Copywriting (per post)
     ↓
HTML Carousel Build (Claude Code)
     ↓
Figma Finesse (optional but recommended)
     ↓
Export as images → LinkedIn post
```

---

## Step 1 — Define Your Audience and Series

Before writing anything, lock down:

- **Who is reading this?** (job title, seniority, industry, what they care about)
- **What is the series about?** (the overarching theme across multiple posts)
- **What is your voice?** (practitioner, not consultant; personal, not branded; honest about what you don't know)
- **What is your posting cadence?** (weekly, biweekly — set it and don't change mid-series)

Write a short brief (3–5 sentences) you can paste into any new Claude session to
re-establish context fast.

**Example brief:**
> I'm a consultant at [Firm] working on [topic]. I'm writing a build-in-public LinkedIn
> series documenting my real experience building [X]. My audience is senior marketers and
> digital leaders who use enterprise tools but don't code. Voice: practitioner, personal,
> no buzzwords, no firm branding. Series name: BUILD IN PUBLIC.

---

## Step 2 — Create a Design Language Doc (one-time)

This is the most important step. Do it once, lock it, never change it mid-series.

Ask Claude to help you define and document:

### Colour Tokens
```
--bg         background (warm off-white)
--surface    inset/card background (slightly darker)
--rule       dividers and borders
--text-1     primary text (near black)
--text-2     secondary text
--text-3     metadata / tertiary
--accent     brand green / teal
--accent-lt  light tint of accent (for callout backgrounds)
--accent-dk  dark version of accent (for close slide background)
--neg        red/dark (for warnings, strikes, negatives)
```

Provide exact hex values and name the file `design-language-v1-locked.md`.

### Typography
- Headlines: Space Mono 700 (monospace, bold)
- Body: IBM Plex Mono 400/500
- Both available free on Google Fonts
- Minimum body size: 10.5px at 540px slide width

### Slide Anatomy
```
[TOPBAR]  series tag LEFT · nothing or counter RIGHT  · 1px rule below
[CONTENT ZONE]  44px margins all sides, top: 98px, bottom: 88px
[BTMBAR]  author name LEFT · slide counter (XX/XX) RIGHT · 1px rule above
```

- Slide 1 (cover): topbar shows series name LEFT, subtitle RIGHT (e.g. "CAMPAIGN BRIEF")
- All other slides: topbar shows section tag LEFT only, no right content
- Btmbar: author name LEFT, `XX / XX` counter RIGHT
- Cover slide btmbar right: `SWIPE →` instead of counter

### Slide Types to define upfront
1. Cover — large headline, left-bar lede quote
2. Diagram / visual — minimal text, most info in SVG
3. List — numbered or bulleted content
4. Comparison — split columns or tiered rows
5. Stats — large numbers, source attribution
6. Close — dark background (accent-dk), closing question

### Rules that never change
- No centred text — everything left-aligned
- No rounded corners
- One accent-coloured word or phrase per slide maximum
- Sharp divider lines between sections
- No bold/italic overuse — use font weight and colour hierarchy instead

Save this as a `.md` file. Reference it in every Claude Code session.

---

## Step 3 — Post Strategy and Slide Map

For each post, before writing any copy, do a slide map in Claude chat first.

Prompt template:
```
I'm writing post [N] in my [series name] series.
Context: [paste your series brief]
Post topic: [one sentence]
My POV: [what I want the reader to walk away thinking]
Audience assumption: [what they already know coming in]

Help me map 6–8 slides. For each slide give me:
- A section tag (topbar label)
- A headline
- The main content (what goes on the slide, not the full copy yet)
- Any visual / diagram idea
```

Iterate on the slide map before touching copy. It's much easier to restructure at this
stage than after copy is written.

**Slide map conventions:**
- Slide 1: always the cover / hook
- Slide 2: context or setup (answers "why does this matter?")
- Slides 3–N-2: the meat (frameworks, options, comparisons, process)
- Slide N-1: the future / stakes / numbers
- Slide N: close with a question (dark background)

---

## Step 4 — Slide Copywriting

Once the slide map is locked, write copy per slide in Claude chat.

Prompt template:
```
Here is my locked slide map: [paste map]
Here is my design language doc: [paste or reference]

Write the full per-slide copy. For each slide:
- Keep it to what fits on a 540x540px slide
- No prose paragraphs — short punchy lines only
- The visual does the content work; copy supports it
- Max 3–4 bullet points per slide
- No bullet points longer than one line where possible
```

**Copy rules:**
- En-dash (–) not em-dash (—)
- No "I'm excited to share", no buzzwords, no consulting-speak
- First person, practitioner voice
- Short sentences — if it needs a comma, consider splitting it
- Closing question on final slide should be genuinely curious, not rhetorical

After copy is written, critique each slide:
- Does the headline carry the point on its own?
- Is there anything that could be cut without losing meaning?
- Does the sequence make sense if you read only the headlines?

---

## Step 5 — HTML Build (Claude Code)

### Setup

Create a project folder with:
```
/my-carousel-series/
  CLAUDE.md              ← feed to Claude Code at session start
  design-language.md     ← your locked design doc
  post-01.html
  post-02.html
  ...
```

### CLAUDE.md template

```markdown
# LinkedIn Carousel Series

## Design System
See design-language.md for all colour tokens, typography specs, and slide anatomy rules.
These are LOCKED. Do not deviate without explicit instruction.

## Fonts
Space Mono 700 (headlines) + IBM Plex Mono 400/500 (body)
Load via Google Fonts CDN in every HTML file.

## Slide Dimensions
540 × 540px per slide. All slides stacked vertically in one HTML file.
Slides separated by a .slide-label div showing "XX / XX – Section Name".

## Build Rules
- Topbar: section tag LEFT, nothing RIGHT (except cover slide)
- Btmbar: author name LEFT, XX/XX counter RIGHT (cover: SWIPE → right)
- 44px margins
- No rounded corners, no centred text, no gradients
- Sharp 1px rule lines in var(--rule) colour
- SVG diagrams inline, no external images
- Emoji allowed sparingly on cover slides (3D / object style)

## Colour Tokens
[paste your hex values here]

## Per-Post Context
[paste slide map and copy for the current post]
```

### Build process

1. Start Claude Code session: `claude` in your project folder
2. Paste your CLAUDE.md context
3. Provide the slide-by-slide copy
4. Claude Code generates the full HTML file
5. Open in browser, screenshot each slide at 540×540
6. Iterate on any slides that need adjustments

### Common HTML patterns to request

- **Cover slide**: large h1, left-border lede quote, no content zone — center vertically
- **2×2 card grid**: for 4-point framework slides (icon + label + body per card)
- **Tiered option rows**: level badge + tool name + 1-line description, divider between rows
- **Numbered process flow**: stage number box + connector line + title + body
- **3-column stat block**: bordered grid, large number + label + source per column
- **Split comparison columns**: two cols with logo + name header + bullet list items
- **Dark close slide**: accent-dk background, all text in white/rgba variants
- **Branded accent slides**: for platform-specific slides (e.g. MS blue bg, Google teal bg)

### Colour-accent slides (for platform comparisons etc.)

When a pair of slides should read as a visual unit (e.g. Microsoft slide + double-click):
- Give both the same tinted background colour
- Use brand colour for topbar tag text and border accents
- Second slide topbar tag uses a continuation marker: `Tool Name ↳`
- Second slide btmbar right: normal counter

---

## Step 6 — Figma Finesse

### Plugin to use
**HTML to Figma** (by Builder.io) — converts your HTML file directly into Figma frames.

Install from Figma Community: search "HTML to Figma"

### Workflow

1. Open your HTML in browser
2. In Figma, create a new file with a 540×540 frame per slide
3. Run the HTML to Figma plugin and paste your HTML
4. Each slide renders as an editable Figma frame
5. Fine-tune:
   - Tighten any text that wrapped awkwardly
   - Adjust spacing between elements
   - Swap any emoji that rendered wrong
   - Add any illustration / 3D emoji touches Claude Code couldn't do
   - Check that brand colours match your locked tokens exactly

### Export
- Select all slide frames
- Export as PNG, 2× resolution
- Name files: `post-XX-slide-01.png` through `post-XX-slide-0N.png`

---

## Step 7 — LinkedIn Post Copy

Write the LinkedIn body text in Claude chat (not Claude Code).

Prompt template:
```
Here are my 9 slides: [paste slide copy or reference PDF]
Write a LinkedIn post to accompany this carousel.

Rules:
- The carousel does the content work. The post is a summary with highlights.
- ~200–280 words max
- No retelling of every slide — just the hook, the key insight, the stakes
- 5–8 emojis max, spaced through the post naturally
- End with a genuine open question to invite comments
- Voice: [your voice brief]
- No "I'm excited to share", no buzzwords
- En-dash (–) not em-dash (—)
```

**Post structure that works:**
1. Hook line (1–2 sentences, what happened / what you tried)
2. The key unlock or insight (2–3 sentences)
3. 1–2 specific highlights from the carousel (not a full retelling)
4. The stakes or "why this matters" (2–3 sentences, optionally with a stat)
5. Your personal next move (1–2 sentences, builds series continuity)
6. Horizontal rule + closing question

---

## Step 8 — Posting

### Before posting checklist
- [ ] All slides export cleanly at 2× (no blurry text)
- [ ] Slide counter is correct (01/09 through 09/09)
- [ ] Author name is consistent across all slides
- [ ] Cover slide btmbar says SWIPE → not a counter
- [ ] No internal notes or "[LIKE DELOITTE]" placeholders left in
- [ ] LinkedIn post copy reviewed for en-dashes vs em-dashes
- [ ] Closing question is genuinely curious, not rhetorical

### LinkedIn upload
- Upload slides in order (LinkedIn lets you drag to reorder)
- Paste post copy into the text field — do not add manual line breaks; let LinkedIn wrap
- Add 3–5 hashtags at the end (below the rule)
- Post natively — do not use a scheduling tool if you want LinkedIn to favour reach

---

## Maintaining Series Continuity

After each post ships:

1. **Update your brief** with what the last post covered and what the next post should
   reference back to
2. **Note any design decisions** made during production that deviate from the locked doc
   (so you can update the doc or consciously revert next time)
3. **Save your shipped PDF** — LinkedIn carousels can be saved as PDF from within the
   post. Use this as the canonical reference for the design, not the HTML (which may
   differ slightly after Figma finesse)
4. **Log the closing question** from each post — your next post's hook should implicitly
   answer or build on it

---

## Workflow Summary (quick reference)

| Step | Tool | Output |
|------|------|--------|
| 1. Series brief | Claude chat | 1-paragraph context doc |
| 2. Design language | Claude chat | `design-language-v1-locked.md` |
| 3. Slide map | Claude chat | 6–8 slide outline |
| 4. Copy | Claude chat | Per-slide text, locked |
| 5. HTML build | Claude Code | `post-XX.html` |
| 6. Figma finesse | Figma + HTML to Figma plugin | Polished frames |
| 7. LinkedIn copy | Claude chat | 200–280 word post body |
| 8. Export + post | Figma → LinkedIn | Live post |

---

## Tips From Production

- **Lock the design doc before building anything.** Changing colours or fonts mid-series
  means rebuilding every prior slide. Don't do it.
- **Slide map first, copy second, HTML last.** Restructuring at the slide map stage costs
  5 minutes. Restructuring at the HTML stage costs an hour.
- **The headline should carry the point alone.** If someone reads only the headlines in
  sequence, they should understand the post's argument. Test this before finalising.
- **Less copy on each slide than you think.** If you're tempted to add another sentence,
  cut one instead. The discomfort of sparse slides usually means the design is working.
- **Diagrams > prose for complex concepts.** An inline SVG diagram built by Claude Code
  communicates more than three bullet points and looks far better.
- **The dark close slide is the most important slide.** Spend extra time on the headline
  and the closing question. That's what people screenshot and share.
- **Feed your shipped PDF back to Claude** when starting the next post. It's a better
  reference than the HTML because it reflects all Figma finesse decisions.
- **Series continuity beats one-off polish.** A slightly imperfect post that references
  the last one and teases the next one outperforms a perfect standalone post every time.
