# claude-skills

> Fragment256's curated collection of public Claude skills.

A Claude Code marketplace. One plugin (`fragment256`) hosting multiple skills, all namespaced as `/fragment256:<skill>`.

## Skills

| Skill | What it does | Trigger |
|---|---|---|
| [`skill-architect`](./.claude/skills/skill-architect/) | Interview-driven skill spec elicitation. Produces a deterministic spec the build agent uses to ship a sharp SKILL.md — research, reference layer, tools, validation, setup, and usability all scoped. | `architect a skill`, `spec out a skill`, `/fragment256:skill-architect` |

More skills land here as Fragment256 ships them.

## Install

In Claude Code:

```
/plugin marketplace add Fragment256/claude-skills
/plugin install fragment256@claude-skills
```

Then trigger by name (`/fragment256:skill-architect`) or by phrase (`architect a skill for X`).

## Structure

```
claude-skills/
├── .claude-plugin/
│   ├── marketplace.json    ← marketplace metadata; lists the fragment256 plugin
│   └── plugin.json         ← plugin metadata; lists the skills inside
├── .claude/
│   └── skills/
│       └── skill-architect/
│           ├── SKILL.md
│           └── examples/
├── README.md
├── LICENSE
└── .gitignore
```

The plugin source is the repo root. New skills land at `.claude/skills/<name>/SKILL.md` and get registered in `.claude-plugin/plugin.json`.

## Contributing

Skills are added by Fragment256 as they reach v0.1+ and are validated against real engagements. External contributions: open an issue with the skill spec (run `skill-architect` against it first) and we'll review.

## License

MIT — see [LICENSE](./LICENSE).

---

Authored by [Fragment256](https://fragment256.com) · `hello@fragment256.com`
