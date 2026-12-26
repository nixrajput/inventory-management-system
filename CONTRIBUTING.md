# Contributing to Inventory Management System

Thanks for your interest in Inventory Management System. Please follow the [Code of Conduct](https://github.com/nixrajput/.github/blob/main/CODE_OF_CONDUCT.md).

## Set up

```bash
git clone https://github.com/nixrajput/inventory-management-system.git
cd inventory-management-system
git config commit.template .gitmessage
```

The [README](README.md#run) describes Python, the packages and the database.

## The checks

```bash
python -m py_compile main.py
grep -E '^(import|from) ' main.py | python -
```

The second command runs only the imports. It fails if a package is not in `requirements.txt`. CI runs both with Python 3.10. It also scans the history for secrets and the packages for known vulnerabilities. The repo has no tests, so try the screens that you changed.

## Workflow

1. Create a branch from `master` with a descriptive name, such as `fix/empty-input`.
2. Change only what the PR is about.
3. If users see the change, update the README in the same PR.
4. Open the PR. Its title becomes the commit message, so write it as a Conventional Commit: `fix: handle empty input`.

## Report a problem

Bugs and ideas go to [Issues](https://github.com/nixrajput/inventory-management-system/issues). Never report a vulnerability in a public issue. Follow the [security policy](https://github.com/nixrajput/.github/blob/main/SECURITY.md) instead.
