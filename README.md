# Copilot Instructions for Python Projects

Comprehensive guidelines for AI coding agents (GitHub Copilot, Cursor, Windsurf, Cline, etc.) to work effectively in Python projects.

## 📋 What's Inside

This repository contains a battle-tested `.github/copilot-instructions.md` file that guides AI agents to:

- **Communicate effectively**: Ask questions before writing code, create technical specifications, work incrementally
- **Follow best practices**: PEP 8, type hints, testing, security, performance
- **Use proven patterns**: SOLID, GRASP, KISS, DRY principles with real examples
- **Maintain quality**: Code review checklists, common pitfall avoidance, dependency management
- **Integrate properly**: Docker, observability stack, CI/CD, database migrations

## 🚀 Quick Start

### 1. Copy to Your Project

```bash
# Copy the instructions file to your project
mkdir -p .github
cp copilot-instructions.md ./.github/
```

### 2. Customize for Your Project

Open `.github/copilot-instructions.md` and update:

- **Key Questions section**: Answer questions about your application type, database, async requirements, etc.
- **Python Environment**: Specify your Python version and dependencies
- **Project Structure**: Adjust folder structure to match your project
- **Add project-specific decisions** as you make architectural choices

### 3. Start Working

Your AI coding agent will now:
- Ask clarifying questions before writing code
- Create technical specifications in `docs/tech_task/`
- Follow your project's conventions and patterns
- Document important decisions in the instructions file

## 📖 How to Use

### For New Projects

1. Copy `copilot-instructions.md` to `.github/` in your project
2. Answer the key questions in the file about your project type
3. Start developing - the AI will follow the workflow

### For Existing Projects

1. Copy the file and merge with your existing conventions
2. Update sections to match your current architecture
3. Add project-specific patterns and decisions

## 🎯 What This Enables

### AI Agent Workflow
- **Never writes code immediately** - always asks and clarifies first
- **Creates technical specifications** - documents requirements before implementation
- **Studies reference projects** - learns from examples you provide
- **Generates code incrementally** - small pieces with confirmation
- **Updates documentation** - keeps instructions current with decisions

### Technical Coverage
- Python environment setup (venv, Docker)
- Security best practices (secrets, dependencies, input validation)
- Code conventions (naming, imports, type hints, docstrings)
- Testing strategies (pytest, coverage, mocking)
- Git workflow (branches, commits, PR process)
- CI/CD guidelines (pre-commit, pipelines, deployments)
- Error handling and logging
- Performance optimization
- Design principles (SOLID, GRASP, KISS, DRY)
- Observability and monitoring
- Data validation (pydantic)
- Concurrency patterns (async, threading, multiprocessing)

## 📁 Repository Structure

```
.
├── README.md                    # This file
└── copilot-instructions.md      # Main instructions file
```

## 🔧 Customization Examples

### Adding a Database Choice
After deciding on PostgreSQL, update the file:
```markdown
## Database
- **Type**: PostgreSQL 15+
- **ORM**: SQLAlchemy 2.0
- **Migrations**: Alembic
```

### Adding API Framework
After choosing FastAPI:
```markdown
## API Framework
- **Framework**: FastAPI 0.104+
- **Documentation**: Auto-generated OpenAPI/Swagger
- **Validation**: Pydantic v2
```

### Adding Authentication
After implementing JWT:
```markdown
## Authentication
- **Type**: JWT tokens
- **Library**: python-jose
- **Token Storage**: HTTP-only cookies
```

## 🌟 Key Features

### TZ (Technical Specification) Management
- Automatically creates specs in `docs/tech_task/TZ-<feature>.md`
- Updates specs iteratively as requirements clarify
- Includes template for consistent documentation

### Reference Project Learning
- Saves examples to `docs/examples/`
- AI studies patterns before implementing
- Maintains knowledge base for future reference

### Incremental Development
- Generates small, focused code pieces
- Waits for confirmation before proceeding
- Reduces risk of large incorrect implementations

## 🤝 Contributing

Found improvements or project-specific patterns worth sharing? Feel free to:
1. Fork this repository
2. Add your enhancements
3. Submit a pull request

## 📝 License

MIT License - feel free to use and adapt for your projects.

## 🔗 Related

- [observability-stack](https://github.com/antonbezkrovnyy/observability-stack) - Centralized logging and metrics (referenced in instructions)

## ✨ Examples

### Before Using These Instructions
```
User: "Add authentication"
AI: *immediately generates 200 lines of auth code*
User: "Wait, I wanted OAuth, not JWT..."
```

### After Using These Instructions
```
User: "Add authentication"
AI: "What type of authentication? (JWT/OAuth/Session)? 
     What user model do you have? 
     Where should credentials be stored?
     Which database are you using?"
     
     Let me create a technical specification first...
```

## 🎓 Learning Path

1. **Start Simple**: Use basic instructions for small projects
2. **Customize**: Add your project-specific patterns
3. **Evolve**: Update instructions as project grows
4. **Share**: Contribute patterns back to community

---

**Made with ❤️ for better AI-assisted development**
