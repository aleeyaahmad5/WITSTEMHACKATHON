Yes — RoleOn and Atlas are solving the same problem but from different angles. RoleOn is the **front door** (fun, visual, swipeable, low friction) and Atlas is the **depth behind it** (profile matching, career timelines, teacher portal). Combined they become one product that's both immediately engaging AND substantively impactful. That's a much stronger pitch.

Here's the combined, expanded PRD:

---

## PRD: *Atlas* — Find Yourself in STEM

> *"Find the woman who walked your exact path — and see where it led."*

---

### The Combined Concept

Two modes, one app:

| Mode                        | Mechanic                                  | Purpose                                                                         |
| --------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------- |
| **Discover** (RoleOn layer) | Tinder-style swipe through story cards    | Low-friction, addictive entry point. Browse without committing.                 |
| **Match** (Atlas layer)     | Profile quiz → weighted identity matching | Precision matching for girls who want to find someone who is *really* like them |

A girl can enter through either door. Both lead to the same outcome: a real woman's story that makes STEM feel possible.

---

### Problem Statement

Girls leave STEM not because they lack ability — they leave because they can't see themselves in it. Existing role model programs show the same 10 famous women: overwhelmingly metropolitan, non-disabled, and from majority backgrounds. A First Nations girl from regional Queensland, or a neurodivergent girl from a low-SES background, looks at this and thinks: *"That's not my path."*

The match is too thin. The discovery is too manual. The engagement disappears between workshops.

**Three gaps named directly in the guidebook Atlas solves:**
- *"Reach is largely metropolitan"* → Atlas weights rural/remote/CALD stories
- *"No persistent digital layer between workshops"* → Atlas is that layer
- *"Discovery and matching remain manual"* → Atlas automates it with identity-first matching

---

### Target Users (Personas)

| Persona                  | Profile                                                                | What Atlas does for her                                                                      |
| ------------------------ | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Anika, 15**            | South Asian, low SES, outer suburban Melbourne, interested in medicine | Matches her to a first-gen South Asian doctor who also had parents pushing commerce          |
| **Jessie, 17**           | First Nations, regional NSW, environmental science                     | Finds a First Nations ecologist who grew up two hours from her town                          |
| **Dani, 19**             | Non-binary, neurodivergent (ADHD), data science                        | Filters by gender identity + neurodivergence — sees herself reflected for the first time     |
| **Ms. Patel**            | STEM teacher, multicultural school                                     | Shares a class link; students self-match; she sees representation gaps in her classroom data |
| **Robogals coordinator** | Program manager                                                        | Post-workshop QR → girls land on Atlas → persistent engagement loop closed                   |

---

### Full Feature Set

**Core MVP — Build/prototype on the day**

| #   | Feature                               | Description                                                                                                                                                                                                               |
| --- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Swipe Discovery (RoleOn layer)**    | Cards scroll/swipe through real role model stories. Each card shows: photo, identity tags (e.g. "First Nations · Regional · Engineering"), current role, and one quote. Heart to save, skip to pass. Instantly addictive. |
| 2   | **Identity Match Quiz (Atlas layer)** | 60-second onboarding: cultural background, location, disability/neurodivergence, gender identity, LGBTQIA+, SES, STEM interest, current stage. Returns your top 3–5 precision matches.                                    |
| 3   | **Story Cards**                       | Each woman: photo, identity tags, what barrier she faced at the user's exact age, how she overcame it, where she is now, one piece of advice.                                                                             |
| 4   | **"Her Path" Timeline**               | Visual journey map from school to now. Highlights turning points — *"Applied for this scholarship at 17," "Changed degrees at 20," "Found a mentor through X program."* Tappable milestones.                              |
| 5   | **Saved Collection**                  | Save role models you love. Your personal board of "women like me." Revisit when confidence is low.                                                                                                                        |

**Phase 2 — Roadmap to show completeness**

