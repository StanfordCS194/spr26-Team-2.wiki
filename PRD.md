# PRD for TreeView
**TreeView | CS 194W | Version 2.0 — Updated After Build Completion & Public Launch**

## Related Documents / Links

- **Live product:** https://spr26-team-2.onrender.com/ (Render web service + MongoDB Atlas)
- **Team contacts:** Rishi Sadanandan (rishi27@stanford.edu), John Salvi (jsalvi05@stanford.edu), Joey Tenesaca (joeytene@stanford.edu)
- **Repository:** https://github.com/StanfordCS194/spr26-Team-2
- **Customer discovery summary:** GitHub Wiki page summarizing 25 real-time student interactions and prototype feedback.
- **Reference material:** Stanford R&DE housing data, team-captured 360° dorm panoramas, resident review sources (Reddit, Roomsurf, Stanford Daily).
- **Engineering design:** Express + MongoDB backend, Pannellum 360° tours, Three.js room designer, Mapbox GL campus map.

---

## Overview

### Press Release
Choosing your dorm shouldn't feel like guessing.

TreeView is a mobile-friendly web app, live at trytreeview.com, that lets incoming students tour real rooms in all 25 Stanford undergraduate residences in 360°, compare dorms using rankings built from real resident ratings and true walking distances, and plan their own space in a true-scale 3D room designer. Students who don't know where to start take a 7-question quiz and get matched to their top three dorms; students who already have a room upload their own photos and furnish it virtually before move-in.

Customer discovery told us students care less about impressive technology and more about whether the room representation feels **trustworthy**. That insight shaped the final build: instead of synthetic 3D models, TreeView uses *real photographs* of real rooms — captured by the team and contributed by students — rendered as immersive, draggable panoramas. **Trust comes from authenticity, not polygon counts.**

### Mission
Make housing decisions transparent, visual, and personalized.

### Vision
Become the default platform universities use to showcase living spaces. The first step is shipped: TreeView includes a self-serve pipeline where any school can create its own TreeView — adding residences and uploading 360° room photos — extending the product beyond Stanford without engineering involvement.

### Product Overview
TreeView is a mobile-first application that combines:
- 360° photo tours of all 25 Stanford undergraduate residences
- An interactive satellite campus map with fly-to dorm pins and in-map tours
- Data-driven dorm rankings, resident reviews, a dorm-match quiz, shortlists, and dorm comparison
- A photo-to-3D room pipeline and a true-scale room designer with save/share
- A multi-school pipeline for any campus to build its own dorm explorer

Initial focus delivered: all Stanford undergraduate residences, with self-serve expansion to other universities now live.

---

## Problem / Benefit

### Current Pain Points
- Dorm selection is based on word-of-mouth, outdated photos, or PDFs
- Students can't visualize room size, layout, or spatial feel
- Freshmen and transfers especially feel uncertain and anxious before move-in

### Benefit
TreeView reduces that uncertainty by turning dorm discovery into something visual, interactive, and practical. Students can make better decisions with more confidence before move-in, leading to:
- Better move-in preparation — see the actual room category, plan furniture at true scale
- Less stress and guesswork — real resident reviews and real walking distances replace rumor
- More excitement and ownership over their future space — a saved, shareable room plan

---

## Opportunity

### Why Now
- Smartphones support 3D rendering and immersive spatial experiences
- Students are already used to tools like Google Maps and Zillow 3D tours
- The status quo — floor plans, inconsistent photos, word of mouth — is fragmented and low-information

### Initial Opportunity (Achieved)
Original target: 10–15 Stanford freshman dorm rooms. Shipped: 360° coverage of all 25 undergraduate residences (7 dorms with dedicated multi-scene tours, the remainder with representative room panoramas), deployed to production.

### TAM (Long-term)
~20M college students in the U.S. The multi-school pipeline is the wedge: every school that builds its own TreeView becomes a new content base, with expansion into off-campus housing, student apartments, and roommate planning tools.

