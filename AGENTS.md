# AGENTS.md

Operating guide for coding agents and contributors working in `brokspace/agent-code-reviewer`: an official Brokspace agent profile
shard. Markdown only: no code runs, no permissions.

## Layout

```text
agents/code-reviewer/AGENT.md    the profile, source of truth
skills/code-reviewer/SKILL.md    byte-for-byte copy of AGENT.md (the profile as a skill)
skills/review-diff/, skills/test-gap-analysis/   the skills that go with the profile
scripts/check.sh      what CI runs (needs brok 0.37 or newer and jq on PATH)
shard.json            manifest
```

## Rules

- Edit `agents/code-reviewer/AGENT.md`, then copy it over `skills/code-reviewer/SKILL.md`. The frontmatter `name` matches the folder.
- Keep the content original. Anything drawn from a third-party source is credited in README.md with its license.
- Every user-visible change goes in CHANGELOG.md (Unreleased).

## Git workflow

Every change reaches `main` through `staging`, the default branch. Branch from staging, use Conventional
Commits with a `Co-Authored-By:` trailer naming the agent, run `scripts/check.sh`, open the pull request
against staging with the template filled in and turn on auto-merge. Never push to `staging` or `main`, open or
merge pull requests into `main`, or merge with `--admin`. Never weaken or skip a check.