| #   | Feature                       | Description                                                                                                                                                                                                       |
| --- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 6   | **"Ask Her" AI**              | AI trained on the woman's real story answers questions in her voice — *"What would you tell a girl from regional NSW who wants to do environmental science?"*                                                     |
| 7   | **Next Step Connector**       | After matching, surfaces relevant scholarships, Robogals workshops, uni pathway programs — filtered by the user's location and background                                                                         |
| 8   | **Teacher Portal**            | Class link → students complete profiles → teacher sees aggregate: *"8 of my students found zero matches for their identity combo — here's what stories we need."* Turns gaps into action.                         |
| 9   | **Story Submission Portal**   | Women in STEM submit their own story. Fills underrepresented identity gaps organically. The more it's used, the more complete it becomes.                                                                         |
| 10  | **Robogals Post-Workshop QR** | Girls scan at end of workshop → land on Atlas → complete profile → get matched → engaged until the next workshop. The persistent digital layer.                                                                   |
| 11  | **"Missing Story" Alert**     | When a user's identity combination has no match, they see: *"You're the first person with this combination. That means we need to find your role model — here's how to request one."* Turns a gap into a mission. |

---

### The Match Algorithm — Explainable, Auditable, Not a Black Box

Each story is tagged across 8 identity dimensions. Each user profile maps to the same 8. Atlas calculates a **representation score** — weighted so that rarer identities (First Nations, regional, disability) count *more* in the match score, because those are the communities most failed by existing programs.

**Why no AI?** Deliberately. The matching logic is transparent — users and teachers can understand exactly why they were matched. This is a design choice that demonstrates **responsible tech**, which you can call out directly to the judges.

The network effect: every new user profile → reveals new representation gaps → drives story recruitment → more matches → more users. The product improves with scale.

---

### UX Flow (for Figma)

```
Landing → "Find someone like you"
    ↓
Door 1: SWIPE  →  Browse cards  →  Save one you love  →  Full story opens  →  Her Path timeline
    ↓
Door 2: MATCH  →  60-sec quiz  →  Top 3 matches  →  Full story + timeline  →  Next step connector
    ↓
Both doors → Save to collection → Return anytime
```

---

### Success Metrics (Impact)

| Metric                                    | What it proves                                                                             |
| ----------------------------------------- | ------------------------------------------------------------------------------------------ |
| % users matched with 3+ identity overlaps | Depth of representation                                                                    |
| Return visit rate at 2 weeks              | Sustained engagement, not one-time use                                                     |
| Click-through to scholarships/programs    | Real-world pipeline action                                                                 |
| Teacher-reported STEM intent increase     | Educational outcome                                                                        |
| Identity combos with zero matches         | Surfaces exactly where representation is still broken — this is your accountability metric |

---

### Intersectionality — The Core Architecture

Every other app treats diversity as a filter. Atlas treats it as the **primary sort key.** Identity dimensions:

- Cultural/ethnic background (including First Nations, CALD)
- Location (metro / suburban / regional / remote — postcode-based)
- Disability (physical, sensory, neurodivergent — self-reported)
- Gender identity (woman, non-binary, trans — self-reported)
- SES (proxy: school type, first-gen university)
- LGBTQIA+ identity
- STEM area of interest
- Education stage (primary → high school → uni → early career)

All identity data is **opt-in, anonymous, never sold, never shared.** Users only share what they're comfortable with.

---

### Pitch Narrative Arc

1. **Open with Jessie** — *"There are zero women on any STEM poster in Jessie's school who look like her. So she doesn't apply. Not because she can't — because she can't see it."*
2. **The data** — 25% Year 12 enrolment. 36% of uni STEM students. Intersectional groups: even lower. Manual matching is the named gap.
3. **The swipe demo** — Show the Discover mode live. It's visual, it's fast, it's immediately understandable.
4. **The match demo** — Jessie builds her profile in 60 seconds. Gets matched to a First Nations ecologist from regional NSW. Sees her exact path.
5. **The depth** — Her Path timeline, Next Step Connector, Teacher Portal.
6. **The accountability metric** — *"Every zero-match combination is a recruitment brief. Atlas doesn't just connect girls to role models — it shows us exactly where representation is still broken."*
7. **Close** — *"We're not building another poster. We're building a mirror."*

---

### Judge Appeal

| Judge             | What lands                                                                                                                                                        |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Lauren Jones**  | Human-centred, psych-backed (representation → belonging → retention), inclusive design is the entire architecture, collaborative — women submit their own stories |
| **Tim Hope**      | Cloud platform, network effects, enterprise school/government distribution, scalable data layer                                                                   |
| **Pratibha Rana** | The "zero match" accountability metric turns a gap into data-driven action. Technical + deeply human. Responsible AI (no black box).                              |
| **Vanitha**       | Emotionally resonant, directly keeps the most marginalised women in the pipeline, story-first format                                                              |

---

Want the **Figma screen-by-screen breakdown** or the **pitch deck slide structure** next?