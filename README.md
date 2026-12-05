# Sightline QA

**The QA half of [AWS AI-DLC](https://github.com/awslabs/aidlc-workflows).**
See the rendered page before writing the selector.

> Status: **design phase**. Nothing here is usable yet. The design is in
> [docs/design.md](docs/design.md); research notes are in
> [docs/research/](docs/research/). Every claim this README will make about
> results will come from a run committed in this repository.

## What this is

AI-DLC's reverse-engineering stage reads code. That gives intended behaviour:
routes, permission guards, feature toggles, API calls. QA automation of an
existing product also needs the **rendered page** (real roles and accessible
names, what is visible in which state, modals, timing) and **execution
evidence** (traces, screenshots, console, network, server logs).

Sightline QA is a set of QA stages, policies and templates for AI-DLC,
packaged as a third-party AI-DLC plugin, with adapters for assistants that read
plain Markdown rules (GitHub Copilot, `AGENTS.md`, Claude Code). It is proven on
[Ghost](https://github.com/TryGhost/Ghost) running locally in Docker.

## Credit and relationship to AI-DLC

[AI-DLC](https://github.com/awslabs/aidlc-workflows) (AI-Driven Development Life
Cycle) is an open-source methodology and workflow engine by AWS Labs, licensed
MIT-0. Sightline QA builds on its
[plugin mechanism](https://github.com/awslabs/aidlc-workflows/blob/v2.11.5/docs/reference/18-plugin-mechanism.md).
It is an independent personal project, not affiliated with or endorsed by AWS.

## License

MIT. See [LICENSE](LICENSE).
