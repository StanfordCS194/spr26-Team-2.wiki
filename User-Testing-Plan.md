## Where we are honestly
We want to be upfront about the state of TreeView going into this test. The current build lets a user pick a dorm (Branner) and a room category (Singles, 1-room doubles, 2-room doubles, 1-room triples, 2-room triples), shows a placeholder image of the selection, and has a "Design your own room" flow that asks the user to upload six photos of a space (N/S/E/W walls, ceiling, floor) with a "Create 3D room" button at the bottom.
What does not yet work:

Uploading six photos does not actually generate a 3D space. The pipeline from photos to room model is not built.
The dorm images shown in "Current Selection" are placeholders. We do not yet have verified, high-quality photos of real Stanford dorms.
Only Branner is wired up. The dorm dropdown does not have other freshman dorms populated with real data.
There is no layout editor, no furniture library, and no save/share.

Given that, the value of the midpoint review is not "does our 3D engine work." The value is checking whether the framing, flow, and the promise of the product land with users, so that when we build out the room generation and layout editor in the back half of the quarter, we are building the right thing.
## Goals and expected outcomes
What we want to learn from testers:

Does the framing make sense in under 10 seconds? When a freshman lands on the welcome screen, do they immediately understand what TreeView does and what they would use it for, or do they read the headline and still need us to explain?
Is the dorm + room category model the right primary axis? Right now we ask the user to pick a dorm first, then a room category. Is that the mental model freshmen actually have, or do they think about it differently (e.g., by neighborhood, by vibe, by roommate count first)?
Does the upload-six-photos flow feel approachable, scary, or pointless? This is our planned path to user-generated dorm content. We want to know if a real freshman would actually go take six photos of their room and upload them, or if that ask is too heavy.
What do users expect to see after they upload? Even though the 3D generation does not work yet, we want to ask "what did you think was going to happen when you clicked Create 3D room?" The gap between expectation and what we can realistically deliver is where we need to manage scope.
Which features feel must-have vs. could-have? From our PRD we have a layout editor, save/share, dorm info overlay, and more. We want to A/B these against testers and see which ones they actually light up about.

Expected outcomes for this session:

6–10 testers walked through the flow
At least 3 clear, repeated points of confusion we can fix
At least 3 feature signals (positive or negative) that change our build priorities for the second half of the quarter
A consolidated feedback log in our shared Google Doc that we can later triage into GitHub issues for the project board

## Setup at our table

Laptop running TreeView open to the welcome screen, reset between testers
A second laptop or phone next to it for the tester to try the experience on mobile, since the PRD commits to mobile-first
Printed copy of this test plan next to the laptop
Note-taker (a teammate) with the shared Google Doc open
Quick one-liner script ready: "We are building a tool for incoming freshmen to preview their dorm before move-in. It is super early. Take a few minutes to use it however feels natural, and just talk out loud as you go. Anything you say is useful, especially the harsh stuff."

## What we ask testers to do
We are going light-touch on directions so we can see what people do unprompted, but we have one fallback prompt if someone freezes.
Primary prompt (give first):

"Pretend you are an incoming Stanford freshman in July, you just got your housing assignment, and a friend sent you this link. Spend 4–6 minutes exploring however you want, and talk out loud about what you are thinking, what you expect to happen, and what is confusing."

Fallback prompt (if the tester gets stuck or is too quiet):

"Try picking a dorm and a room type, then try the 'Design your own room' section as if you had photos of your actual room."

We also ask a few specific questions at the end, regardless of what they did during the session:

In one sentence, what do you think this product is for?
Would you actually use this before move-in? Why or why not?
If you had to pick one thing for us to build next, what would it be?
What did you assume was going to happen when you clicked "Create 3D room"?
On a 1–10 scale, how much does this feel like something a freshman would trust to plan their actual room?

## Feedback capture
We are using a shared Google Doc as the primary capture mechanism. One teammate is the dedicated note-taker for the whole session so the formatting and tagging stay consistent. The doc is structured the same way for every tester so we can spot patterns afterward.
The Google Doc has one section per tester with this template:
Tester N — [year, e.g., "sophomore"] — [time]

Observed behavior:
- (what they clicked, where they paused, where they got stuck)

Quotes / talk-aloud:
- "..."

End-of-session answers:
- One-sentence pitch:
- Would they use it:
- Build next:
- Expectation for "Create 3D room":
- Trust rating (1–10):

Tags: [bug] [ux-confusion] [feature-signal+] [feature-signal-] [enhancement] [out-of-scope]
After the session we triage the doc: anything tagged bug, enhancement, or ux-confusion gets converted into a GitHub issue with the same label so it lands on the project board. Feature signals and quotes stay in the doc and feed the Midpoint Review — Results writeup.
Why a Google Doc over passive logging or a form: testers are at our table for only a few minutes each, and we are not going to instrument analytics this week. The doc is fast, flexible, and lets the note-taker capture tone and quotes alongside the click path, which is the data we actually care about right now.
## When we intervene
Default is: let the tester struggle. If they get visibly frustrated for more than 30 seconds or say "I don't know what to do," we step in with the fallback prompt. We do not explain features unless they explicitly ask, because the confusion itself is data.
One exception: we proactively tell testers up front that the "Create 3D room" button does not actually generate a room yet, because we do not want them thinking the product is broken. We frame it as "we want to know what you expected to see, so we can build the right thing."
## What we are A/B-ing if we have time
If a tester is fast and willing to go longer, we have two soft A/B questions ready:

Dorm-first vs. room-type-first ordering. Show the current flow (dorm → room type), then verbally describe the inverse ("imagine if you picked 'I want a single' first, then saw which dorms have singles"). Ask which mental model feels more natural.
Real photos vs. clean 3D model. Verbally pitch two alternative directions for what "Current Selection" could show: (a) high-quality real photos of the actual dorm room, or (b) a clean modeled 3D room you can rotate. Ask which one they would trust more for actual move-in planning.

These are verbal mockups, not in the build, but the signal is useful for prioritizing the next two sprints.
## What we will document after the session
In a follow-up wiki page titled Midpoint Review — Results:

Number of testers and rough demographics (year, has-lived-in-a-dorm, etc.)
The triaged GitHub issue list, linked
Top 3–5 patterns we saw across testers
What surprised us, what got validated, what got invalidated
Action items going into the second half of the quarter, with owners
An honest "what we would do differently next time we run a user test"