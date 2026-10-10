# Firewall rule modules

Vendor plug-in modules that create, verify and remove firewall drop rules
through each vendor's own management interface. One independent Python module
per vendor, standard library only at run time.

| Module | Vendor | State |
|---|---|---|
| `palo_alto_panos/` | Palo Alto Networks PAN-OS | Built without a lab firewall. No request has reached a PAN-OS device yet: unverified vendor facts are isolated in `src/palo_alto_panos/assumptions.py`, the recordings under `tests/recordings/synthetic/` are synthetic, and the integration tests are skipped without a lab |

## Layout of a module

```
<module>/
  README.md        what the module does, its interface, its limits
  pyproject.toml   tool configuration
  src/             the module
  tests/           unit, replay and integration tests, recordings
  docs/            the administrator role it needs, what is still unverified
```

## Running the gates

Python 3.14. From a module directory:

```
python3 -m venv ../venv && . ../venv/bin/activate
pip install -r ../requirements-dev.txt
pytest -W error -q
pytest -W error -q --cov --cov-branch --cov-report=term-missing
mypy --strict src
ruff check .
black --check -l 88 .
flake8 src tests
bandit -r src --severity-level medium
```

The TLS tests build their test certificates with the `openssl` command and are
skipped when it is missing; a run without it has not tested certificate
verification.

## Rules of this repository

- ASCII only in every file.
- No credential, key, certificate or capture from a real device is ever
  committed.
- Changes arrive on a branch and a pull request; nothing is pushed straight to
  the default branch.
- Enable the commit hook once per clone: `git config core.hooksPath .githooks`

## Licence

Not chosen yet. Until a licence file is added, all rights are reserved.
