# How to add a new free indicator

## Checklist

1. Copy an existing folder as a template:
   ```
   cp -r indicators/aurora-alpha indicators/<new-name>
   ```
2. Rename the `.pine` file to `<new-name>.pine` and update:
   - `title` / `shorttitle` in `indicator()`
   - The MPL-2.0 header (author, Telegram, contact, version, date)
   - The copyright / disclaimer block, if your indicators carry one
3. Rewrite the folder `README.md`:
   - What it does, in one paragraph (English first)
   - Markets / timeframes it is designed for
   - Inputs table (name, default, what it does)
   - How to install + a screenshot (put the image in the folder, link it relatively)
4. Reset `CHANGELOG.md` to a single entry:
   ```
   ## v1.0.0 — YYYY-MM-DD
   - Initial public release.
   ```
5. Add one row to the root `README.md` indicators table.
6. Commit, then tag it:
   ```
   git tag <new-name>-v1.0.0
   git push origin <new-name>-v1.0.0
   ```
7. Create a GitHub Release from that tag and attach the `.pine` file.

## When to split it out into its own repo

Split only if one indicator outgrows the rest — e.g. it becomes the flagship, needs its own release cadence, its own collaborators, or a different license. Until then, keep it in this repo so stars and traffic stay in one place.
