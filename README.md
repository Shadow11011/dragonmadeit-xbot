# DragonMadeIt X Bot

Autonomous X (Twitter) bot for [DragonMadeIt](https://dragonmadeit.vercel.app) — powered by [OpenClaw](https://openclaw.ai), the open-source AI agent framework.

The bot grows DragonMadeIt's X presence by posting original content, replying to relevant conversations, quote-tweeting, composing threads, and liking — all autonomously. It runs two independent **autoresearch loops** that continuously evolve its content strategy based on real performance data.

## How It Works

```
┌──────────────────────────────────────────────────────────┐
│                    VPS (Self-Contained)                    │
│                                                          │
│  OpenClaw Daemon ──► PostgreSQL (local)                  │
│       │                                                  │
│       ├── Decision Engine (every 30 min)                 │
│       │   Pick action → Generate text → Humanizer gate   │
│       │   → Post via twitterapi.io → Log to DB           │
│       │                                                  │
│       ├── Post Autoresearch (every 6h)                   │
│       │   Score posts → Evolve content style weights     │
│       │                                                  │
│       ├── Reply Autoresearch (every 6h)                  │
│       │   Relative scoring → Evolve reply strategy       │
│       │                                                  │
│       ├── Competitor Monitor (every 6h)                  │
│       ├── Analytics Snapshot (daily)                     │
│       └── Heartbeat (every 5 min)                        │
│                                                          │
│  External APIs:                                          │
│  - postforme.dev (read analytics)                        │
│  - twitterapi.io (write tweets/likes)                    │
│  - OpenRouter (AI brain)                                 │
└──────────────────────────────────────────────────────────┘
```

## Budget & Rules

| Action | Daily Limit | Counts? |
|--------|-------------|---------|
| Original posts | 50 combined | Yes |
| Replies | 50 combined | Yes |
| Quote tweets | 50 combined | Yes |
| Threads | 50 combined (1 slot per thread) | Yes |
| Likes | Unlimited | No |
| Recycled posts | Unlimited | No |

## Autoresearch: Self-Improving Strategy

The bot runs two independent learning loops that evolve what works:

### Post Autoresearch
- **Metric:** Engagement-weighted composite score
  `(replies * 3) + (likes * 1) + (impressions * 0.01)`
- **Evaluates after:** 24 hours
- **Evolves:** Content styles (informative, hot-take, data, casual, storytelling) and posting windows

### Reply Autoresearch
- **Metric:** Relative score — our reply's likes vs average reply on the same post
  - Removes audience-size bias (replying to a viral tweet doesn't inflate your score)
- **Evaluates after:** 24 hours
- **Evolves:** Reply tones (helpful, witty, contrarian, amplifier) AND reply targets (big accounts, small accounts, trending, niche)

Both loops cross-inform each other — patterns that work in replies feed into post strategy.

## Humanizer Gate

Every piece of AI-generated text passes through [ai-humanizer](vendor/ai-humanizer/) before posting:

| Score | Action |
|-------|--------|
| < 35 | Post as-is |
| 35-50 | Auto-fix, re-score, then post |
| > 50 | Reject, regenerate with guidance (max 3 attempts) |

Catches AI vocabulary, chatbot artifacts, sycophantic tone, filler phrases, and promotional language.

## Skills (12)

| Skill | Purpose |
|-------|---------|
| `post-original` | Craft and post original tweets |
| `reply-engage` | Find relevant tweets and reply |
| `like-engage` | Like tweets freely (unlimited) |
| `quote-tweet` | Quote-tweet with added value commentary |
| `thread-composer` | Multi-tweet threads (1 budget slot) |
| `trend-scanner` | Monitor trending topics in niche |
| `content-recycler` | Rephrase top past tweets (free) |
| `evaluate-posts` | Autoresearch loop for posts |
| `evaluate-replies` | Autoresearch loop for replies |
| `monitor-competitors` | Track competitor patterns |
| `collect-analytics` | Daily metrics snapshot |
| `humanize-text` | AI text quality gate |

## Setup

### Prerequisites

- VPS with Node.js 22+
- PostgreSQL
- [OpenClaw](https://docs.openclaw.ai) installed (`npm install -g openclaw@latest`)
- API keys for: postforme.dev, twitterapi.io, OpenRouter

### Environment Variables

```bash
export XBOT_DB_URL=postgresql://xbot:password@localhost:5432/xbot_db
export POSTFORME_API_KEY=your_key
export TWITTERAPI_IO_KEY=your_key
export OPENROUTER_API_KEY=your_key
```

### Quick Start

1. Clone this repo to your VPS
2. Point OpenClaw workspace to `openclaw/x.com/`
3. Start the agent — `BOOTSTRAP.md` walks you through:
   - PostgreSQL setup (create DB, run schema + seed)
   - API key verification
   - Competitor tracking setup
   - Content focus configuration
   - Optional test tweet
   - Cron job registration

After onboarding, the bot runs autonomously. Check OpenClaw's web UI to monitor activity.

## Project Structure

```
openclaw/x.com/
├── AGENTS.md          # Behavioral rules, budget, rate limits
├── SOUL.md            # Brand voice & personality
├── TOOLS.md           # API configs + DB connection
├── BOOTSTRAP.md       # Interactive onboarding (runs once)
├── HEARTBEAT.md       # Health checks (every 5 min)
├── MEMORY.md          # Strategy state (evolving weights)
├── db/
│   ├── schema.sql     # PostgreSQL tables
│   └── seed.sql       # Default config
└── skills/            # 12 skill definitions
    ├── post-original/
    ├── reply-engage/
    ├── like-engage/
    ├── quote-tweet/
    ├── thread-composer/
    ├── trend-scanner/
    ├── content-recycler/
    ├── evaluate-posts/
    ├── evaluate-replies/
    ├── monitor-competitors/
    ├── collect-analytics/
    └── humanize-text/

vendor/ai-humanizer/   # AI text detection & humanization
```

## Cron Schedule

| Job | Schedule | Purpose |
|-----|----------|---------|
| Decision Engine | Every 30 min | Pick and execute actions |
| Post Autoresearch | Every 6 hours | Evolve post strategy |
| Reply Autoresearch | Every 6 hours (offset 30m) | Evolve reply strategy |
| Competitor Monitor | 3am & 3pm | Track competitor patterns |
| Analytics Snapshot | Midnight | Daily metrics + budget reset |

## Future Skills (not in v1)

- **dm-responder** — Auto-respond to DMs
- **image-generator** — Branded images for tweets
