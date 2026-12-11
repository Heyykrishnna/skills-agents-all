# Agent Skills Collection (`skills-agents-all`)

A centralized, multi-agent repository of engineering, architecture, planning, security, UI, and writing skills.

Canonical skill definitions live in [`.agents/skills/`](.agents/skills/) and are symlinked into [`skills/`](skills/), `.claude/skills/`, `.bob/skills/`, `.devin/skills/`, `.grok/skills/`, and `.hermes/skills/` so multiple coding agents consume a single source of truth. Routing rules and working standards are defined in [`AGENTS.md`](AGENTS.md).

---

## Featured: System Design Skill

[`system-design`](.agents/skills/system-design/SKILL.md) is a unified, first-principles distributed-systems design skill built around a 6-step reasoning loop (**Clarify -> Estimate -> High-Level Design & APIs -> Trade-offs -> Failure Modes & Observability -> Iterate & Coverage Sweep**) rather than memorized architecture diagrams.

### What is included

- **Core reasoning & guardrails** ([`references/method/`](.agents/skills/system-design/references/method/)):
  - Six-step reasoning loop & 45-minute session time budget (`reasoning-loop.md`)
  - Ten system-design failure modes, 0–5 quality rubric, and Quick Diagnostic (`failure-modes.md`)
  - Trade-off articulation framework: `Decision | Solves | Worsens | Change it when…` (`tradeoff-framework.md`)
  - Collaboration & constraint-pivot playbook (`collaboration-playbook.md`)
  - Cross-block synthesis cascades and index (`building-blocks-index.md`)
  - End-to-end news feed walkthrough (`worked-example-news-feed.md`)
- **20 Bottom-Up Architectural Building Blocks (L0–L7)** ([`references/blocks/`](.agents/skills/system-design/references/blocks/)):
  - **L0 Frame:** `requirements-scoping` (with clarifying-question catalog), `back-of-the-envelope`
  - **L1 Edge:** `dns`, `load-balancing`, `content-delivery`
  - **L2 Services:** `api-design`, `service-decomposition`
  - **L3 State:** `data-storage`, `caching`, `blob-store`, `sequencer`, `sharded-counters`, `distributed-search`
  - **L4 Async:** `messaging-streaming`, `task-scheduling`
  - **L5 Correctness:** `consistency-coordination`
  - **L6 Ops:** `resilience-failure`, `observability`, `distributed-logging`
  - **L7 Growth:** `scaling-evolution` (9-rung bottleneck ladder)
  - Each component block includes a decision guide (`guide.md`), internals (`deep-dive.md`), and modular cloud-provider mappings (`providers/{generic,aws,azure,gcp,temporal}.md`).
- **Deterministic Back-of-the-Envelope Calculator** ([`scripts/botec.py`](.agents/skills/system-design/scripts/botec.py)):
  ```bash
  python3 .agents/skills/system-design/scripts/botec.py \
    --dau 150e6 --actions 2 --peak 2 --obj-bytes 1e6 \
    --media-frac 0.10 --retention-days 1825 --server-qps 1000 --json
  ```
  Verified against its golden fixture (`expected_outputs/twitter_scale.json`) via:
  ```bash
  python3 .agents/skills/system-design/scripts/test_botec.py
  ```
- **Self-Contained HTML+SVG Diagram Engine** ([`references/diagram/`](.agents/skills/system-design/references/diagram/) & [`assets/diagram-template.html`](.agents/skills/system-design/assets/diagram-template.html)):
  - Offline-ready dark-theme SVG canvas with semantic component colors, arrow masking, and optional interactive comment mode (`interactive.md`).
- **Document Templates** ([`assets/`](.agents/skills/system-design/assets/)):
  - `requirements-template.md` and `design-doc-template.md` with built-in validation gates.

---

## Featured: Frontend Design Skill

[`frontend-design`](.agents/skills/frontend-design/SKILL.md) synthesizes 25 specialized UI, motion, performance, stability, and cross-platform disciplines (Emil Kowalski design engineering, Apple Fluid Interfaces, `transitions.dev`, Expo/React Native Reanimated, and modern Swift 6) into one cohesive skill.

### What is included

