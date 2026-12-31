<div align="center">

# award-craft

**A Claude Code plugin that builds and elevates Awwwards-level landing pages, and refuses to call one done until it passes a visual verify loop.**

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![Version](https://img.shields.io/badge/version-0.8.0-informational)
![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757)
![Skills](https://img.shields.io/badge/skills-6-blueviolet)

Fixed target stack: **Next.js · Tailwind · GSAP · Lenis** · optional **React Three Fiber**

[Requirements](#requirements) · [Install](#install) · [Commands](#commands) · [Workflow](#recommended-workflow) · [The flow](#the-flow) · [Doctrine](#doctrine-sources) · [Versioning](#versioning)

</div>

---

award-craft writes the page's story as well as its code: a guided intake, a landing script, three rendered compositions of the first viewport, and a single design-plan gate where you approve what gets built. After that it builds from recipes, generates art-directed assets through Higgsfield, and every run ends in a mandatory visual verify loop: **no page ships on "the build succeeded" alone.**

```mermaid
flowchart LR
    A["Preflight"] --> B["Intake<br/>script · brand · interview"]
    B --> C["3 rendered comps"]
    C --> G{{"Design-plan gate<br/>your one approval"}}
    G --> D["Build<br/>recipes"]
    D --> E["Assets<br/>Higgsfield MCP"]
    E --> V["Verify loop<br/>screenshot · grade · fix"]
    V -->|"fails a check"| V
    V --> R["Report"]
```

| Skill | Role |
|---|---|
| [`craft`](skills/craft/SKILL.md) | Orchestrator: build a new landing end to end |
| [`elevate`](skills/elevate/SKILL.md) | Orchestrator: gap-analyse and improve an existing Next.js landing |
| [`direction`](skills/direction/SKILL.md) | Design plan: tokens, motion identity, art direction, wireframes, signature moment, comps |
| [`build-recipes`](skills/build-recipes/SKILL.md) | Fixed-stack construction from the approved plan |
| [`assets`](skills/assets/SKILL.md) | Generate, refine and integrate media via Higgsfield MCP |
| [`verify`](skills/verify/SKILL.md) | Mandatory screenshot → critique → fix → re-shoot loop |

## Requirements

- Claude Code.
- Skills [gsap-skills](https://github.com/greensock/gsap-skills) and
  [impeccable](https://github.com/pbakaus/impeccable) **v4 or later** installed.
  award-craft shares `PRODUCT.md` and `DESIGN.md` with impeccable and runs its
  detector during verify, so v4's file contract is a hard requirement — the
  preflight reads impeccable's version and stops below 4.0.
- Higgsfield MCP connected (asset generation — hero images, textures,
  background loops).
- Optional: `ffmpeg` on PATH (scroll-video frame extraction — becomes required
  if your signature moment is a scroll-video); remotion / hyperframes for
  custom video (not integrated yet).

Preflight checks these at the start of every run and reports what's missing
before doing any work.

## Install

```
/plugin marketplace add alanvaa06/award-craft
/plugin install award-craft@award-craft
```

Local dev alternative:

```bash
git clone https://github.com/alanvaa06/award-craft
```
```
/plugin marketplace add /path/to/award-craft
/plugin install award-craft@award-craft
```

> [!WARNING]
> **Testing unreleased changes:** installed plugins are served from
> `~/.claude/plugins/cache/award-craft/award-craft/<version>/`, NOT from your
> working tree. Editing a skill on a branch and then running
> `/award-craft:craft` silently runs the last installed version — the run looks
> like a test of your changes and is not one. Either bump the version and
> reinstall from the local marketplace, or follow the working-tree SKILL.md
> files directly for the run. Check which copy is live: the skill announces its
> base directory when it loads.

## Commands

Two entry points. Start here unless you know you want a single stage.

| Command | What it does |
|---|---|
| `/award-craft:craft <brief> [@docs] [--brand <path>]` | Build a new landing page from nothing. Asks what you're selling, writes the script if you don't have one, proposes a design plan, waits for your approval on both, then builds it, generates the images, and checks the result on screen. |
| `/award-craft:elevate [path]` | Take a page you already have and make it better. Reads the code, lists what's weak against the Awwwards checklist, you pick what to fix, it fixes and re-checks. |

The four stages below run automatically inside `craft` and `elevate`. Call one
directly when you only want that piece redone.

| Command | What it does |
|---|---|
| `/award-craft:direction` | Decides how the page should look, move, and sound — colors, fonts, spacing, the motion feel, how the writing should read, a rough box-drawing layout per section, and the one moment meant to be memorable. Writes the plan; writes no code. Needs `PRODUCT.md`. |
| `/award-craft:build-recipes` | Writes the actual code from the approved plan, on the fixed stack. Never runs before a plan is approved. |
| `/award-craft:assets <slot>` | Makes the images and video the page needs (hero shot, texture, background loop, product shot) via Higgsfield, and drops them into place. Locks reusable references first (environment, product, recurring prop or person) so the set reads art-directed rather than stock. Also refines a slot from feedback (`/award-craft:assets hero "what was wrong"`) — cosmetic feedback regenerates immediately, feedback that changes the shot spec waits for your approval first. Needs a `DESIGN.md` with asset slots. |
| `/award-craft:verify` | Screenshots the page on desktop and mobile, grades it against a checklist, fixes what fails, screenshots again. Repeats until it passes. A build that compiled is not done — only a passing screenshot is done. |

## Recommended workflow

### Building a new page

```
/award-craft:craft "<what you're selling>" @script.md --brand ../brand-kit
```

1. **Bring a script if you have one.** Pass it as `@script.md`. Its sections
   become the page sections. No script is fine — it writes one for you
   (`docs/guion.md`) from the interview, and you approve it before any code.
2. **Point at your brand.** `--brand <path>` imports colors, type, and voice as
   local copies. The plugin reads that folder, never writes to it. No brand
   source? It builds one with you.
3. **Answer the intake questions.** Offer, audience, primary CTA, tone in three
   adjectives, references and anti-references, which section is the climax, and
   how much your visitors already know when they land. One at a time. Answer
   honestly — the anti-references matter as much as the references.
   **Say things in your own words, and paste real customer quotes if you have
   them.** Your exact phrasing gets recorded verbatim and reused: headlines
   lifted straight from how customers actually talk beat professionally written
   ones in every test that survived verification.
4. **Review the design plan and the script together. This is the only stop.**
   Colors, motion feel, how the writing should read, the section-by-section
   copy, and the one signature moment — which sits on the story's climax, so
   the page's biggest animation lands on its biggest line. Push back here and
   iterate: changing the plan is cheap, changing a built page is not.
   **You also get three rendered pictures of the first viewport** (unless you
   declined the ~3 credits at intake) — same colors and type in all three, only
   the composition differs, each labelled with what it tests. You pick the one
   that gets built, or a combination. Approving a description you never saw is
   how a page ends up "not what I pictured" after it is already coded. On
   approval `DESIGN.md` is written and locked in — in the shared
   [DESIGN.md spec](https://github.com/google-labs-code/design.md) format, so
   impeccable reads the same file instead of fighting over it. An existing
   `DESIGN.md` is never overwritten without asking.
5. **Everything after runs on its own:** code, then images, then the verify
   loop. Watch it screenshot, grade, fix, and re-shoot.
6. **Read the final report.** It flags where the landing drifted from your
   brand source. Drift that turned out well is worth promoting back into the
   brand kit — that's a decision you make and apply yourself.

### Improving a page you already have

```
/award-craft:elevate ./apps/web
```

1. **Next.js only.** Anything else stops at the read step.
2. **Read the gap analysis** — what the page has, what's missing, what's wrong,
   each with a `file:line`. Copy is graded too, not just the visuals.
3. **Pick your items at the gate.** They're ranked by impact against effort. Take
   the top few rather than everything; you can re-run.
4. **Applied, then verified** automatically, ending with a before/after score
   and side-by-side screenshots.

### Re-running one stage

Once a project has `PRODUCT.md` and `DESIGN.md`, call stages directly:

| You want | Run |
|---|---|
| Check a page you hand-edited | `/award-craft:verify` |
| Regenerate one image | `/award-craft:assets hero` |
| Regenerate an image you didn't like | `/award-craft:assets hero "what was wrong"` |
| Rethink the look and voice, keep the structure | `/award-craft:direction`, then `/award-craft:build-recipes` |
| Rebuild a section from an unchanged plan | `/award-craft:build-recipes` |

Two rules worth keeping: never run `build-recipes` before a design plan is
approved, and never call a page done on a green build — only `verify` decides
that.

## The flow

```
 preflight
    │  (CORE: gsap-skills, impeccable v4+ — stop if missing or older)
    │  (asset CORE: Higgsfield MCP — warn + mark assets blocked)
    ▼
 intake
    │  script (@docs) or written for you + brand source (PRODUCT.md/DESIGN.md,
    │  --brand import, or interview) + comprehension questions, one at a time,
    │  incl. awareness stage, your verbatim wording, and the comp
    │  authorization (~3 credits — asked here so it never becomes a second stop)
    ▼
 comps (3 rendered compositions of the first viewport, world fixed)
    ▼
 design plan + script + comps ══ GATE — human approval, only one ═══════════
    │  look, motion, voice, section copy, signature moment on the climax,
    │  WHICH COMPOSITION gets built, video tier menu (priced live) + credit
    │  ceiling approved with the plan
    │  DESIGN.md written on approval + fidelity inventory recorded
    ▼
 build (recipes)
    │  comp approved → reproduce the first viewport against it before any
    │  motion; screenshot vs comp is the authority, not the model's conviction
    ▼
 assets
    │  Higgsfield MCP — visual-DNA brief per slot; cost preflight hard-stops
    │  if the ceiling or balance would be exceeded
    ▼
 verify (mandatory, never skipped)
    │  build → screenshot desktop+mobile → critique vs checklist (+ impeccable's
    │  detector, + section-by-section side-by-side against the comp) → fix →
    │  re-shoot → rename verified_ → loop (max 3/issue) → reduced-motion pass
    ▼
 report
```

`craft` builds from zero; `elevate` runs the same gate + verify shape against
an existing page, starting from a gap-analysis instead of a blank intake.

## Doctrine sources

Skills and references are distilled from a private research vault: GSAP
official docs and forums, Awwwards evaluation pages, and engineering blogs on
scroll and motion craft. Claims marked `verified` in the references passed a
3-vote adversarial verification pass before being written down. The WebGL /
React Three Fiber reference is practitioner consensus, not independently
verified — treat it as a starting point, not doctrine. Calibration dials,
layout/copy checks and elevate lever ordering are distilled from
[taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT).

Copy doctrine comes from the same vault: Ogilvy, Schwartz's awareness and
sophistication stages, Wiebe's PAS agitation sequence, Shapiro's hero tests,
Miller's grunt test. Two honest caveats. First, none of it originates after
2021 — copywriting fundamentals move slowly, but current award-site copy
practice is under-represented, and every A/B percentage quoted is a single
self-reported test without published statistics. Second, four sub-topics found
no verifiable doctrine at all and are written down as gaps rather than filled
with invention: LatAm bilingual register (tú/usted, false friends), the
methodology for turning brand adjectives into verbal rules, modern AI-copy-tell
lists, and per-section word budgets. The plugin's "verbal identity" section is
built by analogy with motion identity and labeled as such — a working
structure, not established doctrine.

## Versioning

Semantic versioning — see [CHANGELOG.md](CHANGELOG.md).

| Version | What it added |
|---|---|
| v0.1 | Six skills, the design-plan gate, recipe build, Higgsfield assets, the 12-check verify loop |
| v0.2 | Calibration dials, design read, layout/copy checks 13-18, elevate lever ordering |
| v0.3 | The narrative layer: gated script, verbal identity, copy doctrine, checks 19-21 |
| v0.4 | Art-directed assets: reference elements, shot specs at the gate, model routing, checks 22-23 |
| v0.5 | Credit ceiling approved at the gate; cost preflight with hard stop |
| v0.6 | Video tier menu priced at the gate; ceiling derived from picks |
| v0.7 | Refine mode: regenerate assets from feedback, classified before spending |
| v0.8 | Comp round: three rendered first-viewport compositions approved at the gate; `DESIGN.md` in the shared spec format for impeccable v4 interop; checks 24-25 |

Scope and NO-goals: [v0.1 design](docs/superpowers/specs/2026-08-06-award-craft-design.md) ·
[v0.2 taste-skill integration](docs/superpowers/specs/2026-08-06-taste-skill-integration.md).

## Development

[`validate.mjs`](validate.mjs) is a dependency-free structural acceptance test for the plugin (manifests, skills, references, templates). Exit 0 means all green:

```bash
node validate.mjs
```

```
├── .claude-plugin/   # plugin.json, marketplace.json
├── skills/           # craft, elevate, direction, build-recipes, assets, verify (+ references/)
├── templates/        # DESIGN.md, PRODUCT.md and design-plan templates
├── tests/            # golden-brief.md
└── docs/superpowers/ # design specs and plans
```

## License

MIT — see [LICENSE](LICENSE).

---

<div align="center">

Built by **Alan Vazquez, CFA** · [@alanvaa06](https://github.com/alanvaa06)

</div>
