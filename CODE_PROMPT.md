# Coding Prompt: WiFi Mission Experiment

You are coding an extremely small behavioral experiment, not a production WiFi vendo platform.

## Context

The hypothesis is that someone who wants WiFi may prefer completing a tiny human task instead of paying ₱5. The current task is one short video, maximum 10 seconds, reading a supplied sentence.

A second hypothesis is that another person will pay a small fixed amount to request 3 or 4 such videos from real people.

The project must follow this discipline:

- start with the problem
- test real behavior
- think critically instead of listing generic risks
- test many things quickly and cheaply
- preserve resources for the next test
- do not jump into implementation layers before the behavior is proven
- manual fulfillment is acceptable
- keep testing and move fast

## Build target

Create a static, mobile-first site that can run directly on GitHub Pages using only HTML, CSS, and vanilla JavaScript.

Do not add a framework or backend.

### Home screen

Show:

**Need WiFi?**

Two large buttons:

1. **Record a video**
2. **Pay ₱5**

Add a small link below: **Request videos**

### Performer flow

When the user taps **Record a video**:

1. Read mission text from the URL query parameter `message`.
2. If no mission exists, use a default test message.
3. Display the sentence prominently.
4. Display: `Maximum 10 seconds`.
5. Ask for camera and microphone permission only when the user taps Record.
6. Use the browser MediaRecorder API.
7. Stop automatically at 10 seconds.
8. Show a preview.
9. Provide exactly two choices: `Redo` and `Submit`.
10. On submit, show a completion screen saying:
   - `Mission completed.`
   - `Show this screen and your video to MJ to get WiFi.`
11. Allow the user to download the recorded clip locally so MJ can collect it manually during the test.

Do NOT automatically unlock WiFi. Do NOT build router integration.

### Pay ₱5 flow

When the user taps **Pay ₱5**, show:

`Put ₱5 in the test jar and show MJ.`

No payment gateway is needed.

This is the control condition for the experiment.

### Requester flow

Create a `request.html` page.

Fields:

- `What should people say?`
- maximum 100 characters
- quantity selector with only `3 videos` or `4 videos`

Show one fixed experimental price:

`$2 test order`

Add a button:

`Create mission`

When clicked:

1. Validate the message.
2. Generate a shareable performer URL using the message as a query parameter.
3. Display the generated mission URL with a Copy button.
4. Show a clearly labeled placeholder section for a fixed Wise payment link or Wise QR.
5. Do not pretend payment has been verified.

### Experiment tracking

Use localStorage only.

Track simple local counters:

- performer_record_clicked
- performer_submitted
- pay_5_clicked
- requester_mission_created

Add a hidden/simple `stats.html` page that displays these counters on the current device and has a Reset button.

Do not build remote analytics yet.

## Design

- mobile-first
- minimal
- white background
- black text
- system font
- large buttons
- no gradients
- no animations except necessary recording state feedback
- no startup-looking language
- no complex navigation

## Hard constraints

Do NOT build:

- accounts
- login
- database
- authentication
- automatic WiFi credentials
- timers for WiFi access
- bandwidth quotas
- router APIs
- AI moderation
- speech-to-text
- face detection
- payment API integration
- native app
- mission marketplace
- profiles
- wallets
- ratings
- referrals

Those are later-layer implementation problems.

## Success criterion

The code is successful if MJ can publish it on GitHub Pages today, put a phone in front of real people, and measure whether they choose:

**record a ≤10-second video** vs **pay ₱5**.

Optimize for learning speed, not architecture.
