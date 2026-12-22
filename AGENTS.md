# Mozilla VPN Client Kazakh translation review

## Compare and translate

- Edit Kazakh resources in `translation/` in place. Match each resource to the same relative path in `source/` and read the English `<note>` comments.
- Compare `<trans-unit>` `id` attributes across the requested scope, including files untouched by the latest sync. Parse XLIFF 1.2 files with Python's `xml.etree.ElementTree` (or `lxml`).
- Translate untranslated or source-only `<trans-unit>` entries into Kazakh by setting `<target>...</target>` inside each unit. Preserve `<file>`, `<body>`, `<trans-unit id="...">`, `<source>`, and `<note>` elements and English source order. If the entire Kazakh file is absent, check whether the path belongs to the Pontoon catalog and whether the download succeeded before creating the localized file. Flag any catalog mismatch or obsolete resource for review.
- For an existing `<target>`, review changes in English `<source>` meaning and keep terminology consistent with already approved VPN strings. When a sync reverts a reviewed translation, compare the previous wording with the current English entry before restoring it. Leave unrelated translations intact.
- Work in batches of 50 entries, ordered by relative path and then English source order. Count each `<trans-unit>` once.

## Style and verification

- Follow `../translate/data/locales/kk/rules.md` and `../translate/data/locales/kk/glossary.po` where available. Use «Интернет» for “Internet”, «веб» for the Web, «мәселелерді шешу» for general troubleshooting, «адрес» for “address”, «курсор» for “cursor”, and «қол жеткізу» for the verb “access”. Use «өшіру» for “remove” and «сөндіру» for “disable”.
- Preserve IDs, placeholders (such as `%1`, `%2`, `%n`, `{...}`), inline XML/HTML markup, escapes, and significant line breaks. Keep UTF-8 and LF line endings.
- Parse the edited `.xliff` files as valid XML and verify `trans-unit` IDs, no duplicate IDs, preserved placeholders, and run `git diff --check -- translation/`. Report any remaining missing entries and the last entry reviewed when work is incomplete.