- **Core Philosophy & Apple Fluid Interfaces** ([`references/philosophy/`](.agents/skills/frontend-design/references/philosophy/)): Frequency/purpose gates, custom easing curves, velocity handoff, momentum projection, rubber-banding, translucent materials, optical typography, and `learn-taste` session-rule capture.
- **UI Foundations & Prototyping** ([`references/ui-foundation/`](.agents/skills/frontend-design/references/ui-foundation/)): Curated UI library selection (`base-ui`, `cmdk`, `sonner`, `motion`, `NumberFlow`, `dnd-kit`, `virtuoso`), isolated 3–5 variant prototyping with the verbatim dark-glass picker ([`assets/picker/PICKER.md`](.agents/skills/frontend-design/assets/picker/PICKER.md)), complete Sonner guide/API, and 11 mobile-web native fixes.
- **Web Motion, Choreography, Gestures & Performance** ([`references/motion/`](.agents/skills/frontend-design/references/motion/)): 7-step animation builder, Lead/Support/Decoration/Static choreography, track-vs-release gestures, halfway interruption testing, 8ms/16.7ms frame-budget debugging, and reverse-lookup animation vocabulary.
- **Quality Audits, Layout Shift & Worst-Case Stress Testing** ([`references/quality-audits/`](.agents/skills/frontend-design/references/quality-audits/)): Strict diff review, whole-app motion audit + plan template, restrained opportunity hunting, safe subtraction, Playwright Slow-4G CLS harness + before/after video workflow, and realistic worst-case UI breaking behind a dev toggle.
- **Transitions.dev Recipes, Motion Tokens & AI UI Generation** ([`references/transitions/`](.agents/skills/frontend-design/references/transitions/) & [`assets/`](.agents/skills/frontend-design/assets/)): 38 portable `t-*` CSS transitions, shared token scale ([`assets/motion-tokens.css`](.agents/skills/frontend-design/assets/motion-tokens.css)), open/close asymmetry polish rules, and 10 zero-dependency AI UI-generation variants with interactive demos ([`assets/ui-generation/`](.agents/skills/frontend-design/assets/ui-generation/)).
- **Native Mobile & Swift** ([`references/mobile-apple/`](.agents/skills/frontend-design/references/mobile-apple/)): Reanimated 4 UI-runtime animations + `expo-haptics` + 120fps ProMotion setup, and Swift 6.2/6.3 progressive-disclosure engineering + Swift Testing.

---

## Repository Skill Catalog

### Architecture, Design & Security

| Skill | Location | Purpose |
|---|---|---|
| `system-design` | [`.agents/skills/system-design/SKILL.md`](.agents/skills/system-design/SKILL.md) | End-to-end distributed system design, BOTEC sizing, L0–L7 building blocks, trade-offs, failure stress-testing, and HTML+SVG diagramming |
| `codebase-design` | [`.agents/skills/codebase-design/SKILL.md`](.agents/skills/codebase-design/SKILL.md) | Deep-module vocabulary (`module`, `interface`, `depth`, `seam`, `adapter`) and testability design |
| `domain-modeling` | [`.agents/skills/domain-modeling/SKILL.md`](.agents/skills/domain-modeling/SKILL.md) | Domain terminology alignment, `GLOSSARY.md`, and Architectural Decision Records (`ADR`) |
| `improve-codebase-architecture` | [`.agents/skills/improve-codebase-architecture/SKILL.md`](.agents/skills/improve-codebase-architecture/SKILL.md) | Architectural survey for module deepening opportunities |
| `prototype` | [`.agents/skills/prototype/SKILL.md`](.agents/skills/prototype/SKILL.md) | Bounded UI or logic experiments to settle design questions |
| `research` | [`.agents/skills/research/SKILL.md`](.agents/skills/research/SKILL.md) | Background primary-source research with citations |
| `retro` | [`.agents/skills/retro/SKILL.md`](.agents/skills/retro/SKILL.md) | Session retrospective for tooling, checks, and agent instructions |
| `authentication-authorization` | [`skills/authentication-authorization/SKILL.md`](skills/authentication-authorization/SKILL.md) | Production-grade authentication, sessions, cookies, JWTs, OAuth/OIDC, passkeys, MFA, and RBAC/ABAC |
| `product-performance-security-skill` | [`skills/product-performance-security-skill/SKILL.md`](skills/product-performance-security-skill/SKILL.md) | Layered caching, Redis cache-aside, HTTP/CDN rules, Core Web Vitals, and cache security |

### Planning & Requirements