### By June Goal (Class Scope) — Exceeded
Original goal: working prototype for 3–5 dorms with 1–2 room types each, basic layout customization, save/share if time allows. Delivered: a deployed full-stack product with 25 dorms, database-backed reviews/rankings/designs, a user photo-upload pipeline, and multi-school support.

---

## User Segments

**Primary user:** Incoming Stanford freshmen preparing for dorm move-in. This is the user segment we validated through customer discovery and built the MVP for.

**Desperate user:** An incoming freshman who is excited but anxious about move-in and wants to understand the room before deciding what to bring, what to buy, and how to set it up.

**Secondary user:** Roommates, parents, or family members helping coordinate move-in — served directly by shareable shortlists, room designs, and upload links.

**New user segment (shipped):** Students and housing staff at other universities, who can create their school's TreeView and seed it with 360° room photos without any engineering work.

The core use cases we nailed: quickly finding a relevant dorm and room type, exploring real rooms from a phone in a way that feels spatial rather than flat, testing furniture layouts at true scale, and leaving with a saved plan that makes move-in easier.

---

## Core Use Cases (What We Nailed)

- "What does this dorm actually look like?" → 360° tours for every dorm
- "Which dorm should I choose?" → quiz, rankings, reviews, comparison, campus map
- "How far is everything?" → per-dorm walking distances to key campus spots
- "Where would my bed/desk go?" → true-scale room designer with real furniture dimensions

---

## Customer Discovery Signals

We tested an early website prototype with 25 students in real time. The strongest signal was that students responded very positively to the overall idea, but wanted better visual realism before they would fully trust the product for actual planning. Every signal below now maps to something shipped.

| Discovery Signal | Data / Observation | What Shipped |
|---|---|---|
| Overall interest | Average overall idea rating was 8.9/10; 21 students said they would use it before move-in. | Full product shipped to production at trytreeview.com, targeting incoming freshmen. |
| Need for realism | 20 students asked for more realistic dorm models or better room accuracy. | Pivoted from synthetic 3D models to real 360° photography of actual rooms. |
| Customization interest | 17 students were most interested in decoration/customization. | True-scale room designer: scale calibration, floor tracing, 22-item real-dimension furniture library. |
| Flow confusion | 6 students were confused by some part of the prototype flow. | New guided Home onboarding (quiz / map / rankings fork), journey-staged navigation (Discover → Evaluate → Plan), no dead-end pages. |
| Expansion potential | 11 students suggested use cases beyond dorms. | Multi-school pipeline shipped; the architecture is school-agnostic. |

---

## Value Proposition / Differentiators

TreeView's core value is trustworthy clarity. It helps users go from "I think this room might work" to "I've seen it, I've read what residents say, and I already know where my desk goes."

**TreeView helps students preview and plan their dorm room before move-in so they can make better decisions with more confidence.**

### Why Better Than Alternatives

| Current Option | Limitation | TreeView Advantage |
|---|---|---|
| PDFs / floor plans | Hard to visualize | Real 360° room tours, draggable on any phone |
| Google Images | Inconsistent, outdated | Structured per-dorm coverage + resident reviews and ratings |
| Campus tours | Limited access | On-demand, anytime, every dorm |
| Generic room design tools | Not built around real dorm layouts | Designer calibrated to your actual room's photos at true scale |
| Word of mouth | Anecdotal, biased | Rankings computed from real ratings + real walking distances |

---

## Functional Requirements

TreeView lets a user identify a dorm, explore real rooms in a 360°/3D mobile view, customize a room layout at true scale, and save or share the result. The product is lightweight enough to use on a phone but useful enough to meaningfully reduce uncertainty about the space.

The discovery insight held through the build: the most important requirement was not photorealism or AR — it was a trustworthy representation students can plan with. Real photography met that bar.

