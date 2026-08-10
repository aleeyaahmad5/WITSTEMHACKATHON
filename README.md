<div align="center">

# Elevra

**"It is hard to become what you cannot see."**

An identity-first matching platform that connects young women with STEM role models who share their specific lived experience — not the same ten famous names on every poster.

Built in 24 hours at the **Women in STEM: Education Hackathon** (Robogals × DSCubed, sponsored by Versent).

[Live site](https://aleeyaahmad5.github.io/WITSTEMHACKATHON/) · [Devpost submission](https://devpost.com/software/elevra) · [Problem & research](docs/problem-and-research.md) · [Design & UX](docs/design-and-ux.md)

</div>

---

## The problem

Girls with intersecting, underrepresented identities — First Nations, regional/remote, CALD, disabled, LGBTQIA+ — leave the STEM pipeline at a higher rate than their peers. Existing outreach shows them the same small pool of "women in STEM" stories, almost always metropolitan, non-disabled, and from majority backgrounds. Discovery and matching stay manual, so the gap never closes.

Full framing (5 Whys, Hills statement, personas, HEART-framework success metrics): [`docs/problem-and-research.md`](docs/problem-and-research.md)

## What Elevra does

- **Two ways in.** Swipe through role-model stories with zero commitment, or answer a 5-question identity quiz for precision matches — both lead to the same story and action layer.
- **Transparent matching.** A weighted tag-overlap score, not a black-box model — rare identity combinations are weighted *higher*, and the reasoning is shown in plain language ("matched on: First in family · Regional · Neurodivergent"), not a percentage.
- **Her Path timeline.** Every story includes the barrier she faced at the user's exact age, the turning point, and a visual milestone timeline to her current role.
- **Missing Story alert.** A zero-match search isn't a dead end — it's logged as a recruitment brief and surfaced to program coordinators.
- **Take-action hub.** Scholarships, workshops, and courses filtered to the user's profile, with a *Smart Apply* flow that accepts a LinkedIn import, a resume upload, or a guided no-resume conversation for students who don't have either yet.
- **Coordinator dashboard.** Organisers see which identity combinations have demand but no stories — the gap becomes a to-do list.

## Try it

Visit **[aleeyaahmad5.github.io/WITSTEMHACKATHON](https://aleeyaahmad5.github.io/WITSTEMHACKATHON/)** for the full case-study site with the prototype embedded, or run it locally — dependency-light HTML/CSS/JS, no install required:

```bash
git clone https://github.com/aleeyaahmad5/WITSTEMHACKATHON.git
cd WITSTEMHACKATHON
open index.html              # case-study site
open prototype/index.html    # prototype full-screen
```

## Design system

| | |
|---|---|
| Primary | `#C95F4A` warm terracotta |
| Secondary | `#6B9080` sage green |
| Background | `#FAF8F5` warm off-white |
| Type | System font stack (SF Pro / Segoe UI / Roboto) |

Chosen deliberately over the standard blue/purple SaaS palette — this is a product about seeing yourself in someone else, not a dashboard. Full rationale, tokens, and accessibility notes: [`docs/design-and-ux.md`](docs/design-and-ux.md)

## How this was built

Run as a single Agile sprint rather than a phased plan, since requirements were being discovered in real time. Two competing concepts — a low-friction swipe browser and a precision identity-match engine — were prototyped in parallel and merged once the team recognised they solved different parts of the same problem (full story: [`docs/product-history.md`](docs/product-history.md)).

Frameworks applied throughout, drawn from IBM's Enterprise Design Thinking and UX Design methodology:

- **Enterprise Design Thinking** — Hills (Who/What/Wow), the 5 Whys, and the Observe → Reflect → Make loop
- **UX research** — personas, role-action-benefit user stories, journey mapping, the HEART framework for success metrics
- **Project management** — Agile framing for a fixed-time sprint, a prioritised backlog for the post-hackathon roadmap, and a lightweight risk register

See [`docs/roadmap-and-process.md`](docs/roadmap-and-process.md) for the full breakdown and what's next.

## Repo structure

```
index.html                    case-study landing site (served by GitHub Pages)
prototype/index.html          interactive HTML/CSS/JS prototype (22 screens)
docs/problem-and-research.md  problem framing, personas, success metrics
docs/design-and-ux.md         principles, user stories, journey map, design system
docs/roadmap-and-process.md   how it was built, backlog, risk register
docs/product-history.md       how two early concepts merged into Elevra
docs/pitch-script.md          the 3-minute, 4-speaker hackathon pitch
```

## Tech stack

HTML5 · CSS3 · JavaScript — no framework, no build step, no dependencies. A deliberate choice for a 24-hour build: every judge and reviewer can open one file and see the whole product.

## Team

Aleeya Ahmad · Sarah Salman · Anooshey Hassan · Kashaf Fatima

## License

[MIT](LICENSE)
