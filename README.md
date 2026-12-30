# TubeClaws

Research YouTube from your AI app, and analyze a public YouTube video scene by scene.

- **Analyze a video.** Paste a YouTube link and get a report on scenes, hook, pacing, sound and payoff, with timestamps. The report is written by Google's Gemini model.
- **Find videos and channels** by period, country, category, length, view count and channel size.
- **Read statistics and trends**: category and length comparisons, trending search terms, and the videos you saved.

## Where the data comes from

- **YouTube data comes from the official API.** Video and channel titles, descriptions, statistics (views, likes, comment counts, subscribers) and comments are retrieved through the official [YouTube Data API v3](https://developers.google.com/youtube/v3). New uploads are found through YouTube's public channel feeds. The tools do not return transcripts or captions.
- **Video analysis is written by another AI model: Google Gemini.** When you ask for an analysis, TubeClaws sends the public video's link to the Google Gemini API. Google's Gemini model, run by Google, watches the video and writes the report. Your AI app receives that finished report.
- **Trends outside YouTube** are the trending lists published by Naver, Google, Zum and Nate.

## Account

You need a [TubeClaws](https://tubeclaws.com) account. The app opens a TubeClaws sign-in page the first time and asks what it may access.

## Credits

Research tools do not use credits. Video analysis uses the credits in your TubeClaws account. The amount is the same as on tubeclaws.com, and it is shown with your balance before every analysis.

| Video length | Credits |
| --- | --- |
| up to 1 minute | 30 |
| up to 3 minutes | 50 |
| up to 10 minutes | 100 |
| up to 30 minutes | 200 |

A video that TubeClaws has already analyzed in the same language uses 0 credits. A failed analysis is not charged, and repeating the same request is not charged twice.

## Install

**Claude Code**: install `tubeclaws` from the plugin directory. In Claude, add the connector address `https://tubeclaws.com/mcp`.

**ChatGPT and Codex**: install TubeClaws from the plugin directory.

**Gemini**: in the Gemini app, connect TubeClaws under Connected Apps.

**Antigravity**: `agy plugin install <this repository's URL>`. **Gemini CLI** (API key or enterprise accounts): `gemini mcp add --transport http --scope user tubeclaws https://tubeclaws.com/mcp`, then `/mcp auth tubeclaws` to sign in.

## Try it

- Analyze this YouTube Short and tell me why it worked.
- Find today's fastest rising Shorts from channels under 30,000 subscribers.
- Which Shorts length has the highest share of videos above 1M views this month?

## What it connects to

The plugin contains one skill and the address of one remote server, `https://tubeclaws.com/mcp`. It runs no code on your computer and has no hooks. The server receives only the requests your AI app sends to it: search conditions, video links and the report language. For an analysis, the server sends the public video's link, title, channel name and length to the Google Gemini API, and Google's Gemini model writes the report. See the [privacy policy](https://tubeclaws.com/privacy.html) and [terms](https://tubeclaws.com/terms.html).

It cannot edit or upload videos, change your YouTube channel, or make payments.

## Troubleshooting

- **The analysis tools are missing.** Disconnect TubeClaws in your AI app and connect it again. The sign-in page then asks for permission to analyze videos.
- **"Not enough TubeClaws credits".** Nothing was charged. Check your balance on [tubeclaws.com](https://tubeclaws.com).
- **The video cannot be analyzed.** Only public YouTube videos of up to 30 minutes are supported. Private, deleted and longer videos are refused without a charge.
- **The analysis is still running.** Ask again after about 30 seconds. The same analysis is not charged twice.

## Support

support@tubeclaws.com