| Functionality | Freshmen | Helpers | User Story | Priority | Status |
|---|---|---|---|---|---|
| Dorm explorer w/ 360° tours | Yes | Yes | See the room before move-in. | Must | ✅ Shipped — all 25 dorms |
| Trustworthy room representation | Yes | Yes | Trust the representation enough to plan around it. | Must | ✅ Shipped — real photography |
| Simple navigation / onboarding | Yes | Yes | Understand the product without explanation. | Must | ✅ Shipped — guided Home flow |
| Layout editor | Yes | Yes | Test furniture setups and room arrangements. | Must | ✅ Shipped — true-scale designer with auto-save/resume |
| Dorm details | Yes | Yes | Check room types, category, walk times, reviews. | Should | ✅ Shipped — unified dorm detail page |
| Save/share plan | Yes | Yes | Share a layout with a roommate or family member. | Should | ✅ Shipped — shareable designs, uploads, shortlists |
| User photo submission | Yes | No | Submit real room photos to grow platform content. | Should | ✅ Shipped — 6-photo or 360° panorama pipeline |
| Resident reviews & ratings | Yes | Yes | Know what residents really think. | Should (added) | ✅ Shipped — curated + user-submitted with stars |
| Dorm rankings | Yes | Yes | Compare all dorms at a glance on real data. | Should (added) | ✅ Shipped — rating/distance-driven scoring |
| Multi-school support | No | No | Any campus builds its own TreeView. | Could | ✅ Shipped — school → residences → uploads |
| Immersive / AR-style view | Yes | No | Feel more present in the room. | Could | Deferred — 360° panoramas met the trust bar |

---

## Feature Breakdown

### Feature 1: Interactive Dorm Explorer

Users select any of the 25 Stanford undergraduate residences and explore real rooms in a draggable 360° view from their phone or laptop. This solves the problem of translating static photos and floor plans into an intuitive understanding of the actual room, and it remains the foundation of the product.

The shipped version exceeded the MVP bar: every dorm has a working tour (7 with dedicated multi-scene tours with scene-to-scene hotspot navigation, the rest with representative room panoramas), and the explorer is reachable from the campus map, rankings, quiz results, and shortlist.

#### Feature 1.1: Room Selection, Navigation, and Spatial Cues
- Choose a dorm from the dorm detail page picker, the campus map pins, rankings rows, or quiz results — all paths stay in sync
- Rotate/pan through the 360° space intuitively, with zoom and fullscreen controls
- View room categories per dorm (singles through 3-room triples), category labels, and walking distances inline
- The interactive Mapbox satellite campus map flies to each dorm pin and previews its tour without leaving the map

### Feature 2: Room Designer / Layout Editor

Turns TreeView from a viewing tool into a planning tool. Users calibrate the room's true scale (camera height + 1 m reference), trace the floor outline, and place furniture from a 22-item library where every piece has real-world dimensions — so a bed that fits on screen fits in real life.

#### Feature 2.1: Customization, Persistence, and Save/Share
- Select from a 22-piece furniture library (beds, desks, chairs, sofas, storage) and drag/rotate items at true scale
- Designs auto-save on every change with a visible "Saved" indicator; reopening the same room resumes the design
- A "Change room" action returns to the room chooser without losing work; designs are shareable via link
- Scope held: this is a planning tool, not a full interior design suite

### Feature 3: Guided Onboarding Flow

Customer discovery showed flow confusion; the shipped build replaces the flat feature menu with a guided journey.

- A Home landing page forks users by intent: "Help me find my match" (quiz), "Explore the map," or "See the rankings"
- Navigation is staged by journey: Discover → Evaluate → Plan your room → Beyond Stanford
- The 7-question dorm-match quiz produces top-3 matches that link directly into each dorm's detail page
- Every page ends with a next step — no dead ends

### Feature 4: Dorm Detail Page (Info + Reviews + Distances)

One consolidated page per dorm:
- Room categories offered, residence type, and a 360° tour
- Walking distances to Main Quad, Green Library, Arrillaga, Tresidder, and Maples
- Resident reviews: curated quotes from real sources plus user-submitted reviews with star ratings
- Per-dorm notes, shortlist star, and side-by-side dorm comparison

**Priority:** Must-have — ✅ Shipped

### Feature 5: User Photo Submission

Students submit photos of their own room — either six wall photos or a single 360° panorama — which render as navigable 3D rooms with shareable links.

- Drag-and-drop upload with validation (format, size, wall assignment)
- Uploads persist to MongoDB with metadata; rooms are viewable, designable, and shareable

