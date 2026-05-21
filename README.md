# claude-skills

> Fragment256's curated collection of public Claude skills.

A Claude Code marketplace. One plugin (`fragment256`) hosting multiple skills, all namespaced as `/fragment256:<skill>`.

## Skills

| Skill | What it does | Trigger |
|---|---|---|
| [`skill-architect`](./.claude/skills/skill-architect/) | Interview-driven skill spec elicitation. Produces a deterministic spec the build agent uses to ship a sharp SKILL.md — skill type, role, voice, response contract, persuasion levers, RED-phase test plan, build scope, all scoped. | `architect a skill`, `spec out a skill`, `/fragment256:skill-architect` |
| [`skill-bulletproofer`](./.claude/skills/skill-bulletproofer/) | RED-GREEN-REFACTOR hardening for Discipline-type skills. Takes a draft SKILL.md + architect spec, runs the spec's pressure scenarios via subagent, captures verbatim rationalisations, and emits a hardening report the author applies before shipping. | `bulletproof this skill`, `pressure-test the skill`, `/fragment256:skill-bulletproofer` |

The two skills compose: `skill-architect` → draft SKILL.md → `skill-bulletproofer` → harden → ship.

More skills land here as Fragment256 ships them.

### Attribution

Methodology in `skill-architect` (skill-type taxonomy, persuasion levers, CSO description discipline, loophole-closing) and the entire `skill-bulletproofer` RED-GREEN-REFACTOR loop are derived from [superpowers/writing-skills](https://github.com/obra/claude-plugins-official) by Jesse Vincent (MIT, 2025). Fragment256 adds the interview-driven spec architecture, the harden-after-draft positioning, and the persuasion-research-cited framing.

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
│       ├── skill-architect/
│       │   ├── SKILL.md
│       │   └── examples/
│       └── skill-bulletproofer/
│           └── SKILL.md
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
