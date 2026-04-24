# PRD for TreeView
**TreeView | CS 194W | Version 1.1 — Updated After Customer Discovery**

## Related Documents / Links

- **Team contacts:** Rishi Sadanandan (rishi27@stanford.edu), John Salvi (jsalvi05@stanford.edu), Joey Tenesaca (joeytene@stanford.edu)
- **Prototype / UX flows:** Figma link to be added in GitHub Wiki.
- **Customer discovery summary:** GitHub Wiki page summarizing 25 real-time student interactions and prototype feedback.
- **Reference material:** Stanford housing pages, dorm photos, room dimensions, and student-provided move-in planning references.
- **Engineering design:** Repository, system architecture notes, and technical spikes for 3D/mobile web rendering.

---

## Overview

### Press Release
Choosing your dorm shouldn't feel like guessing.

TreeView is a mobile-friendly web app that lets incoming students browse modeled dorm rooms, explore them in an interactive 3D view, and experiment with basic furniture and layout choices. Instead of relying on static visuals or word of mouth, users get a clearer sense of scale, storage, and how their room can actually function.

The biggest update from customer discovery is that students care less about the technology being impressive and more about whether the room representation feels trustworthy enough to help them make real move-in decisions. That changes our MVP emphasis: **accuracy, clarity, and ease of use matter more than advanced AR features.**

### Mission
Make housing decisions transparent, visual, and personalized.

### Vision
Become the default platform universities use to showcase living spaces, extending beyond dorms into apartments, off-campus housing, and campus facilities.

### Product Overview
TreeView is a mobile-first application that combines:
- Interactive 3D dorm room exploration
- Lightweight room visualization and layout planning
- Basic decoration and save/share functionality

Initial focus: Stanford freshman dorms (pilot), with expansion to other universities.

---

## Problem / Benefit

### Current Pain Points
- Dorm selection is based on word-of-mouth, outdated photos, or PDFs
- Students can't visualize room size, layout, or spatial feel
- Freshmen and transfers especially feel uncertain and anxious before move-in

### Benefit
TreeView reduces that uncertainty by turning dorm discovery into something visual, interactive, and practical. The benefit is not just that the product looks cool; the benefit is that students can make better decisions with more confidence before move-in, leading to:
- Better move-in preparation
- Less stress and guesswork around what to bring
- More excitement and ownership over their future space

---

## Opportunity

### Why Now
- Smartphones support 3D rendering and immersive spatial experiences
- Students are already used to tools like Google Maps and Zillow 3D tours
- The status quo — floor plans, inconsistent photos, word of mouth — is fragmented and low-information

### Initial Opportunity (Realistic)
Start with 10–15 Stanford freshman dorm rooms. Target: incoming freshmen preparing for move-in.

### TAM (Long-term)
~20M college students in the U.S. Expand into off-campus housing, student apartments, and roommate planning tools.

### By June Goal (Class Scope)
Fully working prototype for 3–5 dorms with 1–2 room types each, basic layout customization, and a save/share feature if time allows.

---

## User Segments

**Primary user:** Incoming Stanford freshmen preparing for dorm move-in. This is the user segment we validated through customer discovery and the one we are prioritizing for the MVP.

**Desperate user:** An incoming freshman who is excited but anxious about move-in and wants to understand the room before deciding what to bring, what to buy, and how to set it up.

**Secondary user:** Roommates, parents, or family members helping coordinate move-in decisions, packing, purchases, or room setup.

**Future user:** Students at other universities, renters, or housing organizations that want a better way to preview and plan rooms before arrival.

The core use cases we want to nail are: quickly finding a relevant room type, exploring it from a phone in a way that feels spatial rather than flat, testing a few layout options, and leaving with a saved plan that makes move-in easier.

---

## Core Use Cases (What We Will Nail)

- "What does this dorm actually look like?"
- "How big is a typical room?"
- "Where would my bed/desk go?"
- "Which dorm should I choose?"

---

## Customer Discovery Signals

