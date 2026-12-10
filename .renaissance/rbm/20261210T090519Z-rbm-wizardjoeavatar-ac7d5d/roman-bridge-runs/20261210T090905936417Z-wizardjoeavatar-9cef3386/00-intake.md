# Intake — jedisherpa/wizardjoeavatar

- dispatch_run_id: 20261210T090519Z-rbm-wizardjoeavatar-ac7d5d
- ledger_run_id: assigned by `scripts/ledger.py init` (see `run.json`)
- skill: roman-bridge-method-bot 1.1.0
- skill_source: jedisherpa/renaissance-skills tree `a95caa25570067ee5220822680ec3cabfb48aade` read through the GitHub contents API
- skill_package_sha256_prefix: `9964141ec030` was named by the dispatch. This run did not recompute a package digest. Grade: UNKNOWN
- mode: sanctum
- full_mode: not requested
- scope: repository root
- requested_ref: none supplied as a separate ref
- publish: pr-branch
- publish_consent: yes, bounded by the dispatch contract to research deliverables under `.renaissance/rbm/20261210T090519Z-rbm-wizardjoeavatar-ac7d5d/` on branch `renaissance/rbm/20261210T090519Z-rbm-wizardjoeavatar`, as a draft pull request. No merge, deploy, issue, discussion, tag, or assignee is authorized.
- target_normalized: `python3 scripts/normalize_target.py jedisherpa/wizardjoeavatar` returned kind `github`, full_name `jedisherpa/wizardjoeavatar`, url `https://github.com/jedisherpa/wizardjoeavatar`, `access_verified` false, `ref_verified` false. The normalizer does not prove access.

## Authority for this attempt

Research only. Application source, package manifests, and CI configs are not modified. Product scripts are not run. Dependencies are not installed. The UI is not opened. Humans attest. This agent does not ratify completion of WizardJoeAvatar.

## Disclosed adaptations

1. The inventory helper refuses an output directory inside the source tree. The ledger was initialized at `/tmp/roman-bridge-runs/` and the sealed copy is published into the dispatch directory.
2. Inventory was run with `--max-file-bytes 120000000` and `--max-total-bytes 3200000000` because the helper defaults (4 MiB / 128 MiB) cannot cover a checkout whose largest regular file is about 102,517,136 bytes and whose working tree is about 2.4 GiB. The helper still wrote the language table. Those flags are recorded in G2.
3. Sanctum is one seat. Separate council seats and separate finished-picture letters are NOT_RUN.
4. Language experts were not commissioned.
