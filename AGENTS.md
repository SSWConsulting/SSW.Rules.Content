# SSW.Rules.Content agent guide

## Repository

This is a content-only repository. Rules and categories are MDX consumed by the separate [SSW.Rules engine](https://github.com/SSWConsulting/SSW.Rules); there is no root build or test command.

* Rules: `public/uploads/rules/[uri]/rule.mdx`
* Images: beside the rule that uses them
* Top categories: `categories/[top-category]/index.mdx`
* Categories: `categories/[top-category]/[category].mdx`
* Validation utilities: `scripts/`

Use the current schemas and scripts as the source of truth. Before introducing unfamiliar MDX, inspect a recent working rule that uses the same component.

## Claude Code plugins

This section applies to Claude Code only. The shared `.claude/settings.json` adds the `ssw` marketplace ([SSW.AISkills](https://github.com/SSWConsulting/SSW.AISkills)) and enables 2 plugins in this repository:

* `ssw-content` - `/ssw-content:write-ssw-rule` drafts or reviews a rule in the SSW voice and house style
* `ssw-design` - the `image-branding` skill applies SSW colours and checks to rule illustrations

The settings turn the plugins on, but don't download them. Once per clone, trust the folder in Claude Code, then run:

```bash
claude plugin install ssw-content@ssw --scope project
claude plugin install ssw-design@ssw --scope project
```

Then run `/reload-plugins`. SSW.AISkills is private. If the marketplace can't be cloned, run `gh auth login` and `gh auth setup-git`.

`.claude/settings.local.json` is personal and isn't tracked. Use it for your own permissions, or set a plugin to `false` there to turn it off on your machine only.

## Writing rules

* The rule folder name must exactly match its `uri`.
* Titles are questions. Start content headings at `##`; the page title supplies the only H1.
* Start with the pain or context, then add exactly one `<endIntro />` before the main content.
* Use present tense, active voice, and an objective, company-agnostic perspective.
* Explain why the practice matters. Link to product documentation for implementation details that will become stale.
* Prefer concrete good/bad examples when they materially clarify the advice. Every image or example box needs a descriptive `figure`.
* Use asterisks for unordered lists and specify a language on fenced code blocks.
* Bold markdown must not contain whitespace immediately inside the `**` markers - the space leaks out as a literal `**` when rendered (a common Tina editing mistake). Write `**Note:**`, not `** Note: **`. `❌ ** Note: **` → `✅ **Note:**`. The `check-malformed-bold` validator enforces this.
* Link to another rule as `[descriptive title](/[uri])`.
* SSW URLs must use `https://www.ssw.com.au/...`; the URL linter flags the bare domain.
* Put images in the rule folder, use descriptive kebab-case names and lowercase extensions, and embed them with `<imageEmbed>` rather than Markdown image syntax.

Categories contain descriptive body content only and do not use `<endIntro />`.

## Rule frontmatter

For a new rule, copy [the rule template](template/rule.mdx) and replace every placeholder. The frontmatter validator requires non-empty `title`, `guid`, `uri`, `seoDescription`, and `authors`; new rules also follow the repository convention shown here:

```yaml
---
type: rule
title: Do you use a question for every rule title?
seoDescription: Explain the rule in a concise, search-friendly sentence.
guid: 00000000-0000-0000-0000-000000000000
uri: use-question-rule-titles
created: 2026-01-01T00:00:00.000Z
authors:
  - title: Person Name
    url: https://www.ssw.com.au/people/person-name
related: []
categories:
  - category: categories/communication/rules-to-better-technical-documentation.mdx
archivedreason: null
isArchived: false
---
```

* Generate a real UUID and use a real ISO 8601 creation timestamp.
* `related` entries, when present, are objects containing the full repository path:

  ```yaml
  related:
    - rule: public/uploads/rules/related-rule/rule.mdx
  ```

* `categories` entries contain full `categories/.../*.mdx` paths.
* Omit optional fields that have no value. Do not invent or manually change `createdBy*` or `lastUpdated*` fields.

## MDX components

Before adding or modifying custom MDX, read [the SSW Rules custom MDX reference](template/custom-mdx.md). Copy the structure of a recent working example and preserve the exact prop names.

* `<boxEmbed>`: `style`, rich-text `body`, `figurePrefix`, and `figure`. Supported styles are `greybox`, `info`, `warning`, `tips`, `highlight`, `china`, `codeauditor`, `yakshaver`, and `todo`.
* `<imageEmbed>`: `src`, descriptive `alt`, `size` (`small`, `medium`, or `large`), `showBorder`, `figurePrefix`, and `figure`.
* `<emailEmbed>`: `from`, `to`, optional `cc`/`bcc`, `subject`, `shouldDisplayBody`, rich-text `body`, `figurePrefix`, and `figure`.
* `<youtubeEmbed>`: `url` accepts a YouTube URL or video ID; `description` should contain the video title and duration.
* Figure prefixes are `bad`, `ok`, `good`, and `none`.

Wrap rich component content in `body={<> ... </>}`. Avoid raw `{...}` in prose because MDX treats it as an expression.

## Archiving

When archiving a rule:

* Set `isArchived: true`.
* Add a concise `archivedreason`.
* If the guidance moved or is covered elsewhere, link to the active rule using a Markdown link whose target is `/rules/[uri]`.
* Remove links from active rules back to the archived rule.

```yaml
isArchived: true
archivedreason: Merged into [Do you know how to decide what to test?](/rules/how-to-decide-what-to-test)
```

Archive reasons use `/rules/[uri]`, unlike links in rule bodies. Do not put an absolute `https://www.ssw.com.au/rules/...` URL inside an archive-reason Markdown link: one rule-list rendering path can linkify the absolute URL twice.

## Renaming a rule

A rule's URL is its `uri`. TinaCMS locks `uri` on existing rules, so a rename is a git change. Keep the `guid` unchanged.

1. Move the folder: `git mv public/uploads/rules/[old-uri] public/uploads/rules/[new-uri]`.
2. Set `uri: [new-uri]` and add `[old-uri]` under `redirects`, keeping any existing entries.
3. Replace every other reference to `[old-uri]`: category `index` entries, other rules' `related` paths, `/uploads/rules/[old-uri]/` image paths, and `/[old-uri]` rule links.
4. The rename is complete when `git grep -n "[old-uri]"` matches only the new `redirects` entry. Then run the Validation commands for moved rules.
5. In the pull request description, state that the redirect starts working only after the next SSW.Rules production deploy (daily at 06:00 UTC); until then the old URL serves the old page. Anyone with write access can deploy sooner with `gh workflow run scheduled-production-deploy.yml -R SSWConsulting/SSW.Rules`.

The human walkthrough is the [How to Rename Rules](https://github.com/SSWConsulting/SSW.Rules.Content/wiki/How-to-Rename-Rules) wiki page.

## Categories

For a new or recategorized rule:

1. Browse `categories/[top-category]/` and choose the most relevant category.
2. Add its full path to the rule's `categories` array.
3. Ensure the category's `index` contains `- rule: public/uploads/rules/[uri]/rule.mdx`.
4. Remove stale index entries when a rule leaves a category.

The category-sync validator can update the reciprocal category indexes.

## Pull requests

Fill out [the pull request template](.github/pull_request_template.md) completely for every pull request, so reviewers get the context and detail they need. Replace each `INSTRUCTIONS` comment with your answer, and fill in every section, including Merge Danger.

## Validation

Validate only the files relevant to the change. Install script-local dependencies when their `node_modules` directory is absent.

Frontmatter (this command runs from the validator directory, so content paths need `../../`):

```bash
(cd scripts/frontmatter-validator && npm install --silent && node frontmatter-validator.js '../../public/uploads/rules/[uri]/rule.mdx,../../categories/[top-category]/[category].mdx')
```

MDX compilation and repository-specific fixes:

```bash
npm --prefix scripts/check-mdx install --silent
node scripts/check-mdx/check-mdx.js 'public/uploads/rules/[uri]/rule.mdx'
```

Markdown:

```bash
npx --yes markdownlint-cli 'public/uploads/rules/[uri]/rule.mdx' --config .markdownlint/config.json
```

Malformed bold (whitespace inside `**` markers). Omit the file argument to scan the whole repository:

```bash
node scripts/check-malformed-bold/check-malformed-bold.js 'public/uploads/rules/[uri]/rule.mdx'
```

For new, moved, or recategorized rules:

```bash
npm --prefix scripts/category-sync-validator install --silent
node scripts/category-sync-validator/category-sync-validator.js 'public/uploads/rules/[uri]/rule.mdx,categories/[top-category]/[category].mdx'
```

For changed rule files, also run:

```bash
node scripts/find-rules-missing-endintro/find-rules-missing-endintro.js 'public/uploads/rules/[uri]/rule.mdx'
```

Before handing off, ensure the relevant commands pass, reciprocal category references agree, internal links resolve, `git diff --check` passes, and unrelated worktree changes remain untouched.
