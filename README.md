# Lifecycle Marketing Skills

A collection of [Claude](https://claude.ai) skills for lifecycle marketers. Each skill is a self-contained directory you can add to your Claude instance to get expert-level help with specific workflows.

## Skills

| Skill | Description |
|---|---|
| [impact-sizing](./impact-sizing/) | Build impact sizing models for lifecycle marketing experiments. Guides you through a structured intake, then generates a downloadable Excel model with dynamic formulas, sample size calculations, and sensitivity analysis. Supports single-metric, funnel, and promotional model types. |

## Related Skills

| Skill | Author | Description |
|---|---|---|
| [email-marketing](https://github.com/jacquescorbytuech/email-marketing-skill) | [Jacques Corby-Tuech](https://github.com/jacquescorbytuech) | Comprehensive email marketing knowledge base covering strategy, deliverability, list building, segmentation, automation, copywriting, analytics, and platform selection. |

## Installation

1. Download the skill directory you want (e.g., `impact-sizing/`)
2. Copy it into your Claude skills folder
3. The skill will be available in your next conversation

## Contributing

Contributions are welcome! Each skill should follow this structure:

```
skill-name/
├── SKILL.md          # Main skill file with frontmatter and instructions
└── references/       # Optional supporting files
    └── ...
```

The `SKILL.md` file needs YAML frontmatter with `name` and `description` fields. Write from the perspective of an opinionated practitioner — useful defaults and real-world edge cases over generic advice.

## License

MIT
