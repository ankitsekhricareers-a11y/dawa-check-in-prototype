# Dawa Check-In (clickable prototype)

A medication check-in for older parents whose children live in another city. The parent gets a
simple reminder and answers with one tap. The son or daughter sees each dose on a dashboard as
taken, skipped, not sure or no response.

This repo holds the **clickable prototype** I built for the capstone of an AI product builder
cohort (in progress). It is a single HTML file with sample data. There is no backend, no real
login and no messaging; everything is stored in your browser's local storage.

**Try it:** download `index.html` and open it in any browser, or turn on GitHub Pages for this
repo (Settings > Pages > Deploy from branch > `main`, root).

---

## The problem

About half of older Indians with chronic disease miss prescribed doses. Doses get missed when a
parent forgets or when the medicine runs out, and the caregiver often lives in another city with
no easy way to know. Reminder apps assume the parent will install and learn something new.

Dawa Check-In keeps the parent's side to a single question ("Did you take it?") with large
buttons, and moves the tracking to the caregiver.

## What the prototype shows

The page has three views. On a laptop the parent's phone sits beside the dashboard; on a phone,
tabs switch between them.

| View | What you can do |
|---|---|
| **Parent's phone** | See the next due dose (time, medicine, tablet colour, dose, food instruction) and answer **Taken**, **Took only some**, **Skipped** or **Not sure**. A skip asks why: medicine finished, didn't feel like it, felt unwell after it, other reason. Undo is one tap. Switch between English and Hindi. |
| **Dashboard** (caregiver) | Sign in with a mobile number and any 4-digit code (demo only). See a 7-day grid by morning, afternoon and night, the week's counts, the share of doses answered against an 80% goal, a "needs attention" list with refill alerts when a medicine has run out, and recent check-ins. |
| **Setup** (caregiver) | Add, edit or remove medicines (name, strength, times of day, how many, food, purpose, tablet colour), set reminder times, the parent's name and reminder language, and see the code that links the parent's phone. Changes show on the parent's phone straight away. |

**Reset demo** restores the sample week (a parent on three medicines for sugar, BP and
cholesterol, with a mix of answers).

## How the prototype was made

I wrote the PRD first, then built this prototype with Claude to test the flows on screen before
any engineering work. Design choices in the file:

- Large buttons (at least 44 px, main answers 64 px) and large type for older users.
- Hindi in Devanagari and English, chosen at setup.
- Tablet colour shown next to each medicine name, so the parent can match the right tablet.
- "Not sure" is a first-class answer. The dashboard flags it as worth a call instead of
  counting it as taken.

## From the PRD (what the full product is meant to do)

These parts are **specified, not built**. The prototype uses taps only.

- **Personas:** the parent, and the remote caregiver (son or daughter in another city).
- **Scope:** 14 functional requirements with acceptance criteria.
- **Three phases of input:**
  1. Taps and short text replies, in an app and on WhatsApp (the MVP).
  2. Photos of the prescription or medicine strip, read with OCR into a draft schedule that the
     caregiver confirms.
  3. Voice notes and, later, AI calls.
- **LLM classifier (planned):** turns free-text replies in Hindi, English or Hinglish (for example
  "subah wali li, raat wali nahi") into taken, skipped or unsure for each medicine. Replies below a
  confidence threshold, or that mention symptoms, go to the caregiver as unsure, never as a
  guessed "taken". The product never gives medical advice.
- **North-star metric:** known-status rate = doses with a reply ÷ doses scheduled, with a pilot
  target of 80%+.
- **Guardrails:** under 2% false "taken", and zero medical advice.
- **Cost:** messaging plus AI estimated at under ₹30 per parent per month.

### Planned architecture

One backend, two ways for the parent to answer:

- **Caregiver website:** holds medicine schedules, dose history and alerts.
- **Parent app:** push reminders and the big-button screen shown in this prototype.
- **WhatsApp bot** on the official WhatsApp Business (Cloud) API, for parents who won't install
  an app. A server-side scheduler sends an approved template at each dose time. WhatsApp
  Channels can't do this, because they are one-way and have no API for replies.

Both routes write to the same dose record, so the dashboard doesn't care where an answer came from.

## Where the project stands

**Done so far**
- Problem framing and research: missed doses among older Indians with chronic disease, and the
  caregiver who lives in another city.
- PRD: parent and remote-caregiver personas, 14 functional requirements with acceptance criteria,
  the 3-phase plan, the LLM classifier spec, the north-star metric and guardrails, and a cost
  estimate.
- MVP plan: the architecture (caregiver website, parent app, WhatsApp bot), why a WhatsApp bot and
  not a Channel, phased input, and Hindi and English language support.
- This clickable prototype of the phase 1 flows (taps only, sample data).

**Next few months, in order**
1. Set up a Meta Business account and test number, and get the first reminder templates approved
   in Hindi and English.
2. Decide whether WhatsApp or the app is the main check-in route for phase 1 (current leaning:
   WhatsApp first, since parents already use it).
3. Collect 50+ real check-in replies in Hindi, English and Hinglish to test the classifier, and
   decide when an alert goes to the caregiver (for example, two missed or unsure doses in a row).
4. Run a 2-week pilot with 5 parents and measure known-status rate against the 80% target.
5. Then phase 2 (prescription photos) and phase 3 (voice notes and calls), depending on what the
   pilot shows.

## Files

```
index.html   # the whole prototype: HTML, CSS and JavaScript, no build step
README.md
```

The page loads the Mukta font from Google Fonts. Nothing else is fetched and nothing is sent anywhere.
