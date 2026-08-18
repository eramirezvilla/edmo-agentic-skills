# Edmo Agentic Skills

Claude Code [Agent Skills](https://code.claude.com/docs/en/skills) for the **Edmo pipeline** — a three-stage workflow that takes a feature from a vague idea to a reviewed pull request.

Each stage is a skill Claude loads on demand: `/edmo-plan` figures out *what* to build, `/edmo-build` builds it, and `/edmo-review` audits the result.

```mermaid
flowchart LR
    A["/edmo-plan<br/><i>interactive</i>"] -->|requirements doc| B["/edmo-build<br/><i>autonomous</i>"]
    B -->|pull request| C["/edmo-review<br/><i>read-only</i>"]
    C -->|findings as issues| B
```

## The skills

| Skill | Mode | Input | Output |
|---|---|---|---|
| [`edmo-plan`](skills/edmo-plan/SKILL.md) | Interactive | A feature idea | Structured requirements document (PRD) |
| [`edmo-build`](skills/edmo-build/SKILL.md) | Autonomous | A GitHub issue | Commits, a PR, and `step-result.json` |
| [`edmo-review`](skills/edmo-review/SKILL.md) | Read-only | A PR or full diff | GitHub issues, severity-classified |

### `/edmo-plan` — requirements discovery

Runs a Socratic "grill-me" interview to pull out every detail needed for a real PRD. It asks **one question at a time**, reads the existing codebase to ground its questions in reality, and pairs each decision point with an opinionated recommendation rather than an open-ended prompt.

Say `done` or `/exit` and it collapses the conversation into a structured document: problem statement, goals and non-goals, functional and non-functional requirements with acceptance criteria, an architecture decision table with rationale, open questions, and risks with mitigations.

Triggers on: planning, requirements gathering, feature scoping, "grill me", or starting a new pipeline.

### `/edmo-build` — implementation agent

Defines agent behavior for each step of the build pipeline. The agent runs inside an isolated git worktree, so several issues can be worked in parallel without stepping on each other.

The steps, in order:

| Step | What it does |
|---|---|
| `research` | Map the relevant code, patterns, and conventions — **no code written** |
| `plan` | Turn research into an exact file-by-file plan — **still no code** |
| `implement` | Write the code, commit in focused chunks, open a PR |
| `test` | Run the suite, add or update tests, fix failures (up to 3 attempts) |
| `desloppify` | Remove dead code, tighten types and naming, finish error handling — committed separately |
| `codereview` | Review the branch against base and **report only** |
| `reviewfix` | Fix what `codereview` found, committed separately |

### `/edmo-review` — review agent

Strictly read-only: it audits and files findings, and never edits source. It covers four review types — **code review** and **security review** (per PR), plus **E2E testing** and **architecture conformance** against the PRD (both over the full diff).

Findings are classified and filed by severity:

| Severity | Meaning | How it's filed |
|---|---|---|
| **Critical** | Security vulnerability, data loss, production-breaking | One issue per finding |
| **High** | Significant logic error or major pattern violation | One issue per finding |
| **Medium** | Code quality issue or potential edge case | Batched into one issue per review type |
| **Low** | Style, naming, or minor cleanup | Batched into one issue per review type |

Issues carry a `review-finding` label plus `severity:<level>`, and route by kind with `security`, `test-failure`, or `arch-drift`.

## Shared contracts

The two autonomous skills coordinate with an orchestrator through two files. The orchestrator itself lives outside this repo — this repo holds the skill definitions that describe the contract.

**`.claude/step-result.json`** — written before an agent exits, and how the orchestrator decides what happens next:

```json
{
  "status": "success | failed | needs-input",
  "summary": "What you did and key decisions made",
  "files_changed": ["src/foo.ts", "tests/foo.test.ts"],
  "pr_number": null,
  "error": null
}
```

- `success` — advance to the next step
- `failed` — retry the step (up to 3x)
- `needs-input` — a decision needs human judgment; the issue pauses and the user is notified

**`SHARED_TASK_NOTES.md`** — maintained by the orchestrator as the context bridge between parallel agents. It carries decisions made elsewhere, patterns established by earlier issues, and known gotchas, so an agent in one worktree isn't blind to what the others have settled.

## Installation

Clone the repo and link the skills into your personal skills directory:

```bash
git clone https://github.com/eramirezvilla/edmo-agentic-skills.git
cd edmo-agentic-skills

for skill in skills/*/; do
  ln -sfn "$PWD/$skill" ~/.claude/skills/"$(basename "$skill")"
done
```

Symlinking means `git pull` updates the skills in place. To install for a single project instead, link into `.claude/skills/` in that project's root. Copy the directories rather than symlinking if you'd prefer to pin a version.

Verify with `/help` in Claude Code — the three skills should be listed and invocable as `/edmo-plan`, `/edmo-build`, and `/edmo-review`.

## Layout

```
skills/
├── edmo-plan/SKILL.md
├── edmo-build/SKILL.md
└── edmo-review/SKILL.md
```

Each `SKILL.md` carries YAML frontmatter with a `name` and a `description`. The description is what Claude matches against to decide when to load a skill automatically, so edit it deliberately — it's the trigger, not just documentation. You can always invoke a skill by name regardless.
