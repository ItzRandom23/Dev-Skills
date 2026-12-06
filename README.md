# Dev Skills

Two agent skills that guide an AI assistant through full-stack work with a production mindset.

| Skill | Covers |
| ----- | ------ |
| [`backend-production`](backend-production/SKILL.md) | Backend from zero to production: requirements, architecture, database, API design, security, reliability, testing, observability, CI/CD, performance, go-live checklist, operations |
| [`frontend-ui-design`](frontend-ui-design/SKILL.md) | Frontend from brief to shipped: UX flows, design tokens, layout and responsive design, components and states, forms, accessibility (WCAG 2.2 AA), performance (Core Web Vitals), theming, i18n, QA, ship checklist |

Both are stack-agnostic. They use progressive disclosure: a focused `SKILL.md` plus reference files that the assistant reads only when needed, which keeps token use low.

## Structure

```
dev-skills/
├── backend-production/
│   ├── SKILL.md
│   └── references/ (architecture, database, api-design, security, testing,
│                    observability-ops, deployment, performance-scaling,
│                    production-checklist)
├── frontend-ui-design/
│   ├── SKILL.md
│   └── references/ (foundations, layout-responsive, components-states,
│                    accessibility, performance, implementation, ship-checklist)
└── README.md
```

## Installation

These skills are folders, so copy the **whole folder** (not just `SKILL.md`).

### Claude Code
```bash
git clone https://github.com/ItzRandom23/dev-skills.git
mkdir -p ~/.claude/skills
cp -r dev-skills/backend-production dev-skills/frontend-ui-design ~/.claude/skills/
```
For a single project, copy into `.claude/skills/` inside the project instead.

### Claude.ai
Zip each skill folder (the folder itself at the root of the zip) and upload it under **Settings → Capabilities → Skills**. Menu names and availability depend on your plan.

### Other agents
Copy the folders to your agent's skills directory (for example `.opencode/skills/`), following its documentation.

## Usage

The skills trigger automatically from your request. Examples:

- "Design and build a REST API for a booking app, ready for production."
- "Review my backend for security and reliability problems."
- "Is this ready to launch? Run the production checklist."
- "Build a responsive landing page for my product."
- "Review this UI for accessibility and performance."

Use `frontend-ui-design` together with the built-in `frontend-design` skill when you want a distinctive visual identity as well as a solid, accessible, fast implementation.

## How the skills behave

- Ask at most 3 clarifying questions, otherwise state assumptions and continue.
- Prefer boring, proven technology and simple architectures, and add complexity only for a stated need.
- Give findings by severity when reviewing, and a concrete fix for each.
- Answer narrow questions narrowly, without dumping a full checklist.

## Limitations

- Guidance is general. Always check current documentation for specific libraries, cloud services, prices, limits, and laws.
- Legal and compliance notes (GDPR, India's DPDP Act, PCI DSS) are pointers, not legal advice.
- Thresholds such as Core Web Vitals and WCAG criteria are updated over time. Verify against current standards.
- Test the skills on your own prompts before relying on them.

## License

MIT
