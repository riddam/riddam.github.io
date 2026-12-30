---
title: "Making AI Coding Assistants Reliable: My Playbook"
description: "The working discipline I've settled on for getting dependable, secure, low-regret results from AI coding assistants — prompting frameworks, model selection, context hygiene, and safety rules, learned the hard way."
pubDate: 2026-06-04
updatedDate: 2026-12-30
tags: ["ai-assisted-coding", "github-copilot", "prompting", "developer-productivity"]
cover: assist
---

Over the last couple of years I've gone from occasionally accepting an autocomplete to running multi-file agents against real codebases every day. Along the way these tools have saved me genuine hours — and, on the days I got sloppy, handed me confident, subtly wrong code that cost me more hours than they saved. This post is the working discipline I've settled on to get the upside without the regret. It's the guide I'd give a version of myself two years ago.

*My examples lean on the stack I use daily — Python (uv, pytest, click) and TypeScript (AWS CDK) — but every principle transfers. It's written for cloud engineers and early-career developers.*

The goal is simple: make AI coding assistance **reliable, secure, and low-regret**. These assistants are spectacular accelerators and confident liars, often in the same minute. In my experience the difference between the days they make me faster and the days they quietly make me slower isn't the model — it's the discipline around it.

## TL;DR

**Defaults**

