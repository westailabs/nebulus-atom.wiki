# Troubleshooting

## Core Agent Issues

### "Connection refused" when starting

**Symptom**: Agent fails to connect to the LLM server.

**Fix**: Verify your LLM server is running and the URL is correct:

```bash
curl http://localhost:5000/v1/models
```

Check `NEBULUS_BASE_URL` in your `.env` file.

### Streaming errors with MLX/Ollama

**Symptom**: Garbled output or connection drops during streaming.

**Fix**: Some backends don't support streaming well. Disable it:

```bash
NEBULUS_STREAMING=false
```

### "No module named 'chromadb'"

**Symptom**: Import error when using RAG features.

**Fix**: Install the full requirements:

```bash
pip install -r requirements.txt
```

### Tests fail with import errors

**Symptom**: `ModuleNotFoundError` when running tests.

**Fix**: Make sure you're in the project root and the virtualenv is activated:

```bash
cd /path/to/nebulus-atom
source .venv/bin/activate
pip install -r requirements-dev.txt
```

## Swarm Issues

### Overlord can't connect to Slack

**Symptom**: `slack_bolt` connection errors on startup.

**Checklist**:
1. Verify `SLACK_BOT_TOKEN` starts with `xoxb-`
2. Verify `SLACK_APP_TOKEN` starts with `xapp-`
3. Confirm Socket Mode is enabled in Slack app settings
4. Check that the bot is invited to the configured channel
5. Verify `SLACK_CHANNEL_ID` is correct (use Slack's "Copy Channel ID")

### Minion container fails to start

**Symptom**: `DockerException` or `ImageNotFound` when spawning minions.

**Fix**: Build the minion image:

```bash
docker build -t nebulus-minion:latest -f nebulus_swarm/minion/Dockerfile .
```

Verify Docker is accessible:

```bash
docker ps
docker images | grep minion
```

### Minion times out

**Symptom**: Minion killed by watchdog after 30 minutes.

**Possible causes**:
- LLM server is slow or overloaded
- Issue is too complex for the configured timeout
- Network issues between minion and LLM server

**Fix**: Increase the timeout:

```bash
MINION_TIMEOUT_MINUTES=60
```

Or route complex issues to a faster model. See [[Model Router]].

### GitHub rate limiting

**Symptom**: `RateLimitExceededException` during queue sweeps.

**Fix**: The Overlord tracks rate limits and backs off automatically. If you're hitting limits:

1. Reduce cron frequency: `CRON_SCHEDULE=0 */6 * * *` (every 6 hours)
2. Reduce watched repos
3. Use a GitHub App token instead of a personal access token (higher limits)

### "No module named 'slack_bolt'" in tests

**Symptom**: Test imports fail because `slack_bolt` isn't installed.

**Fix**: This is expected in development. Tests mock `slack_bolt`:

```python
import sys
from unittest.mock import MagicMock
sys.modules.setdefault("slack_bolt", MagicMock())
```

All test files that import Overlord modules include these mocks.

### Docker socket permission denied

**Symptom**: Overlord can't spawn minions due to Docker socket permissions.

**Fix**: The Overlord container needs access to the Docker socket:

```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
```

On Linux, ensure the container user has docker group access, or run with appropriate permissions.

### Dashboard shows "Overlord unreachable"

**Symptom**: Swarm Dashboard can't connect to the Overlord API.

**Checklist**:
1. Verify the Overlord is running: `curl http://localhost:8080/health`
2. Check `OVERLORD_URL` is set correctly for the dashboard
3. If using Docker, ensure the dashboard can reach the Overlord's network
4. Check firewall rules aren't blocking port 8080

### State database corruption

**Symptom**: SQLite errors or missing data.

**Fix**: The state database can be reset (you'll lose history):

```bash
# Backup first
cp /var/lib/overlord/state.db /var/lib/overlord/state.db.bak

# Delete and let Overlord recreate
rm /var/lib/overlord/state.db
docker restart overlord
```

## Pre-commit Hook Issues

### ruff fails on commit

**Symptom**: Commit rejected by ruff linting.

**Fix**: ruff auto-fixes most issues. Re-stage and commit:

```bash
git add -u
git commit -m "your message"
```

If the issue persists, run ruff manually to see details:

```bash
python3 -m ruff check <file>
```

### ruff-format changes files

**Symptom**: ruff-format reformats files during commit.

**Fix**: This is normal. Re-stage the formatted files and commit again:

```bash
git add -u
git commit -m "your message"
```

## Getting Help

- Check the [GitHub Issues](https://github.com/jlwestsr/nebulus-atom/issues) for known problems
- Review logs: `docker compose logs -f`
- For Overlord: check `/var/log/overlord/overlord.log` (if configured)
- Enable debug logging: `LOG_LEVEL=DEBUG`
