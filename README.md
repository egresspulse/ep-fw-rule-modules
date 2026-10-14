# Firewall rule modules

Vendor modules that turn one block decision into one drop rule on one firewall,
through that vendor's own management interface: they create the rule and the
objects it needs, prove the rule is in force, and remove it on request. Each
module is an independent Python package that uses only the standard library at
run time, so it can be read, tested and adopted on its own.

## Modules

| Directory | Vendor and product | State | Latest tag |
|---|---|---|---|
| [`palo_alto_panos/`](palo_alto_panos/README.md) | Palo Alto Networks PAN-OS firewalls (XML and REST API) | Release candidate. On a VM-Series lab firewall running PAN-OS 11.1.15, 32 of 33 acceptance tests passed (2026-10-13); the remaining test was re-specified for a device fact (P12: the firewall drops, never refuses, a connection to a closed port) and runs again before the release tag | `v0.3.0-rc1` |
| [`cisco_fmc/`](cisco_fmc/README.md) | Cisco Secure Firewall Management Center, managing Threat Defense devices (REST API) | Release candidate. Unit and replay tests only; not yet run against a Management Center | `v0.4.0-rc1` |
| planned | Fortinet FortiGate (FortiOS REST API) | Planned | - |
| planned | Check Point (Security Management Server, Management API) | Planned | - |

**Implementations.** The platform runs Rust ports of these modules. Once a
module's Rust port exists, the port is the source of truth for that vendor and
the Python module here is kept as the historical reference it was ported from:
its tests, synthetic recordings and lab suite stay the yardstick the port is
compared against. Until then the Python module is the reference implementation.

## What every module has in common

- **The same calls**: `capabilities`, `authenticate`, `refresh_session`,
  `health_check`, `apply_block_rule`, `remove_block_rule`, `verify_status`,
  `list_managed_rules`, `apply_provider_block`, `remove_provider_block`,
  `activate` and `close`, each returning a result object with a closed set of
  error classes and states; a context object built from a mapping; one hard
  deadline per call.
- **A managed prefix**: every name a module creates begins with it, and a module
  never changes or removes anything without it.
- **No secret leaves the module**: credentials are never logged, returned or put
  in a URL; the tests search every log line and recording for them.
- **Verified vendor facts only**: a value the vendor's documentation or a device
  has not settled lives in the module's `assumptions.py` and in its
  `docs/verification-report.md`, marked as such.
- **Three test levels**: unit tests against a stateful fake of the vendor's
  device, replay tests against synthetic recordings (marked `SYNTHETIC`), and a
  lab acceptance suite (marker `lab`) that runs against a real device and fails,
  never skips, when its settings are missing.

## Layout

```
<vendor>_<product>/          one directory per module, snake_case
  README.md                  what the module does, its interface, its limits
  pyproject.toml             tool configuration (mypy strict, ruff, black, pytest)
  requirements-dev.txt       pinned test and lint tools
  .flake8                    flake8 settings, carried with the module
  src/<vendor>_<product>/    the package; assumptions.py holds unverified facts
  tests/unit/                unit tests (default run)
  tests/recordings/synthetic/  synthetic recordings, replayed by the replay
                             tests (tests/replay/, or tests/unit/test_replay.py)
  tests/acceptance/          lab acceptance suite (marker lab)
  docs/admin-role.md         the least-privilege account the module needs
  docs/integration-notes.md  how the calling platform uses each result
  docs/verification-report.md  each vendor fact: verified, documented or open
requirements-dev.txt         includes the pinned tools of a module
.githooks/pre-commit         the commit hook (ASCII, ignored files)
```

Lab recordings (`tests/recordings/lab/`) are written by the lab suite and are
git-ignored: they never enter this repository.

## Running the gates

Python 3.14. From a module directory:

```
python3 -m venv ../venv && . ../venv/bin/activate
pip install -r requirements-dev.txt
pytest -W error -q
pytest -W error -q --cov --cov-branch --cov-report=term-missing
mypy --strict src
ruff check .
black --check .
flake8
bandit -q -r src --severity-level medium
```

The default run deselects the `lab` marker and has no skipped test. The loopback
TLS tests need the `openssl` command. Each module's README gives the command and
the settings of its lab acceptance suite.

## Adding a module

1. Create `<vendor>_<product>/` with the layout above; the package name equals
   the directory name.
2. Implement the common calls and result objects; keep every unverified vendor
   value in `assumptions.py` and list it in `docs/verification-report.md`.
3. Build the stateful fake of the device first, then the unit tests, the
   synthetic recordings and the replay tests.
4. Write the lab acceptance suite, driven by `<VENDOR>_LAB_*` settings that are
   read from files or the environment and never printed.
5. Pin the test and lint tools at the versions the other modules use (the
   modules' style tests compare them).
6. Add the module to the table above, with its state stated plainly.
7. Gates clean, then a pull request; the first release candidate is tagged after
   the merge.

## Releases and tags

A release is a tag on `main`. From now on each module is tagged on its own, as
`<module>-v<major>.<minor>.<patch>` with `-rc<N>` for a release candidate, for
example `palo_alto_panos-v0.3.0`. A module's final tag requires its lab
acceptance suite to have passed in full on a real device, with the run id and
the device's software version recorded in the release notes.

The first tags were repository-wide and stay as history:

| Tag | Content |
|---|---|
| `v0.2.0` | Palo Alto PAN-OS module, second round |
| `v0.3.0-rc1` | Palo Alto PAN-OS module, rounds three and four |
| `v0.4.0-rc1` | adds the Cisco Management Center module, first round |

## Rules of this repository

- ASCII only in every file.
- No credential, key, certificate or capture from a real device is ever
  committed, and no contract document, review report or lab recording.
- Changes arrive on a branch and a pull request; pull requests are merged by
  squash or rebase only; nothing is pushed straight to `main`.
- Enable the commit hook once per clone: `git config core.hooksPath .githooks`

## Licence

Not chosen yet. Until a licence file is added, all rights are reserved.
