# Fork changes

This repository is a customized fork of
[engrshoaibh/owasp-security-audit-skill](https://github.com/engrshoaibh/owasp-security-audit-skill)
(Apache License 2.0; upstream copyright in `LICENSE` and `NOTICE`, both unchanged).
Everything not listed here is upstream content, unmodified.

## Skill (`SKILL.md`)

- Frontmatter skill name renamed from `owasp-security-audit` to `owasp-audit`.
- Fork note added at the top of the document.
- New "House rules" section: findings and audit states in plain words; no em dashes in report text that
  may be posted publicly; SARIF output (`--format sarif --fail-on high`) as the machine-readable format
  for CI gating, with Markdown as the human register.
- New "Owner stack archetypes" scoping table in Step 1, covering the project shapes this fork is used on:
  Python CLI/library (pickle-sentry style), Go CLI (Terraformer/K67 style), FastAPI services, Next.js PWAs,
  and GitHub Actions workflows, each with the references to load first and the risks to weight.

## Scanner (`scripts/loophole_scanner.py`)

- `SCANNER_VERSION` bumped from `2.0.0` to `2.1.0-fork.1`. Rule count goes from 42 to 45.
- Three new rules, all CWE-502, all restricted to `.py` files, each shipped with a positive and a negative
  case in `tests/test_loophole_scanner.py`:
  - **DESER-02** (High, medium confidence): `marshal.load` / `marshal.loads`. marshal has no safety or
    integrity guarantees and crafted input can crash or corrupt the interpreter.
  - **DESER-03** (Medium, medium confidence): `shelve.open`. shelve is pickle-backed, so a crafted shelf
    database executes code when values are read.
  - **DESER-04** (High, medium confidence): `numpy.load` / `np.load` without `allow_pickle=False` in the
    call. Pickled arrays execute code on load.
- Verified before adding: `marshal`, `shelve` and `allow_pickle` had no coverage upstream. `eval(`,
  `os.system` and `subprocess shell=True` were already covered (INJ-02, INJ-03) and were not duplicated.

## Packaging

- `.claude-plugin/plugin.json`: plugin renamed to `owasp-audit`, version `0.2.0`, author, homepage and
  repository pointed at this fork; description notes the upstream origin.
- `.claude-plugin/marketplace.json`: marketplace renamed to `owasp-audit-skill`, owner set to this fork,
  plugin entry renamed to `owasp-audit`.
- `README.md`: fork header prepended (what this is, upstream attribution and link, what changed, and a
  "Call it from your agents" section). Upstream README content below the header is unchanged.
- `.github/workflows/` files (ci, fuzz, release, scorecard) are kept in this working copy but were not
  part of the initial snapshot push to GitHub, because the GitHub App token used for snapshot pushes
  returns 403 on workflow files. They can be added through the GitHub web editor.
