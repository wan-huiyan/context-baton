# context-baton (retired)

> **Use [wan-huiyan/session-handoff](https://github.com/wan-huiyan/session-handoff) instead.**
> No further updates will land in this repo.
>
> If you installed session-handoff from here, remove that copy first:
>
> ```
> /plugin uninstall session-handoff@wan-huiyan-context-baton
> /plugin marketplace add wan-huiyan/session-handoff
> /plugin install session-handoff@wan-huiyan-session-handoff
> ```
>
> This marketplace no longer offers session-handoff. The old copy of its files is
> still in `plugins/session-handoff/` for reference.
>
> **successor-handoff** (handing a long autonomous run from one agent to a fresh
> one) is frozen at v1.0.0 and has no replacement from this author. It is still
> listed here, and its file is
> [`plugins/successor-handoff/SKILL.md`](plugins/successor-handoff/SKILL.md).

---

## Historical context

This marketplace originally bundled two skills for passing context across boundaries:

| Skill | Current home |
|---|---|
| **session-handoff** | → **[wan-huiyan/session-handoff](https://github.com/wan-huiyan/session-handoff)** (maintained) |
| **successor-handoff** | This repo (frozen at v1.0.0) |

The pair was useful when Claude Code's mid-run context handling left the agent→agent baton drop to the skill layer. As of mid-2026, that gap has closed enough that the standalone session-handoff repo covers the cases users actually hit.

See [wan-huiyan/session-handoff](https://github.com/wan-huiyan/session-handoff) for the current README, install instructions, version history, and related skills.

## License

MIT — see [LICENSE](LICENSE).
