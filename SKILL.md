---
name: nr-sport-viral-clip
description: "Turn a sports highlight video into a hook-first vertical 9:16 clip with Indonesian voice narration, burned-in Indonesian captions, channel branding, a cover image, and a ready-to-copy posting caption. Use when the user sends a match highlight link or video and wants a short clip for TikTok, Reels, or Shorts in the NR SPORT style."
license: MIT
compatibility: Requires yt-dlp, ffmpeg with libass, and an Indonesian text-to-speech voice. Designed for Muse on Linux or macOS.
metadata:
  author: Yasir alsundawi
  version: "1.1.0"
---

# NR SPORT Viral Clip

An original workflow from the NR SPORT channel ("Media & Seputar Olahraga"):
take a sports highlight, put the single best moment first as the hook, then
tell the rest of the story in Indonesian with your own narration, so the
clip is a new piece of content — not a repost.

## Output contract

Every finished job delivers all of these together:

1. The final vertical clip: 1080x1920, 30 fps, no third-party watermark.
2. A vertical cover image (1080x1920) with the star moment, the score,
   and the channel logo.
3. A ready-to-copy Indonesian posting caption: hook line, one engagement
   question, and hashtags.
4. A short report: duration, moment order, and anything unverified.

## Workflow

### 1. Confirm the brief in one message

Ask only what is missing, and offer ready defaults so the user can just
say "ok": duration (default 90 seconds), language (default Indonesian),
format (default vertical 9:16), branding (channel logo on, outro at the
end). Never start cutting before the duration is settled — the number of
moments depends on it.

### 2. Get the source and find the moments

- Download the video the user supplied with yt-dlp. Only work with
  footage the user has the right to use or transform; when the source is
  a broadcaster upload, the added narration and editing must make it a
  genuinely new commentary piece, and the user decides on posting risk.
- Prefer the platform's own captions to locate goals and key moments;
  fall back to speech transcription when captions are missing.
- Verify every scorer, minute, and score from the commentary or a
  reliable match report. Never guess a name or a score.

### 3. Order for the hook, not the clock

- Rank the moments by shareability: the most spectacular goal, save, or
  incident opens the clip, even if it happened last.
- After the hook, run the remaining moments in match order so the story
  still makes sense.
- Each moment gets a clean in-point a few seconds before the action and
  an out-point on the celebration or reaction.

### 4. Write and record Indonesian narration

- One to two short, energetic sentences per moment. Name the player,
  the score, and why it matters. Write for the ear, not the page.
- Record with an Indonesian voice that fits the channel. Keep the
  original stadium sound low underneath; never let commentary in another
  language compete with the narration.
- Burn Indonesian captions that match the narration, large enough to
  read on a phone, clear of the platform's bottom UI area.
- Time every caption line from the actual recorded narration audio for
  that line. Never stretch a caption across the whole video segment:
  when the voice finishes early, the text must finish with it, so voice
  and text stay in sync at every second of the clip.

### 5. Brand it like a channel

- Place the channel logo in a corner at a consistent size and position
  across every clip. Do not add any other watermark or credit line.
- Keep the corner badge small. When it covers a broadcaster's corner
  logo area, size the badge to that area only — no larger than the
  logo it replaces, so it never dominates the frame.
- Put the branded outro at the end (about 3 seconds), never as an
  intro — the hook must be the first thing a viewer sees.
- Make the cover from the hook moment: big readable score, player
  celebration, clean logo. No clutter.

### 6. Verify before delivering

- Check the final file with ffprobe: 1080x1920, expected duration,
  audio present.
- Extract frames at the start, middle, and end and actually look at
  them: captions readable, logo clean and small, no black bars, no
  leftover third-party watermark.
- Spot-check voice/text sync at a mid-clip second, not only at the
  start: the caption on screen must be the line being spoken then.
- If the master file is heavy for chat delivery (roughly over 30 MB),
  also deliver a lightweight 720x1280 version at the same duration so
  it opens and uploads smoothly from a phone.
- Decode the whole file once to catch corrupt frames.
- State plainly anything you could not verify, such as lip sync or
  exact crowd audio levels.

### 7. Caption and posting order

- Caption structure: one hook line in capitals or with a strong verb,
  one question that invites comments, then 5-8 hashtags mixing the
  teams, the league, and Indonesian football terms.
- When delivering several clips from one match, recommend a posting
  order: best moment first, then the rest by shareability.

## Rules that keep clips viral and safe

- Hook first, always. A chronological opening loses viewers.
- Narration in Indonesian, captions in Indonesian, no exceptions unless
  the user asks for another language.
- No watermark or credit line burned into the video.
- Facts come from the footage or a checked source, never from memory.
- Respect platform rules and rights holders: transformative commentary,
  your own branding, and no bulk reposting of raw broadcasts.
