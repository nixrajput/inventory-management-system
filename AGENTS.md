# AI agent guidelines

## Project

**inventory-management-system**: a desktop app in Python and Tkinter to manage products, brands, orders and invoices in an Oracle database.

This is an old project. Keep it working and safe. Do not modernize or restructure it unless the owner asks.

## Checks

Run these commands with Python 3.10 before you call a change done. CI runs the same ones, a secret scan of the whole history and a vulnerability scan of `requirements.txt`. The repo has no tests, and CI does not start the app.

```bash
pip install -r requirements.txt
python -m py_compile main.py
grep -E '^(import|from) ' main.py | python -
```

## Good to know

- The whole app is in `main.py`. It opens its images and writes its PDFs by relative path, so start it in the project folder.
- `Database()` in `main.py` holds the Oracle connection string. Never commit a real password.
- `cx_Oracle` 8.3.0 is its last release. It has prebuilt packages up to Python 3.10 only, and the build from source fails with current `setuptools`. Its successor is `oracledb`, which needs a change in the code.
- `db_structures/` holds the SQL of the tables and triggers as notes with Python code between them. It is not a script that you can run.

## CI

- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`.
- Set `persist-credentials: false` on each checkout, unless a later step pushes.
- Never use `pull_request_target`.
- When you add a package manager, add an entry to `.github/dependabot.yml`.

## Conventions

- Write Conventional Commits. Use the imperative, at most 50 characters and no trailing period. `.gitmessage` has the format.
- `master` changes only through a squash-merged PR. The PR title becomes the commit message.
- Write one line per paragraph and per list item in Markdown. Never wrap a paragraph at a fixed column.
- Never use an em dash. Use a hyphen or two sentences.
- Write comments that explain why, not what.
