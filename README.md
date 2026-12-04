# MindCompanion (Psiho AI): AI Emotional Support & CBT Companion

**MindCompanion** is a web application for emotional support and psychoeducation, built on principles from **Cognitive Behavioral Therapy (CBT)**, **Acceptance and Commitment Therapy (ACT)** and **mindfulness**. It combines an AI chat companion powered by Google Gemini, guided self-help activities, an interactive 3D avatar, voice interaction, a strict crisis protocol and encrypted storage of sensitive data.

> **Important:** MindCompanion is a self-help and psychoeducation tool. It is not therapy, a medical device or a substitute for professional care, and it does not provide diagnoses. If you are in danger or in crisis, contact your local emergency services or a crisis line.

---

## Table of Contents

- [Key Features](#key-features)
- [Guided Activities](#guided-activities)
- [Personalization & Settings](#personalization--settings)
- [Safety by Design](#safety-by-design)
- [Privacy & Security](#privacy--security)
- [Tech Stack](#tech-stack)
- [Author](#author)

---

## Key Features

### AI Chat Companion
- Conversation powered by **Google Gemini**, with a configurable support style (see [Personalization](#personalization--settings)).
- **Contextual suggestions:** the AI detects how the user is feeling and offers at most one relevant activity per message, with a button that opens it directly.
- **Discuss the result:** after finishing any activity, the user can send a summary to the chat with one click and reflect on it with the AI.
- **Optional long-term memory,** which the user controls: it can be switched off, reviewed, edited and deleted.

### Home Dashboard
- Quick mood check-in (slider and emotion selection).
- A recommended activity for the day, adapted to the user.
- One-tap access to continue the previous conversation.

### Progress
- Mood evolution chart, completed activities, daily streak and distribution by activity type.
- Simple, qualitative observations, with no clinical labels or diagnoses.

### 3D Avatar & Voice
- Interactive animated avatars (Mihai, Elena, Mindy, Pufi, Aura) with lip-sync and natural blinking.
- Voice interaction with configurable text-to-speech (voice, speed, pitch).

---

## Guided Activities

Twelve interactive, step-by-step activities, each saved to the user's activity log:

1. **Guided breathing:** box breathing (4-4-4-4), 4-7-8 breathing and calming breathing (4-6), with an animated visual guide and adjustable duration.
2. **5-4-3-2-1 grounding:** five sensory steps with fields to fill in.
3. **Mood check-in:** 1-10 scale, selectable emotions, optional note and history.
4. **Guided journal:** daily reflection prompts or free writing, with search.
5. **CBT thought record:** situation, automatic thought, emotion and intensity, evidence for and against, balanced alternative thought, and re-rating of intensity.
6. **Gratitude:** three positive things per day.
7. **Progressive muscle relaxation and body scan:** guided scripts with an automatic timer.
8. **Worry time:** a 15-minute structured session that sorts worries into what can and cannot be controlled, ending with an action plan.
9. **Values and small actions (ACT):** pick a value domain and commit to a five-minute micro-action.
10. **Evening sleep ritual:** brain dump, relaxation checklist and 4-7-8 breathing.
11. **Goals and habits:** simple daily tracking with streaks, without pressure or guilt messaging.
12. **Personal safety plan (Stanley-Brown):** warning signs, coping strategies, people to contact, professional contacts and crisis lines, and securing the environment. It is reachable instantly from a floating button on any screen.

---

## Personalization & Settings

- **Profile:** name or nickname, language (Romanian / English) and time zone.
- **AI style:**
  - *Default support mode:* "Just listen" (empathy and validation), "Think it through together" (Socratic guidance) or "Concrete steps" (practical, structured).
  - *Tone:* very gentle, balanced or direct.
  - *Response length:* short, medium or detailed.
  - *Preferred approach:* CBT, ACT, mindfulness or a mix.
  - *Focus topics:* anxiety, stress, relationships, sleep, self-esteem and more.
- **Notifications:** daily check-in and activity reminders at configurable times, with quiet hours respected automatically.
- **Appearance:** light, dark or automatic theme, text size, and reduced motion.
- **Accessibility:** high contrast, full keyboard navigation and ARIA support.

---

## Safety by Design

- **Crisis protocol** with local (Romania) and international resources.
- **Risk detection** on chat messages and on every text entered in journals, thought records and check-ins. When signs of danger are detected, the app shows a crisis card with emergency resources.
- **Always-available help:** the risk filter and the "Immediate help" button cannot be turned off by the user.
- **Trusted contacts** and a personal safety plan that the user can edit.

---

## Privacy & Security

- **Encryption at rest:** sensitive data (mood entries, journal entries, thought records and the safety plan) is encrypted with **AES-256-GCM**.
- **User control:** full data export in JSON, clearing of all conversations, and account and data deletion with double confirmation.
- **Transparent data policy** displayed in the app.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | HTML, CSS, JavaScript, Canvas (avatar animation and charts), Web Notifications API |
| **Backend** | Node.js |
| **Database** | SQLite with AES-256-GCM encryption |
| **AI** | Google Gemini |

---

## Author

**Daniel-Robert Rădoi**: [@RobertRa2](https://github.com/RobertRa2)
