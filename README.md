# claude-skills

> Fragment256's curated collection of public Claude skills.

A Claude Code marketplace. Skills here are utility-named (no `f256-` prefix) — they're tools anyone can use, authored by [Fragment256](https://fragment256.com).

## Plugins

| Plugin | What it does | Trigger |
|---|---|---|
| [`claude-skill-architect`](./claude-skill-architect/) | Interview-driven skill spec elicitation. Produces a deterministic spec the build agent uses to ship a sharp SKILL.md — research, reference layer, tools, validation, setup, and usability all scoped. | `architect a skill`, `spec out a skill`, `/claude-skill-architect` |

More skills land here as Fragment256 ships them.

## Install

In Claude Code:

```
/plugin marketplace add Fragment256/claude-skills
/plugin install claude-skill-architect@claude-skills
```

Then trigger the skill the usual way (`architect a skill for X`, or `/claude-skill-architect`).

## Structure

```
claude-skills/
├── .claude-plugin/
│   └── marketplace.json          ← lists every plugin in this repo
├── claude-skill-architect/
│   ├── .claude-plugin/
│   │   └── plugin.json           ← plugin metadata
│   └── .claude/
│       └── skills/
│           └── claude-skill-architect/
│               ├── SKILL.md
│               └── examples/
└── README.md
```

Each plugin is a self-contained directory at the repo root with its own `.claude-plugin/plugin.json` and `.claude/skills/<name>/SKILL.md`. The top-level `marketplace.json` lists them.

## Contributing

Skills are added by Fragment256 as they reach v0.1+ and are validated against real engagements. External contributions: open an issue with the skill spec (run `claude-skill-architect` against it first) and we'll review.

## License

MIT — see [LICENSE](./LICENSE).

---

Authored by [Fragment256](https://fragment256.com) · `hello@fragment256.com`