We tested an early website prototype with 25 students in real time. The prototype included the basic product flow and an example 3D room exploration experience. The strongest signal was that students responded very positively to the overall idea, but wanted better visual realism before they would fully trust the product for actual planning.

| Discovery Signal | Data / Observation | PRD Decision |
|---|---|---|
| Overall interest | Average overall idea rating was 8.9/10; 21 students said they would use it before move-in. | Keep incoming freshmen as the first target segment. |
| Need for realism | 20 students asked for more realistic dorm models or better room accuracy. | Prioritize accurate room models and spatial fidelity over advanced AR scope. |
| Customization interest | 17 students were most interested in decoration/customization. | Keep basic layout editing in MVP, but constrain it to simple presets and a small furniture library. |
| Flow confusion | 6 students were confused by some part of the prototype flow. | Simplify onboarding, navigation, and labels in the next prototype. |
| Expansion potential | 11 students suggested use cases beyond dorms. | Stay focused on dorms now but keep the architecture flexible for future housing contexts. |

---

## Value Proposition / Differentiators

TreeView's core value is clarity. It helps users go from "I think this room might work" to "I understand this space and already know how I want to set it up."

**TreeView helps students preview and plan their dorm room before move-in so they can make better decisions with more confidence.**

### Why Better Than Alternatives

| Current Option | Limitation | TreeView Advantage |
|---|---|---|
| PDFs / floor plans | Hard to visualize | Interactive 3D exploration |
| Google Images | Inconsistent, outdated | Structured, verified room models |
| Campus tours | Limited access | On-demand, anytime, from your phone |
| Generic room design tools | Not built around real dorm layouts | Real Stanford dorm context + planning |

---

## Functional Requirements

TreeView should let a user identify a dorm room, explore it in a clear 3D/mobile view, customize a basic room layout, and save or share the result. The product should feel lightweight enough to use on a phone but still useful enough to meaningfully reduce uncertainty about the space.

After customer discovery, the most important requirement is not perfect photorealism or advanced AR. It is giving users a trustworthy enough representation of a room that they can plan with it. If time becomes tight, accurate room exploration and basic design interactions are must-haves. Advanced AR, richer assets, and deeper collaboration features are valuable but secondary.

| Functionality | Freshmen | Helpers | User Story | Priority |
|---|---|---|---|---|
| Dorm explorer | Yes | Yes | See the room before move-in. | Must |
| Accurate room model | Yes | Yes | Trust that the room representation is close enough to reality to plan around. | Must |
| Simple navigation / onboarding | Yes | Yes | Understand how to use the prototype without much explanation. | Must |
| Layout editor | Yes | Yes | Test furniture setups and basic room arrangements. | Must |
| Dorm details | Yes | Yes | Check dimensions, included furniture, and practical move-in tips. | Should |
| Save/share plan | Yes | Yes | Share a layout with a roommate or family member. | Should |
| User photo submission | Yes | No | Submit real room photos to help grow the platform's content. | Should |
| Immersive / AR-style view | Yes | No | Better judge scale and feel more present in the room. | Could |

---

## Feature Breakdown

### Feature 1: Interactive Dorm Explorer

This feature lets users select a Stanford dorm room model and explore it in an interactive 3D environment from their phone or laptop. It solves the problem of not being able to translate static photos and floor plans into an intuitive understanding of the actual room. This is the foundation of the product; without it, TreeView loses its core value.

For the MVP, this should support at least a small set of freshman room types, intuitive camera/navigation controls, and enough visual fidelity that users can trust the space. "Trustworthy enough to plan around" is the bar we care about most.

#### Feature 1.1: Room Selection, Navigation, and Spatial Cues
- Choose a dorm or room type from a simple selection interface
- Rotate or pan through the 3D space intuitively
- View basic reference information: relative scale, furniture position, key constraints
- Labels, dimensions, and simple instructions make the model feel informative without overcomplicating the experience

### Feature 2: Room Designer / Layout Editor

This feature lets users personalize a room by moving or placing furniture and trying different setups. It turns TreeView from a viewing tool into a planning tool, directly addressing the practical planning problem students face before move-in.

