# project-context — Claude Code Skill

An interactive skill for [Claude Code](https://claude.com/claude-code) that turns a rough project brief into a structured Project Context Document through a gap-filling interview.

## What it does

1. You share whatever you have — a PRD, bullets, rough notes, screenshots.
2. The skill walks you through a **structured interview**, one section at a time, asking only about what your input left unclear. Skippable at any point.
3. Once you confirm, it writes an eight-section Project Context Document to `docs/ProjectContext_v1.md`:
    - Problem Statement
    - ICP (Ideal Customer Profile)
    - Pain Points
    - Proposed Solution
    - Success Metrics
    - Design Constraints
    - Open Questions
    - Gaps
4. It updates your project's `CLAUDE.md` Project summary if one exists.

Good as the first artifact for any new design or build project.

## Install

**Global** (available in every project):

```bash
git clone https://github.com/brianamazzio/project-context-skill.git
cp -r project-context-skill/project-context ~/.claude/skills/
```

**Project-scoped** (just one project):

```bash
git clone https://github.com/brianamazzio/project-context-skill.git
cp -r project-context-skill/project-context <your-project>/.claude/skills/
```

Restart Claude Code (or start a new session) and invoke with `/project-context`.

## Usage

1. Run `/project-context`.
2. Share your brief, notes, bullet points, or screenshots.
3. Walk through the interview — one section at a time, skippable with "I don't know" or "skip."
4. Confirm the summary and the doc writes to `docs/ProjectContext_v1.md`.
