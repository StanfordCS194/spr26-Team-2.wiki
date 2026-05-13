# TreeView User Testing Plan

**CS 194W | Midpoint Review of Work**

## Purpose

This plan is designed to guide midpoint user testing for TreeView and to produce actionable feedback that can be converted into GitHub issues, PRD updates, and build priorities for the second half of the quarter.

---

## 1. Product Context and Alignment With Prior Work

TreeView is a mobile-friendly web application that helps incoming college students preview and plan their dorm room before move-in. Our current PRD and Customer Discovery Summary both point to the same core insight: incoming freshmen often make real move-in decisions without reliable spatial context. They may have a dorm name, a rough floor plan, scattered photos, or advice from older students, but they usually do not have a clear sense of what the room actually looks or feels like.

The target user remains incoming freshmen preparing for dorm move-in. This testing plan is aligned with that focus. We are not testing TreeView as a general interior design tool yet. We are testing whether the current prototype helps users understand the value of previewing and planning a dorm room, and whether the new upload-to-3D pipeline feels like a credible way to support more schools and more room types over time.

---

## 2. What Has Changed Since the Earlier Prototype

Since the earlier customer discovery and PRD drafts, we have made several important product changes that this test plan now reflects:

- Users can upload six files or photos representing a room from wherever they are, including:
  - North wall
  - South wall
  - East wall
  - West wall
  - Ceiling
  - Floor
- The product now includes a flow that is intended to create a 3D version of the user’s space from those six uploads.
- This upload flow is now part of our broader pipeline for expanding TreeView beyond one manually modeled Stanford dorm.
- If the flow works, students at other schools could eventually generate or contribute room representations without our team having to model every room manually.
- The interface has been improved to work on both mobile and web.
- The current prototype still includes a dorm and room-category selection flow, currently centered on Branner and several room categories.
- The upload flow is now just as important to test because it represents the scalable content strategy for future versions.

---

## 3. Current Prototype State

The current TreeView build allows a user to:

- Land on a welcome screen and understand the general product concept.
- Use TreeView on both web and mobile-sized screens.
- Select Branner as the currently available dorm.
- Select a room category, including:
  - Singles
  - One-room doubles
  - Two-room doubles
  - One-room triples
  - Two-room triples
- View a current-selection area with placeholder imagery for the selected dorm or room type.
- Enter a **Design Your Own Room** flow.
- Upload six room files/photos from wherever they are:
  - North wall
  - South wall
  - East wall
  - West wall
  - Ceiling
  - Floor
- Click a button intended to create a 3D version of the uploaded space.

The following parts are still limited or not fully implemented:

- The upload-to-3D pipeline is early and should be treated as a prototype experience rather than a polished production feature.
- The dorm images shown in the current selection area are placeholders rather than verified, high-quality photos of real Stanford rooms.
- Only Branner is currently wired up with the full selection flow.
- Other freshman dorms are not yet populated with real data.
- The full layout editor, furniture library, and save/share experience are not yet complete.

**Testing implication:** Because the full product is not complete yet, this midpoint test is focused on user understanding, expectation-setting, trust, workflow clarity, and feature prioritization. We are not trying to claim that the finished 3D modeling engine or full room planner is done. We are trying to learn whether the current direction is the right one to build out.

---

## 4. Main Goals for This Test

| Goal | What We Want to Learn |
|---|---|
| Product understanding | Can a new user understand within about 10 seconds that TreeView helps incoming students preview and plan a dorm room before move-in? |
| Dorm and room-category flow | Does selecting a dorm and then a room category match how incoming freshmen think about housing, or would they rather start with room type, roommate count, neighborhood, or something else? |
| Upload flow clarity | Do users understand why TreeView asks for six room photos/files, and does the upload flow feel manageable rather than confusing or too much work? |
| 3D creation expectations | What do users expect to happen after they click the button to create a 3D version of their space? Does the wording set the right expectation? |
| Trust and realism | What would make users trust TreeView enough to use it for actual move-in planning: real dorm photos, clean 3D models, dimensions, labels, or a combination? |
| Mobile and web usability | Does the experience feel usable on both a laptop and mobile screen, and are there any layout or navigation issues specific to either device? |
| Next-build priorities | Which planned features matter most next: realistic dorm models, upload-to-3D, layout editing, save/share, room details, furniture presets, or onboarding improvements? |

