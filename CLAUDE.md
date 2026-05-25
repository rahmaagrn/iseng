## gstack (recommended for Codex)

This project uses [gstack](https://github.com/garrytan/gstack) for AI-assisted workflows.
Install it for the best experience:

```bash
git clone --depth 1 https://github.com/garrytan/gstack.git ~/.codex/skills/gstack
cd ~/.codex/skills/gstack && ./setup --host codex --team
```

Skills like office-hours, qa, ship, review, investigate, and browse become available after install.
In Codex, invoke them by naming the skill in your request, for example:

- `office-hours`: "run office-hours for this idea"
- `review`: "run review"
- `qa`: "run qa for http://localhost:3000"
- `investigate`: "run investigate for this bug"
- `browse`: "use browse to open http://localhost:3000"

Use browse for all web browsing. Use ~/.codex/skills/gstack/... for gstack file paths.

## Design System

Always read DESIGN.md before making any visual or UI decisions.
All font choices, colors, spacing, content hierarchy, and aesthetic direction are defined there.
Do not deviate without explicit user approval.
In QA or review mode, flag any code that does not match DESIGN.md.