| Skill | Location | Purpose |
|---|---|---|
| `ask-matt` | [`.agents/skills/ask-matt/SKILL.md`](.agents/skills/ask-matt/SKILL.md) | Workflow router across planning and engineering skills |
| `grilling` | [`.agents/skills/grilling/SKILL.md`](.agents/skills/grilling/SKILL.md) | Structured design/plan stress-test interview primitive |
| `grill-me` | [`.agents/skills/grill-me/SKILL.md`](.agents/skills/grill-me/SKILL.md) | Stateless design interview without repository docs |
| `grill-with-docs` | [`.agents/skills/grill-with-docs/SKILL.md`](.agents/skills/grill-with-docs/SKILL.md) | Design interview that persists `GLOSSARY.md` and ADRs |
| `wayfinder` | [`.agents/skills/wayfinder/SKILL.md`](.agents/skills/wayfinder/SKILL.md) | Decision mapping for large, uncertain multi-session initiatives |
| `to-spec` | [`.agents/skills/to-spec/SKILL.md`](.agents/skills/to-spec/SKILL.md) | Synthesize settled requirements into a specification |
| `to-tickets` | [`.agents/skills/to-tickets/SKILL.md`](.agents/skills/to-tickets/SKILL.md) | Split specifications into vertical tracer-bullet tickets |
| `to-questionnaire` | [`.agents/skills/to-questionnaire/SKILL.md`](.agents/skills/to-questionnaire/SKILL.md) | Draft structured questionnaires when missing facts belong to others |
| `loop-me` | [`.agents/skills/loop-me/SKILL.md`](.agents/skills/loop-me/SKILL.md) | Identify recurring workflows and author workflow specs |

### Implementation, Diagnosis & Review

| Skill | Location | Purpose |
|---|---|---|
| `implement` | [`.agents/skills/implement/SKILL.md`](.agents/skills/implement/SKILL.md) | Single-ticket or feature implementation workflow |
| `implement-spec` | [`.agents/skills/implement-spec/SKILL.md`](.agents/skills/implement-spec/SKILL.md) | Parallel ticketed-spec implementation onto an integration branch |
| `tdd` | [`.agents/skills/tdd/SKILL.md`](.agents/skills/tdd/SKILL.md) | Test-first development along public seams |
| `diagnosing-bugs` | [`.agents/skills/diagnosing-bugs/SKILL.md`](.agents/skills/diagnosing-bugs/SKILL.md) | Reproduction-first debugging with minimal feedback loops |
| `code-review` | [`.agents/skills/code-review/SKILL.md`](.agents/skills/code-review/SKILL.md) | Independent Standards and Spec review of diffs/PRs |
| `pr` | [`.agents/skills/pr/SKILL.md`](.agents/skills/pr/SKILL.md) | Structured pull request descriptions with evidence |
| `migrate-to-shoehorn` | [`.agents/skills/migrate-to-shoehorn/SKILL.md`](.agents/skills/migrate-to-shoehorn/SKILL.md) | Test data construction and assertion migration with Shoehorn |
| `triage` | [`.agents/skills/triage/SKILL.md`](.agents/skills/triage/SKILL.md) | Issue and external PR triage into agent-ready briefs |

### Setup, Coordination, UI & Writing

| Category | Skills |
|---|---|
| **Setup & Guardrails** | `setup-matt-pocock-skills`, `setup-pre-commit`, `setup-ts-deep-modules`, `git-guardrails-claude-code`, `wizard` |
| **Coordination & Communication** | `chief-of-staff`, `handoff`, `claude-handoff`, `wait-what` |
| **Writing & Teaching** | `writing-for-agents`, `writing-fragments`, `writing-shape`, `writing-beats`, `teach`, `scaffold-exercises` |
| **UI & Components** | [`frontend-design`](.agents/skills/frontend-design/SKILL.md), `liquid-glass` |

---

## Repository Structure

```text
skills-agents-all/
├── AGENTS.md                 # Agent working rules, code quality standards & routing directory
├── README.md                 # Repository overview and skill catalog
├── skills-lock.json          # Upstream skill lockfile
├── .agents/skills/           # Canonical skill sources
├── skills/                   # Symlinks (plus local standalone skills)
├── .claude/skills/           # Claude Code skill symlinks
├── .bob/skills/              # Bob skill symlinks
├── .devin/skills/            # Devin skill symlinks
├── .grok/skills/             # Grok skill symlinks
├── .hermes/skills/           # Hermes skill symlinks
└── src/                      # Next.js web workspace
```

## Verification & Development

```bash
# Verify deterministic BOTEC sizing calculator against its golden fixture
python3 .agents/skills/system-design/scripts/test_botec.py

# Lint and build the Next.js workspace
npm run lint
npm run build
```
