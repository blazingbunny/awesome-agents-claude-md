# Contributing Guidelines

Please note that this project is released with a [Contributor Code of Conduct](https://www.contributor-covenant.org). By participating in this project you agree to abide by its terms.

## Guidelines

Please ensure your pull request adheres to the following guidelines:

- Search previous suggestions before making a new one, as yours may be a duplicate.
- Make an individual pull request for each suggestion.
- Titles should be capitalized following [title case](https://titlecase.com).
- Use the following format: `[Name](link) - Description.`
- Keep descriptions short, objective, and free of marketing language.
- New entries must be about root-level, orchestrator/main-agent configuration files (`CLAUDE.md`, `AGENTS.md`, or equivalent) — not sub-agent, skill, or slash-command definitions.
- Link only to maintained, non-archived projects.
- End all descriptions with a period.
- Check your spelling and grammar.
- New categories, or improvements to the existing categorization, are welcome.
- Run [awesome-lint](https://github.com/sindresorhus/awesome-lint) against your changes before submitting.

## Source Verification

Every entry has to clear this before it's added — this list previously included AI-content-farm sources that failed all four checks, so these are enforced, not optional:

1. **GitHub repos — verify via the API, not a blog's claim.** Check `gh api repos/<owner>/<repo>` for real stars/activity yourself. When multiple repos share a name (rebrands, forks, translations), cite the actual highest-signal original, found by searching GitHub directly — not whichever copy a blog happened to link.
2. **Non-GitHub sources (blog posts, guides) must clear a trust check.** Named, verifiable author only — no anonymous "Team"/"Staff" bylines. Run a domain check (age, spam score, referring-page-to-referring-domain ratio via a tool like DataForSEO or similar). Reject if: under 12 months old, spam score above 5, or a link-farm pattern (many referring pages from very few referring domains). Reject generic templated "Best X in <year>" listicles with no original testing or data behind them.
3. **Attribution must be accurate.** If a file or project is "inspired by" a person's public post but they didn't write or endorse it, say so explicitly in the description — never credit the work to them. Trace "X said/did Y" claims back to the actual primary post or commit, not a paraphrase of a paraphrase.
4. **No solo-sourced superlatives.** Don't describe an entry as "famous" or "well-regarded" based on one secondary source repeating the claim. Needs two or more independent primary/named-practitioner confirmations, or direct evidence (real GitHub stars, a real linked original post).

Thank you for your suggestions!
