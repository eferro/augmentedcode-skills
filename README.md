# Claude Code Skills Collection

A curated collection of skills for [Claude Code](https://code.claude.com/), Anthropic's official CLI tool.

## What are Skills?

Skills are specialized prompts that give Claude Code specific expertise in domains like testing, security, architecture, and more. They help Claude provide better analysis, suggestions, and automation for your development workflow.

## Available Skills

### Test Desiderata

Analyze and improve test code quality using Kent Beck's Test Desiderata framework.

**Use this skill when:**
- Reviewing test files
- Identifying test quality issues
- Suggesting test improvements
- Evaluating tests against best practices

**Key features:**
- Evaluates tests across 12 quality dimensions (Isolated, Composable, Deterministic, Fast, Writable, Readable, Behavioral, Structure-insensitive, Automated, Specific, Predictive, Inspiring)
- Provides concrete, actionable recommendations with code examples
- Explains tradeoffs between different testing properties
- Includes comprehensive pattern library with good/bad examples

**Location:** [`test-desiderata/`](test-desiderata/)

**Attribution:** All Test Desiderata concepts are created by Kent Beck. See [testdesiderata.com](https://testdesiderata.com/)

## Installation

### Project-level Installation

To make a skill available to everyone working on your project:

```bash
# From your project root
mkdir -p .claude/skills
cp -r path/to/this/repo/test-desiderata .claude/skills/
```

Commit the `.claude/skills/` directory to your repository.

### Personal Installation

To make a skill available across all your projects:

```bash
mkdir -p ~/.claude/skills
cp -r path/to/this/repo/test-desiderata ~/.claude/skills/
```

## Usage

### Automatic Activation

Claude Code automatically activates skills based on context. For example, the Test Desiderata skill activates when you're working with test files.

### Manual Invocation

You can also explicitly invoke a skill using slash commands:

```bash
/test-desiderata
```

Then ask Claude to analyze your tests:
```
"Analyze the tests in tests/user_test.py and suggest improvements"
"Are these tests well isolated?"
"How can I make these tests faster?"
```

## Skill Structure

Each skill follows the [Anthropic standard structure](https://code.claude.com/docs/en/skills.md):

```
skill-name/
├── SKILL.md        # Required - main skill prompt with frontmatter
├── reference.md    # Optional - detailed documentation and examples
├── LICENSE.txt     # Optional - license and attribution
└── scripts/        # Optional - utility scripts
```

## Contributing

Want to add a new skill or improve an existing one?

1. Fork this repository
2. Create a new skill directory following the Anthropic standard
3. Ensure all content is in English
4. Include proper attribution for any frameworks or methodologies used
5. Add documentation and examples
6. Submit a pull request

## License

Individual skills may have their own licenses. Check each skill's directory for details.

This repository structure and organization: MIT License

## Resources

- [Claude Code Documentation](https://code.claude.com/docs/)
- [Agent Skills Best Practices](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices)
- [Agent Skills Overview](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
