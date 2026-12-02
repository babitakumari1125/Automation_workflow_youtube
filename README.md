# Trend Decode 10 — YouTube Automation Workflow

A practical guide to building and running **Trend Decode 10**, a daily YouTube Shorts channel covering the top 10 trending stories, topics, creators, products, entertainment moments, technology updates, and internet conversations across India and the world.

> **Project status:** This README documents the channel strategy and the proposed automation workflow. A scheduled GitHub Actions job will only run after the workflow code, dependencies, API credentials, and publishing integration have been added and tested.

## 1. Channel overview

| Item | Plan |
|---|---|
| Channel name | **Trend Decode 10** |
| Audience | India + global audience |
| Language | English + Hindi mix (Hinglish) |
| Core format | Daily Top 10 roundup |
| Supporting format | Occasional deep dives |
| Primary platform | YouTube |
| Main publishing format | YouTube Shorts (vertical video) |
| Publishing target | 1 Short every day |
| Editorial promise | Explain what is trending and, importantly, why people are talking about it |

### Purpose

The channel helps viewers quickly understand the stories and conversations gaining attention online. Each Short should do more than list headlines: it should explain the context, why a topic is trending, and why it matters.

### Content principles

- Cover a balanced mix of India and global topics.
- Prioritise relevance, freshness, and evidence over views or hype.
- Explain the reason behind a trend in simple language.
- Use original narration, commentary, and editing.
- Verify claims with reliable sources before publishing.
- Clearly distinguish confirmed facts, allegations, opinions, and speculation.
- Avoid misleading thumbnails, fabricated quotes, and unverified breaking-news claims.
- Respect copyright: do not download and reuse other creators' videos, music, or footage without the necessary rights.

## 2. Content pillars

Use these categories to keep the daily roundup varied:

1. India news and public conversations
2. World news and major global events
3. Technology, AI, and startups
4. Business, economy, and brands
5. Entertainment, films, and streaming
6. Social media and creator trends
7. Sports and major events
8. Science, space, and innovation
9. Lifestyle, culture, and internet moments
10. Useful or surprising stories people are discussing

The daily selection does not need to contain exactly one story from each category. Choose the strongest verified stories of the day and avoid repeating yesterday's topics unless there is a meaningful update.

## 3. Daily Short format

**Recommended length:** 45–60 seconds. Keep the story count small enough to explain clearly; a fast Top 3–5 is often more useful in a Short than squeezing ten stories into an unreadable montage. The channel's broader Top 10 roundup can also be published as a longer video or a series of Shorts.

Suggested structure:

| Time | Segment | What to include |
|---|---|---|
| 0–3 sec | Hook | A compelling question or the day's biggest trend |
| 3–8 sec | Context | What happened and when |
| 8–40 sec | Main stories | Concise trend summaries and why they matter |
| 40–52 sec | Takeaway | The most important insight or common thread |
| 52–60 sec | CTA | Ask viewers what they think; invite them to subscribe |

### Script template

```text
[HOOK]
Here are today's trends you should know about!

[TREND 1]
What happened: [one clear sentence]
Why it's trending: [verified reason]

[TREND 2]
What happened: [one clear sentence]
Why it's trending: [verified reason]

[TREND 3]
What happened: [one clear sentence]
Why it's trending: [verified reason]

[TAKEAWAY]
The bigger story today is [short insight].

[CTA]
Which trend should we decode next? Comment below and follow Trend Decode 10.
```

Use natural Hinglish, short sentences, and pronounceable names. Avoid robotic translations and exaggerated claims.

## 4. End-to-end daily automation

The intended workflow is:

```mermaid
flowchart TD
    A[Daily GitHub Actions schedule] --> B[Collect trend candidates]
    B --> C[Deduplicate and rank topics]
    C --> D[Verify facts with reliable sources]
    D --> E[Select stories and save source links]
    E --> F[Generate Hinglish script]
    F --> G[Editorial review and approval]
    G --> H[Generate voiceover]
    H --> I[Create vertical video and captions]
    I --> J[Render and validate video]
    J --> K[Upload to YouTube]
    K --> L[Schedule or publish Short]
    L --> M[Save video URL and run status]
    M --> N[Review analytics and improve tomorrow's plan]
```

### Step-by-step workflow

