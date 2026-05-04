<!-- Title format: feat: short description / fix: ... / docs: ... / chore: ... -->

## What

<!-- One paragraph describing the change. -->

## Why

<!-- Motivation. Link to issue if any. -->

## Test plan

- [ ] `ruff check .`
- [ ] `ruff format --check .`
- [ ] `mypy --strict twocaptcha_mcp`
- [ ] `pytest --cov=twocaptcha_mcp --cov-branch --cov-fail-under=88`
- [ ] Manual smoke (if applicable): `python -m twocaptcha_mcp`

## SemVer impact

- [ ] PATCH — bug fix or doc change, no tool surface change
- [ ] MINOR — new tool / new optional field / loosened constraint
- [ ] MAJOR — renamed/removed tool, removed/renamed required field, type change

## Checklist

- [ ] CHANGELOG `[Unreleased]` updated
- [ ] If touching MCP surface: snapshot tests updated, `EXPECTED_TOOL_COUNT` adjusted
- [ ] No mocks added to production code
