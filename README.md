# ZeroForge

A reusable AI agent team starter kit for building software projects with a 5-agent Kanban workflow.

## What Is This?

ZeroForge gives you a pre-configured team of 5 AI agents that collaborate via a Kanban pipeline to take a product idea from brief to shipped code. Each agent has a defined role, skill file, and handoff protocol.

## Team

| Role | Placeholder | Model | Responsibility |
|------|-------------|-------|----------------|
| Product Owner | `{{PO_NAME}}` | Opus | Vision, backlog, priorities |
| Architect | `{{ARCHITECT_NAME}}` | Opus | Technical design, ADRs, API contracts |
| Lead Developer | `{{LEAD_DEV_NAME}}` | Sonnet | Implementation, best practices |
| UX Designer | `{{UX_NAME}}` | Sonnet | Wireframes, interactions, accessibility |
| QA Tester | `{{QA_NAME}}` | Sonnet | Devil's advocate, idempotent test scripts |

## Quick Start

### 1. Generate a Product Brief

Use the prompt in [prompts/create-product-brief.md](prompts/create-product-brief.md) to generate a product brief for your project.

### 2. Customize Placeholders

Run a search-and-replace across all files to swap the `{{PLACEHOLDER}}` tokens with your project-specific values:

| Placeholder | Replace With | Example |
|-------------|-------------|---------|
| `{{PROJECT_NAME}}` | Your project name | Vulcan Brownout |
| `{{PROJECT_SLUG}}` | Kebab-case slug | vulcan-brownout |
| `{{TEAM_DIR}}` | Team directory path | vulcan-brownout-team |
| `{{PO_NAME}}` | Product Owner name | Freya |
| `{{ARCHITECT_NAME}}` | Architect name | FiremanDecko |
| `{{LEAD_DEV_NAME}}` | Lead Dev name | ArsonWells |
| `{{UX_NAME}}` | UX Designer name | Luna |
| `{{QA_NAME}}` | QA Tester name | Loki |
| `{{TARGET_USER}}` | Target user type | Home Assistant users |

### 3. Rename the Team Directory

```bash
mv zeroforge-team/ {{PROJECT_SLUG}}-team/
```

### 4. Customize Tech-Specific Sections

Each agent skill has `<!-- CUSTOMIZE -->` comments marking sections that should be tailored to your project's tech stack (e.g., the Lead Dev's technical standards, the UX Designer's design principles, the QA Tester's edge cases).

### 5. Run the Pipeline

Read `{{TEAM_DIR}}/pipeline/SKILL.md` and start Stage 1 (PO + UX Designer design session).

## Project Structure

```
zeroforge/
├── README.md                          # This file
├── product-brief.md                   # Your product brief (generate with prompt)
├── .gitignore                         # Standard ignores + .env protection
├── .env.example                       # Template for secrets
├── prompts/
│   └── create-product-brief.md        # Prompt to generate a new product brief
├── sprints/                           # Sprint deliverables go here
├── zeroforge-team/
│   ├── pipeline/SKILL.md              # Kanban orchestration
│   ├── git-commit/SKILL.md            # Commit convention
│   ├── product-owner/SKILL.md         # PO agent
│   ├── architect/SKILL.md             # Architect agent
│   ├── lead-dev/SKILL.md              # Lead Dev agent
│   ├── ux-designer/SKILL.md           # UX Designer agent
│   ├── ux-designer/ux-assets/
│   │   └── mermaid-style-guide.md     # Diagram conventions
│   └── qa-tester/SKILL.md             # QA Tester agent
```

## Pipeline Flow

```
BACKLOG → DESIGN → ARCHITECT → BUILD → VALIDATE → DONE
           PO+UX    Architect   Lead Dev  QA Tester
```

Each stage reads the previous stage's output and produces artifacts for the next. See [pipeline/SKILL.md](zeroforge-team/pipeline/SKILL.md) for full details.

## Conventions

- **Diagrams**: All Mermaid, following [mermaid-style-guide.md](zeroforge-team/ux-designer/ux-assets/mermaid-style-guide.md)
- **Commits**: Strict format per [git-commit/SKILL.md](zeroforge-team/git-commit/SKILL.md)
- **Secrets**: `.env` file, never committed, `.env.example` as template
- **Sprints**: Max 5 stories, idempotent deployment scripts every sprint
- **README**: Each agent maintains their own section after project kickoff
