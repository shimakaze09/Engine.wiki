# Contributing

Before changing engine code, read [`CLAUDE.md`](https://github.com/shimakaze09/Engine/blob/main/CLAUDE.md). It is the
contributor contract, and this page does not replace it. In outline: C++23
with no exceptions and no RTTI, `std::expected` for new error paths,
module dependencies only downward, no heap allocation on hot paths,
self-contained public headers, authored data written through staged
atomic replacement, and tests for every change to math, ECS, physics,
renderer or scripting behavior.

## Workflow

1. **Find or file an issue.** The [tracker](https://github.com/shimakaze09/Engine/issues)
   is the only source of truth for open work. Use the templates under
   [`.github/ISSUE_TEMPLATE/`](https://github.com/shimakaze09/Engine/tree/main/.github/ISSUE_TEMPLATE) (bug report,
   feature request, audit finding, weakness). Severity follows impact, from
   **P0** (data loss or a critical crash) to **P3** (hygiene).
2. **Branch from `main`.** Keep each change small and focused on one concern.
3. **Build and test locally** (see [[Getting Started]]). The
   [`verify` skill](https://github.com/shimakaze09/Engine/blob/main/.claude/skills/verify/SKILL.md) lists what each kind
   of change must prove. Renderer changes need a human to look at the
   running editor, because no CI lane draws a frame.
4. **Open a pull request against `main`.** CI must pass before it can merge.

## How `main` is protected

`main` is covered by the repository ruleset defined in
[`.github/rulesets/protect-main.json`](https://github.com/shimakaze09/Engine/blob/main/.github/rulesets/protect-main.json):

| Rule | Effect |
| --- | --- |
| Require a pull request | No direct pushes. Every change lands through a PR, and review threads must be resolved |
| Require status check **Required CI quality gate** | The PR cannot merge until every CI job has passed |
| Block force pushes | `main`'s history cannot be rewritten |
| Restrict deletion | `main` cannot be deleted |
| Bypass | Repository admins may bypass the rules only when merging a PR, never on a direct push |

## What CI runs

[`.github/workflows/ci.yml`](https://github.com/shimakaze09/Engine/blob/main/.github/workflows/ci.yml) runs on every
push to `main` and on every PR:

- Windows, Linux and macOS builds in Debug and Release on the canonical
  toolchains, with headless tests
- MSVC and GCC compatibility lanes
- A cross-platform determinism hash comparison
- `cppcheck` plus the audit gates in `tools/check_*.py` (source comments,
  comment quality, module dependencies, dependency pins, test timing,
  error handling, asset metadata)
- `clang-tidy` with warnings as errors, and a dedicated `-Werror` build
- ASAN/UBSAN and TSAN sanitizer lanes
- Coverage with a minimum threshold
- Benchmarks gated against `tests/benchmark/perf_baseline.json`
- **Required CI quality gate**, which passes only when all of the above pass

You can run the audit gates locally before pushing, for example
`python3 tools/check_module_deps.py` or
`python3 tools/check_comment_quality.py`.

## Procedures

The [`.claude/skills/`](https://github.com/shimakaze09/Engine/tree/main/.claude/skills) directory holds step-by-step
procedures that human contributors can follow as well:

| Skill | Use it when |
| --- | --- |
| `verify` | Claiming a change works, or writing a PR's evidence |
| `comment` | Writing comments or adding a file |
| `close-finding` | Working a tracked issue, or deciding whether a fix is done |
| `consolidate-primitive` | You find one concept implemented twice |
| `serialization` | Adding or changing anything that is saved to disk |
| `steward` | Driving a PR to mergeable: CI failures, review comments, conflicts |
