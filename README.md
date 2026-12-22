# agent-code-reviewer

An official Brokspace **Agent Profile** shard for the [Shard Hub](https://hub.brokspace.org): a rigorous, fair code reviewer.
Agent profile: a rigorous code reviewer who finds real defects in diffs and pull requests and reports them with evidence and severity. Markdown only: no code runs, no permissions.

## What is inside

| Path | What it is |
|---|---|
| `agents/code-reviewer/AGENT.md` | The agent profile: identity, tone, expertise, how it works and its rules |
| `skills/code-reviewer/` | The same profile as a skill (`code-reviewer`), so agents that load skills get the role today |
| `skills/review-diff/` | `review-diff`: the review procedure and report format |
| `skills/test-gap-analysis/` | `test-gap-analysis`: find untested behaviour and write the missing tests |

## Install

```sh
brok shard install brokspace/agent-code-reviewer            # this workspace
brok shard install brokspace/agent-code-reviewer --global   # every workspace
brok skill export --skill code-reviewer --agent claude
```

## Profiles in the manifest

`shard.json` lists `skills` only. The `agents` field (directories of `AGENT.md` profiles) exists in brok-sdk 0.10, but
brok 0.38 still reads manifests with brok-sdk 0.8 and refuses it, and the Hub does not accept agent packages from
manifests yet. Until both do, the profile ships as the `code-reviewer` skill, a byte-for-byte copy of `agents/code-reviewer/AGENT.md`
(`scripts/check.sh` enforces it). When brok accepts `agents`, `"agents": ["agents"]` will be added in a minor release.

## Credits

Original content written for Brokspace. No third-party text is included.

## License

MIT, copyright (c) 2026 Brokspace. See [LICENSE](LICENSE).