#### Feature 2.1: Basic Customization, Presets, and Save/Share
- Select from a limited furniture library and reposition items
- Apply a few preset layouts
- Save or share a final design
- Scope constraint: this is not a full interior design suite — enough flexibility to meaningfully compare options while keeping the build realistic for the course timeline

### Feature 3: Simplified Prototype Flow

Customer discovery showed that some users needed extra explanation to understand the prototype flow. The next build should make the first-time experience immediately clear.

- Add a short first-use explanation or guided prompt
- Use clearer labels for room selection, 3D exploration, and layout editing
- Reduce the number of clicks needed to reach the room view
- Make the save/share action visible but not distracting

### Feature 4: Dorm Info Overlay

Shows contextual information alongside the room view:
- Room type and approximate size
- Number of roommates
- Included furniture and practical move-in tips

**Priority:** Must-have

### Feature 5: User Photo Submission

Lets students submit photos of their own room for review before they appear on the platform. Helps TreeView grow with real, verified student content over time.

- Simple photo upload form
- Basic approval flow before publishing

**Priority:** Should-have

---

## MVP Scope and Non-Goals

**In scope for the MVP:** One or more Stanford freshman dorm room models, mobile-friendly 3D exploration, basic room details, simple layout customization, and a save/share flow if time allows.

**Out of scope for the MVP:** Fully photorealistic rendering, a complete database of every Stanford dorm room, complex furniture purchasing flows, multi-user real-time collaboration, and full physics-based AR features that would slow down the core room explorer.

**Reasoning:** Customer discovery showed that the highest-value next step is improving realism and usability, not expanding into every possible feature.

---

## Success Metrics and Measurement Plan

Our first prototype test relied on numeric ratings, verbal feedback, and behavioral observations. For the next version, we want to collect more objective usage data so we can see how people actually use the product instead of only asking what they think.

| Metric | Why It Matters | Target / Directional Goal |
|---|---|---|
| Time spent in 3D room view | Shows whether users actually engage with the explorer. | Users spend enough time to inspect the room rather than bouncing immediately. |
| Rooms or views explored | Shows whether users understand navigation and want to compare spaces. | Users explore at least one room view without needing major guidance. |
| Layout actions taken | Shows whether customization is useful rather than decorative. | Users try at least one furniture or preset layout action. |
| Save/share attempts | Shows whether the product produces an output worth keeping or sending. | A meaningful share of users save or share a room plan. |
| Post-test ratings | Lets us compare against the first test. | Improve visual quality and functionality scores from the first prototype. |
| Confusion points | Shows whether the flow is getting simpler. | Reduce the number of users confused by the prototype flow. |

---

## Risks and Open Questions

- Can we create room models accurate enough for students to trust within the course timeline?
- Can the 3D experience feel smooth on mobile without becoming too technically heavy?
- How much customization is enough to feel useful without turning the MVP into a broad interior design tool?
- Will users still find the product valuable if we start with only a small set of representative Stanford dorm rooms?
- What is the best way to collect more objective usage data while keeping the prototype lightweight?

---

## Next Phase Planning

| Workstream | Next Step | Priority |
|---|---|---|
| Modeling | Replace the example room with a more accurate Stanford freshman dorm model or a clearly labeled representative model. | High |
| UX flow | Simplify onboarding, room selection, and 3D navigation. | High |
| Customization | Add or refine basic layout presets and a small furniture library. | Medium |
| Measurement | Instrument basic events such as time in room view, interactions, layout actions, and save/share attempts. | High |
| Content | Set up user photo submission flow for future verified student-submitted room photos. | Low |
| Wiki / documentation | Keep the Customer Discovery Summary and PRD linked and updated in the GitHub Wiki. | Medium |

---

## Final Product Direction After Customer Discovery

TreeView should stay focused on helping incoming freshmen feel prepared before move-in. The best version of the MVP is not the broadest possible housing platform. It is a clear, believable, mobile-friendly dorm explorer that helps students understand their future room and make better planning decisions. If we can make that experience feel useful with Stanford freshmen first, we will have a stronger foundation for expanding beyond Stanford dorms later.