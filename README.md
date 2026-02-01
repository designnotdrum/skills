# Skills

A collection of Claude Code skills for specialized workflows.

## Available Skills

| Skill | Description |
|-------|-------------|
| [macos-hig-designer](./macos-hig-designer) | Design native macOS apps following Apple's Human Interface Guidelines and Liquid Glass design system |

## Usage

### With Claude Code CLI

Skills can be loaded directly by placing them in your Claude Code skills directory:

```bash
# Copy a skill to your global skills directory
cp -r macos-hig-designer ~/.claude/skills/

# Or symlink for easy updates
ln -s $(pwd)/macos-hig-designer ~/.claude/skills/macos-hig-designer
```

### Skill Structure

Each skill follows the standard Claude Code skill format:

```
skill-name/
└── SKILL.md      # Skill definition with frontmatter
```

The `SKILL.md` file contains:
- YAML frontmatter with `name` and `description`
- Workflow guidance
- Code examples and patterns
- Reference tables and checklists

## Contributing

New skills welcome! Follow the existing format and ensure skills are:
- Self-contained in their own directory
- Focused on a specific domain or workflow
- Well-documented with practical examples
