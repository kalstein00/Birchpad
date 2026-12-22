# Agent instructions for kalstein00/Birchpad

These instructions apply to this fork and all its worktrees. Report progress and results to the user in Korean. Use English for repository changes and review drafts unless the user requests otherwise.

## Publication requires explicit approval

**Treat SecurityTrip/Birchpad as read-only until the user explicitly approves a specific upstream action.** Reading, fetching and comparing public refs are allowed. Do not create, reopen, edit or comment on upstream issues, discussions, reviews or pull requests. Do not create draft PRs, push refs, trigger workflows or perform any other upstream write without that approval. This includes PRs whose head is in this fork but whose base is upstream.

- A request to implement an issue, a successful test run, permission to push to the fork, a previous submission plan or a contribution guide is not approval to publish upstream. Approval for one issue or PR does not authorize another action. Do not retry a closed upstream issue.
- If upstream consultation is recommended, prepare the proposed message locally and continue independent work in the fork. Show the user the exact target, intended action, relevant branch or diff and proposed text before asking for approval. Wait for explicit approval before that write.
- Use the fork for issue tracking. Always pass `--repo kalstein00/Birchpad` to GitHub CLI commands for these tasks, or explicitly select that repository in the connector. Never rely on the CLI default in a fork. Do not open duplicate issues, automatically comment, close issues, submit PRs or enable auto-merge as a side effect of implementation.
- Verify the actual destination before any permitted push with `git remote get-url --push --all origin`. Require a single GitHub URL for exactly `kalstein00/Birchpad`. Inspect URL rewrites, hooks and automation if relevant. If the target is uncertain or a workflow would post upstream, retain the local commit and report the problem. Never force-push or push directly to main during feature work.
- Keep this file fork-local. Any later approved upstream contribution should start from the upstream base and include only the reviewed feature commits. Inspect the full outgoing diff. Exclude this file, local instructions, private data, generated logs and unrelated fork history. Never use bare fork issue numbers in an upstream submission.

## Work queue

Read the requested issues and their comments before coding. The implementation requirements and acceptance checks are in the fork issues. No external instruction file is required.

| Issue | Branch | Scope |
|---|---|---|
| [#1 Background Find All](https://github.com/kalstein00/Birchpad/issues/1) | `feat/background-find-all` | Stream ordered results and preserve interaction while searching. Keep existing matching semantics. |
| [#2 Result scrollbars](https://github.com/kalstein00/Birchpad/issues/2) | `feat/search-results-scrollbars` | Add draggable scrollbars for wrapped and unwrapped virtual lists. |
| [#3 Large-log performance](https://github.com/kalstein00/Birchpad/issues/3) | `perf/parallel-document-find-all` | Accelerate a single document while preserving #1 results and validating with #2. |

1. Check `git status --short --branch`, `git remote -v`, `git worktree list` and existing branches. Preserve user changes. Record the baseline commit. Read CONTRIBUTING.md, relevant ADRs, pinned toolchain, CI and any applicable nested instructions.
2. When asked for all three, work in issue order. Reuse existing work. Start #1 and #2 independently from the fork's default branch. Base #3 on the verified #1 commit or its merged version. Keep separate focused commits. Verify #1 and #2 independently and test their combined behavior with #3 in a temporary local integration worktree.
3. For implementation of #1 and #2, push only the corresponding feature branches to the verified fork after validation unless the user requests local-only work. Use explicit head and destination refs. Keep #3 local until separately requested. Save any review descriptions as local Markdown outside the repository. Never treat a local draft as permission to create a GitHub Draft PR.

## Engineering and validation

- Follow repository architecture, localization, version and clean-room rules. Keep core independent of UI and text positions in UTF-8 byte offsets. Preserve unsaved document content. Reuse existing components and dependencies where possible.
- Use public manuals, observed behavior and independently written code. Do not read or adapt implementation sources of klogg, Notepad++, Scintilla, Lexilla, their plugins or other GPL/MPL editors for these features.
- Add deterministic regression tests under each crate's tests directory. Avoid sleeps for ordering assertions. Check both correctness and responsiveness. Keep synthetic fixtures reproducible and out of Git when large. Never publish workplace logs, local paths containing personal data, credentials or private screenshots.
- Use Windows x64 release builds for performance and interaction testing. Record CPU, RAM, toolchain, base and head SHAs, search options, dataset size, match and row counts. Measure first paint and total completion separately. Distinguish worker delivery from screen paint and cached from uncached performance.
- Check current CI and run applicable commands below. If nextest is unavailable, use `cargo test --workspace`. Identify pre-existing failures, report blockers accurately and continue independent checks.

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets
cargo nextest run --workspace
cargo test -p birchpad --features e2e --test e2e
cargo build --release -p birchpad
cargo run -p birchpad-release-tool -- crate-versions
git diff --check
```

Inspect the final diff against each recorded base, including committed changes. Report issue links, branch and commit IDs, actual push destinations, tested executable path, measurements, unverified cases and remaining risks. State whether any upstream writes occurred.