---

## 5. Expected Outcomes

- 6-10 testers complete the flow during the midpoint review.
- At least 3 repeated points of confusion are identified.
- At least 3 repeated feature-priority signals are identified.
- At least 5 trust ratings and 5 likelihood-to-share ratings are collected.
- At least 5 responses are collected about whether six uploads feels reasonable.
- A consolidated feedback log is created in a shared Google Doc.
- Bugs, UX issues, and enhancement requests are triaged into GitHub issues or project-board items.
- The team leaves the midpoint review with a clear second-half build plan.

---

## 6. Testing Setup

- Laptop running TreeView, reset to the welcome screen between testers.
- Phone or mobile-sized browser view available so testers can experience the mobile-first version.
- Printed or easily visible copy of this user testing plan at the table.
- One teammate acting as facilitator.
- One teammate acting as dedicated note-taker.
- Shared Google Doc open for consistent feedback capture.
- GitHub project board ready for post-test triage.
- Optional backup screenshots or mock screens in case the live app has a temporary issue.

---

## 7. Welcome and Orientation Script

We will start every test with the same short script so that each tester receives the same context:

> Thanks so much for helping us test TreeView. We are building a tool for incoming freshmen to preview and plan their dorm room before move-in. The prototype is still early, so we are mostly testing what makes sense, what is confusing, and what you would expect the product to do. Please talk out loud as you use it. Harsh feedback is genuinely useful.

We will also add this clarification before they begin:

> One note: the upload-to-3D flow is still an early prototype. We are especially interested in whether the six-upload process makes sense and what you expect to happen when TreeView creates a 3D version of your space.

---

## 8. Primary User Task Flow

### Primary Prompt

We will give testers this prompt first:

> Pretend you are an incoming Stanford freshman in July. You just got your housing assignment, and a friend sent you this link. Spend 4-6 minutes exploring TreeView however you naturally would. Please talk out loud about what you think the product does, what you expect to happen, and anything that feels confusing.

### Fallback Prompt

If the tester gets stuck or is too quiet, we will use this prompt:

> Try selecting a dorm and room type. Then try the Design Your Own Room flow as if you had six photos or files of your actual room.

---

## 9. What We Will Observe

- Whether the tester understands the product within the first 10 seconds.
- What they click first and whether they naturally follow the intended flow.
- Whether the dorm-first and room-category selection makes sense.
- Where they pause, hesitate, or seem confused.
- Whether the interface feels usable on the device they are using.
- Whether they understand why six uploads are requested.
- Whether six uploads feels reasonable, annoying, or unrealistic.
- What they expect the uploaded files/photos to become.
- What they expect after clicking the create-3D-space button.
- Whether they mention trust, realism, room accuracy, dimensions, or labels.
- Whether they ask for features like layout editing, furniture, save/share, roommate collaboration, or real photos.

---

## 10. End-of-Test Questions

1. In one sentence, what do you think TreeView is for?
2. Would you actually use this before move-in? Why or why not?
3. What part of the product felt most useful?
4. What part felt most confusing or least useful?
5. Did the dorm and room-category selection flow match how you would think about housing?
6. Did the six-upload flow make sense to you?
7. Would you personally be willing to upload six photos/files to create a 3D version of your space?
8. What did you expect to happen after clicking the create-3D-space button?
9. Which would you trust more for move-in planning: real dorm photos, a clean 3D model, or both?
10. If we could only build one thing next, what should it be?
11. On a 1-10 scale, how much would you trust TreeView to help plan your actual dorm room?
12. On a 1-10 scale, how likely would you be to send TreeView to another incoming freshman?

---

## 11. Feedback Capture Method

