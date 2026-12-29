# Agent-Orchestration

**A team of AI agents that ships your feature end to end, and a live dashboard to watch it happen.**

A plugin for [Claude Code](https://claude.com/claude-code). You type `/ship <feature>`. A planner
writes the plan and waits for your approval, then a coder, a tester and a reviewer build it, in one
repository or several at once.

![The hall: five teams at work, one waiting for its plan to be approved](docs/images/hall.png)

[Quickstart](#quickstart) · [How it works](#how-it-works) · [Dashboard tour](#dashboard-tour) ·
[Configuration](#configuration) · [Learn more](#learn-more)

## Quickstart

You need Claude Code, Git, [Node.js](https://nodejs.org) 18+ and Python 3.8+. There is nothing to
`npm install` or `pip install`.

**1. Install the plugin**, then restart Claude Code:

```
/plugin marketplace add DevInventor/Agent-Orchestration
/plugin install agent-orchestration
```

**2. Ship something:**

```
/ship "add a /health endpoint that returns 200 and the build SHA"
```

**3. Approve the plan.** Read it in the chat or on the dashboard, ask for changes if you want them, then
reply `finalize` in the chat. No code is written before that.

| You have | Run | From |
|---|---|---|
| An idea for one repository | `/ship "<feature>"` | that repository |
| A feature across several repositories | `/ship "<feature>"` | the folder that contains them |
| A written spec | `/ship-from-spec ./docs/my-spec.md` | either |

The dashboard starts with your first run. Claude prints its address, normally
**http://localhost:4600**.

## How it works

```mermaid
flowchart LR
    S["/ship"] --> P[Planner]
    P --> G{{"You approve"}}
    G --> C[Coder]
    C --> T[Tester]
    T -- "fails: up to 5 fix rounds" --> C
    T -- passes --> R[Reviewer]
    R -- "blocking finding" --> C
    R --> Q[QA gate]
    Q --> D(["You merge and deploy"])
```

| Agent | What it does | Can edit | Model |
|---|---|---|---|
| **Planner** | Turns the feature into tasks, acceptance criteria and a time estimate | Nothing | Opus |
| **Coder** | Builds the tasks, at most two per fresh context, and fixes what comes back | Code | Opus |
| **Tester** | Writes and runs scenarios from the acceptance criteria | Tests | Sonnet |
| **Reviewer** | Checks the change against the plan and the design rules | Nothing | Opus |
| **Operator** | Deploys, restarts or diagnoses, only when the plan calls for it | Nothing | Sonnet |

Your Claude Code session is the **orchestrator**: it moves the work between agents and stops when it
needs you. With several services, the independent ones run in parallel, dependent ones wait their turn,
and each has its own budget of 5 fix rounds.

**What keeps it honest**

- **You hold the gates.** Nothing is built before you approve the plan, and merging and deploying stay yours.
- **Tests you can read.** Criteria and scenarios are written as Given / When / Then in plain words.
- **One set of design rules.** The planner designs to them, the coder checks against them, and the
  reviewer cites them by id. Your repository's own rules win.
- **QA is a check, not an opinion.** Unfinished tasks, failing tests or blocking findings stop the run.
- **Teams stay apart.** Parallel features work in separate Git worktrees, and finished ones are cleaned
  up only when they are clean and already merged or pushed.

## Dashboard tour

It runs on your machine only and has a light and a dark theme.

### Hall: every team at a glance

The screenshot at the top of this page. Each card shows who is working, when the work should finish,
and whether it needs you. Tabs split teams into *Active*, *Ready to deploy*, *Completed* and *Hidden*,
and the **Alerts** button turns on browser notifications.

The two moments that need you are easy to spot:

| Approve the plan | Take the finished work live |
|:---:|:---:|
| <img src="docs/images/gate.png" width="400" alt="A plan waiting for approval, with its tasks by service and the Finalize, In place and Reject buttons"> | <img src="docs/images/ready.png" width="400" alt="Finished work with the steps left for you and a Mark completed button"> |
| The approach, the tasks and the finish time in one place. Reply `finalize` in the chat to start the build. | QA is green. The card lists what is left for you; mark it completed once it is live. |

### Office: the same teams, as a building

Teams plan at the orchestrator's table, then walk to their own desks once you approve. A raised hand
means a team is waiting on you, and a red rug means it is blocked. You can pick anyone up and watch
them walk back.

![The office: team desks, the orchestrator's cabin, a server room and a cafeteria](docs/images/office.png)

### Board: one run in detail

Click a team to open its board: agent messages on the left, tasks by service and stage in the middle,
and the selected task's estimate, timing and acceptance criteria on the right.

![The board: a run in its test phase, with one failing test on its second fix round](docs/images/board.png)

### Estimates: how long it really takes

Every plan comes with a finish time, and finished runs make the next estimate better. Over the 56 real
runs scored below, estimates learned from history were typically off by **×1.44**, against **×3.62**
for the fixed rules. Time spent waiting on you is never counted as work.

![The estimates page: fixed rules, calibrated estimate and actual work for each finished run](docs/images/estimates.png)

<sub>The teams in the hall, office and board screenshots are sample data. The estimates page shows real
measurements with the run names changed.</sub>

### Try it without shipping anything

Clone this repository and load the sample teams:

```bash
python scripts/demo_estate.py          # add the sample teams
node ui/server.js                      # open the address it prints
python scripts/demo_estate.py --down   # remove them
```

## Configuration

Optional. Without it, services are discovered for you. To name them yourself, put an
`agent-orchestration.config.json` in the folder that contains your repositories:

```json
{
  "$schema": "https://raw.githubusercontent.com/DevInventor/Agent-Orchestration/master/agent-orchestration.schema.json",
  "reposRoot": ".",
  "services": [
    { "name": "api", "path": "services/api", "test": "npm test", "build": "npm run build" },
    { "name": "web", "path": "services/web", "test": "npm test", "dependsOnServices": ["api"] }
  ]
}
```

| Service field | Meaning |
|---|---|
| `name` | Required. A unique name for the service |
| `path` | Where the repository is, relative to `reposRoot` or absolute. Defaults to `name` |
| `test`, `build` | Commands to run inside that folder |
| `dependsOnServices` | Services that must finish first |

Add a top-level `humanSteps` list to replace the default merge, deploy and verify steps. Every field is
in the [schema](agent-orchestration.schema.json).

**Works better with:** the `superpowers` and `ponytail` plugins and the `codebase-memory` MCP server.
Agents use them when installed and carry on without them.

## Good to know

- **Where runs live.** Each run's state is a folder of plain files in `~/.agent-orchestration/pipelines`,
  outside your repositories. Set `AGENT_ORCHESTRATION_HOME` to move it.
- **Usage limits.** A limit pauses a run, and the dashboard shows it as paused.
- **Long chats cost more.** `/ship` asks once before starting in a chat that is already large. A fresh
  chat is cheaper.
- **Windows.** Works natively. The Microsoft Store `python3` stub is detected and skipped.

## Learn more

| Read | For |
|---|---|
| [Orchestration runbook](docs/orchestration-runbook.md) | The full process, phase by phase |
| [Glossary](CONTEXT.md) | What run, wave, gate and the other terms mean |
| [Design rules](skills/design-rules/SKILL.md) | The code rules, also usable alone as `/agent-orchestration:design-rules` |
| [Test scenarios](skills/test-scenarios/SKILL.md) | How criteria and tests are written |
| [Decision records](docs/adr) | Why it is built this way |

## License

[MIT](LICENSE)
