# codex-review

An external code-review, prompt-eval, and web-research CLI (and agent skill) for your working tree,
powered by [OpenAI Codex](https://github.com/openai/codex).

Run one review round against your code, get findings in a Markdown file, fix them, and re-review on
the **same thread** until it's clean. Critique a prompt, or run it and have its output judged blind
against one you already have. Ask a question that needs outside facts and get a sourced answer. It
drives `codex` in a **read-only** sandbox: the model runs no commands that write to your tree.

- **Read-only.** The model's commands can't modify your source. The tool itself writes only its
  output file and its thread state (under `--out-dir` and the state directory), and it sends the
  material under review to Codex (the same as any code-review tool).
- **Threaded.** Each review, research question, and prompt critique keeps a Codex thread per topic,
  so a follow-up round re-verifies earlier findings against your current code.
- **Consistent strong defaults.** Every action (`review`, `research`, `eval-advise`, and
  `eval-compare` generate and blind judge) defaults to `gpt-6.3-astra` at `high`, with
  `gpt-6-astra` / `gpt-6-sol` fallback on older CLIs (`gpt-6-luna` runs only for the optional
  tier router).
- **No lock-in.** Two Python files, standard library only. Nothing to `pip install`.
- **Spend-aware.** A one-line token-usage summary on every run, a `limits` check for your plan usage
  (no tokens, no network), and `runs`/`kill` so a long background run is never a runaway.

## Features

- **Topic-based threads.** One job is one kebab-case topic slug. The thread and the output file key
  on it, so every round stays grouped.
- **Resumable review sessions.** A `fix-round` resumes the same Codex thread and re-verifies each
  earlier finding against the current tree, so the reviewer remembers what it already flagged. State
  is keyed on origin, branch, and topic, and lives across checkouts (pruned after 30 days).
- **Four review kinds.** `plan`, `design`, `implementation`, and `fix-round`, each with its own
  prompt template.
- **Web research.** `research` answers a question with live web search and cites its sources; a
  review's `--research` flag lets the reviewer look up an outside fact (a release, an advisory,
  documented API behavior) when a finding depends on it.
- **Prompt evals.** `eval-advise` critiques a prompt and returns a revised version with a way to test
  it. `eval-compare` runs a prompt through Codex and, given an existing result, judges the two
  **blind**: shuffled into A and B, judged outside your repository, then unblinded in the file.
- **Uniform strong model selection.** Every action defaults to `gpt-6.3-astra` at `high` across all
  tiers (`--tier light|standard|deep`, or let the optional `gpt-6-luna` / `low` router classify
  first), checked against your live model catalog (`advise` previews the choice for free). Older
  CLIs fall back cleanly to `gpt-6-astra` or `gpt-6-sol`.
- **Selectable reviewer & effort.** Override with `--model` and `--effort` (or
  `CODEX_REVIEW_MODEL` / `CODEX_REVIEW_EFFORT` env vars); explicit choices are validated against the
  live catalog and never swapped.
- **Security SDLC workflows.** Includes guidance to generate `SECURITY.md` and
  `docs/security/threat-model.md`, and run `@openai/codex-security` CLI scans, GitHub/Dependabot
  alert validation, and CI severity gates.
- **Token-usage reporting.** A one-line usage summary on every run, with `--usage [text|json]` for a
  fuller breakdown.
- **Subscription-limits check.** `limits` reads your plan usage off disk (no tokens, no network) and
  reports `OK` / `NEAR` / `REACHED`, so an agent can gate a long run on remaining headroom.
- **Trackable, killable runs.** `runs` lists in-flight runs and `kill` stops one, so a long
  background run is never an invisible runaway.
- **Credential-safe state.** Any credentials embedded in the git remote URL are stripped before the
  origin is stored, and state files are created owner-only.