Primary feedback mechanism: a shared Google Doc maintained by one dedicated note-taker. This keeps the tester focused on the app instead of forcing them to context-switch into a form. It also lets us capture behavior, quotes, confusion points, and ratings in one consistent place.

Each tester will get one section using this template:

| Field | Notes |
|---|---|
| Tester number |  |
| Year / role |  |
| Has lived in Stanford dorm housing? | Yes / No |
| Device tested | Laptop / Phone / Both |
| Time spent |  |
| Observed behavior | Clicks, pauses, mistakes, places they got stuck |
| Quotes / talk-aloud notes |  |
| One-sentence product understanding |  |
| Most useful / most confusing parts |  |
| Six-upload willingness |  |
| Trust rating / share rating |  |
| Tags | `[bug]` `[ux-confusion]` `[feature-signal+]` `[feature-signal-]` `[enhancement]` `[trust-issue]` `[mobile-issue]` `[out-of-scope]` |

### Post-Test Triage

After testing, anything tagged as a bug, UX confusion, mobile issue, or enhancement will be converted into a GitHub issue or project-board item. Strong feature signals and quotes will be kept in the feedback doc and referenced in the Midpoint Review Results writeup.

---

## 12. When We Will Intervene

Our default is to let the tester explore without help, because confusion is useful data. We will intervene only if:

- The tester is stuck for more than about 30 seconds.
- The tester explicitly asks what to do.
- The tester cannot continue without clarification.
- The confusion is no longer producing useful learning.

If we intervene, we will use the fallback prompt rather than explaining the full product. We do not want to accidentally sell the idea during the test; we want to see what the interface communicates on its own.

---

## 13. Lightweight A/B Tests and Comparison Questions

| Comparison | What We Want to Learn |
|---|---|
| Dorm-first vs. room-type-first | Current flow: pick a dorm, then choose a room type. Alternative flow: pick single/double/triple first, then see available dorms. We will ask which feels more natural and why. |
| Real photos vs. 3D model vs. both | We will ask whether users would trust real dorm photos, a clean rotatable 3D model, or a combination for move-in planning. |
| Prebuilt dorm models vs. upload-generated spaces | We will ask whether users would rather use models created by TreeView or upload six photos/files to generate their own 3D room. |
| Mobile vs. web | If time allows, we will ask users to compare the experience on phone and laptop to see whether the mobile-first flow still feels natural on web. |

---

## 14. Success Metrics for This User Test

- At least 6 completed tester sessions.
- At least 5 trust ratings and 5 share-likelihood ratings.
- At least 5 responses about willingness to complete six uploads.
- At least 3 repeated UX issues.
- At least 3 repeated feature requests or priority signals.
- At least 5 GitHub issues or action items after triage.
- A clear decision about what to prioritize next:
  - Real dorm data
  - 3D model quality
  - Upload flow
  - Layout editing
  - Save/share
  - Onboarding improvements

---

## 15. What We Will Document After the Session

After the midpoint review, we will create a Wiki page titled **Midpoint Review — Results**. It will include:

- Testing setup.
- Number of testers and rough demographics.
- Summary of what users did during the test.
- Explanation and commentary on the data collected.
- Top surprises, validations, and invalidations.
- Main usability issues and mobile/web issues.
- Main feature-priority signals.
- Links to triaged GitHub issues or project-board items.
- Conclusions and next actions.
- What we did well and what we would do differently next time.
- How the insights will update the PRD and next build cycle.

---

## 16. How We Will Use the Results

- Decide whether to keep dorm-first selection or switch to a room-type-first flow.
- Decide whether to prioritize real dorm photos, 3D models, or a combined view.
- Evaluate whether the six-upload flow is a realistic way to scale TreeView to other schools.
- Improve the wording and expectation-setting around creating a 3D version of a space.
- Identify mobile/web UI issues that need to be fixed before the final demo.
- Decide whether layout editing and save/share should remain top MVP features for this quarter.
- Convert repeated tester feedback into concrete issues, owners, and sprint priorities.

---

## Bottom Line

This plan tests our target user, new upload-to-3D pipeline, and mobile/web experience while producing concrete feedback for the second half of the project.