- Default model: **Claude Sonnet 5.6** (or Copilot's Auto model selection on the Balance tier)
- Default workflow: **Ask → Plan → Agent → Review → Test**
- Rule: small diffs, explicit constraints, always add or verify tests

**Model ladder** (as of December 2026 — revisit quarterly, this changes fast)

- Quick tiny edits → **Claude Haiku 5.5**, or a fast Gemini (Gemini Helium)
- Most coding tasks → **Claude Sonnet 5.6**
- Multi-file patch + lots of tests → **Claude Sonnet 5.6**, or **GPT-6.2 Sol** (OpenAI's current coding tier) as a different family
- Long-running agent work / deep debugging / security review → **Claude Opus 5.6** if your admin has enabled it, otherwise **Claude Opus 5.5**
- Problems Opus at high effort still can't crack → **Claude Fable 5.2**, if your admin has enabled it
- Second opinion → a different vendor's frontier model (**GPT-6.3 Astra** or **Gemini 4 Carbon**), or Rubber Duck in VS Code

## 1. What an AI Assistant Is (and Isn't)

Think of Copilot not as a replacement for a developer, but as a highly skilled, tireless intern with a photographic memory and no common sense.

### What it's good at

- **Accelerating mechanical coding** — boilerplate, wiring up DTOs and interfaces, repetitive edits across large blocks of code.
- **Agentic multi-file scaffolding** — drafting entire feature skeletons: a new API endpoint, its service layer, and its database model in one pass.
- **Generating test matrices** — edge-case matrices, pytest parameterization, and mock setups for legacy code that no human wants to write by hand.
- **Code forensics** — explaining legacy modules, tracing call graphs, finding hidden side effects ("Which functions in this module write to S3?").
- **Constraint-based refactoring** — safe refactors ("rewrite this without changing the public API") when you provide a "golden example" from the repo to mimic.
- **On-the-fly documentation** — README updates, docstrings, and architectural summaries derived directly from code.

### What it's not

- **An independent architect.** It now drafts credible architectures and UI designs, but it can't weigh trade-offs that depend on business context you haven't given it. Use it to generate and compare options; the decision stays with you.
- **A source of truth.** It doesn't "know" your system state — it predicts from whatever context it's given: your active file, what it searches up, what you attach. Stale context produces outdated advice.
- **A replacement for quality gates.** It doesn't replace code review, integration tests, or threat modeling. AI-generated code needs *more* rigorous review, not less.
- **A security expert.** It's a pattern mimic. It will happily suggest insecure patterns — hardcoded credentials, permissive IAM wildcards — because those patterns are everywhere in public training data.
- **An autopilot for high-risk code.** IAM policies, encryption logic, and auth handlers require deep human verification plus specialized tooling (Snyk, Checkov, bandit).

> **The golden rule:** trust the AI for the syntax, trust yourself for the logic and security. If you wouldn't merge a junior developer's code without reading it, don't merge the AI's.

## 2. Modes & Sessions: Choosing How It Thinks and Where It Works

Modern Copilot is no longer a chat box — it's a tiered workflow system. Picking the right **mode** (how it thinks) and **session** (where it works) is the difference between a clean PR and a messy refactor.

**Which harness runs it.** Since VS Code 1.143 (October 2026), new agent sessions run on the **Copilot harness** — the same runtime Copilot CLI and the Copilot app use, so your customizations carry across all three. Claude and Codex harnesses sit alongside it in the same sessions list, and picking a Claude *model* in a Copilot session doesn't switch you to the Claude *harness*. If anything you rely on still runs on the older Local harness, move it now: VS Code 1.146 deprecated it, and it's removed in February 2027. What a harness actually is gets its own post: [the words for the layer around the model](/engineering/harness-engineering-vocabulary/).

### Modes — the "brain" selection

**Ask (analyze & explore).** For forensics ("trace the call graph of this function"), strategy ("brainstorm test approaches for this module"), and gut checks ("is this IAM policy too permissive?"). Avoid it when you want code written and applied — that's Agent mode.

**Plan (architect & align).** Produces a Markdown plan and checklist of files to touch and tests to add *before* any code changes. Best for multi-file work where you want to review the "Step 1, Step 2…" logic first, and for surfacing side effects early.

**Agent (autonomous execution).** Implements features spanning multiple layers, applies patterns consistently across folders, and self-heals: it runs tests and linters, reads the errors, and fixes its own code until green.

Guardrails I include in *every* agent prompt:

- "No new dependencies."
- "Limit scope to [specific folder]."
- "Stop when the plan is ready, and again before opening a PR." (I only ask for a stop after every step on IAM or production data paths; elsewhere it just slows a capable agent down.)
- "Run `uv run pytest` after changes."

### Sessions — the "workspace" selection

- **New chat** — start fresh for each ticket, or whenever the context feels polluted with old logs. Stale context measurably degrades reasoning.
- **Current folder (interactive)** — short tasks where you watch every edit in real time. Best for small fixes and tests in the file you're already in.
- **Background (worktree)** — delegated tasks of half an hour to a few hours ("write 20 integration tests"). Start a Copilot session in the Agents window with **New Worktree** selected: the agent works in an isolated Git worktree while you keep coding; you review the diff and apply or merge it when done.
- **Cloud (remote / PR agent)** — large refactors and repo-wide tasks. Runs on remote infrastructure, opens a draft pull request, and assigns you as reviewer.
- **Autopilot** — fully autonomous runs. Only for well-scoped tasks with strong tests, and only inside the isolation rules in section 13.

The workflow I use for 90% of non-trivial tasks:

```mermaid
flowchart LR
  A["Ask<br/>understand the code"] --> B["Plan<br/>design and align"]
  B --> C["Worktree session<br/>execute in isolation"]
  C --> D["Review the diff"]
  D --> E["Run the tests"]
  E -->|"pass"| F["Apply and commit"]
  E -->|"fail"| C
```

## 3. Context Window: The AI's Working Memory

AI reliability isn't about model size anymore — it's about **context engineering**. Most tools now show real-time token usage (e.g. `15K / 128K`); learn to read it.

**Why it matters:**

- **Too little context** → the AI guesses your repo patterns: hallucinated internal APIs, generic boilerplate that doesn't fit your stack.
- **Too much noisy context** → "context rot." Models get measurably less accurate when the window fills with irrelevant code, dead logs, and failed attempts.
- **The 80% rule** → when usage climbs past roughly 80% of the limit, compact the conversation or start a new chat.

### Practical context hygiene

**1. Curate your workspace.** Inline suggestions read your open files; chat and agents pick up only the active file and selection automatically, then search for the rest. So keep open — and `#`-attach in chat — the file you're editing, its test file (the "contract" for success), one golden example of the pattern you want, and config files only when relevant.

**2. Use explicit references.** Don't let it guess which files matter:

> "Implement the logic in #UserService.py following the pattern in #AuthService.py."

**3. Run the "inferred convention" check.** Before letting it write 100 lines, verify its mental model:

> "Before you begin coding, summarize the architectural conventions, naming patterns, and testing libraries you've inferred from my open files. If any convention is unclear, ask me instead of guessing."

**4. Manage session history.** Use `/compact` to summarize the conversation and prune dead context. Switching goals (CLI work → infrastructure work)? New chat. Mixing goals leads to logic leaks.

Think of the context window as working memory: if *you'd* be overwhelmed by 30 open tabs, so is the model.

## 4. Which Model to Use When

The current generation of models is optimized for agentic workflows and long-horizon coding, not just chat. Use a ladder to balance cost, speed, and accuracy — and expect this table to age; revisit whatever your tool offers every quarter.

| Situation | My pick (December 2026) | Why |
| --- | --- | --- |
| Default daily driver | **Claude Sonnet 5.6** | Near-frontier quality on coding and agentic work at mid-tier cost. Handles most planning and implementation. |
| Quick tasks / tiny edits | **Claude Haiku 5.5** / a fast Gemini | Surgical for scoped edits, boilerplate tests, renames, and docs — at a fraction of the cost. Haiku 5.5 has been in Copilot since October 2026. |
| Multi-file patch + heavy tests | **Claude Sonnet 5.6**, or **GPT-6.2 Sol** | Sonnet handles most of these; GPT-6.2 Sol, OpenAI's current coding tier, is a strong alternative family for structured, multi-file changes. |
| Long-running agent work / deep debugging / security review | **Claude Opus 5.6**, or **Opus 5.5** where it isn't enabled | The heavy artillery: long-horizon autonomy, strong first-try rate on complex tasks, 1M-token context (opt-in in the model picker) for sprawling codebases. Opus 5.6 reached Copilot on 21 December 2026 and is off by default for organizations without a zero-data-retention arrangement, for the same reason as Fable below. |
| Hardest problems, after Opus at high effort has failed | **Claude Fable 5.2** | In Copilot since 9 November 2026 on Pro+, Max, Business and Enterprise, but the admin policy is off by default. Anthropic retains prompts and outputs to run its safety checks, so unless your organization has a zero-data-retention arrangement, keep customer data out of that session. Anthropic itself recommends starting on Opus. |
| Second opinion / logic check | **A different vendor's frontier model** (GPT-6.3 Astra, Gemini 4 Carbon) | Different training, different blind spots — a useful cross-check on architectural trade-offs and math-heavy algorithms. |
| Unsure | **Auto** (Balance tier) or **Copilot Fusion** | Auto picks per request and shows which model answered. Fusion can also split a task across models, one drafting while another reviews, and bills each model at its own rate. |

### The escalation strategy

Don't sit on one model all day — switch based on the risk profile of the task:

```mermaid
flowchart TD
  A["Task arrives"] --> B{"Risk and complexity?"}
  B -->|"mechanical: renames,<br/>boilerplate, docs"| C["Downgrade<br/>Haiku 5.5 / fast tier"]
  B -->|"normal feature work,<br/>planning, tests"| D["Default<br/>Claude Sonnet 5.6"]
  B -->|"high ambiguity: security audit,<br/>15+ interdependent files,<br/>race conditions"| E["Upgrade<br/>Claude Opus 5.6,<br/>or 5.5 if not enabled"]
  D -->|"stuck or hallucinating<br/>an internal API"| F["Cross-check<br/>a different model family"]
  E -->|"still failing<br/>at high effort"| G["Escalate<br/>Claude Fable 5.2, if enabled"]
```

**Try a higher effort level before a bigger model.** Opus at higher effort (set it from the model picker) often solves what looked like a reason to move up, and if a model keeps inventing an internal API, the fix is usually more context (section 5), not a bigger model. When that still fails, try a different family — specialized code models are often more rigid (in a good way) about sticking to the signatures you provide.

**Check what you've pinned.** Copilot retired Claude Opus 4.7 on 2 October 2026, Claude Opus 4.8, Claude Opus 5 and GPT-5.6 Terra on 16 November, and Claude Haiku 4.5, Claude Fable 5, Gemini 3.8 Flash and Gemini 4 Argon on 14 December. Any prompt file, custom agent or script that names one of them needs a new model.

**Settle model arguments with data.** VS Code's Compare Models (in the Agents window) runs the same task on several models or harnesses side by side, and an optional judge model recommends one. Run one real ticket on Sonnet 5.6 and Opus 5.6 before you change a team default.

## 5. The Contract Model: Why Assistants Become Reliable

Copilot gets "buggy" when it has to guess your architecture. The fix is a **contract-first** approach: bind the AI to the same truth sources humans follow.

### 5.1 System rules (the always-on layer)

Bake non-negotiables into `.github/copilot-instructions.md` (or `AGENTS.md`) so they attach to every request:

- **Dependency discipline** — no new libraries unless explicitly requested.
- **Security hygiene** — never log secrets or print tokens.
- **Atomic changes** — small, incremental diffs; no drive-by refactors.
- **Test-driven execution** — every logic change ships with a test or verification checklist.
- **Infrastructure** — least privilege always; IAM wildcards (`*`) require a comment explaining why, or they get rejected in review.

### 5.2 Repo signals (defining the truth)

Attach these with `#` in VS Code chat (`@` in most CLI agents) to ground the AI in your actual stack:

| Category | Python (uv) | TypeScript (CDK) |
| --- | --- | --- |
| Build & deps | `pyproject.toml`, `uv.lock` | `package.json`, `tsconfig.json` |
| Quality gates | `ruff.toml`, `.pre-commit-config.yaml` | `eslint.config.js`, `.prettierrc` |
| Test logic | `tests/`, `conftest.py` | `test/`, `jest.config.js` |
| Conventions | `README.md`, `CONTRIBUTING.md` | `README.md`, `docs/architecture.md` |

### 5.3 The task prompt (ticket-level contract)

When handing a ticket to an agent, include four pillars:

1. **Anchor** — specific file paths and a golden example to mimic.
2. **Behavior** — clear inputs and outputs ("the CLI takes `--json` and returns a flat object").
3. **Constraints** — explicit don'ts ("don't call boto3 directly; use the existing storage wrapper").
4. **Acceptance** — how to verify ("`uv run pytest tests/unit` passes").

**Write or approve the acceptance tests before the agent implements.** Tests an agent writes after its own code tend to confirm what the code does, not what the ticket asked for. Where those tests sit in the loop is covered in [spec-driven development](/engineering/spec-driven-development-tdd-bdd-ai-agents/#the-loop-and-where-the-human-checkpoints-are).

**The truth-check prompt**, for when you suspect a hallucinated API:

> "Stop. Check the definitions in #pyproject.toml and the actual module source. Are you using a real method or guessing? If guessing, ask me for the correct import."

## 6. The 4-Part Prompt: A.T.C.D.

**Anchor, Task, Constraints, Done-means.** Without an anchor the AI defaults to "generic internet style"; without exit criteria an agent doesn't know when to stop.

Copy-paste template:

```markdown
# Context: You are acting as a senior engineer in this repository.

### ANCHOR
- Primary file: #src/cli/deploy.py
- Reference pattern: follow the argument parsing style in #src/cli/auth.py

### TASK
- Goal: [describe the feature or fix]
- Signature: add_record(id: str, data: dict) -> bool
- Business rules: [rule 1], [rule 2]

### CONSTRAINTS
- Dependencies: no new libraries — existing uv / npm packages only
- Security: no PII or secrets in logs; least-privilege IAM
- Style: follow the ruff / eslint config in the repo root
- Diff: minimal changes only; do not refactor unrelated logic

### DONE MEANS
- [ ] Logic implemented in [path]
- [ ] Unit tests added/updated in [path]
- [ ] Verification: uv run pytest
- [ ] Edge cases handled: empty input, timeout, 403
```

For complex tasks, add a chain-of-thought trigger at the bottom:

> "Before writing any code, explain your reasoning and list the files you intend to modify. Wait for my GO to proceed."

**Current models take you literally.** Say who owns the code: "you own `src/commands`; fix problems you find there", or "report nearby problems, don't fix them". Without that, agents tend to build on top of the existing structure and only mention what's broken. And drop style rules you don't need: hard limits like "bullets only" or "max 5 lines" make the output choppier, not better. A goal plus an acceptance test beats a long list of don'ts.

## 7. Prompt Profiles: Choosing Reasoning Intensity

Match the instruction set to the task, like choosing a gear.

### Generate (fast)

For atomic edits and one-liners. Ideal model: Haiku 5.5 / fast tier.

> "Minimal diff. Change ONLY the logic inside this function. Do not refactor, do not add comments, do not rename variables. If the fix is more than 5 lines, stop and ask."

### Safe (default)

For daily feature work. Ideal model: Sonnet 5.6. The rhythm: **plan → you approve → implement one step → verify with tests**. Plan twice, code once.

### Forensics (legacy & infrastructure)

For high-stakes areas — legacy modules, complex CDK stacks, IAM logic. Ideal model: Opus 5.6 (or 5.5) with a higher thinking effort (set it from the model picker). The discovery prompt:

> "Before suggesting any changes, analyze this module: 1) **System map** — key responsibilities. 2) **Side effects** — does this touch S3, a database, or external APIs? 3) **Safe seams** — where is the safest place to inject new logic? 4) **Blast radius** — if this fails, what breaks downstream? Return a bulleted report before proposing code."

**The profile switcher rule:** if a "fast" task starts getting complicated, abort and restart in Safe mode. Hallucinations cluster exactly where a complex problem meets a fast instruction set.

## 8. Prompt Cookbook: Battle-Tested Recipes

### Module forensics

> "Analyze this module for a new engineer. Return bullets covering: core mission, the 3 most critical functions and their callers, any AWS / database / filesystem / network touches, which env vars or config files dictate behavior, and the lowest-risk seams for injecting new logic."

### The plan-act handoff

> "Propose a 4-step implementation plan for [feature] following the patterns in #file. Constraints: no new dependencies, minimal diff, pytest verification. Provide the plan first — do not write code. Once I approve, implement the whole plan, run the tests after each step, and stop if a failure survives two fixes."

### Pytest matrix & parameterization

> "Given this function, propose a pytest test matrix covering happy paths, boundaries (max/min, empty strings, None), and error propagation (403s, timeouts). Write the tests with @pytest.mark.parametrize and fixtures from #conftest.py. Strictly no network calls — mock all AWS and external APIs."

### Click CLI testing

> "Write pytest tests using click.testing.CliRunner for [command]. Cover exit codes (0 vs non-zero), stdout/stderr, and the --dry-run and --json flags. For --json, assert the output dictionary schema."

### CDK fine-grained assertions

> "Write unit tests using the aws-cdk-lib assertions library for this construct. Verify resource properties in the synthesized template: encryption settings, retention policies, mandatory tags. Do not use snapshots — use template.hasResourceProperties (has_resource_properties in Python) for targeted assertions."

### The safe refactor

> "Refactor this function to reduce cyclomatic complexity. Constraints: zero behavior change, add type hints and docstrings, keep the public signature identical. Propose the refactor plus pytest tests that would protect existing behavior during the swap."

### Facts-only documentation

> "Update the docs for [feature]. Document ONLY behavior and flags explicitly present in the provided code. If unsure about a side effect, omit it. Include 3 usage examples and common failure modes with their error messages."

### The self-critique pass

> "Critique your own solution: 1) Security — hardcoded secrets, IAM wildcards? 2) Performance — O(n²) loops, excessive API calls? 3) Constraints — did you stick to #pyproject.toml dependencies? 4) Edge cases — network down, malformed input? Return a fix list before I merge."

## 9. VS Code Surfaces: What to Use When

**Inline suggestions** — the flow state. Micro-edits, repetitive wiring, next edit suggestions. Steer with a comment:

```python
# Create an SQS queue with a 14-day DLQ and KMS encryption
```

Avoid inline for multi-file logic or anything security-sensitive.

**Chat (Ask mode)** — the researcher. Ask about repo architecture (the agent searches the codebase on its own; add `#codebase` to force a semantic search, or use `/explain` on a selection), root-cause a stack trace from terminal output (`#terminalSelection`), and plan before touching code.

**Agent & Plan modes** — the executors. Plan researches and drafts a step-by-step TODO list; Agent applies edits, runs commands, and fixes its own errors.

**Session types in practice:**

| Session | Best for | How it works |
| --- | --- | --- |
| Current folder | Interactive tasks, real-time Keep/Undo review | Edits your working tree directly |
| Background (worktree) | Long tasks of half an hour to a few hours (bulk test-writing, folder-wide refactors) | Copilot session in the Agents window with New Worktree; review and apply when done |
| Cloud | Repo-wide migrations, "document everything" | Remote infrastructure; opens a draft PR |

**Watch the context window control.** As it fills, VS Code auto-compacts and your early instructions can get summarized away — run `/compact` on your own terms or start fresh.

### What changed in the last quarter of 2026

VS Code ships weekly, so treat this as a dated snapshot (status as of 30 December 2026) and check your organization's policy before relying on anything marked preview or experimental.

| Feature | Status | What it means for you |
| --- | --- | --- |
| Copilot harness | Default for new sessions since 1.143 | One runtime for VS Code, Copilot CLI and the Copilot app. The Local harness is deprecated and goes in February 2027. |
| Copilot Fusion | Generally available | Copilot picks the models and effort per task, and can have one model draft while another reviews. Each model it calls is billed at its own rate. High effort needs Pro+ or above; Max effort needs Max, Business or Enterprise. |
| Compare Models | On by default, Agents window only | The same task on several models or harnesses, with an optional judge. Its Synthesize step starts a new session from the verdict; it doesn't merge code for you. |
| Assisted permissions | Generally available | An AI risk check lets clearly safe tool calls through and asks about the rest. Needs folder isolation, and your organization can restrict it. See section 13. |
| Connectors | Preview | Slack, Notion and Microsoft Learn context without installing an MCP server. |
| Customization Marketplace | Preview | Browse skills, MCP servers and plugins in one place. Admins can require or block named plugins. |
| Computer use | Experimental | Agents operate desktop apps after you approve each one (`/computer on`). Keep it off on any machine with cloud credentials. Cloud sessions can now do this in a remote sandbox instead (preview). |

## 10. The Agent Workflow, Step by Step

### Step 1: Interactive agent (scaffolding in your folder)

1. Ensure a clean Git state so you can diff everything.
2. Open the Chat view → **New Chat**, keep **Copilot** as the Session Target (the default harness) and pick **Agent** in the agent picker, with your default model.
3. Prompt with the A.T.C.D. structure.
4. Review with the Keep/Undo UI, cherry-picking suggestions.

Example: *"Create a CLI skeleton using click with a command group and one subcommand. No new dependencies; use uv. Done means: pytest tests using CliRunner and the exact uv run command."*

### Step 2: Plan + background agent (delegated execution)

1. **Commit first** — a worktree session starts from your last commit.
2. Open the Agents window, start a new session with the **Copilot** target and **New Worktree** selected, and type `/plan` followed by the roadmap you want.
3. Review the plan, then choose **Implement Plan**.
4. Keep coding while the agent works in its isolated worktree.
5. Review the completed diff and apply or merge it.

Note: a worktree session starts from your last commit — uncommitted, untracked and git-ignored files (like `.env`) aren't there unless you commit them or list them in `git.worktreeIncludeFiles`.

### Step 3: Cloud agent (PR-scale work)

For repo-wide changes and migrations: the agent runs remotely, works on a branch and opens a pull request. Your CI doesn't run on its pushes until you inspect the changes and click **Approve and run workflows**. Review it exactly like a human's PR — because that's the contract that keeps quality up.

## 11. Instruction Files: Reducing Bugs Through Grounding

The most common cause of hallucination is a lack of grounding. Instruction files are the AI's law books.

**What counts as an instruction file:** anything that defines the rules of the repo — `pyproject.toml` and lockfiles (which libraries are allowed), linter configs (style and strictness), CI workflows (how code is actually tested and deployed), and `CONTRIBUTING.md` (conventions and philosophy).

**Three habits:**

1. **The attach rule.** When dependency decisions matter, attach `#pyproject.toml` rather than trusting a background tab — chat and agents only pick up your active file automatically (open tabs matter for inline suggestions, not for chat).
2. **Explicit grounding.** "Write this test using the fixtures defined in #conftest.py." Don't assume it read your configs.
3. **Forbidden invention.** Models love suggesting popular libraries (`requests`, `pandas`) whether or not they're in your stack: *"Strictly use only the dependencies listed in #pyproject.toml. Do not suggest new libraries."*

**The repo-level instruction file.** Create `.github/copilot-instructions.md` (Copilot) or `AGENTS.md` (the open cross-tool format most agents now read) at the repo root with your hard rules: "We use uv for all Python tasks." "CDK tests use fine-grained assertions, never snapshots." "CLI output must support --json."

> If a rule isn't in a file, it doesn't exist for the AI. Document your conventions to automate your conventions.

One refinement I'd add to that, written up later in [the words for the layer around the model](/engineering/harness-engineering-vocabulary/): an instruction file is *advisory*. The model reads it and weighs it against everything else in context, so on a long session it can lose. If a rule genuinely must hold every time — tests before commit, never touch production — a hook enforces it and an instruction file only asks. Write the rule down either way; just put the non-negotiable ones where they're executed rather than read.

## 12. Repository Ergonomics: What an Agent Reads First

Section 11 is about the rules you write down. This one is about everything else
the repository tells an agent, which it reads whether or not you wrote it.

An agent's first act on any task is to look around: run something, open a few
files, work out where things live. What it finds there decides the quality of
everything after. A well-grounded instruction file in a repository that takes
twelve steps to set up will still produce a bad afternoon.

**A test command fast enough to be the feedback loop.** This is the single
highest-leverage item on the list. If the suite takes ten minutes, the agent
will not run it between changes — and neither will you. It will write code,
assert that it looks correct, and hand you something unverified. Pick a
threshold and hold the repository to it — the tests for the thing you're
changing in seconds rather than minutes, with the full suite reserved for CI.
If you only do one thing in this section, make a fast subset runnable by one
command.

**Scripts instead of explanations.** Twelve documented steps become one command.
A `Makefile`, a `scripts/` directory, or a `uv run` entry point is agent
documentation that cannot go stale, because it either works or fails loudly.
Prose describing the same twelve steps rots silently and is read as a suggestion.
This applies to setup, to seeding a local database, to deploying to a sandbox —
anything where the current answer is "ask someone who knows".

**Structure that keeps it out of the wrong half.** Clear directory boundaries do
more work than a paragraph asking the agent to stay away from generated code.
If `generated/`, `vendor/` and `migrations/` are separate directories with
obvious names, you rarely have to write the rule at all. If everything lives in
one `src/` with historical naming, no amount of instruction-file text will
reliably keep an agent out of the parts you meant.

**Short instruction files survive.** Everything in section 11 still applies, with
one addition from the other direction: an always-loaded file is paid for on every
prompt, so length is a real cost, and a file nobody is willing to delete from has
stopped being a configuration.
[Where the context comes from](/engineering/where-the-context-comes-from/) covers
the mechanism — what is actually in the window, and what compaction throws away —
and I won't repeat it here.

The pattern across all four: an agent is worst exactly where a new joiner is
worst, and for the same reasons. Every item above pays off whether or not anyone
on your team ever runs an agent, which is what makes it the cheapest work in this
whole playbook.

## 13. Safe Usage Rules (Security & Privacy)

AI-assisted coding is now a real attack vector — both for leaking your data and for pulling malicious code in.

### Data privacy

Treat every prompt as a record that may be stored and logged.

- **No secrets.** Never paste API keys, tokens, or credentials. Use placeholders like `<MY_API_KEY>`.
- **Redact PII.** No customer names, emails, or production data — use synthetic data (`test_user_123`) for debugging.
- **Prompt hygiene.** Don't describe proprietary algorithms in detail; use abstract descriptions. If you're doing this at work, know your employer's AI usage policy before pasting anything.
- **Keep secrets files out of reach.** Use Copilot's content exclusion, and `permissions.deny` rules for `.env` and other secrets files in Claude Code's settings.

### Infrastructure & IAM

AI agents lack common sense about permissions. They suggest wildcards (`*`) because wildcards always work — and always create holes.

- **Least privilege:** S3 access means a policy for *one bucket*, not `s3:*`.
- **The "why" rule:** any AI-suggested wildcard needs a manual comment justifying it.
- **Audit trail:** tag AI-generated infrastructure code — `# Generated with AI — reviewed by <name>`.

### Agent permissions and autonomy

Agents that run commands and open PRs widen the attack surface well beyond what you type into a prompt. Which of these controls only ask and which actually stop something is the subject of [who is allowed to do what](/engineering/who-is-allowed-to-do-what/); these are the rules I hold to.

- **Approvals stay on** for shell commands that write, deploy, or touch a cloud account. Allow-list only read-only and test commands (`uv run pytest`, `ruff`, `git status`).
- **No production write access.** Never give an agent session credentials that can change production.
- **Full autonomy only in a box.** Autopilot, approve-everything and skip-permissions modes run only in a sandbox, worktree or dev container with no production credentials.
- **Classifier approvals are not a boundary.** Copilot's assisted permissions and Claude Code's auto mode let a classifier approve low-risk actions. Claude Code now starts interactive sessions in auto mode, so check which mode you're in. Use them in an isolated folder, worktree or container; they don't relax the rule above.
- **Fence the agent's own edits.** In Claude Code, turn on `permissions.blockWritesOutsideWorkingDirectories` in the project settings. It stops the agent's file-editing tools from writing outside the repo, but not shell commands, MCP tools or hooks — a seatbelt, not a sandbox.
- **Computer use stays off** on any machine with cloud credentials or a signed-in browser.
- **Extensions are dependencies.** MCP servers, plugins, skills and connectors run with your access. Install only ones you've vetted — here's [what to check before installing](/engineering/what-can-go-wrong-with-an-mcp-server/#10--what-to-actually-check-before-installing).
- **Untrusted text can carry instructions.** Issues, web pages, docs and logs the agent reads can contain prompt injection. Don't let it act on instructions it found there without review — [where the instructions can come from](/engineering/who-is-allowed-to-do-what/#05--where-the-instructions-can-come-from) shows how it happens.

### Human-in-the-loop verification

Never blind-merge AI code. A meaningful share of AI suggestions still contains subtle vulnerabilities — SQL injection, insecure deserialization, over-broad permissions.

- Security-critical code (auth, IAM, encryption, data handling) gets human senior review, full stop.
- Run scanners in pre-commit: `ruff`, `bandit`, `checkov`.
- **Check for phantom dependencies.** Verify every new import actually exists in your lockfile. Attackers register packages under names AI models commonly hallucinate ("slopsquatting") — an import that "looks right" can be a supply-chain attack.

## 14. Definition of Done for AI-Assisted Changes

Because AI is probabilistic, "done" needs a verification loop. My PR checklist:

- [ ] **Small diff, scoped to the ticket** — no drive-by refactors.
- [ ] **Contract alignment** — verified against `pyproject.toml` (deps) and `conftest.py` (test patterns).
- [ ] **No phantom dependencies** — every new import exists in the lockfile.
- [ ] **Tests added/updated** — happy path plus at least two edge cases.
- [ ] **Local verification passed** — `uv run pytest` / `npm test` ran and passed on your machine, not only in the agent's report.
- [ ] **Lint & type checks pass.**
- [ ] **Facts-only docs** — updated from the final code, not from intentions.
- [ ] **Security gut-check** — no secrets, no unjustified wildcards, no PII in logs.
- [ ] **Second-pass review** — a self-critique, a review by a different model or tool, or an automated code review on the PR.
- [ ] **The explain-back test** — can *you* explain why the AI chose this logic? No black-box code allowed.

Automate the tail end by ending agent prompts with:

> "When finished, provide a verification report: 1) files changed, 2) the exact command you ran to test, 3) confirmation that no new libraries were added."

## 15. Going Deeper

**Learn to verify, not just to prompt.** The skills that matter most for auditing AI output:

1. **Advanced pytest** — fixtures, `parametrize`, `monkeypatch`. The AI writes test logic well; humans must design the test *strategy*.
2. **Fine-grained CDK assertions** — snapshots are brittle and AI defaults to them; targeted assertions make infrastructure tests survive refactors.
3. **Secure-by-design IAM** — you need to spot an over-privileged suggestion at a glance.
4. **Legacy refactoring patterns** — seams, the strangler-fig pattern, working effectively with untested code. Large AI refactors need stepwise human strategy.

**References worth your time:** the [VS Code AI documentation](https://code.visualstudio.com/docs/agents/overview) and [agents guide](https://code.visualstudio.com/docs/agents/run/agent-harnesses), the [Universe release notes](https://github.blog/changelog/2026-10-28-github-copilot-in-vs-code-universe-releases) for the October changes, GitHub's [supported models page](https://docs.github.com/en/copilot/reference/ai-models/supported-models) with its retirement history, plus [Anthropic's prompt-engineering docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) — most of it transfers directly to any coding assistant.

## 16. Expert-Level Pitfalls

- **Avoid vibe coding.** Never accept code because it looks clean and the AI sounds confident. Run the tests. Confidence is a UI feature, not a correctness signal.
- **Combat context rot.** Models get less sharp as the window fills. `/compact` often; new chat per ticket.
- **Don't trust the agent's own report.** "All tests pass" is a claim. Check the command it ran and the output.
- **Watch parallel-agent sprawl.** Five sessions produce five diffs you have to review. Run only as many as you can review today.
- **Resist autonomy creep.** Autopilot or skip-permissions "just this once", on a machine with production credentials, is how the bad day starts.
- **Use cross-repo awareness deliberately.** With both services in the workspace, `#codebase` can trace how service A's schema change breaks service B — ask for the blast radius before you change shared contracts.

## Appendix: Quick Prompt Snippets

**Diff control**

> **Minimal diff:** "Change ONLY the code inside the target function. No unrelated refactors, no reformatting, no import changes unless strictly required."

> **No new dependencies:** "Use only libraries already in #pyproject.toml / #package.json. If a task requires a new one, stop and ask."

> **Ask before guessing:** "If unsure about a repo convention or internal API, ask a clarifying question. I prefer a question over a hallucination."

**Python & CLI**

> **Type-strict:** "Implement with full type hints; explicit return types everywhere."

> **Click hygiene:** "Every @click.option gets a help string and a defined type, matching the existing help-text style."

**Infrastructure**

> **Least-privilege IAM:** "Generate the IAM policy with no wildcards for actions or resources. Use specific ARNs."

> **CDK assertions:** "Test with the assertions library, focusing hasResourceProperties on encryption and public-access settings. No snapshots."

**Quality & debugging**

> **Manual verification checklist:** "Give me a checklist to verify manually: happy-path test, an error state to trigger, and logs to monitor."

> **Log forensics:** "Analyze this stack trace against #file. Give the most likely failing line and 3 ranked hypotheses."

> **Blast radius:** "If I change the return type of get_user_auth in #auth.py, trace all downstream dependencies across #codebase and list every file needing a signature update."

---

*This playbook is a snapshot of 2026. The models will change; the discipline — anchor, constrain, verify, never blind-merge — won't.*
