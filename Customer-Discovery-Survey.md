# Customer Discovery Summary
**TreeView | CS 194W**

## Product Overview

TreeView is a mobile-friendly web application that helps incoming students understand and plan their dorm room before move-in. In our current MVP, we are focusing on Stanford freshman dorms. Students can browse modeled rooms, explore a room in a 3D view, and experiment with basic furniture or layout choices.

The broader goal is to reduce the uncertainty of moving into a dorm by replacing scattered photos, partial floor plans, and word-of-mouth advice with a clearer and more interactive representation of the actual space.

This summary is intended to live in our GitHub Wiki and connect directly to our updated PRD. The main customer discovery takeaway is that students do not just want a visually interesting 3D room. They want a practical planning tool that helps them understand scale, layout, storage, and what they should bring before they arrive on campus.

---

## 1. Rationale for Determining the Target Audience

Our target audience is incoming college students, especially freshmen preparing to move into dorm housing. We chose this group because they have a specific, time-sensitive problem: before move-in, students need to decide what to bring, what to buy, and how to think about their room without actually seeing the space in a meaningful way. For many students, the available information is limited to a dorm name, a rough floor plan, inconsistent photos, or advice from older students. That makes it hard to understand room size, storage, furniture layout, and what will realistically fit.

We see incoming freshmen as our "desperate user" because the pain is highest before they arrive on campus. Once students have moved in, much of the uncertainty disappears. Before move-in, however, they are making real planning decisions with limited information, and many are also anxious about what their room will actually look and feel like.

- They have a time-sensitive planning problem before move-in.
- The current alternatives are fragmented, inconsistent, and low-information.
- The emotional cost is real because students want to feel prepared before arriving on campus.
- Our MVP is already built around freshman dorm rooms, making this a focused and realistic first wedge.

For that reason, we are not starting with every housing market or every type of room. Stanford freshmen are a strong early segment because the need is concrete, the users are reachable for testing, and the product can provide value even before it becomes a fully polished AR or room-design platform.

---

## 2. How We Became More Expert on This Target Audience

We became more informed about this audience through direct, real-time conversations with students about their move-in experience, what they knew before arriving, what information felt missing, and how they planned what to bring. These conversations were not just general product opinions. We asked students to describe how they actually prepared for dorm move-in, what they wished they had known, and how they reacted when seeing our early prototype.

These conversations helped us understand the problem in two ways. First, they confirmed the practical need: students want better spatial context so they can plan furniture, storage, decorations, and packing. Second, they revealed an emotional need: students want to feel less uncertain and more in control before starting college. The product is therefore not just about making a cool 3D room viewer. It is about making the move-in process feel less confusing and more manageable.

The customer discovery process also helped sharpen the core use cases in the PRD: finding a relevant room type, exploring the space on a phone in a way that feels more spatial than a flat photo, testing a few basic layout choices, and leaving with a saved plan that makes move-in easier.

---

## 3. Number of Target Audience Members We Interacted With in Real Time

We interacted with **25 members** of the target audience in real time. Each team member spoke with about five students, giving us roughly 25 total student conversations. Since TreeView is a consumer-facing student product, we felt it was important to speak with more than just a few people. A sample of 25 gave us enough feedback to identify repeated patterns rather than relying only on one-off reactions.

These were real-time interactions, not just passive survey responses. Students were able to react to the idea, walk through the early prototype, and explain what was clear, confusing, useful, or missing.

---

## 4. Prototype Tested and How We Measured Response

We put an early website prototype in front of students. The prototype showed the basic TreeView product flow and included an example of how a 3D room exploration experience would work. Although the prototype did not yet use a fully accurate Stanford dorm model and the visuals were still early, it was enough for students to evaluate the core interaction: using a phone-friendly web app to preview and understand a dorm room before move-in.

We measured responses in three main ways:

1. **Numeric ratings:** Students rated the prototype from 1 to 10 on UI design, functionality, overall idea, and visual quality.
2. **Qualitative feedback:** We collected verbal feedback during conversations, including moments of confusion, excitement, skepticism, and feature requests.
3. **Behavioral observations:** We watched whether students understood the concept without much explanation, whether they engaged with the 3D feature, whether they could imagine using it for their own housing, and whether they suggested adjacent use cases.

This made our feedback stronger than discussion-only discovery because students interacted with an actual prototype rather than only reacting to a hypothetical idea. At the same time, we learned that our next version should be more instrumented. In future prototype tests, we plan to track passive usage data such as time spent in the 3D view, number of room interactions, layout actions taken, and whether users save or share a room plan.