1. **Trigger:** GitHub Actions starts the workflow once a day at the configured time.
2. **Trend discovery:** Collect candidate topics from approved trend/news sources and APIs. Store the source URL, publication time, region, and category for each candidate.
3. **Deduplication:** Remove repeated stories and topics already covered recently.
4. **Ranking:** Rank candidates using freshness, relevance, source credibility, audience interest, and India/global balance. Do not treat a platform's trend ranking as proof that a claim is true.
5. **Fact-checking:** Verify important details against reliable primary or reputable secondary sources. If a story cannot be verified, exclude it.
6. **Script generation:** Create a concise English-Hindi mix script with a hook, context, explanation of why each topic is trending, and a CTA.
7. **Human approval:** Review the script, names, pronunciation, facts, source links, and copyright risks before rendering or uploading. Keep automatic public publishing disabled until the process is consistently reliable.
8. **Voiceover:** Generate narration using a licensed text-to-speech service, or record an original voiceover.
9. **Video creation:** Build a 9:16 vertical video with original visuals, licensed assets, readable captions, and consistent channel branding.
10. **Quality checks:** Confirm the video plays, has the expected aspect ratio, has clear audio, contains no blank frames, and has readable captions.
11. **YouTube upload:** Upload through the YouTube Data API using an authorised channel account. Add a clear title, description, relevant hashtags, and any required AI/synthetic-content disclosures.
12. **Scheduling:** Upload as private and set a future `publishAt` time, or use YouTube Studio to schedule it manually. Confirm the returned video ID and scheduled status.
13. **Logging:** Save the date, selected topics, source links, script, render path, upload ID, scheduled time, and errors as workflow artifacts or records.
14. **Analytics:** Review views, viewed-vs-swiped-away, average view duration, retention, likes, comments, and subscribers gained. Use these insights to improve future scripts.

## 5. Daily publishing schedule

Use **9:00 AM India Standard Time (IST)** as the initial target publishing time. This is a starting experiment, not a guaranteed best time; review YouTube Analytics after a few weeks and adjust based on when the audience is active.

GitHub Actions cron uses UTC. India Standard Time is UTC+05:30.

| Activity | Target time (IST) | GitHub Actions equivalent |
|---|---:|---:|
| Start daily content workflow | 6:00 AM | 00:30 UTC |
| Review / approve script and video | 8:00 AM | Manual approval step |
| Publish Short | 9:00 AM | YouTube scheduled publish time |

GitHub Actions schedule example:

```yaml
name: Daily Trend Decode 10 Short

on:
  schedule:
    # Every day at 00:30 UTC = 06:00 AM IST
    - cron: "30 0 * * *"
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: daily-trend-decode-short
  cancel-in-progress: false

jobs:
  create-short:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi

      - name: Run daily Short workflow
        run: python -m src.daily_workflow
        env:
          YOUTUBE_CLIENT_SECRETS_JSON: ${{ secrets.YOUTUBE_CLIENT_SECRETS_JSON }}
          YOUTUBE_TOKEN_JSON: ${{ secrets.YOUTUBE_TOKEN_JSON }}
          TREND_API_KEY: ${{ secrets.TREND_API_KEY }}
          LLM_API_KEY: ${{ secrets.LLM_API_KEY }}
          TTS_API_KEY: ${{ secrets.TTS_API_KEY }}
          PUBLISH_MODE: "approval"
```

**Important:** This is a starter workflow template. It will not create or publish a video until `src.daily_workflow` and the relevant integrations exist. Replace the example environment variables with the secrets actually used by the implementation. Pin third-party GitHub Actions to reviewed commit SHAs before using this in a production workflow.

GitHub Actions scheduled workflows:
- Run on the default branch.
- Can be delayed during periods of high GitHub Actions load.
- Are not a precise publishing clock.
- Should trigger content preparation early; let YouTube handle the exact scheduled publication time.

## 6. YouTube Shorts publishing requirements

Before publishing, check the current YouTube Shorts eligibility and upload requirements in YouTube Help. Design videos in vertical 9:16 format (for example, 1080 × 1920) and keep the content within the current Shorts duration limit.

For API-based scheduling:
- Enable the YouTube Data API v3 in a Google Cloud project.
- Configure the OAuth consent screen and OAuth client.
- Authorise the YouTube channel owner account with the required upload scope.
- Store OAuth credentials securely as GitHub Actions secrets.
- Upload the video with `videos.insert`.
- For a scheduled public release, set privacy to `private` and provide a future RFC 3339 `publishAt` timestamp, subject to YouTube API scheduling requirements.
- Verify the upload response and confirm the scheduled video in YouTube Studio.

Do not commit OAuth tokens, client secrets, API keys, passwords, or downloaded private data to this repository.

## 7. Repository structure (recommended)

As the project grows, organise files like this:

