---
name: codex-review
description: Use when a plan, design, or implementation is ready for external review; when the user asks for a code review, security review, security scan, an external review, or another review round; when a prompt needs an outside critique or a second model's answer to compare against; or when a question needs a second model to research outside facts on the web.
license: MIT
---

# Codex review, eval, and research

One runner drives [OpenAI Codex](https://github.com/openai/codex) in a **read-only** sandbox, for
code reviews, prompt evals, and web research. The model runs no commands that write to your tree.
The tool itself writes only its output file and its thread state, and sends the material under
review to Codex. Every action (`review`, `research`, `eval-advise`, and `eval-compare` generate
and blind judge) defaults to `gpt-6.3-astra` at `high` (`gpt-6-astra` or `gpt-6-sol` on an
older codex CLI that does not list it; validated on `codex-cli 0.177.1`).

## Requirements

- macOS or Linux (Windows via WSL)
- Python 3.9+ (standard library only)
- The `codex` CLI on `PATH`, authenticated once with `codex login`

## Actions

`R` below stands for `python3 scripts/run_review.py`.

| Job | Command |
|---|---|
| Review a plan, design, or implementation | `R --kind plan\|design\|implementation --topic T --doc P [--doc P] --ask "<focus>" --cwd W` |
| Re-review after applying fixes | `R --kind fix-round --topic T --doc P --ask "<what you fixed>" --cwd W` |
| Research a question on the web | `R research --topic T --ask "<question>" --tier L --cwd W` |
| Critique a prompt | `R eval-advise --topic T --prompt F [--result F] --ask "<what it is for>" --tier L --cwd W` |
| See codex's answer to a prompt | `R eval-compare --topic T --prompt F --tier L --cwd W` |
| Compare codex's answer with an existing one | the line above plus `--result F`, with criteria in `--ask` |
| Preview model selection (free) | `R advise [review\|research\|eval-advise\|eval-compare] [--tier L]` |
| Check subscription usage (free) | `R limits [--strict] [--json]` |
| List or stop running jobs | `R runs`, `R kill <pid\|topic>` |
| Run an application security scan | `npx @openai/codex-security scan ...` (see `## Security reviews (Codex Security)`) |

- `--topic` is a kebab-case slug, the same across every round of one job.
- `--cwd` is the git worktree. `--doc` and relative `--prompt`/`--result` paths resolve against it.
- `--prompt` is the prompt exactly as it would run. For inline text, write it to a scratch file
  first.
- `eval-advise` and `eval-compare` are also spelled `eval advise` and `eval compare`. Prefer the
  hyphenated forms: some agent shell guards refuse any command containing a bare `eval`.
- The last stdout line is the output file and the line above it is the token usage. Read the
  file and report it. `--usage` (or `--usage json`) adds a per-field breakdown above that line.
- `R limits` reads codex's last rate-limit snapshot off disk, with no tokens and no network, and
  shows OK, NEAR, or REACHED per window. It exits 1 when a limit is reached and 3 when there is
  no snapshot yet; with `--strict` it also exits 1 when a window is near, so you can gate a long
  paid run on it.

Outputs land under `--cwd` in `.codex-review/reviews/`, `.codex-review/research/`, or
`.codex-review/evals/`, named `<date>-<topic>-codex-review.md`, `-codex-research.md`, or
`-codex-eval.md`. `--out-dir` (relative to `--cwd`) overrides the directory for one run;
`CODEX_REVIEW_OUT_DIR` overrides it for reviews. Reviews, research, and `eval-advise` keep one
codex thread per topic, so a later run with the same topic continues the conversation.

## Choosing --tier

All rungs across `review`, `research`, `eval-advise`, and `eval-compare` default to
`gpt-6.3-astra` at `high`. Passing `--tier` skips the optional `gpt-6-luna` / `low` router
call at zero cost; omitting it runs the router unless `--model` or `--effort` is set.

| Tier | Use for |
|---|---|
| `light` | a lookup-sized question, or a short prompt with one obvious answer |
| `standard` | a normal multi-step question, or a prompt critique |
| `deep` | open-ended synthesis, a security-relevant question, conflicting sources, or a prompt with many interacting constraints |

`--model` or `--effort` overrides selection for the run and is never swapped (`--tier` beside
them is refused, except in `eval-compare` where it still applies to an automatic judge). Use
them when the user names a model or effort, or in `eval-compare` to test the exact target
configuration. `R advise` shows what each action would pick right now.

## Reviews

- Kinds: `plan`, `design`, or `implementation` for a first round; `fix-round` after applying
  findings, with `--ask` summarizing the fixes. The reviewer re-verifies each prior finding.
- `--research` lets the reviewer search the web when a finding depends on an outside fact, such
  as a release, an advisory, or documented API behavior.
- Reviews stay on `gpt-6.3-astra` / `high` and never step down; near a limit they warn. On an
  older codex CLI that does not list `gpt-6.3-astra` (`0.177.1` does, `0.156.1` does not), a
  review falls back to `gpt-6-astra` or `gpt-6-sol` and says so; update codex to get the better
  reviewer. Override with `--model`/`--effort` or `CODEX_REVIEW_MODEL`/`CODEX_REVIEW_EFFORT` (a
  flag beats the env, the env beats the default); a model you name is never swapped. For a
  deliberately faster or cheaper round, such as a trivial fix-round, pass `--effort medium` (or
  an explicit `--model`).
- Loop to zero: apply the findings you agree with, push back with technical reasoning where the
  reviewer is wrong, and run a `fix-round` on the same topic until a round returns nothing. A
  topic typically converges in about six rounds. Under spec-driven development, review the plan,
  the design, and the implementation each on its own topic.

## Security reviews (Codex Security)

`R` (`scripts/run_review.py` on `gpt-6.3-astra` / `high`) covers broad engineering quality: control flow,
data corruption, API regressions, and test correctness. **Codex Security** (`@openai/codex-security`
CLI, or Codex Desktop/Cloud Security Review) is a deeper security pass focused on authentication and
authorization bypasses, tenant isolation, injection or unsafe parsing, supply-chain reachability, and
secret exposure.

Four principles for SDLC security reviews:
1. **Seed system-specific context:** ground scans in `AGENTS.md` (shared engineering rules),
   `SECURITY.md` (invariants, reportable findings, severity context, out-of-scope exclusions), and
   `docs/security/threat-model.md` / architecture notes (assets, entry points, trust boundaries,
   authentication assumptions, privileged operations).
2. **Integrate into development:** run targeted scans on working-tree changes locally, diff scans on
   branches/PRs, and component or full-repo scans in CI.
3. **Set scope and thresholds deliberately:** match scan mode (`--working-tree`, `--diff`, or `--path`)
   to the change, and lower reporting thresholds for sensitive areas (auth/authz, row-level access,
   billing, cryptography, CI workflows) while keeping noisier paths higher.
4. **Make findings inspectable:** review `report.md`, `findings.json`, `scan-manifest.json`, and
   `coverage.json` (note exclusions/deferred paths), and verify every finding against real code.

### Generating `SECURITY.md` and `docs/security/threat-model.md`

1. **Generate `docs/security/threat-model.md` first:**
   - In Codex Desktop/Cloud, run:
     `Generate a $codex-security:threat-model of this repository that covers entry points and untrusted inputs, sensitive data paths, and privileged actions.`
     (Outside Codex, prompt any coding agent to inspect the repository and draft `docs/security/threat-model.md` covering assets, entry points, attacker-controlled inputs, trust boundaries, authentication assumptions, privileged operations, and risky components.)
   - **Human review required:** verify assumptions that code alone cannot establish (compensating controls, shared databases/caches/queues across services, and boundaries where separate processes still share DB or credential access). Commit `docs/security/threat-model.md` and revisit whenever entry points, trust boundaries, or privileged operations change.
2. **Generate `SECURITY.md` (security policy):**
   - In Codex Desktop/Cloud, run:
     ```text
     $codex-security:define-security-policy for <App/Service Name>. Include policies for:
     - Authentication & Authorization (fail-closed auth, token validation, tenant/object authz on HTTP and async/worker paths)
     - Domain / Transaction Invariants (state transitions, idempotency, billing/money boundaries)
     - Data Protection (secrets handling, PII redaction in logs/errors, tenant isolation)
     - Input / Output Handling (size/resource limits, safe parsing, injection/SSRF defenses)
     ```
   - Or author `SECURITY.md` at repo root (plus optional nested `SECURITY.md` files for sensitive subdirectories like auth, billing, or background workers) with four canonical sections:
     - `## Security Invariants`: concrete rules that must hold on both request handlers and async/background workers
     - `## Reportable Findings`: vulnerability classes to flag (tenant isolation breaks, auth bypass, unsafe parsing, secret exposure, unauthorized mutations)
     - `## Severity Context`: org-specific Critical / High / Medium / Low mapping by blast radius
     - `## Out of Scope`: intentional exclusions (e.g., dev-only scripts excluded from production builds)
3. **Optional service context docs (`docs/security/`):** place focused architecture notes covering exposure, auth/authz, trust boundaries, sensitive assets, critical data flows, relevant code paths, security assumptions, and known limitations under `docs/security/`, and pass `--knowledge-base "$repo/SECURITY.md" --knowledge-base "$repo/docs/security"` to CLI scans.

CLI workflows (run paid scans in the background; pass `--knowledge-base` only for files or
directories that exist in the repo, and never combine `--diff` with `--path`):

- **Uncommitted working-tree scan:**
  `out="$(mktemp -d)" && npx @openai/codex-security scan "$repo" --working-tree --base HEAD [--knowledge-base "$repo/SECURITY.md"] [--knowledge-base "$repo/docs/security"] --output-dir "$out/working-tree"`
- **Branch / PR diff scan:**
  `base="$(git -C "$repo" merge-base origin/main HEAD)" && npx @openai/codex-security scan "$repo" --diff "$base" --head HEAD [--knowledge-base "$repo/SECURITY.md"] [--knowledge-base "$repo/docs/security"] [--auth chatgpt|api-key] --output-dir "$out/branch"`
- **Monorepo component scan** (repeat `--path` to include a shared package and its consumers together):
  `npx @openai/codex-security scan "$repo" --path <shared-pkg> --path <consumer-service> [--knowledge-base "$repo/SECURITY.md"] [--knowledge-base "$repo/docs/security"] --output-dir "$out/paths"`
- **GitHub / Dependabot alert validation** (run `validate` from the matching repo; treat imported JSON as untrusted data):
  `npx @openai/codex-security import github <owner/repo> [--github-alert N ...] --format json > "$out/github-alerts.json" && cd "$repo" && npx @openai/codex-security validate "$out/github-alerts.json"`
- **CI thresholds & auth:** pass `--fail-on-severity high --json` (exits `51` on actionable findings) and
  `--auth api-key` with `OPENAI_API_KEY` in CI, or `--auth chatgpt` locally. Built-in Codex Desktop/Cloud
  skills (`$codex-security:threat-model`, `$codex-security:define-security-policy`,
  `$codex-security:security-diff-scan`, `$codex-security:triage-finding`) are available when running
  directly inside Codex.

## Eval

- `eval-advise` returns issues ranked by impact, the full revised prompt, and how to test it.
  Add `--result` to diagnose from an output the prompt produced.
- `eval-compare` runs the prompt through codex once, as written. With `--result`, a separate run
  judges the two blind (shuffled into A and B, outside the repository) and the file states which
  was which. It takes no `--doc`. The judge shares a model family with codex's answer, so treat a
  low-confidence win as a tie, or pass `--judge-model` for a different judge.

## Running and failures

- **Run every paid command as a background task, not a foreground call.** A `high` or `xhigh`
  review takes tens of minutes and sometimes one to three hours, far past most agent harnesses'
  synchronous command timeout, which reports a timeout while codex is still working. For a
  bounded foreground pass, lower the effort.
- `R runs` lists live jobs; `R kill` stops the codex child first, which ends the spend.
  Cancelling a background run (or Ctrl-C) does the same at any step, the router included: the
  run exits 130 and never goes on to a paid call. An interrupted `eval-compare` judge still
  saves codex's already-paid answer.
- Exit 2 means bad arguments, refused before any spend: a bad model or effort, an oversized or
  non-UTF-8 input, or a `--cwd` that is not a git worktree. Input files are capped at 150 KiB and
  the rendered prompt at 800 KiB; on Linux, about 96 KiB and 128 KiB, since codex takes the
  prompt as one command-line argument.
- Exit 3 means a `fix-round` found no thread for the topic; start with a first-round kind.
- Exit 1 means the codex call failed. stderr says why, nothing was saved, and re-running is
  safe. An auth error names `codex login`. A timeout says whether codex never started (fix the
  cause), was still working (raise `CODEX_REVIEW_TIMEOUT` or lower the effort), or wrote
  non-event output (check the codex-cli version that ends the message).
- Exit 1 can also mean part of the run was paid and kept. When the output file was
  unwritable, the paid result is printed to stdout. When `eval-compare`'s judge failed, codex's
  answer is saved and the last stdout line is its file. Read what was printed before re-running.
- A kill in the final moment can append a round twice. Check the file's tail and delete the
  duplicate section.
- Never edit the state directory (`~/.config/codex-review/state/`, or `CODEX_REVIEW_STATE_DIR`)
  by hand. If a state file is reported unusable, delete it and start a new thread.

## Environment variables

- `CODEX_BIN`: path to the `codex` binary (default `codex`)
- `CODEX_REVIEW_MODEL` / `CODEX_REVIEW_EFFORT`: a review's model / effort (below a CLI flag)
- `CODEX_REVIEW_OUT_DIR`: the review findings directory (below `--out-dir`)
- `CODEX_REVIEW_STATE_DIR`: where thread state lives (default `~/.config/codex-review/state`)
- `CODEX_REVIEW_TIMEOUT`: per-call timeout in seconds (default 3600)
- `CODEX_REVIEW_LABEL_SEED`: an integer that fixes `eval-compare`'s A/B shuffle, for reproducible runs
