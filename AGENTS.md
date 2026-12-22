# Mozilla VPN Client Kazakh translation review

## Compare and translate

- Edit Kazakh resources in `translation/` in place. Read the English `<source>` text and `<note>` comments in each XLIFF.
- Check `<trans-unit>` IDs and targets across the requested scope, including files untouched by the latest sync. Parse XLIFF 1.2 files with Python's `xml.etree.ElementTree` (or `lxml`). Compare with the upstream English resource if an entry appears to be missing from Pontoon.
- Translate untranslated or source-only `<trans-unit>` entries into Kazakh by setting `<target>...</target>` inside each unit. Preserve `<file>`, `<body>`, `<trans-unit id="...">`, `<source>`, and `<note>` elements and English source order. If a Kazakh file is absent, check the Pontoon catalog and download the resource if listed. Flag any catalog mismatch, failed download, or obsolete resource for review.
- For an existing `<target>`, review changes in English `<source>` meaning and keep terminology consistent with already approved VPN strings. When a sync reverts a reviewed translation, compare the previous wording with the current English entry before restoring it. Leave unrelated translations intact.
- Work in batches of 50 entries, ordered by relative path and then English source order. Count each `<trans-unit>` once.

## Style and verification

- Follow `../translate/data/locales/kk/rules.md` and `../translate/data/locales/kk/glossary.po` where available. Use «Интернет» for “Internet”, «веб» for the Web, «мәселелерді шешу» for general troubleshooting, «адрес» for “address”, «курсор» for “cursor”, and «қол жеткізу» for the verb “access”. Use «өшіру» for “remove” and «сөндіру» for “disable”.
- Preserve IDs, placeholders (such as `%1`, `%2`, `%n`, `{...}`), inline XML/HTML markup, escapes, and significant line breaks. Keep UTF-8 and LF line endings.
- Parse the edited `.xliff` files as valid XML. Verify that `trans-unit` IDs and order match the pre-edit export, no IDs are duplicated, and placeholders are preserved. Run `git diff --check -- translation/`. Report any remaining missing entries and the last entry reviewed when work is incomplete.
