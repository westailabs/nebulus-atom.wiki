# Swarm Overlord

The Overlord is the control plane of Nebulus Swarm. It receives commands via Slack, manages minion containers through Docker, tracks state in SQLite, and coordinates the full work lifecycle.

## Components

```
Overlord
├── SlackBot          # Slack integration (Socket Mode)
├── LLMCommandParser  # Natural language command parsing
├── DockerManager     # Container lifecycle management
├── GitHubQueue       # Issue scanning and label management
├── OverlordState     # SQLite state persistence
├── ModelRouter       # Complexity-based model selection
└── ReviewWorkflow    # Automated PR review (optional)
```

## Slack Integration

The Overlord connects to Slack using **Socket Mode** (no public URL required). It listens for messages in a configured channel and routes them through the command parser.

### Message Flow

```
Slack message → SlackBot → LLMCommandParser → Command handler → Response
```

The LLM parser uses a small model (default: llama-3.1-8b) to interpret natural language commands with a 5-second timeout. Falls back to regex parsing if the LLM is unavailable.

### Thread Replies

The Overlord tracks Slack threads for the clarifying questions feature. When a minion asks a question, the Overlord posts it as a Slack message. Human replies in that thread are captured and forwarded back to the minion.

## Docker Management

The `DockerManager` handles the full container lifecycle:

- **Spawn**: Creates containers with environment variables for the minion's task
- **Monitor**: Tracks active containers and their status
- **Kill**: Terminates containers on request or timeout
- **Cleanup**: Removes dead/exited containers
- **Sync**: Recovers container tracking after Overlord restart

Each minion container runs in the `nebulus-swarm` Docker network with resource limits (2GB RAM, 1 CPU).

## State Management

SQLite database (`/var/lib/overlord/state.db`) tracks:

- **Active minions**: ID, repo, issue, status, heartbeat timestamps
- **Work history**: Completed/failed tasks with duration and error details
- **Minion lookups**: By ID, by issue, active list

### Key Methods

| Method | Description |
|--------|-------------|
| `add_minion()` | Register a new minion |
| `update_minion_status()` | Update status and heartbeat |
| `get_active_minions()` | List all active minions |
| `get_minion_by_issue()` | Find minion working on an issue |
| `get_work_history()` | Query history with filters |
| `get_distinct_repos()` | List unique repositories |

## Queue Management

The `GitHubQueue` scans watched repositories for issues labeled `nebulus-ready`:

1. Fetch all open issues with the work label
2. Skip issues already in-progress
3. Sort by priority (high-priority label) then creation date
4. Return as `QueuedIssue` objects

### Cron Sweeps

When cron is enabled (default: daily at 2:00 AM), the Overlord:

1. Scans all watched repos for ready issues
2. Checks available minion slots
3. Warms up the LLM server
4. Routes each issue through the Model Router
5. Spawns minions for top-priority issues
6. Notifies Slack of each spawn

## HTTP Endpoints

The Overlord exposes health and API endpoints on port 8080:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check (returns 200) |
| `/status` | GET | System status, active minions, pending questions |
| `/queue` | GET | Cached queue scan results |
| `/minion/report` | POST | Minion event callbacks |
| `/minion/answer/{id}` | POST | Answer a minion's question |

### `/status` Response

```json
{
  "paused": false,
  "active_minions": [...],
  "docker_available": true,
  "config": {
    "max_concurrent": 3,
    "timeout_minutes": 30
  },
  "pending_questions": [...]
}
```

## Clarifying Questions

When a minion encounters ambiguity, the Overlord:

1. Receives a QUESTION event from the minion
2. Posts the question to Slack
3. Stores it as a `PendingQuestion` with the thread timestamp
4. Waits for a human to reply in the Slack thread
5. Routes the reply back to the minion via the answer endpoint

Constraints: max 3 questions per minion, 10-minute timeout per question.

## Watchdog

A background task monitors minion health:

- Checks heartbeat timestamps every 60 seconds
- Kills minions that haven't sent a heartbeat within the configured timeout (default: 5 minutes)
- Notifies Slack of timed-out minions
- Cleans up dead Docker containers

## Configuration

See [[Configuration]] for all Overlord environment variables.

## Related Pages

- [[Nebulus Swarm]] - System overview
- [[Swarm Minion]] - Worker agent details
- [[Model Router]] - How models are selected
- [[Swarm Dashboard]] - Monitoring the Overlord
