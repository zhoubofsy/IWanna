# Project IWanna

## Project Overview
`IWanna` is a repository for developing and managing custom skills for the Gemini CLI. These skills provide specialized procedural knowledge and automated workflows to extend the agent's capabilities.

## Directory Structure
- **`skills/`**: Contains the source code for individual skills.
    - **`diet-recommender/`**: A skill that recommends daily meals based on the current date and user location, focusing on balanced nutrition, muscle building, fat loss, and seasonal vegetables.

## Usage & Development
This directory is used as a development environment for creating and refining Gemini CLI skills.

### Adding a New Skill
1. Use the `skill-creator` built-in skill to initialize a new skill directory.
2. Define the core logic and metadata in `SKILL.md`.
3. Add supporting files in `references/`, `scripts/`, or `assets/`.

### Guidelines
- **Concise Instructions**: Keep `SKILL.md` files focused on essential procedural knowledge.
- **Trigger Clarity**: Ensure the `description` in the YAML frontmatter of each skill is specific and covers the intended use cases.
- **Resource Management**: Use the `references/` directory for detailed documentation to keep the main context window lean.
