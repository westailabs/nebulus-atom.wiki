# Nebulus Swarm

Nebulus Swarm is a multi-agent orchestration system that autonomously processes GitHub issues. An **Overlord** receives work requests via Slack or cron schedules, spawns containerized **Minion** agents that clone repos, work on issues, create PRs, and report results back.

## Architecture

```
┌──────────┐     Slack      ┌──────────────┐     Docker    ┌──────────────┐
│  Human   │ ──────────────→│   Overlord   │──────────────→│   Minion 1   │
│  (Slack) │ ←──────────────│              │               │  (Container) │
└──────────┘   Notifications│  - SlackBot  │               └──────┬───────┘
                            │  - State DB  │                      │
┌──────────┐    Cron/API    │  - Docker    │     Docker    ┌──────┴───────┐
│  GitHub  │ ←─────────────→│  - Queue     │──────────────→│   Minion 2   │
│  Issues  │    Labels/PRs  │  - Router    │               │  (Container) │
└──────────┘                │  - Reviewer  │               └──────────────┘
                            └──────┬───────┘
                                   │
                            ┌──────┴───────┐
                            │  Dashboard   │
                            │ (Streamlit)  │
                            └──────────────┘
```

## Components

| Component | Description | Details |
|-----------|-------------|---------|
| **Overlord** | Control plane | Slack integration, Docker management, state tracking |
| **Minion** | Worker agent | Clones repos, works on issues, creates PRs |
| **Model Router** | LLM selection | Routes tasks to appropriate models by complexity |
| **Dashboard** | Monitoring UI | Streamlit web app with live status and analytics |
| **PR Reviewer** | Code review | Automated review of minion-created PRs |

## Quick Start

### 1. Configure Environment

```bash
cp .env.swarm.example .env.swarm
```

Edit `.env.swarm` with your credentials:

```bash
# Slack
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_APP_TOKEN=xapp-your-app-token
SLACK_CHANNEL_ID=C0123456789

# GitHub
GITHUB_TOKEN=ghp_your_token
GITHUB_WATCHED_REPOS=owner/repo1,owner/repo2

# LLM
NEBULUS_BASE_URL=http://192.168.4.30:8080/v1
NEBULUS_MODEL=qwen3-coder-30b
```

### 2. Build and Start

```bash
# Build images
docker build -t nebulus-overlord:latest -f nebulus_swarm/overlord/Dockerfile .
docker build -t nebulus-minion:latest -f nebulus_swarm/minion/Dockerfile .

# Start Overlord
docker compose -f docker-compose.swarm.yml up -d overlord
```

### 3. Issue a Command via Slack

In your configured Slack channel:

```
work on owner/repo#42
```

The Overlord spawns a Minion, which clones the repo, reads the issue, implements a solution, creates a PR, and reports back.

## Workflow

```
1. Issue labeled "nebulus-ready" on GitHub
       ↓
2. Overlord detects issue (cron sweep or Slack command)
       ↓
3. Model Router analyzes complexity → selects model
       ↓
4. Docker spawns Minion container with selected model
       ↓
5. Minion: clone → branch → read issue → work → test → PR
       ↓
6. PR Reviewer examines the PR (if enabled)
       ↓
7. Minion reports completion → Overlord notifies Slack
       ↓
8. Human reviews and merges
```

## Slack Commands

| Command | Description |
|---------|-------------|
| `work on owner/repo#42` | Spawn a minion to work on an issue |
| `stop minion-abc123` | Kill a running minion |
| `status` | Show active minions and system health |
| `pause` | Pause queue processing |
| `resume` | Resume queue processing |
| `queue` | Show pending issues |

Natural language variants are also supported via the LLM command parser:
- "can you take a look at issue 42?"
- "what's the status of the swarm?"
- "stop all minions"

## GitHub Labels

The Overlord manages issue lifecycle through labels:

| Label | Meaning |
|-------|---------|
| `nebulus-ready` | Issue is ready for automated work |
| `in-progress` | A minion is actively working on it |
| `in-review` | PR created, awaiting review |
| `needs-attention` | Minion failed, human review needed |
| `high-priority` | Processed before normal priority |

## Related Pages

- [[Swarm Overlord]] - Control plane details
- [[Swarm Minion]] - Worker agent details
- [[Model Router]] - Multi-LLM routing
- [[Swarm Dashboard]] - Monitoring UI
- [[Configuration]] - Environment variables
- [[Deployment]] - Docker deployment guide
