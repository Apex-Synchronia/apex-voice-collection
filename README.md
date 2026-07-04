# ATM Voice Data Collection — Shona Speech Corpus

Internal tool for **Apex Synchronia** to collect Shona voice recordings that will be used to fine-tune a speech recognition model (Whisper) for two-way voice interaction on ATMs.

## What this does

Speakers are given a unique ID and walked through 9 prompts covering:
- Language selection (English / Shona)
- Core ATM intents (withdraw, deposit, check balance), answered in the speaker's own words
- Confirmation responses (hongu, kwete, yes, no)

Each recording uploads directly to our Supabase project (storage + database), along with the speaker's ID and the labeled intent.

## Live link

Hosted via GitHub Pages: `https://<org-or-username>.github.io/<repo-name>/`

## Folder structure

```
index.html        → the recording tool itself
prompts/          → pre-recorded audio prompts played to the speaker at each step
  01_language_english.wav
  02_language_shona.wav
  03_withdraw.wav
  04_deposit.wav
  05_balance.wav
  06_confirm_hongu.wav
  07_confirm_kwete.wav
  08_confirm_yes.wav
  09_confirm_no.wav
```

## Setup (for maintainers)

The tool connects to a Supabase project (storage bucket `recordings`, tables `speakers` and `recordings_log`) and sends a completion email via EmailJS. Credentials for both are set near the top of `index.html`.

To add a new approved speaker, insert a row into the `speakers` table with their assigned ID — the tool only accepts IDs that exist there.

## Status

Recordings currently need manual transcription after collection (the exact spoken words aren't known in advance since responses are open-ended) — see the `recordings_log` table's `transcript` column, which is filled in as `PENDING_TRANSCRIPTION` until reviewed.
