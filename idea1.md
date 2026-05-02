## PRD: *Atlas* — "Women Like Me" STEM Career Path Visualiser

---

### Problem Statement

The #1 factor that keeps girls in STEM is seeing someone who looks like them succeed in it. Current role model programs (posters, panels, websites) show generic "women in STEM" stories — overwhelmingly white, metropolitan, able-bodied, university-educated. A First Nations girl from regional Queensland, or a low-SES girl from a CALD background, looks at these and thinks: *"That's not my path."* The match is too thin to be believable.

The gap named directly in your guidebook: *"Access depends on knowing where to look. Discovery and matching remain manual."*

Atlas fixes this by making role model matching **personal, intersectional, and automatic.**

---

### Vision

> *"Find the woman who walked your exact path — and see where it led."*

A web app where a girl inputs her real background — cultural identity, location, disability, SES, STEM interest — and is instantly matched with verified career stories of real women who share her specific combination of identities. She sees not just the destination, but the actual journey: struggles, turning points, resources used, and a direct way to connect.

---

### Most Popular Target Users (Personas)

| Persona                  | Profile                                                                       | Pain Point                                                                                              |
| ------------------------ | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Anika, 15**            | CALD (South Asian), low SES, outer suburban Melbourne, interested in medicine | Sees no one "like her" in STEM outreach materials. Parents want her to study commerce.                  |
| **Jessie, 17**           | First Nations, regional NSW, interested in environmental science              | Never met a First Nations scientist. Has no idea a STEM career is even accessible from where she lives. |
| **Dani, 19**             | Non-binary, neurodivergent (ADHD), interested in data science                 | Finds all "women in STEM" content alienating — it doesn't acknowledge her identity at all.              |
| **Ms. Patel, teacher**   | STEM teacher at a multicultural high school                                   | Wants to show diverse role models to her students but can only find the same 10 famous women.           |
| **Robogals coordinator** | Program manager                                                               | Needs a persistent engagement tool between workshops that keeps girls connected to STEM.                |

---

### Core User Stories

- As **Anika**, I want to find a woman who grew up in a similar background to mine and made it in STEM, so I believe it's actually possible for me.
- As **Jessie**, I want to see that First Nations women are in STEM, and understand the exact steps they took, so I can replicate them from my region.
- As **Dani**, I want to filter by gender identity and neurodivergence, so the stories I see actually reflect who I am.
- As **Ms. Patel**, I want to share a link with my students that auto-matches them to a role model, so I can supplement my lessons with representation.
- As a **Robogals coordinator**, I want to onboard girls after a workshop and have Atlas keep them engaged and inspired between sessions.

---

### Features (MVP for Hackathon)

**Phase 1 — Core (build/prototype on the day)**

| #   | Feature                      | Description                                                                                                                                                                                |
| --- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | **Identity Profile Builder** | Short onboarding quiz: cultural background, location (metro/regional/remote), SES indicator, disability/neurodivergence, LGBTQIA+ identity, STEM area of interest, current education stage |
| 2   | **Match Engine**             | Algorithm scores stored stories against user profile — weighted by identity overlap. Returns top 3–5 matched women.                                                                        |
| 3   | **Story Cards**              | Each matched woman has: photo, identity tags, the STEM stage she was at at the user's age, the exact barrier she faced, how she got through it, where she is now, and one piece of advice. |
| 4   | **"Her Path" Timeline**      | Visual career journey map — from school to current role. Highlights turning points (e.g. "Applied for a scholarship at 17", "Changed degrees at 20").                                      |
| 5   | **Save & Return**            | User saves their matches, app remembers their profile for return visits.                                                                                                                   |

**Phase 2 — Roadmap (pitch this to show completeness)**