```text
Automation_workflow_youtube/
├── .github/
│   └── workflows/
│       └── daily-short.yml       # Daily GitHub Actions trigger
├── config/
│   ├── content_categories.yml    # Topics and editorial rules
│   └── channel.yml               # Channel settings (no secrets)
├── prompts/
│   ├── trend_research.md         # Trend research instructions
│   ├── script_writer.md          # Hinglish script prompt
│   └── metadata_writer.md        # Title and description prompt
├── src/
│   ├── daily_workflow.py         # Main pipeline entry point
│   ├── trends.py                 # Collect and rank topics
│   ├── fact_check.py             # Source and claim verification
│   ├── script_writer.py          # Script generation
│   ├── voiceover.py              # Narration generation
│   ├── video_builder.py           # Vertical video and captions
│   ├── quality_checks.py          # Render validation
│   └── youtube_uploader.py        # Upload and scheduling
├── assets/
│   ├── branding/                  # Logo, fonts, brand elements
│   └── music/                     # Only licensed/original audio
├── output/                        # Generated files (normally gitignored)
├── logs/                          # Run summaries (avoid secrets/personal data)
├── tests/
├── .gitignore
├── requirements.txt
└── README.md
```

This is a suggested structure, not a claim that all these files already exist.

## 8. GitHub setup checklist

1. Open the repository **Settings → Secrets and variables → Actions**.
2. Add only the secrets required by the integrations you implement, for example:
   - `YOUTUBE_CLIENT_SECRETS_JSON`
   - `YOUTUBE_TOKEN_JSON`
   - `TREND_API_KEY`
   - `LLM_API_KEY`
   - `TTS_API_KEY`
3. Add the daily workflow file under `.github/workflows/daily-short.yml`.
4. Add and test the Python entry point and each pipeline module.
5. Run the workflow manually using **Actions → Daily Trend Decode 10 Short → Run workflow**.
6. Start with `PUBLISH_MODE=approval`; inspect the generated script and video.
7. Test upload and scheduling with a private/unlisted test video before enabling scheduled public releases.
8. Enable daily scheduling only after a successful end-to-end test.

## 9. Quality and editorial checklist

### Before creating a video
- [ ] Topics are current and relevant to India and/or global viewers.
- [ ] Every factual claim has a traceable source.
- [ ] Dates, names, numbers, and context have been checked.
- [ ] Duplicate or stale stories have been removed.
- [ ] The script explains why each topic is trending.
- [ ] The Hinglish narration sounds natural and respectful.

### Before uploading
- [ ] Human approval is recorded.
- [ ] Video is vertical and meets current Shorts requirements.
- [ ] Captions are synchronised and readable on a phone.
- [ ] Voiceover is clear and music/assets are licensed.
- [ ] No misleading claims, watermarks, or third-party clips without permission.
- [ ] Title and description accurately represent the video.
- [ ] Required altered/synthetic content disclosures are completed.

### After uploading
- [ ] Video ID and YouTube URL are saved.
- [ ] Scheduled publication time is correct (IST).
- [ ] Upload errors are logged without exposing credentials.
- [ ] Analytics are reviewed and learnings recorded.

## 10. Reliability, safety, and cost controls

- Use retries with backoff for temporary API failures and respect API quotas.
- Prevent duplicate uploads by using a unique run date/idempotency key.
- If research, fact-checking, rendering, or upload fails, notify the maintainer and do not publish a partial or unverified video.
- Keep a human approval gate for sensitive, political, health, financial, crisis, or breaking-news topics.
- Never let an AI-generated script invent facts or sources.
- Store generated videos as workflow artifacts or external object storage rather than committing large media files to Git.
- Set retention limits for logs and artifacts.
- Track API, model, voice, storage, and rendering costs.
- Follow YouTube's current Community Guidelines, copyright rules, monetisation policies, and API terms.

## 11. Success metrics

Review these weekly rather than judging the channel from one upload:

- Publishing consistency: Shorts published per week.
- Viewed vs. swiped away.
- Average view duration and audience retention.
- Rewatches, likes, comments, and shares.
- Subscribers gained per Short.
- Accuracy corrections or viewer trust concerns.
- Production time and cost per Short.

## 12. First implementation milestones

- [ ] Finalise channel logo, banner, About description, and visual style.
- [ ] Create a reliable list of trend research sources.
- [ ] Implement trend collection, deduplication, and source storage.
- [ ] Implement fact-checking and script generation.
- [ ] Add voiceover and vertical video rendering.
- [ ] Add quality checks and human approval.
- [ ] Configure YouTube OAuth and test private uploads.
- [ ] Add YouTube scheduled publishing.
- [ ] Configure the daily GitHub Actions schedule.
- [ ] Monitor the first 14 daily runs and improve the workflow.

---

**The operating goal:** create one accurate, engaging, well-edited Trend Decode 10 Short every day, with a repeatable workflow and a human quality check before public release.
