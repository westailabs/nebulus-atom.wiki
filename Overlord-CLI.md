# Overlord CLI Reference

The Overlord provides a CLI for meta-orchestration tasks across your project ecosystem. All commands are accessed via `nebulus-atom overlord <command>`.

## Configuration

### `overlord config`

Display the loaded Overlord configuration.

```bash
nebulus-atom overlord config
```

**Output:**
- Projects discovered
- Dependency relationships
- Test commands
- Build/check scripts

**Options:**
- `--validate` - Validate circular dependencies and missing projects

---

## Discovery

### `overlord discover`

Scan the workspace for `overlord.yml` files and discover all projects.

```bash
nebulus-atom overlord discover [--path /path/to/workspace]
```

**Options:**
- `--path PATH` - Workspace root (default: parent of current directory)
- `--save` - Save discovered projects to registry

**Output:**
- List of discovered projects
- Paths to their `overlord.yml` files
- Quick validation status

---

## Status & Scanning

### `overlord status`

Show the current state of all projects: git status, branch, test health.

```bash
nebulus-atom overlord status [--projects PROJECT ...]
```

**Options:**
- `--projects PROJECT [PROJECT ...]` - Filter to specific projects (default: all)
- `--format {table,json}` - Output format (default: table)

**Output:**
- Git status (clean, dirty, ahead, behind)
- Active branch
- Test status (passed, failed, not run)
- Last commit timestamp

---

### `overlord scan`

Deep scan of all projects: git state, test execution, health check.

```bash
nebulus-atom overlord scan [--projects PROJECT ...] [--run-tests]
```

**Options:**
- `--projects PROJECT [PROJECT ...]` - Filter to specific projects
- `--run-tests` - Actually run test suites (slow, default: skip)
- `--save` - Save scan results to memory

**Output:**
- Detailed git state
- Test results (if run)
- Uncommitted changes count
- Unpushed commits count

---

## Dependency Graph

### `overlord graph`

Visualize and query the project dependency graph.

```bash
# Show full dependency graph (ASCII tree)
nebulus-atom overlord graph

# Show dependencies of a specific project
nebulus-atom overlord graph --project nebulus-core

# Show what depends on a project
nebulus-atom overlord graph --project nebulus-core --mode dependents

# Show affected projects if nebulus-core changes
nebulus-atom overlord graph --project nebulus-core --mode affected

# Extract subgraph for specific projects
nebulus-atom overlord graph --subgraph nebulus-core,nebulus-prime
```

**Modes:**
- `full` - Complete dependency graph (default)
- `upstream` - What this project depends on
- `downstream` - What depends on this project (dependents)
- `affected` - All projects affected by a change to this project

**Options:**
- `--project PROJECT` - Focus on a specific project
- `--mode {full,upstream,downstream,affected}` - Graph mode
- `--subgraph PROJECT,PROJECT,...` - Extract subgraph
- `--format {tree,json}` - Output format (default: tree)

**Output:**
- ASCII dependency tree
- Dependency order (topological sort)
- Cycle warnings (if any)

---

## Action Scope

### `overlord scope`

Evaluate the blast radius and autonomy suitability of a proposed change.

```bash
nebulus-atom overlord scope --project nebulus-atom --type local
```

**Change Types:**
- `local` - Changes only affect the project itself
- `upstream` - Changes to dependencies (affects downstream)
- `downstream` - Changes to dependents (may need upstream updates)
- `cross_cutting` - Changes affect multiple unrelated projects

**Options:**
- `--project PROJECT` - Project being changed (required)
- `--type {local,upstream,downstream,cross_cutting}` - Change type (required)
- `--targets PROJECT [PROJECT ...]` - Specific affected projects (optional)

**Output:**
- Scope category (narrow, moderate, broad)
- Affected project list
- Autonomy recommendation (auto-dispatch vs. human review)
- Confidence score
- Suggested reviewers

---

## Memory

### `overlord memory remember`

Store a cross-project observation or learning.

```bash
nebulus-atom overlord memory remember \
  --project nebulus-core \
  --observation "After changing LLMClient, always rebuild nebulus-prime Docker image" \
  --category gotcha \
  --confidence high
```

**Options:**
- `--project PROJECT` - Associated project (can specify multiple)
- `--observation TEXT` - The observation to remember (required)
- `--category {pattern,gotcha,decision,performance,security}` - Observation type
- `--confidence {low,medium,high}` - Confidence level (default: medium)

---

### `overlord memory search`

Search stored observations by keyword or project.

```bash
# Search by keyword
nebulus-atom overlord memory search "docker build"

# Search by project
nebulus-atom overlord memory search --project nebulus-prime

# Search by category
nebulus-atom overlord memory search --category gotcha
```

**Options:**
- `--project PROJECT` - Filter by project
- `--category CATEGORY` - Filter by category
- `--limit N` - Max results (default: 10)

**Output:**
- Matching observations with timestamps
- Associated projects
- Confidence levels
- Categories

---

### `overlord memory forget`

Remove an observation by ID.

```bash
nebulus-atom overlord memory forget <observation-id>
```

---

### `overlord memory prune`

Clean up stale observations (older than threshold, low confidence).

```bash
nebulus-atom overlord memory prune --days 90 --min-confidence medium
```

**Options:**
- `--days N` - Remove observations older than N days (default: 180)
- `--min-confidence {low,medium,high}` - Remove below this confidence (default: low)
- `--dry-run` - Show what would be deleted without deleting

---

## Daemon

### `overlord daemon`

Start the background daemon with scheduled sweeps and Slack integration.

```bash
# Start the daemon
nebulus-atom overlord daemon start
```

**What it does:**
- Connects to Slack via Socket Mode (if tokens set)
- Runs scheduled tasks via croniter (scan, test-all, clean-stale-branches)
- Routes detections through the ProposalManager for approval
- Sends daily digest notifications

**Environment variables:**
- `SLACK_BOT_TOKEN` - Slack bot token
- `SLACK_APP_TOKEN` - Slack app token (Socket Mode)
- `SLACK_CHANNEL_ID` - Channel for Overlord messages

**Schedule configuration** (in `overlord.yml`):
```yaml
schedule:
  scan: "0 * * * *"           # Hourly health check
  test-all: "0 2 * * *"       # Nightly test sweep
  clean-stale-branches:
    cron: "0 3 * * 0"         # Weekly branch cleanup
    enabled: true

notifications:
  urgent_enabled: true
  digest_enabled: true
  digest_cron: "0 8 * * *"    # 8 AM UTC daily
```

---

## Examples

**Check health of all projects:**
```bash
nebulus-atom overlord status
```

**Find what depends on nebulus-core:**
```bash
nebulus-atom overlord graph --project nebulus-core --mode downstream
```

**Evaluate scope of changing nebulus-atom:**
```bash
nebulus-atom overlord scope --project nebulus-atom --type local
```

**Remember a cross-project gotcha:**
```bash
nebulus-atom overlord memory remember \
  --project nebulus-prime,nebulus-edge \
  --observation "TabbyAPI and MLX server have different streaming response formats" \
  --category gotcha \
  --confidence high
```

**Search for Docker-related observations:**
```bash
nebulus-atom overlord memory search "docker"
```

---

## Related Pages

- [[Swarm Overlord]] - Overlord architecture and components
- [[CLI Reference]] - Main CLI reference
- [[Configuration]] - Overlord configuration details
