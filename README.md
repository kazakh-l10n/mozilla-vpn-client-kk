# Mozilla VPN Client Kazakh translation review

`translation/` holds the Kazakh XLIFF 1.2 resource files exported by Pontoon for Mozilla VPN Client (`kk/mozilla-vpn-client`). `source/` holds matching English files from Mozilla’s `mozilla-vpn-client-l10n` main branch (`en/`). Each directory preserves the Pontoon resource paths.

## Sync from Pontoon

Run from this directory with Python 3.10 or later (for example `%USERPROFILE%\venv-po\Scripts\python.exe`). Downloads are public. Install the upload dependency with `python -m pip install -r requirements.txt`.

```powershell
git status --short -- source translation
python download.py --sync
git diff --stat -- source translation
```

Preserve local work before syncing because changed downloads replace local copies. `--sync` fetches every resource listed for Kazakh Mozilla VPN Client and its matching English source. It leaves byte-identical files untouched and reports obsolete files without deleting them. Check for failed downloads before committing the sync as the baseline for the next review.

Pass a resource path to sync just that file, or use `--no-source` to refresh only the Kazakh tree. Running `python download.py` without a mode fills in missing files.

## Review new and changed messages

1. Compare corresponding paths and `<trans-unit>` IDs in `source/` and `translation/`. Check the whole scope under review, since an English entry can be missing or untranslated in a file that did not change in the latest sync.
2. Translate each untranslated or missing `<trans-unit>` into Kazakh and place it inside `<target>...</target>` in English source order. Review entries whose English wording changed, and use Git history to check any reviewed wording that the sync replaced.
3. Follow the Kazakh style guide, glossary, and batch workflow in [AGENTS.md](AGENTS.md). Check the edited files for valid XML/XLIFF syntax, matching IDs, no duplicates, and preserved placeholders and markup. Run `git diff --check -- translation/`.
4. Commit the reviewed Kazakh changes separately from the sync. Use that review commit or the affected resource paths when uploading.

`python download.py --list` shows counts of unreviewed suggestions and remaining untranslated strings in Pontoon. Use the Unreviewed filter to review them in the editor. [Pontoon’s Kazakh Mozilla VPN Client editor](https://pontoon.mozilla.org/kk/mozilla-vpn-client/)

## Upload reviewed translations

Run in the terminal where `PONTOON_PAT` is set. Pass one or more resource paths to upload the current working-tree copies. To select files added or modified anywhere under `translation/` since the sync, use `--base` with the sync commit. Add new files to Git so the comparison can see them.

```cmd
python upload.py extras.xliff --dry-run
python upload.py extras.xliff
python upload.py --base BASE_REV --dry-run
python upload.py --base BASE_REV
```

Use `--commit REV` to select translation files added or modified by one commit and upload the versions stored in that commit. Merge commits are compared with their first parent. Include resource paths to upload only those files from the selected commit.

```cmd
python upload.py --commit REV --dry-run
python upload.py --commit REV
```

The script uploads the complete contents of each selected file. Pontoon requires translator rights and either replaces the current approved translation or approves a matching suggestion. This includes entries that changed in Pontoon after the local export. Each response reports updated entries, unchanged entries, and unknown keys. If Pontoon reports an unknown key, check the resource path and key against the current Pontoon resource before retrying.

The script appends one JSON record per upload attempt to `pontoon-upload.jsonl`, including the resource, UTC timestamp, HTTP status, and Pontoon's JSON response when available. For failed uploads or unexpected responses, it also shows and logs up to 4,096 characters of the response body, the content type, and any request IDs it receives. Git ignores the log, and dry runs leave it alone.

If an upload stops, find the failed resource in the terminal output or the log. Reuse the same selection with `--resume-from` to retry that file and continue through the remaining files.

```cmd
python upload.py --base BASE_REV --resume-from mozillavpn.xliff
```

[REST API and authentication](https://pontoon.mozilla.org/docs/dev/api/) · [Downloading translations](https://pontoon.mozilla.org/docs/localizer/translate/) · [Mozilla’s VPN Client English reference](https://github.com/mozilla-l10n/mozilla-vpn-client-l10n)
