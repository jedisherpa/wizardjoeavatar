# Preflight — jedisherpa/wizardjoeavatar

Retrieval window: 2026-12-10, GitHub connector repository object received before the local git inspection at 2026-12-10T09:08:32Z. A follow-up commit list for the same SHA was read after that inspection, still on 2026-12-10.

## Connector result

Access method: authenticated GitHub connector (`get_repository` and `list_commits` on `jedisherpa/wizardjoeavatar`). This is a metadata read, not a clone.

| Field | Value | Grade |
| --- | --- | --- |
| full_name | jedisherpa/wizardjoeavatar | SUPPORTED |
| visibility | public (`private`: false, `visibility`: public) | SUPPORTED |
| default_branch | main | SUPPORTED |
| license | null | SUPPORTED |
| description | avatar for chatbot | SUPPORTED |
| language field | Python | SUPPORTED |
| created_at | 2026-07-12T18:02:39Z | SUPPORTED |
| pushed_at | 2026-08-09T09:09:59Z | SUPPORTED |
| open_issues_count | 1 | SUPPORTED |
| issue body | not read | UNKNOWN |
| archived / disabled | false / false | SUPPORTED |
| fork | false | SUPPORTED |
| size (GitHub KB field) | 3550174 | SUPPORTED |
| permissions returned | admin, maintain, push, triage, pull | SUPPORTED |

Result: the named repository was readable. No 404. No substitute target.

## Local checkout

Access method: read-only git inspection of the approved workspace checkout. `core.fsmonitor` disabled. No checkout, reset, clean, pull, hook, or test command.

| Field | Value |
| --- | --- |
| path | `/workspace` |
| branch | `renaissance/rbm/20261210T090519Z-rbm-wizardjoeavatar` |
| HEAD | `65b5988e96801cc21e9ca2ae814f7b28f7947d2e` |
| origin/main | `65b5988e96801cc21e9ca2ae814f7b28f7947d2e` |
| subject | kingfisher: lock excitement beak pair |
| author / committer | Paul <paul@CGs-Mac-Studio.local> at 2026-08-02T21:55:12Z |
| porcelain at 2026-12-10T09:08:32Z | empty (clean, no untracked files) |
| upstream of the feature branch | none at inspection time |

The connector commit list, started at that SHA, returned the same SHA first, with the same subject and author date. Grade for commit identity agreement: SUPPORTED.

Remote URLs that contain credentials are not copied here. The remote host and repository name are `github.com/jedisherpa/wizardjoeavatar`.

## What preflight did not do

Product tests, servers, browsers, and dependency installs: NOT_RUN. The open issue was counted and not read.
