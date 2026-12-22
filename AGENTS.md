> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Terminology

- The product is called **Amira Analyze**. Never use InsightFlow or QNova in texts. The domains `api.insightflow.studio` and `docs.insightflow.studio` stay as they are.
- Use "evaluation form" in guides and `questionnaire` for the API resource
- Use American spelling ("organization", "anonymize")

## Style preferences

{/* Add any project-specific style rules below */}

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

- Document only what customers can call with an API key
- Never name the AI vendors or models behind Amira Analyze
- Never document internal fields, admin features, or the staging environment
