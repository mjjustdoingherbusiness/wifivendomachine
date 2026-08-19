# WiFi Mission Project Instructions

## Core rule

Start with the problem and the behavior. Do not jump to implementation.

This project is not "build a WiFi vendo machine." The current experiment is:

1. When someone wants WiFi, will they record a short video mission instead of paying ₱5?
2. Will anyone pay a small fixed amount to request those videos?
3. What mission length, reward, price, and quantity actually work?

The first version exists to answer those questions cheaply and quickly.

## Danny's advice translated into operating rules

- Do not spend time on weak risks before there is real usage. Privacy at massive scale is not today's bottleneck.
- Do not answer pushback by asking AI for generic risks and copying the result. Think about what can actually kill the experiment now.
- Critical thinking means forming a hypothesis, testing it cheaply, observing behavior, changing one thing, and testing again.
- Preserve enough money, time, and attention to run the next experiment.
- Move fast. Do not make the first test dependent on hardware, router APIs, payment integrations, AI moderation, or a full marketplace.
- A manual process is acceptable if it gets real behavior today.
- Use a ₱5 jar as the control. Give people a real choice: pay ₱5 or complete the mission.
- The mission should be extremely simple. Current constraint: one short video, maximum 10 seconds.
- Test parameters instead of arguing about them. Examples: 3 vs 4 videos, ₱5 vs free WiFi, $1 vs $2, 5 vs 10 seconds, one sentence vs two.
- Do not automate something before proving people will do it manually.

## Current MVP

### Performer side

A person who wants WiFi sees exactly two choices:

1. Record a short video mission.
2. Pay ₱5.

The mission shows one sentence. The person records a video of no more than 10 seconds saying the sentence.

For the first experiment, MJ manually checks the result and manually gives WiFi access.

No automatic router integration yet.

### Requester side

A requester can:

1. Type one short sentence.
2. Choose 3 or 4 requested videos.
3. See a fixed test price.
4. Create a mission link.
5. Pay through a fixed Wise payment link/QR when configured.

For the first test, payment confirmation and fulfillment can be manual.

## What not to build yet

Do NOT add these unless real experiments prove they are needed:

- automatic WiFi password generation
- router integration
- bandwidth metering
- 200 MB caps
- automatic 30-minute timers
- user accounts
- complex authentication
- mission marketplace
- rankings
- wallets
- referral systems
- AI moderation
- speech recognition verification
- face recognition
- duplicate-face detection
- database infrastructure
- app installation
- native mobile apps
- analytics dashboards
- privacy architecture designed for millions of users

These are later-layer problems.

## Coding rules

Every code change must answer one of these questions:

- Does this help us test whether people choose mission vs ₱5?
- Does this help us test whether requesters will pay?
- Does this help us test the right mission parameters?
- Does this remove friction that is visibly blocking the experiment?

If the answer is no, do not build it yet.

Prefer:

- static HTML/CSS/JavaScript
- GitHub Pages
- no framework unless absolutely necessary
- no backend for the first test
- localStorage only for temporary local experiment state
- URL query parameters for shareable mission links
- browser MediaRecorder for video capture
- minimal dependencies
- mobile-first UI

## UX rules

The experience must be brutally simple.

### Performer

Landing page:

**Need WiFi?**

- Record a video
- Pay ₱5

If they choose video:

- show one mission sentence
- show "Maximum 10 seconds"
- record
- preview
- redo or submit
- show a clear "Show this to MJ" completion screen

Do not make them create an account.

### Requester

Requester page:

- one sentence field
- strict character limit
- 3 or 4 videos only
- fixed price shown clearly
- create mission button
- generated link
- Wise payment placeholder until the real fixed-payment link is inserted

No mission categories. No marketplace browsing.

## Experiment log

After every test session, record:

- number of people offered the choice
- number who chose video
- number who chose ₱5
- number who refused both
- video completion rate
- average retries
- actual completion time
- common confusion
- mission sentence used
- reward offered
- requester price
- number of paid requester orders
- number of repeat requester orders

Do not call interest validation. Real validation means behavior:

- performer actually records the video
- requester actually pays
- MJ actually fulfills it

## Decision discipline

Do not ask "Can this become huge?" before the small behavior exists.

Ask:

- Did they do it?
- Did they pay?
- Where did they stop?
- What parameter should change next?

Build only after the answer creates a reason to build.
