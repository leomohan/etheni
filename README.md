# e-Theni Local Content Editor

A private local helper for editing existing e-Theni entries and adding new writing to the correct website section. It is **not** part of the public website and must not be committed or deployed.

## Install and run

1. Extract `build.py`, `editor.html`, and this README into the root of your local `etheni` repository, beside `index.html`.
2. Confirm that `data/articles.json` exists.
3. In Terminal, run:

   ```bash
   cd /Documents/Github/etheni
   python3 build.py
   ```

4. Open <http://127.0.0.1:8765> in your browser.

## Add a new article

1. Select **+ புதிய படைப்பு**.
2. Enter the title, author, section, and full text. Source URL and private editor note are optional.
3. Click **புதிய படைப்பைச் சேர்க்கவும்**.

The editor adds a new record to `data/articles.json` with its chosen category. It will appear automatically in that section of the website after the updated catalogue is deployed. New writing is not added to the historical recovery inventory.

## Edit an existing article

Choose **இருப்பதைத் திருத்து**, select an entry, make changes, and save. For historical entries with a matching source URL, the editor also updates the matching row in `data/recovery-inventory.csv`.

## Backups and safety

Before saving, timestamped backups are written outside the repository to:

`~/.etheni-editor-backups/etheni/`

The server binds only to `127.0.0.1` and is not exposed to your network. Stop it with Ctrl+C. Keep these three utility files out of Git commits. Stage only the website files you intend to publish.
