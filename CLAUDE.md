# arch-agent

AI-driven architecture design assistant for Claude Code. Transforms PRD into structured software architecture design through guided multi-round dialogue.

## Usage

```
/arch-agent <prd-file-path | inline-text> [--fast]
```

- **Dialogue mode** (default): Walk through 6 phases of guided architecture design
- **Fast mode** (`--fast`): Generate architecture document directly without dialogue

## Skill Structure

```
.claude/skills/arch-agent/
├── SKILL.md                        # Main skill definition
└── references/
    ├── dialogue-phases.md          # Phase-by-phase dialogue prompts
    ├── output-template.md          # Output document template (CN/EN)
    └── nfr-checklist.md            # Non-functional requirements checklist
```

## Output

Generates a Markdown architecture design document with Mermaid diagrams, covering: overview, requirements, architecture, modules, data model, APIs, NFRs, tech stack, deployment, and risks.
