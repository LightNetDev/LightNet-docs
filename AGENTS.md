# Repository instructions

Starlight/Astro documentation site. Pages live in `src/content/docs/` and are all `.mdx`.

Before editing or reviewing a page, read `style-guide.md`; its "Writing for the reader" section covers how to write for each audience.

## Audiences

- **Ministry Documentation** is every page in `src/content/docs/ministry/`. **Developer Documentation** is every other page.
- Developer Documentation is for Site Administrators: the software developers who set up and run a LightNet site.
- Ministry Documentation is for ministries, who make project decisions and approve purchases, and for content administrators, who upload content through the Administration UI and aren't expected to be developers.

## Tasks

- When reviewing terminology, skip pages with `draft: true` unless asked otherwise.
- Spelling is checked by CSpell in CI only. For a legitimate project term, add its lowercase spelling to `words` in `cspell.json` instead of disabling the check.
