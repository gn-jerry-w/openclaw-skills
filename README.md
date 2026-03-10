# OpenClaw Skills

Custom Claude Code skills for VPS deployment.

## Structure

```
skills/
  skill-name/
    skill.md       # Skill definition
    README.md      # Documentation (optional)
```

## Usage

1. Develop skills locally
2. Test with Claude Code
3. Deploy to VPS

## Creating a Skill

```markdown
---
name: my-skill
description: Short description
user_invocable: true  # if callable via /my-skill
---

Skill instructions here...
```
