# Lovart Local Skill and Knowledge Base

This workspace stores reusable Lovart operating knowledge for Codex.

## Entry Points

- Skill: `skills/lovart-design-agent/SKILL.md`
- Knowledge base: `knowledge/lovart/README.md`
- Prompt templates: `knowledge/lovart/prompt-library.md`

## Use

When the user asks Codex to operate Lovart, use the project-local `lovart-design-agent` skill first, then load the knowledge files only when more detail or prompt templates are needed.

The current operating standard is a closed loop: operate on the live Lovart canvas, wait for generation/editing to finish, and verify through the visible canvas plus right-side chat or Generated Files list.
