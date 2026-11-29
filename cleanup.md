## Cleanup passes

1. A cleanup pass tidies work that has already landed so it reads as if the repo's original careful author wrote it, and it is neither a bug hunt nor a restyle.
2. Its default scope is every commit since the newest commit whose subject starts with "Cleanup of"; state that range (first and last commit, counts of commits, files and lines, and the topics it holds) before reading anything, and never narrow it on your own.
3. Split the range into topics by feature, not by folder, and clean, check and commit each topic on its own so a pass stopped halfway still lands what it finished.
4. Every change preserves behavior: what the user sees and what an API returns stay the same, and anything that would change them goes in the report as a proposal.
5. Within that limit be bold, because deleting dead code, merging duplicate implementations, splitting an overgrown module or moving a concern to its owner preserves behavior however many lines it moves.
6. Settle "maybe still used" with evidence: grep the name across the whole repo and use `git log -S'<name>'` to see when its last caller went, then delete it if dead, or propose it along with what the search found.
7. Expect to restructure: read the end state as one design and rebuild what the incremental steps bent, such as a file past ~1,000 lines, a function past ~100, a module with a second job, an adapter between two shapes of one record, or a repeated per-case switch that one table would replace.
8. Expect to delete: find what the new work superseded (the old component, its styles, endpoint, settings, tests and doc sections), including in files the diff never touched.
9. Remove compatibility shims, fallbacks and settled flags unless something still needs them, such as a released client or stored data that was never migrated, and then leave a comment naming that reason.
10. Make new code conform to the repo's existing controls, classes, helpers and design tokens instead of inventing new ones, and never restyle the old parts to match the new.
11. Replace hard-coded colours, sizes, durations and repeated magic numbers with tokens or one named constant, and delete CSS, state, props and handlers that nothing uses.
12. Cut over-engineering: abstractions with one caller, options nothing sets, defensive branches for impossible states, speculative utilities, unmeasured caching, and wrapper layers that exist only so code "could" be swapped.
13. For each test, ask which plausible bug would make it fail, and delete tests that cannot fail, mirror the implementation, or only detect change (exact wording, CSS values, whole snapshots).
14. Merge near-identical tests into parametrized ones, move pure logic out of browser tests into unit tests, and always keep regression tests and every behavior's last test.
15. Rewrite changed docs as plain reference prose by cutting praise adjectives, process narration ("now", "previously", "no longer"), throat-clearing, hedges and sentences over ~25 words.
16. Check that the docs are still true: every name they mention exists, every new endpoint, setting or file is documented, and sections about replaced implementations are deleted.
17. Collect findings first, then apply them in this order: delete superseded and dead code, prune tests, restructure and dedupe, simplify, replace raw values, conform the UI, rewrite the docs.
18. Edit only the files the scoped commits touched, the files holding what they superseded, and shared files a fix must reach, and leave any file that was dirty before the pass began alone.
19. When a topic's affected tests, lint and doc-link checks pass, commit it by explicit path under "Cleanup of <topic>: <what changed>" (asking for a cleanup counts as asking for these commits), and never use `git add -A`, `commit -a`, stash, amend or push.
20. Finish by removing worktrees and branches that are merged and clean, asking about any that have uncommitted or unmerged work, and reporting the scope, the changes applied, the tests pruned, the proposals, unfinished work (TODOs, stubs, debug prints, half-built pairs) as next tasks, and the verification results.