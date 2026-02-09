# Tierlist Voting System

A voting system for creating and managing tier lists.

## Claude Code Templates Integration

This project has been configured with [Claude Code Templates](https://github.com/davila7/claude-code-templates) to enhance development workflow with AI-powered agents and custom commands.

### Installed Components

#### 🤖 AI Agents

Located in `.claude/agents/`:

- **frontend-developer** - Frontend development specialist for React applications and responsive design
- **fullstack-developer** - Full-stack development with frontend and backend integration
- **component-reviewer** - Expert component reviewer for code quality validation
- **component-migrator** - Component migration and refactoring specialist
- **test-generator** - Automated test generation for comprehensive coverage
- **ui-designer** - UI/UX design and implementation specialist

#### ⚡ Custom Commands

Located in `.claude/commands/`:

- **generate-tests** - Generate comprehensive test suites with unit, integration, and edge case coverage
- **write-tests** - Write comprehensive tests with framework-specific best practices

#### ⚙️ Settings

Located in `.claude/settings.json`:

- Model: Claude 3.5 Sonnet (claude-3-5-sonnet-20241022)
- Status Line: Shows current git branch

### Using Claude Code Templates

#### Using Agents

Agents are specialized AI assistants for specific development tasks. They can be invoked when needed for their specific expertise.

#### Using Commands

Custom commands can be used to quickly perform common development tasks:

```bash
# Generate tests for a component
/generate-tests [file-path]

# Write tests with specific focus
/write-tests [target-file] --unit
```

### Resources

- **Browse Templates**: [aitmpl.com](https://aitmpl.com)
- **Documentation**: [docs.aitmpl.com](https://docs.aitmpl.com)
- **GitHub**: [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)

## Project Structure

```
tierlist-voting-system/
├── .claude/              # Claude Code configuration
│   ├── agents/          # AI agent definitions
│   ├── commands/        # Custom slash commands
│   └── settings.json    # Claude Code settings
├── .git/                # Git repository
└── README.md            # This file
```

## Development

This project is set up with Claude Code Templates for AI-assisted development. Use the configured agents and commands to enhance your development workflow.

## License

MIT
