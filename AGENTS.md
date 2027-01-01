# Vibe Mono

- For a new project, follow [template adoption](openwiki/workflows/template-adoption.md).
  Replace sample identities, verify the remaining markers and remove the scanner.
- For package boundaries, see [workspace and runtime](openwiki/architecture/runtime.md).
- For local checks and packaging, use the [operations guide](openwiki/operations/development.md).
  Review automatic fixes before committing.

## Project knowledge

- Use the [quickstart](openwiki/quickstart.md) to find the page for your task.
- For documentation ownership, read [wiki maintenance](openwiki/operations/wiki-maintenance.md).
- Keep recurring rules here. Record settled decisions and their reasons in the
  relevant OpenWiki page when they change. Distinguish plans from verified behavior.
- After the code and tests settle, use `$openwiki` in this session to update
  affected pages before delivery. Verify the cited source and tests. Skip
  unchanged content. Report incomplete updates.
- Sunday maintenance uses Codex to check for omissions. Keep wiki work out
  of GitHub Actions and PR checks.

<!-- OPENWIKI:START -->

## OpenWiki

This repository has a generated `openwiki/` evidence index. It is optional just-in-time context, not required startup reading.

- Do not enumerate, preload, or search wikis at task start. Use retrieval when the user asks for it, when unfamiliar architecture or dependency behavior materially affects the task, or when source inspection leaves an important uncertainty. Stop once the question is grounded.
- When those conditions apply and OpenWiki retrieval tools are available, use `openwiki_search` for just-in-time context and `openwiki_read` for the relevant complete sections. If search returns `workspace_required`, ask which listed workspace to use and retry with its ID.
- Use `openwiki_list_workspaces` or `openwiki_list_wikis` when workspace membership itself needs to be discovered.
- If the retrieval tools are unavailable, read `openwiki/quickstart.md` and follow its links to the relevant pages.
- Treat source code and tests as authoritative. A brief's unknowns and review items are verification gaps, not automatic requirements.
- Prefer the narrowest quiet validation that proves the changed behavior. Preserve complete failure output.

Use the repository's documented maintenance process to refresh generated pages after source changes. Check its configuration and completed runs before relying on automatic updates. Do not hand-edit generated OpenWiki pages unless explicitly asked; prefer updating source code/docs and letting OpenWiki regenerate.

<!-- OPENWIKI:END -->