---

## 5. Data Collected

### Summary Ratings from 25 Student Interactions

| Metric | Average Score (1–10) | Lowest Score | Highest Score |
|---|---|---|---|
| UI Design | 7.8 | 5 | 9 |
| Functionality | 7.1 | 4 | 9 |
| Overall Idea | 8.9 | 7 | 10 |
| Visual Quality | 6.4 | 4 | 8 |

### Behavioral and Qualitative Data

| Observation Category | Result |
|---|---|
| Total students interviewed | 25 |
| Students who said they would use this before move-in | 21 |
| Students who said room visualization would reduce housing stress | 19 |
| Students most interested in decoration/customization | 17 |
| Students who asked for more realistic dorm models | 20 |
| Students confused by some part of the prototype flow | 6 |
| Students who suggested expansion beyond dorms | 11 |

### Patterns Observed

| Theme | Evidence from Interactions | Product Implication |
|---|---|---|
| Strong interest in the core concept | Most users immediately understood why a dorm preview would be useful before move-in. | Keep incoming freshmen as the first target audience. |
| Visual realism matters | 20 students asked for more realistic dorm models or better room accuracy. | Prioritize accurate dorm models and spatial fidelity in the MVP. |
| Customization is valuable | 17 students were especially interested in decorating or planning room setup. | Keep basic furniture/layout editing, but keep the scope manageable. |
| Prototype flow needs simplification | 6 students were confused by at least one part of the flow. | Clarify navigation and reduce friction in the next prototype. |
| There may be broader use cases later | 11 students suggested uses beyond dorms, such as rentals or short-term housing. | Stay focused on dorms now, but preserve the long-term expansion path. |

---

## 6. What We Learned

The main learning from customer discovery is that the problem is real, but the value comes from clarity more than novelty. Students were not mainly excited because the product uses 3D or AR-style technology. They were excited because the product could help them answer basic questions they actually care about before move-in: How big is the room? What does the layout feel like? What should I bring? Where could I put my things?

The strongest signal was the high rating for the overall idea, with an average score of **8.9 out of 10**. At the same time, the lower visual quality score, **6.4 out of 10**, showed us that students will only trust the product if the room models feel realistic enough. In other words, the concept tested well, but the prototype needs more accurate dorm visuals and a cleaner interaction flow.

We also learned that customization should be included, but not allowed to take over the MVP. Students liked the idea of decorating or trying different layouts, but the first version should still focus on the core job: helping freshmen understand their room before move-in. More advanced customization can come later once the room exploration experience is reliable.

---

## 7. PRD Updates Based on Customer Discovery

**Target user definition:** We kept incoming freshmen as the primary user segment and made the target user more specific: students preparing for dorm move-in who need practical spatial information before arriving on campus.

**Core value proposition:** We shifted the framing away from "AR novelty" and toward reducing move-in uncertainty. The product should help students feel prepared by showing what the room actually looks and feels like.

**MVP priorities:** We moved realistic dorm models and better spatial fidelity higher in priority because repeated feedback showed that trust depends on visual accuracy.

**Customization scope:** We kept basic layout and decoration features in the MVP, but limited them to a simple furniture library and a few preset choices so that the product does not become too broad too early.

**Prototype flow:** We added simplification of the onboarding and navigation flow as a priority because some students needed extra explanation to understand how to move through the prototype.

**Measurement plan:** We added a more objective measurement plan for future testing, including tracking time spent in the 3D view, rooms explored, layout actions taken, and whether users save or share a plan.

---

## 8. Updated Next Steps

- Replace the placeholder/example 3D room with at least one more accurate Stanford freshman dorm model.
- Simplify the prototype flow so users can understand the room explorer with less explanation.
- Keep customization lightweight: presets, a small furniture library, and basic layout changes.
- Add basic instrumentation in the next prototype test to collect more objective usage data.
- Keep dorm rooms as the initial wedge, while noting that students see possible future use cases in rentals and other housing contexts.

---

## Conclusion

Customer discovery supported our decision to begin with incoming freshmen living in dorms. These students have a clear planning problem, they are reachable for continued testing, and they responded positively to the idea of a more visual and interactive dorm preview. The biggest takeaway is that students do not just want a "cool" 3D room. They want reliable spatial information that makes move-in feel less uncertain.

Going forward, our next step is to improve the realism of the dorm models, make the prototype flow easier to understand, and collect more objective usage data from future tests. This keeps TreeView focused on the part of the problem students cared about most: helping them feel prepared before they ever walk into their room.