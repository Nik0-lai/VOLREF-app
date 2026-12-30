# VOLREF translations

This folder is for VOLREF interface translations and website translations.

## App interface translations

The app currently supports:

- English (`en`)
- Russian (`ru`)
- Estonian (`et`)

Translation files are JSON key/value files. When contributing:

1. Create a copy of the English file and keep the same keys.
2. Keep placeholders such as `{count}`, `{name}` and `{limit}` unchanged.
3. Do not translate brand names (`VOLREF`, `PRO`).
4. Keep text concise so it fits mobile screens.
5. Open a pull request describing the language and the changes.

## Website translations

The website is planned to support:

- English: `/`
- Russian: `/ru/`
- Estonian: `/et/`

To translate the website, copy the pages into the matching language folder:

- `docs/index.md` → `docs/ru/index.md`, `docs/et/index.md`
- `docs/support/index.md` → `docs/ru/support/index.md`, `docs/et/support/index.md`
- `docs/privacy/index.md` → `docs/ru/privacy/index.md`, `docs/et/privacy/index.md`
- `docs/terms/index.md` → `docs/ru/terms/index.md`, `docs/et/terms/index.md`

Keep the same file structure and update internal links (`../privacy/`, `../support/`) for the language folder.

## Important

Do not add application source code, keystores, `.p8` keys, service account JSON files or any private credentials to this public repository.

Contact: [volref.app@gmail.com](mailto:volref.app@gmail.com)