- **Zero dependencies.** Standard library only. Works as a plain CLI and as a
  [skills.sh](https://www.skills.sh/) agent skill.

## Why an external Codex review?

The point is a **second, independent reviewer**: one that didn't write the code. Reviewing your own
work, or having the same model that wrote the code review it, inherits the author's blind spots. A
separate Codex pass is an objective check, and Codex is particularly strong at catching **oversights**
and at **reasoning** about correctness and edge cases.

## Recommended workflow

Best used inside an agent (e.g. Claude Code) as part of spec-driven development: review each stage on
its own thread, and **loop each to zero findings** rather than taking a single round as the verdict.

1. Review the **plan** (`--kind plan`) → fix → re-review until clean.
2. Review the **design** (`--kind design`) → same loop.
3. Review the **implementation** (`--kind implementation`) → same loop.

Each round is one turn of a converging loop. In practice it takes **~6 rounds** to reach zero:

> Codex reports findings → the agent applies fixes (and pushes back, with reasoning, where the
> reviewer is wrong) → `--kind fix-round` re-verifies every prior finding against the new tree →
> repeat until a round returns nothing.

Keep the same `--topic` across the loop so the thread remembers earlier findings and checks whether
each is resolved.

**Keep reasoning high.** The default `gpt-6.3-astra` at `high` is thorough (minutes to tens of
minutes a round) on purpose: stronger reasoning drives the reviewer across more files and edge
cases, which is the whole value. Reviews never step down on their own. Pass `--effort medium` (or
an explicit `--model`) only when you deliberately want a quick, lighter pass.

## Requirements

- **Platform: macOS or Linux** (both CI-tested). Windows is not supported natively; run it under
  WSL, which is Linux.
- Python 3.9+ (standard library only)
- The [OpenAI Codex CLI](https://github.com/openai/codex) on your `PATH`, authenticated once with
  `codex login`
- Last validated end to end with codex-cli 0.177.1 (`VALIDATED_CODEX_CLI` in the script). Newer
  releases usually work; every failure message reports the version in use so a CLI change is
  visible at once.

## Install

### As a plain CLI

```bash
git clone https://github.com/cloudsignal/codex-review
python3 codex-review/scripts/run_review.py --help
```

### As an agent skill ([skills.sh](https://www.skills.sh/))

```bash
npx skills add cloudsignal/codex-review
```

The `SKILL.md` tells an agent (Claude Code, or any skills.sh-compatible tool) when and how to run a
review, an eval, or a research question. To update an installed copy, run the same command again.

## Usage

### Reviews

```bash
python3 scripts/run_review.py \
  --kind <plan|design|implementation|fix-round> \
  --topic <kebab-slug> \
  --doc <path> [--doc <path> ...] \
  --ask "<what to focus on; for fix-round: what you changed>" \
  --cwd <worktree to review> \
  [--research]
```

The last line printed is the **output file path**; read it for the review.

> **Run long reviews in the background.** At `high` or `xhigh` effort a round often takes tens of
> minutes (sometimes hours) on a real codebase. Run it as a background job and wait cleanly, rather
> than a foreground call that may time out while codex is still working. Lower `--effort` for a
> faster, lighter pass.

| Kind | When |
|------|------|
| `plan` | Review a plan before you build it |
| `design` | Review a design doc |
| `implementation` | Review the code you wrote |
| `fix-round` | Re-review after applying findings (same thread) |

Use the same **topic** slug across every round of one review, because the thread and the findings
file key on it.

### Research

```bash
python3 scripts/run_review.py research --topic <slug> --ask "<question>" \
  [--tier light|standard|deep] [--doc <context path> ...] --cwd <worktree>
```

Answers with live web search and cites its sources. A later run on the same topic continues the
thread, so a follow-up question keeps the earlier context.

### Prompt evals

```bash
# Critique a prompt; add --result to diagnose from an output it produced
python3 scripts/run_review.py eval-advise --topic <slug> --prompt <file> \
  [--result <file>] --ask "<what the prompt is for>" [--tier L] --cwd <worktree>

# Run a prompt through codex; add --result to judge the two outputs blind
python3 scripts/run_review.py eval-compare --topic <slug> --prompt <file> \
  [--result <file>] [--ask "<judging criteria>"] [--tier L] --cwd <worktree>
```

`--prompt` is the prompt exactly as it would run; write inline text to a file first. Each
`--prompt`/`--result` file is capped at 150 KiB and the rendered prompt at 800 KiB. On Linux the
caps are about 96 KiB and 128 KiB: codex takes the prompt as one command-line argument, and Linux
limits a single argument to 128 KiB. An input over a cap is refused before any spend. The judge
shares a model family with codex's answer, so treat a low-confidence win as a tie, or pass
`--judge-model` for a different judge. `eval advise` and `eval compare` (with a space) also work;
the hyphenated forms exist because some agent shell guards refuse a bare `eval`.

### Model selection

Every action (`review`, `research`, `eval-advise`, and `eval-compare` generate and blind judge)
defaults to `gpt-6.3-astra` at `high` unless you override it. On an older codex CLI that does not
list `gpt-6.3-astra` (`0.177.1` does, `0.156.1` does not), default picks fall back to `gpt-6-astra`
or `gpt-6-sol` and report why on stderr/stdout and in the output file. A model you name with
`--model`, `--judge-model`, or `CODEX_REVIEW_MODEL` is never swapped.

Passing `--tier` (`light`, `standard`, or `deep`) skips the optional `gpt-6-luna` (`low`) router
call at zero cost. All tiers currently select `gpt-6.3-astra` / `high`:

| Action | light | standard | deep |
|---|---|---|---|
| review (`--model auto` or pinned) | `gpt-6.3-astra` / `high` | `gpt-6.3-astra` / `high` | `gpt-6.3-astra` / `high` |
| research | `gpt-6.3-astra` / `high` | `gpt-6.3-astra` / `high` | `gpt-6.3-astra` / `high` |
| eval-advise | `gpt-6.3-astra` / `high` | `gpt-6.3-astra` / `high` | `gpt-6.3-astra` / `high` |
| eval-compare (generate) | `gpt-6.3-astra` / `high` | `gpt-6.3-astra` / `high` | `gpt-6.3-astra` / `high` |
| eval-compare (judge) | `gpt-6.3-astra` / `high` | `gpt-6.3-astra` / `high` | `gpt-6.3-astra` / `high` |

Each pick is checked against the live catalog (`codex debug models`, no spend). Explicit `--model`
or `--effort` overrides turn automatic selection off for that run (missing half defaults to the
standard rung). Near a usage limit (a window at 80% or more that has not reset), pinned reviews
warn and keep `gpt-6.3-astra` / `high`.

```bash
python3 scripts/run_review.py advise [review|research|eval-advise|eval-compare] [--tier L] [--json]
```

`advise` prints what each action would pick right now and why. It calls no model and spends
nothing.

### Common options

```
--model <codex-model>       # default: gpt-6.3-astra (falls back to gpt-6-astra / gpt-6-sol on older CLIs)
--effort <low|medium|high|xhigh|...>   # default: high; checked against the live catalog
--tier <light|standard|deep>           # skip the optional router call (with --model auto for reviews)
--out-dir <dir>             # default: .codex-review/<reviews|research|evals>/ (relative to --cwd)
--usage [text|json]         # fuller token-usage breakdown
```

Precedence for a review's model/effort: CLI flag > `CODEX_REVIEW_MODEL` / `CODEX_REVIEW_EFFORT`
env > default. A bad model or effort fails before Codex runs.

## Security reviews (Codex Security)

`scripts/run_review.py` (`gpt-6.3-astra` / `high`) covers broad engineering quality: control flow,
data corruption, API regressions, and test correctness. **Codex Security** (`@openai/codex-security`
CLI, or Codex Desktop/Cloud Security Review) provides a deeper security pass focused on auth/authz
bypasses, cross-tenant data access, injection and unsafe parsing, supply-chain reachability, and
secret exposure.

Four SDLC security practices (from OpenAI's Codex Security workflow):

1. **Seed system-specific context:** ground scans in `AGENTS.md` (engineering conventions),
   `SECURITY.md` (security policy, invariants, reportable findings, severity context, out-of-scope
   exclusions), and `docs/security/threat-model.md` (assets, entry points, trust boundaries, auth
   assumptions, privileged operations).
2. **Integrate into development:** run targeted working-tree scans locally while coding, diff scans
   on branches/PRs, and component or repo scans in CI.
3. **Set scope and thresholds deliberately:** match scan mode (`--working-tree`, `--diff`, or `--path`)
   to the change, and use stricter thresholds on auth, tenant isolation, billing, crypto, and CI
   workflow paths while filtering noisier directories higher.
4. **Make findings inspectable:** review `report.md`, `findings.json`, `scan-manifest.json`, and
   `coverage.json`, and verify every finding against real code.

### Generating `SECURITY.md` and `docs/security/threat-model.md`

Recommended layout in your repository:

```text
SECURITY.md
docs/security/
├── threat-model.md
└── service-context.md   # optional focused architecture/trust-boundary notes
```

1. **Generate `docs/security/threat-model.md` first.**
   - In Codex Desktop/Cloud, invoke the built-in `$codex-security:threat-model` skill:

     ```text
     Generate a $codex-security:threat-model of this repository that covers entry points and untrusted inputs, sensitive data paths, and privileged actions.
     ```

   - Outside Codex, ask your coding agent to inspect the repo and draft `docs/security/threat-model.md`
     covering assets, entry points, attacker-controlled inputs, trust boundaries, authentication
     assumptions, privileged operations, and risky components.
   - **Human review required:** check assumptions code alone cannot verify, such as compensating
     controls, shared databases or caches between separate hosts, and shared service credentials.
     Revisit the threat model whenever entry points, trust boundaries, or privileged operations
     change.

2. **Generate `SECURITY.md` (security policy).**
   - In Codex Desktop/Cloud, invoke `$codex-security:define-security-policy`:

     ```text
     $codex-security:define-security-policy for <App/Service Name>. Include policies for:
     - Authentication and Authorization (fail-closed auth, token validation, tenant/object authz on HTTP and async worker paths)
     - Domain / Transaction Invariants (state transitions, idempotency, billing/money boundaries)
     - Data Protection (secrets handling, PII redaction in logs/errors, tenant isolation)
     - Input / Output Handling (size/resource limits, safe parsing, injection/SSRF defenses)
     ```

   - Or create `SECURITY.md` at the repo root (plus optional nested `SECURITY.md` files for sensitive
     subdirectories such as auth, billing, or workers) using this four-section structure:

     ```markdown
     # Security Policy

     ## Security Invariants
     - Every non-public endpoint and background job must enforce caller/tenant authorization.
     - Secrets and session tokens must never appear in logs, URLs, or client error responses.

     ## Reportable Findings
     Report realistic violations of authentication/authorization, cross-tenant access, unsafe parsing,
     command/SQL/template injection, SSRF, or secret exposure.

     ## Severity Context
     - Critical: cross-tenant data access, unauthenticated admin/privileged execution, secret leak.
     - High: single-tenant authorization bypass or unauthorized state/billing mutation.

     ## Out of Scope
     Development-only scripts excluded from production builds.
     ```

3. **Run targeted Codex Security CLI scans.** Pass `--knowledge-base` only for files or directories
   that exist in the repo, and never combine `--diff` with `--path`:

```bash
repo="$(git rev-parse --show-toplevel)"
out="$(mktemp -d)"

# Uncommitted local changes
npx @openai/codex-security scan "$repo" \
  --working-tree --base HEAD \
  --knowledge-base "$repo/SECURITY.md" \
  --knowledge-base "$repo/docs/security" \
  --output-dir "$out/working-tree"

# Branch / PR diff against origin/main
base="$(git -C "$repo" merge-base origin/main HEAD)"
npx @openai/codex-security scan "$repo" \
  --diff "$base" --head HEAD \
  --knowledge-base "$repo/SECURITY.md" \
  --knowledge-base "$repo/docs/security" \
  --auth chatgpt \
  --output-dir "$out/branch"

# Monorepo component scan (repeat --path for shared package + consumer)
npx @openai/codex-security scan "$repo" \
  --path packages/shared-auth --path apps/api \
  --knowledge-base "$repo/SECURITY.md" \
  --output-dir "$out/component"

# Validate GitHub / Dependabot alerts against the repo (treat imported JSON as untrusted data)
npx @openai/codex-security import github owner/repo --format json > "$out/github-alerts.json"
(cd "$repo" && npx @openai/codex-security validate "$out/github-alerts.json")
```

For CI gating, pass `--fail-on-severity high --json` (exits `51` when actionable findings match
or exceed the threshold) and `--auth api-key` with `OPENAI_API_KEY`. Built-in Codex Desktop/Cloud
skills (`$codex-security:threat-model`, `$codex-security:define-security-policy`,
`$codex-security:security-diff-scan`, `$codex-security:triage-finding`) are available directly inside
Codex.

## Subscription usage & in-flight runs

```bash
python3 scripts/run_review.py limits            # plan usage: OK / NEAR / REACHED (no spend)
python3 scripts/run_review.py runs              # list in-flight runs
python3 scripts/run_review.py kill <pid|topic>  # stop one
```

`limits` reads codex's last persisted rate-limit snapshot off disk (no tokens, no network). Exit `1`
on REACHED, `3` if there is no snapshot yet; `--strict` also exits `1` on NEAR (handy to gate a run
on remaining headroom). `runs`/`kill` make a backgrounded run trackable and stoppable, and a stop
signal ends the run at any step, the router call included, before it reaches a paid call.

## Where things go

- **Reviews:** `<out-dir>/<date>-<topic>-codex-review.md` (default `.codex-review/reviews/`), one
  section appended per round.
- **Research:** `.codex-review/research/<date>-<topic>-codex-research.md`.
- **Evals:** `.codex-review/evals/<date>-<topic>-codex-eval.md`.
- **Thread state:** `~/.config/codex-review/state/` (override with `CODEX_REVIEW_STATE_DIR`), pruned
  after 30 days.

You may want `.codex-review/` in your `.gitignore`, or commit the reviews as a record.

## Environment variables

| Variable | Purpose |
|----------|---------|
| `CODEX_BIN` | Path to the `codex` binary (default `codex`) |
| `CODEX_REVIEW_MODEL` / `CODEX_REVIEW_EFFORT` | A review's model / effort (below a CLI flag) |
| `CODEX_REVIEW_OUT_DIR` | Review findings directory (below `--out-dir`) |
| `CODEX_REVIEW_STATE_DIR` | Where thread state lives |
| `CODEX_REVIEW_LABEL_SEED` | An integer that fixes `eval-compare`'s A/B shuffle, for reproducible runs |
| `CODEX_REVIEW_TIMEOUT` | Per-call timeout in seconds (default 3600). The timeout message says whether codex was still working (raise this, or lower `--effort`), produced no output at all (a startup or input problem; a longer timeout will not help), or wrote something other than its `--json` events (check the CLI version named at the end of the message) |

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Run completed; output written |
| `1` | Codex call failed (an auth error names `codex login`; every failure names the codex-cli version in use and whether it is the validated one). When part of a run was already paid, the result is kept: printed to stdout if the output file was unwritable, or saved when only `eval-compare`'s judge failed |
| `2` | Bad arguments, refused before any spend (e.g. an invalid topic slug, an unknown model or effort, an oversized input, a `--cwd` that is not a git worktree) |
| `3` | No thread exists for this topic; start with a non-`fix-round` kind |
| `130` | Stopped by a signal (Ctrl-C, `kill`, or a cancelled background task) |

## Security note

This tool runs an executable script that shells out to your local `codex` CLI in a read-only
sandbox. Under the state directory it stores a thread id, the output path, per-round metadata, and
the repository's remote URL **with any embedded credentials stripped** (`https://user:token@host/repo`
→ `https://host/repo`). State files are created owner-only (`0600`), and the state directory is
created `0700` when the tool makes it; an existing directory you point it at is left as you set it
(POSIX modes; on Windows this is best-effort). It makes no network calls of its own; all model access
goes through `codex`, and only `research` and a review's `--research` let the model search the web.
Prompts and results passed to the eval actions are fenced as data, and the blind judge runs in an
empty directory outside your repository. Review the script before installing, as you would any skill
that ships code.

Platform note: macOS and Linux are supported and CI-tested. Windows is not a supported target; run
it under WSL. If run on native Windows the wrapper degrades safely (non-destructive `OpenProcess`
liveness, and `kill`'s identity check declines rather than risk the wrong process), but that path is
untested. On POSIX, `kill` ignores a marker past its run's deadline and, before signaling, checks via
`ps` that the PID's command still names `run_review`/`codex`, failing closed if it can't verify. This
makes signaling the wrong process after a crash-leftover marker plus PID reuse very unlikely, but it
is a heuristic, not a guarantee: it does not compare process creation identity.

## Development

```bash
python3 -m unittest discover -s tests
```

Standard-library `unittest`; no third-party dependencies. The tests drive a stub `codex` and spend
nothing.

## License

MIT. See [LICENSE](LICENSE).
