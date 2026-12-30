---
name: youtube-video-analysis
description: Analyze a public YouTube video or Short with TubeClaws by watching its picture and sound. The analysis report is written by Google's Gemini model through the Google Gemini API. Use when the user shares a YouTube link or asks to break down, review or report on a YouTube video's scenes, hook, pacing, editing, sound, or why it performed, and when they ask to find or compare YouTube videos, channels, niches or trends.
---

# YouTube video analysis with TubeClaws

Two kinds of tools:

- **Research data, no credits:** `find_videos`, `find_channels`, `get_stats`, `inspect`, `get_external_trends`, `list_categories`, `get_my_collection`. Text and numbers TubeClaws already stores, collected through the official YouTube Data API v3.
- **Video analysis, uses the user's TubeClaws credits:** `quote_video_analysis` (free price check), then `analyze_video` (Google's Gemini model watches the video and writes the report; spends the quoted credits).

If numbers or comments answer the question, use the research tools. Use video analysis when the answer depends on what is seen or heard.

## Analyze a video

1. Call `quote_video_analysis` with the link and the user's language code.
2. Tell the user the price in one line, in their language, and wait for a yes:
   "I'll use TubeClaws video analysis. It uses 30 credits (you have 1,000)."
   - If `credits` is 0, say it is already analyzed and continue without waiting.
   - If the user already agreed to this exact price for this video, continue.
   - If `enoughCredits` is false, say how many credits are needed and how many they have. Then offer what `inspect` can show without credits.
   - For several videos, quote them all first and ask once with the total.
3. Call `analyze_video` with the `quoteId`.
   - `status: "running"`: call it again with the same `quoteId` after about 30 seconds. It is not charged twice.
   - An error that says nothing was charged: tell the user, and get a new quote only if they want to retry.
4. Write the report from the returned `analysis`, and end with the credits used (`creditsCharged`).

## Write the report

- Start with the one reason the video works or does not, then the evidence with timestamps.
- Cover the hook, the scene flow, sound and captions, pacing, the payoff, and what can be reused.
- Convert `startSec` and `endSec` to m:ss.
- Separate what was observed from your own interpretation, and pass on the `limitations`.
- View counts and channel numbers are not in the analysis. Take them from `inspect`, or leave them out.
