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

---

### Mutation Testing - JavaScript/TypeScript

Analyze JavaScript and TypeScript code using mutation testing to verify test effectiveness and find weak tests.

**Use this skill when:**
- Analyzing JavaScript/TypeScript branches for weak tests
- Verifying test effectiveness in JS/TS projects
- Strengthening test suites for Node.js applications
- Reviewing code changes to ensure tests catch potential bugs
- Integrating with Stryker for automated mutation testing

**Key features:**
- Systematic branch analysis for changed code
- Mental mutation operators (arithmetic, conditional, logical, string, array operations)
- Concrete examples showing weak vs. strong tests
- Stryker integration guidance
- Test strengthening patterns specific to JavaScript/TypeScript
- Method expression mutations (startsWith, endsWith, some, every, etc.)
- Optional chaining and nullish coalescing mutations

**Location:** [`mutation-testing-js/`](mutation-testing-js/)

**Attribution:** Mutation testing patterns by Paul Hammond. [https://github.com/citypaul/.dotfiles/blob/main/claude/.claude/skills/mutation-testing/SKILL.md](https://github.com/citypaul/.dotfiles/blob/main/claude/.claude/skills/mutation-testing/SKILL.md)

---

### Mutation Testing - Python

Analyze Python code using mutation testing to verify pytest effectiveness and find weak tests.

**Use this skill when:**
- Analyzing Python branches for weak tests
- Verifying pytest test effectiveness
- Strengthening Python test suites
- Reviewing Python code changes to ensure tests catch potential bugs
- Integrating with mutmut for automated mutation testing

**Key features:**
- Systematic branch analysis for changed Python code
- Python-specific mutation operators (arithmetic, comparison, boolean, identity, membership)
- Concrete examples with pytest assertions
- mutmut integration guidance (installation, configuration, workflow)
- Python-specific patterns: dictionary operations, None handling, list comprehensions, exception handling
- Test strengthening patterns for pytest
- Identity check mutations (`is` vs `==`)
- Collection mutations (list, dict, set)

**Location:** [`mutation-testing-python/`](mutation-testing-python/)

**Attribution:** Based on mutation testing patterns by Paul Hammond adapted to python. [https://github.com/citypaul/.dotfiles/blob/main/claude/.claude/skills/mutation-testing/SKILL.md](https://github.com/citypaul/.dotfiles/blob/main/claude/.claude/skills/mutation-testing/SKILL.md)

---

## Installation

### Project-level Installation

To make a skill available to everyone working on your project:

```bash
# From your project root
mkdir -p .claude/skills
cp -r path/to/this/repo/test-desiderata .claude/skills/
cp -r path/to/this/repo/mutation-testing-js .claude/skills/
cp -r path/to/this/repo/mutation-testing-python .claude/skills/
```

Commit the `.claude/skills/` directory to your repository.

### Personal Installation

To make a skill available across all your projects:

```bash
mkdir -p ~/.claude/skills
cp -r path/to/this/repo/test-desiderata ~/.claude/skills/
cp -r path/to/this/repo/mutation-testing-js ~/.claude/skills/
cp -r path/to/this/repo/mutation-testing-python ~/.claude/skills/
```

## Usage

### Automatic Activation

Claude Code automatically activates skills based on context. For example:
- **Test Desiderata** activates when analyzing test files
- **Mutation Testing - JavaScript/TypeScript** activates when reviewing JS/TS code changes
- **Mutation Testing - Python** activates when reviewing Python code changes

### Manual Invocation

You can also explicitly invoke a skill using slash commands:

```bash
/test-desiderata
/mutation-testing-js
/mutation-testing-python
```

Then ask Claude to analyze your code:

**For test quality:**
```
"Analyze the tests in tests/user_test.py and suggest improvements"
"Are these tests well isolated?"
"How can I make these tests faster?"
```

**For mutation testing (JavaScript/TypeScript):**
```
"Review the changes in src/calculator.ts for weak tests"
"Would my tests catch a mutant that changes >= to >?"
"How can I strengthen the tests for the canAccess function?"
```

**For mutation testing (Python):**
```
"Review the changes in src/auth.py for weak tests"
"Would my tests catch a mutant that changes 'and' to 'or'?"
"Analyze the calculate_discount function for surviving mutants"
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
