# Awesome Agents & Claude MD [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of root-level agent instruction files — `CLAUDE.md`, `AGENTS.md`, and equivalents — for orchestrator and main-agent configuration, plus the research behind what makes them effective.

This list is scoped to files that configure the **top-level/orchestrator agent** a human talks to directly. It excludes sub-agent definitions, skill files, and slash-command scripts — those get their own lists.

## Contents

- [Curated Lists](#curated-lists)
- [Guides & Research](#guides--research)
- [Real-World Examples](#real-world-examples)
- [Specs](#specs)

## Curated Lists

- [josix/awesome-claude-md](https://github.com/josix/awesome-claude-md) - 108 categorized real-world CLAUDE.md files from public GitHub projects, with analyses.
- [TakatoPhy/awesome-claude-md](https://github.com/TakatoPhy/awesome-claude-md) - A curated list of CLAUDE.md examples, templates, and best practices for Claude Code.
- [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) - The large, hand-curated index of Claude Code resources, covering workflows, hooks, and slash commands in addition to CLAUDE.md patterns.

## Guides & Research

- [How to write a great agents.md: Lessons from over 2,500 repositories](https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/) - GitHub's analysis of thousands of repos, covering structure, length, and the six core areas a good file should address.
- [A good AGENTS.md is a model upgrade. A bad one is worse than no docs at all.](https://www.augmentcode.com/blog/how-to-write-good-agents-dot-md-files) - Measured evidence for procedural workflows, decision tables, and pairing every prohibition with an alternative.
- [The Code Agent Orchestra](https://addyosmani.com/blog/code-agent-orchestra/) - Addy Osmani (Google Chrome team) on what actually makes multi-agent coding setups work.

## Real-World Examples

- [anthropics/claude-code](https://github.com/anthropics/claude-code) - Anthropic's own dogfooded CLAUDE.md; short, opinionated, structured around the developer loop.
- [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) - A single-file CLAUDE.md distilling four behavioral rules (think before coding, simplicity first, surgical changes, goal-driven execution). Karpathy-inspired, not Karpathy-authored — derived from [his post](https://x.com/karpathy/status/2015883857489522876) on LLM coding failures by a separate developer; over 200K stars.
- [BMAD-METHOD/bmad-method](https://github.com/bmad-code-org/BMAD-METHOD) - Multi-agent swarm patterns with explicit agent roles, hand-off contracts, and lock-file protocols.
- [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) - Distinguishes stable from experimental APIs and separates framework code from examples.
- [run-llama/llama_index](https://github.com/run-llama/llama_index) - Tiered context: a thin repo-level file plus per-package READMEs to avoid bloat.
- [sst/opencode](https://github.com/sst/opencode) - Package maps and workspace rules for coordinating a TypeScript monorepo.
- [vercel/next.js](https://github.com/vercel/next.js) - Proof the pattern scales to a massive OSS project (Next.js), including bug-repro workflows and legacy-zone warnings.
- [supabase/supabase](https://github.com/supabase/supabase) - Handles a polyglot stack (TypeScript, Go, Rust, SQL) for Supabase with pre-PR checklists and safety rules.

## Specs

- [agentsmd/agents.md](https://github.com/agentsmd/agents.md) - The open AGENTS.md format specification, with working examples in OpenAI's Codex, Apache Airflow, and Temporal's Java SDK.

## Contributing

See [contributing.md](contributing.md) for guidelines.

---

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)
