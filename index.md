---
layout: default
title: Talkee — Privacy Policy
---

# Privacy Policy — Talkee

**Last updated:** 26 May 2026

Talkee is a personal language learning app. This policy explains what data the app collects, where it goes, and how it is used.

---

## Who operates this app?

Talkee is developed and operated by Harry Birrell for personal use by a small group of authorised users (currently two people). It is distributed via Google Play's internal testing track and is not publicly available.

---

## What data does the app collect?

### Data you enter directly

- **Profile information** — your name, target language, proficiency level, grammar milestones, and any freeform notes you add to your profile.
- **Conversation messages** — text you type or speak during practice sessions, stored locally on your device.

### Data collected automatically

- **Voice recordings** — when you use the microphone, your audio is captured and sent to Microsoft Azure for speech-to-text transcription and pronunciation assessment. Audio is processed in real time and is not stored by the app beyond the transcription result.
- **WaniKani data** (Japanese users only, opt-in) — if you provide a WaniKani API token, the app fetches your level and known kanji list from WaniKani's API. This token is stored locally on your device.
- **Anki vocabulary** (optional) — if you grant permission, the app reads mature vocabulary items from AnkiDroid on your device. This data never leaves your device except as part of prompts sent to Anthropic (see below).

---

## Where is data sent?

### Anthropic (Claude AI)

Your profile data, conversation history (up to the last 10 turns), and speech transcripts are sent to Anthropic's Messages API to generate tutor responses. This includes:

- Your learner profile (name, language, proficiency fields, freeform notes)
- Your spoken or typed messages
- Pronunciation assessment summaries (where enabled)
- Anki vocabulary you have synced (where applicable)

Anthropic processes this data under their [Privacy Policy](https://www.anthropic.com/privacy) and [Usage Policy](https://www.anthropic.com/legal/usage-policy). Input data may be used by Anthropic to improve their models unless you opt out via their API settings. As this app uses the Anthropic API directly (not a consumer product), the data is processed under API terms.

### Microsoft Azure (Speech Services)

Audio recordings are streamed to Microsoft Azure's Speech Services for:

- Speech-to-text transcription
- Pronunciation assessment (where enabled for your language)
- Text-to-speech playback

Azure processes this data under Microsoft's [Privacy Statement](https://privacy.microsoft.com/privacystatement). Audio is not retained by Azure beyond the duration of the API call under standard Speech Services terms.

### WaniKani

If you configure a WaniKani API token, requests are made to the WaniKani API (api.wanikani.com) to fetch your account data. WaniKani's [Privacy Policy](https://www.wanikani.com/privacy) applies.

### No other third parties

The app has no analytics SDK, no advertising SDK, no crash reporting service, and no other network connections beyond those listed above.

---

## Where is data stored?

All conversation history, profile data, and settings are stored **locally on your device** using a Room (SQLite) database. There is no backend server. Uninstalling the app permanently deletes all locally stored data.

---

## Data retention

- **Local data** — retained until you delete the profile, delete the conversation, or uninstall the app.
- **Anthropic** — subject to Anthropic's data retention policies for API usage.
- **Azure** — audio is not retained beyond the API call; transcription results are returned to the app and stored locally.

---

## Permissions the app requests

| Permission | Why |
|------------|-----|
| `RECORD_AUDIO` | Voice input for speech-to-text and pronunciation assessment |
| `READ_WRITE_DATABASE` (AnkiDroid) | Read vocabulary from AnkiDroid (optional, user-initiated) |
| Internet | Required to reach Anthropic and Azure APIs |

---

## Children's privacy

This app is not directed at children under 13 and does not knowingly collect data from children.

---

## Changes to this policy

If the app's data practices change materially, this document will be updated and the "last updated" date revised. As this is an internal-only app, users will be notified directly.

---

## Contact

For any questions about this policy, contact: [talkeezapp@gmail.com](mailto:talkeezapp@gmail.com)
