# CLAUDE.md - PDF to Obsidian Project

## Project Overview
A tool to convert PDF documents into Obsidian-compatible markdown notes, designed for research and data analysis workflows. This helps streamline the process of importing academic papers, reports, and documents into a knowledge management system.

## About the Developer
- **Technical Level**: Technical-lite economist with data analysis background
- **Coding Style**: Vibe-coding focused - prioritize getting things working over perfect architecture
- **Goals**: Build functional web apps for niche use cases, gradually expanding to more ambitious projects
- **Domain**: Economics, data analysis, knowledge management

## Development Principles

### Code Philosophy
- **Clarity over cleverness**: Write code that's easy to understand and modify
- **Iterative development**: Get it working first, refactor when needed
- **Practical solutions**: Focus on solving the actual problem, not theoretical perfection
- **Comment liberally**: Explain the "why" behind non-obvious code decisions

### When Working with Claude
- Explain technical concepts in accessible terms when introducing new patterns
- Suggest simple, maintainable solutions before complex ones
- Flag potential issues but don't over-engineer for edge cases
- Provide context for architectural decisions so I can learn and adapt

## Tech Stack Preferences

### Language & Runtime
- **JavaScript/Node.js** for backend (familiar, good ecosystem)
- **Python** for data processing tasks (economist-friendly, great for analysis)
- **TypeScript** acceptable for larger projects, but keep it simple

### Web Framework
- Keep it lightweight: Express.js, Fastify, or similar
- Avoid heavy frameworks unless there's a clear benefit

### Frontend
- Simple HTML/CSS/vanilla JS for small tools
- Consider React or Vue only if interactivity demands it

### Data & Storage
- JSON files for simple data storage
- SQLite for structured data (lightweight, no setup)
- PostgreSQL if scaling up

## Project-Specific Context

### Key Features
- PDF text extraction
- Markdown conversion with proper formatting
- Metadata extraction (authors, dates, citations)
- Integration with Obsidian folder structure
- Batch processing capability

### Important Files
- Keep configuration simple (JSON or YAML)
- Store output in organized directories
- Log processing results for troubleshooting

### Quality Standards
- Code should be readable by a non-expert in 6 months
- Error messages should be helpful and actionable
- Documentation should explain what and why, not just how
- Tests are good but don't block shipping working features

## Development Workflow

### Testing
- Manual testing is fine for early iterations
- Add automated tests for critical paths
- Don't let perfect testing block shipping

### Documentation
- README with setup instructions and examples
- Inline comments for complex logic
- Document API endpoints and data formats

### Iteration Approach
1. Build minimal viable version
2. Test with real use case
3. Identify pain points
4. Refactor and improve
5. Gradually add features

## Collaboration Style

When implementing features:
- Start with a brief plan explaining the approach
- Point out architectural decisions and alternatives
- Ask questions when requirements are ambiguous
- Suggest improvements but defer to my priorities
- Celebrate small wins - every feature working is progress

## Ambitions

While staying practical, I want to:
- Learn better software architecture patterns
- Build more complex data pipelines
- Create web apps that handle real-world scale
- Develop good habits without getting overwhelmed by best practices

## Notes for Claude

- I'm here to learn while building, so explain your reasoning
- Suggest better approaches, but keep them achievable
- Don't gatekeep behind "proper" software engineering if a simple solution works
- Help me build confidence by starting simple and scaling up
- Economics background means I think in terms of tradeoffs - explain them

---

**Remember**: The goal is to build useful tools that work, learn along the way, and gradually level up technical skills. Perfect is the enemy of done, but done can always be improved.
