# Transcription Comparison — Mission Leadership Meeting, 30 Dec 2026

**Meeting:** "Meeting — 06:30" · Hex ID `1798608645252-84907` · 27:09
**Audio:** `~/Library/Application Support/hex/meetings/1798608645252-84907/system.wav` and `microphone.wav` (16 kHz mono, float32 PCM)

## Method

| | Hex (reference) | My transcription |
|---|---|---|
| Engine | Parakeet Unified English (via Hex) | Whisper large-v3-turbo (whisper.cpp, Metal) |
| Tracks | System + microphone, combined with speaker turns | Transcribed separately |
| Pre-processing | Hex internal | System: high-pass 60 Hz + loudnorm. Microphone: +26 dB gain, high-pass + loudnorm (track is very quiet, ~-70 dB mean) |
| Settings | — | `-l en -mc 0` (no cross-segment conditioning; default settings looped and were discarded) |
| Output | 409 segments (345 system / 64 microphone), ~3,187 words | System ~2,586 words · Microphone ~3,015 words (includes room bleed of other speakers) |

Saved outputs in this folder:

- `hex-transcript.md` — Hex's transcript (copy of the export)
- `whisper-system.txt` / `whisper-system.srt` — my transcription of the system track
- `whisper-microphone.txt` / `whisper-microphone.srt` — my transcription of the amplified microphone track

## Verdict

Both transcripts agree on the substance of the meeting. **Hex is the better base text**: cleaner sentences, punctuation and turn-taking. **Whisper is useful as a second witness**: it corrects product names and the camera figure, and its microphone track recovers a Daniel-only explanation that Hex almost completely lost.

Both fail on the opening prayer in tongues (00:00–~01:25); usable text begins around 01:29. Hex's speaker tags are also unreliable: several Daniel lines are labelled "Them" (e.g. the "No sir, there's also Bro Timi…" line at 10:51), so attribution had to be corrected manually from context and the mic track.

## Where Whisper corrects Hex or recovers missing content

| Time | Hex | Whisper / combined reading | Why it matters |
|---|---|---|---|
| 01:29–02:30 | Garbled "Kolom Salati… Oko Arkashu…", then prayer from 02:29 | Recovers the English prayer: "We trust that we have in wisdom… therefore your counsel and strategy on how to do all that we are to do… aided and guided by your spirit… for the fulfillment of the mission…" | Opening tongues remain untranscribable, but Whisper recovers the English prayer more fully and ~1 minute earlier. |
| 06:06–06:30 | "the audience pets design idea… EV Drone… images, we can add text images, audio videos and all" | "in respect to the **audio snippets design**… images… text, images, audio, videos" | Clarifies the topic as the audio-snippets design/assets discussion. Still partly garbled. |
| 10:27–11:20 | "botany", "Brotomy", "Botimi" | "Brotimi / Brotini" → **Bro Timi** | Fixes the name. The mic track also confirms this whole report was Daniel speaking, not "Them". |
| 12:45–13:27 | "I wanted to about brought him… I've been like maybe moving closer to him or like trying to get" — detail missing | Daniel: moving closer to Bro Timi, trying to get a proper inroad; Timi could only get time off on Wednesday; the plan was for him to join Wednesday, but he had a family emergency and had to travel to **Lagos** — "which I believe is what [the pastor] is referring to in coded terms." | Major recovery of a Daniel-only explanation that Hex dropped completely. |
| 14:15–14:45 | "I saw 1.492 for the used one" | "I saw **1.492500** for the used one… includes lens, includes HDMI… other components will be plus or minus in price… wait for when maybe it's like at 1.5 1.6" | Gives the full figure (1,492,500) and confirms what is included in the quote. |
| 23:30–23:35 | "going **SOGB** mode or going for **Plus** mode" | "going SOGP mode or going for a **Pleros/pluralist** mode" (Hex itself has "Plerus mode" in the same sentence at another point) | Confirms the product names: **SOGP mode** and **Pleros mode** (the "dashboard-ish mode"). |
| 25:14–25:30 | "Plotifilos / Ploto Philosophos" | "Protifilos / Plotifilos" | Both uncertain; do **not** treat either spelling as correct. |
| 10:39 | "Broadjam and Rotefluos" | "Grojan and Grofeifless" | Unresolved names of the two expected givers. |

## Where Hex is cleaner or more useful than Whisper

- **13:45–13:55** — Daniel: "opened the conversation with him about getting a devotional cadence going… that will kick in this week" — clean in Hex, noisy in Whisper (though the mic track corroborates it).
- **16:15–16:45** — Reference pastors for the close-up video style. Hex gives "Pastor Bodi Johnson… Pastor Reposter and Pastor Love… Pastor Podrimande… Pastor Iren"; Whisper degrades to "pastor of religion…". Hex is far more useful here; "Pastor Iren" is the most plausible name.
- **18:04–19:21** — Lighting/backdrop back-and-forth (Samsung phone, backdrop, two lights from Akin's house, four lights at the top of the venue's backdrop grid, lighting as a blind spot). Hex is clearer and better punctuated.
- **20:55–25:00** — Website/dashboard section: Hex is much cleaner on "dashboard needs to be conspicuous", "top bar", "card or conspicuous button", "Telegram thing is out", "introduction video might be out", "podcast mode, doctrinal mode".
- **Continuous sentences** generally: Whisper often splits one idea across fragments or drops punctuation; Hex reads as continuous prose.

## Other observations

- **Microphone track is not Daniel-only.** It picks up the room (Akin's voice too), and is ~40 dB quieter than the system track; after amplification Whisper transcribes both speakers on it. It is still useful precisely where the system track is silent (Daniel-only stretches).
- **System track has ~5 minutes of digital silence / near-silence**, which is how Daniel's turns can be located (system silent + mic energy present).
- **Numbers/names needing a human ear or confirmation:** Bro Timi is solid; "Bro [Plotifilos]" uncertain; the two names at 10:39 uncertain; the reference pastors at 16:15–16:45 partly uncertain; "audio snippets / EVD" unclear; the "5 p.m." remark at 25:01 is ambiguous.
