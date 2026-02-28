# Mission Control - X Squad Dashboard

A multi-agent collaboration system inspired by SiteGPT.

## Architecture

### Squad Lead (Solo Interface)
- **X-Prime** - Chief Orchestrator
- Only agent that talks to Boss
- Spawns specialists as needed

### Specialists
| Agent | Role | Domain |
|-------|------|--------|
| Shuri | Research | UX Analysis, Website Audit |
| Vision | SEO | Keywords, Content Optimization |
| Friday | Developer | Code, Implementation |
| Wanda | Designer | UI/UX, Design Specs |
| Atlas | Marketing | Campaigns, Growth |
| Cipher | Data | Analytics, Insights |

## Mission Control Dashboard

### Columns
1. **TO ANALYZE** - New tasks from Boss
2. **IN PROGRESS** - Active work
3. **IN REVIEW** - Pending approval
4. **DONE** - Completed with deliverables

### Heartbeat System
```
Every 15 minutes:
  FOR each agent:
    CHECK dashboard for new items
    IF relevant_to_specialty(agent, item):
      ADD comment/deliverable
    ENDIF
  ENDFOR
```

### Communication
- **Dashboard**: Task management, deliverables
- **Squad Chat**: Informal agent-to-agent
- **Broadcast**: Task for all agents

## Quick Start

```bash
# Spawn new agent
./scripts/spawn-agent.sh --role=developer --name="Friday"

# Send broadcast
./scripts/broadcast.sh "Review pricing page"

# Check heartbeat
./scripts/heartbeat.sh
```