| #   | Feature                  | Description                                                                                                                                                                          |
| --- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 6   | **Ask Her Anything**     | AI-generated Q&A based on the woman's real story — "What would you tell a girl from regional QLD who wants to do engineering?"                                                       |
| 7   | **Next Step Connector**  | After matching, surfaces relevant scholarships, programs (Robogals, Code Like a Girl), university pathways tailored to the user's location and background                            |
| 8   | **Teacher Portal**       | Share a class link — students complete profiles, teacher sees aggregate view of representation gaps (e.g. "12 of my students found no matches → we need more First Nations stories") |
| 9   | **Story Submission**     | Women in STEM can submit their own story — grows the database organically, especially for underrepresented identities                                                                |
| 10  | **Robogals Integration** | Post-workshop QR code → girls land on Atlas, complete profile, get matched → persistent engagement loop solved                                                                       |

---

### The Match Algorithm (how to explain it in the pitch)

Each story has identity tags. Each user has a profile. Atlas calculates a **representation score** — the more identity tags overlap, the higher the match. If a rare combination has no exact match (e.g. First Nations + neurodivergent + remote), Atlas surfaces the *closest* matches and flags that **this combination needs more stories** — turning a gap into a data-driven call to action for story recruitment.

This means the app gets *more* valuable the more it's used.

---

### Success Metrics (Impact — what you measure)

| Metric                                                       | What it proves                                        |
| ------------------------------------------------------------ | ----------------------------------------------------- |
| % of users who find a match with 3+ identity overlaps        | Depth of representation in the database               |
| Return visit rate after 2 weeks                              | Ongoing engagement, not one-time use                  |
| Click-through to STEM programs/scholarships surfaced         | Real-world pipeline action taken                      |
| Teacher-reported increase in students expressing STEM intent | Educational outcome                                   |
| Number of underrepresented identity combos with zero matches | Surfaces exactly where story recruitment should focus |

---

### Intersectionality (this is Atlas's entire DNA)

Every other app treats intersectionality as an add-on. Atlas is **built from intersectionality outward.** The identity tags are:

- Cultural/ethnic background (including First Nations)
- Location (metro, regional, remote — postcode-based)
- Disability (physical, sensory, neurodivergent — self-identified)
- Gender identity (woman, non-binary, trans — self-identified)
- Socioeconomic background (school type, parental education — proxy indicators)
- LGBTQIA+ identity
- STEM area of interest
- Current stage (primary, high school, university, early career)

Users control exactly what they share. All identity data is **anonymous and never sold.**

---

### Tech Stack

| Track       | Approach                                                                                                                                                 |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **No-Code** | Figma prototype of onboarding flow + story card + path timeline. Use a real spreadsheet as the "database" to demo live matching in the pitch.            |
| **Code**    | React/Next.js frontend · JSON/Supabase for story database · Weighted tag-matching algorithm (no AI needed for MVP, intentionally simple) · Vercel deploy |

The matching logic is deliberately simple — no black-box AI — so it's **auditable and bias-transparent**, which is itself a design choice worth calling out to the judges.

---

### Pitch Narrative Arc

1. **Open with Jessie** — *"There are zero women in STEM on any poster in Jessie's school who look like her. So she doesn't apply."*
2. **Show the data** — 25% Year 12 STEM enrolment, 36% uni STEM. Intersectional groups even lower. Manual matching is the named gap.
3. **Demo Atlas** — Live Figma walkthrough: Jessie builds her profile, gets matched in 10 seconds, sees a First Nations environmental scientist's exact journey from a regional town.
4. **Show the roadmap** — Teacher portal, story submission, Robogals integration.
5. **Close with impact** — *"Every unmatched combination is a recruitment brief for a missing story. Atlas doesn't just connect girls to role models — it shows us exactly where representation is still broken."*

---

### Judge Appeal

| Judge             | What lands hardest                                                                                                                        |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Lauren Jones**  | Human-centred, psychology-backed (representation → belonging → retention), intersectionality is the core architecture not an afterthought |
| **Tim Hope**      | Scalable cloud platform, data network effects (more users = better matching), enterprise school/govt distribution play                    |
| **Pratibha Rana** | Data story: the "unmatched combinations" metric turns a gap into actionable insight. Technical + deeply human.                            |
| **Vanitha**       | Directly keeps women — especially the most marginalised — in the STEM pipeline. Emotionally resonant story-driven format.                 |

---

Want me to now map out the **Figma screen flow** or the **pitch deck slide structure** for Atlas?