**Priority:** Should-have — ✅ Shipped

### Feature 6: Multi-School Pipeline (New)

Any school can build its own TreeView with no engineering involvement:
- Create a school (name + location) or join an existing one
- Add residences, then upload 360° room panoramas per residence
- Rooms appear instantly as draggable 360° tours for anyone browsing that school

**Priority:** Could-have stretch goal — ✅ Shipped

---

## MVP Scope and Non-Goals

**Shipped scope:** 360° tours for all 25 Stanford undergraduate residences, guided onboarding, campus map, review/distance-driven rankings, resident reviews, dorm-match quiz, true-scale room designer with persistence and sharing, user photo uploads, and the multi-school pipeline — live at trytreeview.com.

**Still out of scope:** Fully photorealistic 3D reconstruction, furniture purchasing flows, multi-user real-time collaboration, physics-based AR, and user accounts/authentication.

**Reasoning:** Customer discovery showed the highest-value path was trustworthy realism and usability. Real photography delivered that without the technical weight of AR or photogrammetry.

---

## Success Metrics and Measurement Plan

With the product in production, measurement shifts from test-session observation to real usage data.

| Metric | Why It Matters | Target / Directional Goal |
|---|---|---|
| Time spent in 360° tours | Shows whether users actually engage with the explorer. | Users inspect rooms rather than bouncing immediately. |
| Dorms explored per session | Shows comparison behavior and navigation clarity. | Users explore at least two dorms per session. |
| Quiz completion rate | Shows onboarding effectiveness for unsure users. | Majority of quiz starters reach the results page. |
| Reviews and ratings submitted | Trust flywheel — ratings directly feed the rankings. | Growing weekly review submissions. |
| Designer save/resume rate | Shows planning value beyond browsing. | Returning users resume saved designs. |
| Photo uploads (Stanford + other schools) | Content growth engine. | Sustained user-contributed room coverage. |
| Schools created | Expansion signal for the multi-school pipeline. | First non-Stanford school with real content. |

**Next instrumentation step:** lightweight server-side event logging (page views, tour opens, quiz funnel) — the API layer makes this straightforward.

---

## Risks and Open Questions

- **Content authenticity:** 18 of 25 dorms currently use representative room photos rather than photos of that specific dorm — a tension with the trust promise. Needs a photography push or per-dorm crowdsourced uploads.
- **Ephemeral uploads:** user-uploaded photos live on local disk and are wiped on redeploy (Render free tier). Needs S3/R2 object storage before heavy usage.
- **No accounts/auth:** reviews and uploads are open endpoints; spam and abuse are possible at scale. Stanford email verification is the likely next step.
- **Rating sparsity:** rankings degrade gracefully without ratings (neutral baseline), but legitimacy grows only as real reviews accumulate.
- **Media in git:** panoramas are repo-hosted (~50 MB pushes); should move to object storage/CDN as content grows.

---

## Next Phase Planning

| Workstream | Next Step | Priority |
|---|---|---|
| Content | Replace representative photos with real per-dorm photography; run per-dorm photo drives. | High |
| Trust & safety | Stanford email verification for reviews; basic rate limiting on open endpoints. | High |
| Infrastructure | Move uploads and panoramas to object storage (S3/R2); add event instrumentation. | High |
| Accounts | Cross-device persistence beyond browser-keyed profiles. | Medium |
| Multi-school growth | Onboard one real non-Stanford school as a pilot. | Medium |
| Wiki / documentation | Keep the Customer Discovery Summary and PRD linked and updated in the GitHub Wiki. | Medium |

---

## Final Product Direction After Launch

The discovery insight held all the way through the build: trust beat technology. TreeView wins not because its 3D is impressive but because the rooms are real, the reviews are real, and the distances are real. The foundation for expansion is no longer hypothetical — the multi-school pipeline exists — but the next phase should deepen Stanford trust (authentic per-dorm photos, verified reviews, accounts) before chasing breadth. The bar for success: a freshman should be able to say, "I chose my dorm, packed, and planned my room with TreeView — and it looked exactly like I expected when I walked in."