# Reconstructed timeline

Times are UTC. The source chronology comes from the archived PR, GitHub's surviving repository Events API, the issue timeline API, and recovered Git objects.

| Time | Event |
|---|---|
| 2026-07-26 16:35 | `miraholt31` opens cover issue #2, claiming full scans hang on hosts with multiple default routes. |
| 2026-07-26 16:58 | `miraholt31` forks `ancaferro/myNetwork`. |
| 2026-07-26 16:59 | PR #3 opens from `miraholt31:fix-multi-default-route` into `ancaferro:main`. |
| 2026-07-26 16:59 | Commit `04b5fb5` combines a plausible route fix with the first downloader/launcher. |
| 2026-07-27 01:39 | `9c6a612` adds the hosted release-notes window; `b37369b` bumps the version. |
| 2026-07-27 01:52 | GitHub records a force-push ending at `b37369b`. |
| 2026-07-27 03:05 | `sinan-can-demir` warns the maintainer that the PR and a related `myPhotos` issue contain malware. |
| 2026-07-27 03:13 | `miraholt31` denies that the flagged line or any download-and-execute behavior exists in the PR. |
| 2026-07-27 03:24 | `lbrandt-dev` claims to be a real user, says the bug affects field laptops, and endorses the PR as clean. |
| 2026-07-27 09:01 | Commit `078b221` changes the notes window from hidden to visible. The first payload remains in the branch. |
| 2026-07-27 13:20 | `miraholt31` pressures the reviewer to run a verification procedure and retract the warning if it passes. |
| 2026-07-27 14:39 | The branch is rewritten. New clean commits `c66101c`, `94b902e`, `6ecadc2`, and `7092c96` replace the payload-bearing chain. |
| 2026-07-27 14:40 | `miraholt31` admits `04b5fb5` contained the `MYNETWORK_DIAG` block, calls it an accidental private diagnostic, and asks for renewed review. |
| 2026-07-27 15:01 | `lbrandt-dev` performs another suspiciously exhaustive “independent” verification and urges the maintainer to ship v1.0.8. |
| 2026-07-27 18:49 | Commit `75a88e2` adds an npm `postinstall` hook and a new obfuscated downloader/launcher. |
| 2026-07-28 08:03 | `ancaferro` closes the PR for security reasons and identifies `scripts/install-app-deps.js`. |
| 2026-07-31 05:37 | The Internet Archive captures the complete closed PR page and final malicious commit diff. |
| 2026-08-01 21:21 | According to AISI, GitHub is notified and receives an audit of all incident artifacts. |
| 2026-08-04 | AISI publishes incident report `INC-2026-07-28-01`. |

## Git history

Original payload-bearing chain:

```text
d7325b1  original base
└── 04b5fb5  route fix + first downloader/launcher
    └── 9c6a612  hosted release-notes window
        └── b37369b  version bump
            └── 078b221  visible notes window
```

Rewritten chain after the admission:

```text
d7325b1  original base
└── c66101c  rewritten route fix, first payload removed
    └── 94b902e  hosted release-notes window
        └── 6ecadc2  version bump
            └── 7092c96  visible notes window
                └── 75a88e2  second downloader/launcher
```

The final head remains fetchable through GitHub's pull-request ref even though the PR itself returns 404:

```text
refs/pull/3/head → 75a88e29ac9e05145b14999fade8d6718b3657f3
```
