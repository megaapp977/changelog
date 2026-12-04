# MEGA Changelog rules

This repository publishes the public MEGA changelog at https://megaapp977.github.io/changelog/ in Spanish (`es`), Portuguese (`pt`) and English (`en`). Every MEGA release gets one entry, written for customers in the style of the Chatwoot changelog: a short story of what changed and why it matters, with real screenshots.

## When

Publish the entry for every MEGA release (`megaapp977/mega` GitHub release `vX.Y.Z`), on the same day the release is published. Patch releases with only internal changes (CI, chores, refactors) do not get an entry.

## Source of the content

1. Read the release notes: `gh release view vX.Y.Z -R megaapp977/mega`.
2. Read the PRs listed there to understand what each change does for the user.
3. Group the changes:
   - **Highlights**: 1 to 3 features or improvements a customer would notice. Each one gets its own section and a screenshot.
   - **Other updates and fixes**: the rest of the customer-visible changes, one short line each.
   - **Leave out**: `ci`, `chore`, refactors, test-only changes, dependency bumps and anything a customer cannot see.

## Files

Write the same entry in the three languages, with the same file name, `ref` and `version`:

- `es/_posts/YYYY-MM-DD-vX-Y-Z.md`
- `pt/_posts/YYYY-MM-DD-vX-Y-Z.md`
- `en/_posts/YYYY-MM-DD-vX-Y-Z.md`

Start from `_templates/release.md`. `YYYY-MM-DD` is the release date.

Front matter:

| Key | Value |
|---|---|
| `title` | One headline naming the main highlights, e.g. "Twilio calls and the MEGA Voice Engine" |
| `ref` | `vX-Y-Z`, identical in the three languages (links the translations) |
| `version` | `vX.Y.Z`, as in the GitHub release |
| `tags` | Any of `new`, `improvement`, `fix` that apply to the entry |

## Body structure

1. **Intro**: one paragraph (2 to 3 sentences) summarizing what the release brings and who benefits.
2. **One `###` section per highlight**: what it is, how to use it (where to find it in the app) and what problem it solves. 1 or 2 short paragraphs, then the screenshot.
3. **`### Other updates and fixes`** (`Otras mejoras y correcciones` / `Outras melhorias e correções`): a bullet list, one line per change, written as the user-visible result.

## Screenshots

- Every highlight section has at least one capture of the real running app: a GIF when the highlight is a flow of several steps, a PNG when one still view explains it. Never mockups or generated images.
- Capture with demo data only: no real customer names, phone numbers, emails, tokens or internal URLs.
- Desktop at 1440 px wide, light mode, cropped to the relevant area. PNG under 500 KB; GIF about 10 to 15 seconds, 12 fps, at most 960 px wide and under 2 MB.
- Save them in `assets/releases/vX.Y.Z/` with descriptive names (`voice-engine-ivr.png`). Capture once, with the app in Spanish, and share the same files in the three languages: only the entry text is translated.
- Reference them with alt text in the entry language:
  `![Alt text]({{ '/assets/releases/vX.Y.Z/name.png' | relative_url }})`

## Writing rules

- Write for customers: benefits and how to use it, not implementation details.
- Plain, neutral language in each locale (`es` neutral Spanish, `pt` Brazilian Portuguese, `en` US English). Translate meaning, not word by word.
- Never mention PR numbers, commit hashes, branch names, internal tool names, upstream Chatwoot, customers or secrets.
- Use the public product names customers see, never internal code names: the AI assistant module is **Major** (internally Captain), so write "Major" for its assistants, scenarios and settings.
- Security fixes are described generically ("improved access control for inbox settings"), without explaining how to exploit them.
- Do not announce anything that is not in a published release.

## Before publishing

1. Preview locally (see `README.md`) and check the three languages, desktop and mobile, light and dark.
2. Check that the language switcher on the entry opens the same release in the other languages.
3. Commit as `docs(changelog): vX.Y.Z` and push to `main`. GitHub Pages publishes it in one or two minutes.
