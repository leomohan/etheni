# e-Theni Local Article Editor

This is a private local helper. It is **not** intended to be committed to GitHub or deployed to Cloudflare Pages.

## Install

1. Unzip these two files into the root of your local `etheni` repository, beside `index.html`.
2. Confirm the project contains `data/articles.json` and `data/recovery-inventory.csv`.
3. Open Terminal and run:

   ```bash
   cd /Documents/Github/etheni
   python3 build.py
   ```

4. Open <http://127.0.0.1:8765> in your browser.
5. Select an article, paste its complete text, check the title/byline/source URL and recovery status, then click **Save to project files**.

## What it updates

- `data/articles.json`: the selected record's text, title, author, category, source URL, status and optional recovery note.
- `data/recovery-inventory.csv`: matching source row, using the source URL. If no matching row exists, it adds one.

The editor does not create article HTML pages; the existing site reads from `articles.json`.

## Backups and safety

Before every save, the tool copies the current JSON and CSV to:

`~/.etheni-editor-backups/etheni/`

The local server binds only to `127.0.0.1`, so it is not exposed to your network. Stop it with Ctrl+C.

Keep `build.py`, `editor.html` and this README outside Git commits. They are workflow utilities, not website files. If they are copied into the repository root, do not run `git add .`; stage only the website files you intend to commit.
