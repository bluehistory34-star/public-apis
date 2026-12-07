# Token-saving rules

`README.md` is ~3200 lines (~2700 APIs). NEVER read it whole.

- Find a category's start line with: `grep -n '^### ' README.md`
- Read only that section: `sed -n 'START,ENDp' README.md` (END = next category's start - 1)
- Search by keyword: `grep -in 'keyword' README.md` (prefer `| head -20`)
- Filter by columns: rows are `| [Name](url) | Description | Auth | HTTPS | CORS |`
  - no key + HTTPS: `grep -E '\| No \| Yes \|' README.md`
- Do not open `scripts/` unless the task is about validation. Format rules live in CONTRIBUTING.md; read only when adding an entry.
- Adding an entry: insert one table row alphabetically inside the right `###` section, same column format. Do not rewrite or reformat the file.
- Keep replies short. No file recaps, no listing results already shown.
