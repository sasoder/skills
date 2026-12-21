# Skills

Reusable agent skills by Samuel Söderberg.

| Skill | When to use it |
| --- | --- |
| [disinfect](skills/disinfect/SKILL.md) | After a change settles, remove leftover scaffolding, dead fallbacks, and abandoned designs. |
| [merge-ready](skills/merge-ready/SKILL.md) | Verify a finished change, clean it up, review the pull request and check CI before merging. |
| [overnight-analysis](skills/overnight-analysis/SKILL.md) | Work until a deadline, finish the task early, then use the remaining time for deeper checks. |
| [prod-check](skills/prod-check/SKILL.md) | Confirm a merged change is live, test it in production and report regressions. |

## Install

```sh
npx skills add sasoder/skills
```

Choose the skills and agents to install to. To install just one:

```sh
npx skills add sasoder/skills --skill disinfect
```

Add `-g` to install across projects. These skills use the [Agent Skills format](https://agentskills.io/specification) and contain no project-specific commands or services.

## Use

Ask your agent to use the skill by name.

```text
Use disinfect to clean up the finished change.
Use merge-ready to prepare this pull request for merging and show me how to test it.
Use overnight-analysis to investigate this until 09:00 tomorrow, in my timezone.
Use prod-check to verify pull request #42 once it ships.
```

`disinfect` reviews the change and its immediate callers and callees. It preserves external contracts and verifies its cleanup.

`merge-ready` uses `disinfect` when installed and works on its own. It follows your project's review process, defaults to at most five rounds and stops before merging.

`overnight-analysis` keeps a state file and checkpoints every 30 minutes. Unattended execution depends on the host's ability to keep working or resume the session. The skill does not grant extra permissions or spending approval.

`prod-check` can run independently after a merge. It checks which version users actually get and reports anything it could not verify.

## License

[MIT](LICENSE).
