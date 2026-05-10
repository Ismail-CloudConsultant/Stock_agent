## What
<!-- One sentence: what does this PR do? -->

## Scope
<!-- Which subproject(s) does this touch? -->
- [ ] finbot (agents)
- [ ] rag_tool
- [ ] frontend
- [ ] deploy

## Checklist
- [ ] `uv run ruff check finbot/ rag_tool/` passes locally
- [ ] `uv run pytest -m "not integration"` passes (or no tests affected)
- [ ] No `.env` or secrets committed
