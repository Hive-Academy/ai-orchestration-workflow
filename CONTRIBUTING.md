# 🤝 Contributing to AI Orchestration Workflow

First off, thank you for considering contributing to this project! 🎉

This template helps developers implement Context Engineering with AI coding assistants, and your contributions can help thousands of developers work more effectively with AI.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Contribution Guidelines](#contribution-guidelines)
- [Pull Request Process](#pull-request-process)
- [Style Guide](#style-guide)

---

## Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/0/code_of_conduct/). By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

---

## How Can I Contribute?

### 🐛 Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include:

- **Clear title** describing the issue
- **Steps to reproduce** the behavior
- **Expected behavior** vs actual behavior
- **Environment details** (Claude Code version, VS Code version, OS)
- **Screenshots** if applicable
- **Logs or error messages**

### 💡 Suggesting Features

Feature suggestions are welcome! Please include:

- **Use case**: What problem does this solve?
- **Proposed solution**: How should it work?
- **Alternatives considered**: What other approaches did you consider?
- **Additional context**: Any other relevant information

### 📝 Improving Documentation

Documentation improvements are highly valued! You can:

- Fix typos or grammatical errors
- Add examples or clarifications
- Translate to other languages
- Add tutorials or guides

### 🔧 Code Contributions

#### Good First Issues

Look for issues labeled `good first issue` - these are great starting points!

#### Types of Contributions We're Looking For

1. **New Agent Personas**
   - Domain-specific agents (e.g., data-scientist, devops-engineer)
   - Framework-specific agents (e.g., react-developer, django-developer)

2. **Improved Prompts**
   - Better anti-hallucination protocols
   - More effective verification strategies
   - Framework-specific instructions

3. **Workflow Enhancements**
   - New workflow strategies
   - Better orchestration patterns
   - Improved user validation flows

4. **Integration Support**
   - Support for other AI coding tools
   - CI/CD integration
   - IDE plugins

5. **Bug Fixes**
   - Path handling issues
   - Verification failures
   - Edge case handling

---

## Development Setup

### Prerequisites

- Git
- A text editor (VS Code recommended)
- Claude Code or GitHub Copilot (for testing)

### Setup Steps

1. **Fork the repository**

   Click the "Fork" button on GitHub

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR-USERNAME/ai-orchestration-workflow.git
   cd ai-orchestration-workflow
   ```

3. **Create a branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Make your changes**

5. **Test your changes**
   - Test with Claude Code and/or GitHub Copilot
   - Ensure workflows complete successfully
   - Verify documentation is accurate

6. **Commit your changes**
   ```bash
   git commit -m "feat(agents): add data-scientist persona"
   ```

7. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

8. **Create a Pull Request**

---

## Contribution Guidelines

### Adding a New Agent

When adding a new agent persona:

1. **Create both Claude Code and GitHub Copilot versions**
   - `.claude/agents/your-agent.md`
   - `.github/chatmodes/your-agent.chatmode.md`

2. **Follow the existing structure**
   ```markdown
   ---
   name: your-agent
   description: Brief description
   ---
   
   # Agent Name
   
   ## Core Responsibilities
   - ...
   
   ## Quality Standards
   - ...
   
   ## What You NEVER Do
   - ...
   ```

3. **Include anti-hallucination measures**
   - Evidence-based decisions
   - Verification requirements
   - Codebase investigation steps

4. **Document integration with other agents**
   - Which agents hand off to this one?
   - Which agents receive from this one?

### Modifying Existing Prompts

When modifying prompts:

1. **Test thoroughly** before submitting
2. **Document the change** in your PR
3. **Explain the reasoning** behind the change
4. **Consider backward compatibility**

### Adding Workflow Strategies

When adding new workflow strategies:

1. **Document when to use** the strategy
2. **List all agents involved**
3. **Include user validation points**
4. **Add to the orchestrator** (both Claude Code and GitHub Copilot versions)

---

## Pull Request Process

### Before Submitting

- [ ] I have tested my changes with Claude Code and/or GitHub Copilot
- [ ] I have updated documentation as needed
- [ ] I have added entries for both `.claude` and `.github` if applicable
- [ ] My commit messages follow the [conventional commits](https://www.conventionalcommits.org/) format
- [ ] I have searched for existing issues/PRs before creating this one

### PR Title Format

Use conventional commits format:
```
feat(agents): add data-scientist persona
fix(orchestrator): correct path handling on Windows
docs(readme): add video tutorial link
```

### PR Description Template

```markdown
## Description
Brief description of what this PR does

## Type of Change
- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to change)
- [ ] Documentation update

## How Has This Been Tested?
Describe how you tested your changes

## Checklist
- [ ] My code follows the style guidelines
- [ ] I have performed a self-review
- [ ] I have commented my code where necessary
- [ ] I have updated the documentation
- [ ] My changes generate no new warnings
```

### Review Process

1. **Automated checks** must pass
2. **At least one maintainer** review required
3. **All conversations** must be resolved
4. **CI/CD checks** must pass (if applicable)

---

## Style Guide

### Markdown Files

- Use ATX-style headers (`#`, `##`, `###`)
- One sentence per line (for easier diffs)
- Use fenced code blocks with language identifiers
- Include alt text for images

### Agent Personas

- Start with clear role definition
- Include "Core Responsibilities" section
- Include "What You NEVER Do" section
- Add anti-hallucination protocols
- Reference codebase patterns with file:line citations

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance

**Scopes:**
- `agents`: Agent persona files
- `prompts`: Prompt files
- `orchestrator`: Orchestration logic
- `chatmodes`: GitHub Copilot chatmodes
- `commands`: Claude Code commands
- `docs`: Documentation
- `ci`: CI/CD configuration

---

## Recognition

Contributors will be recognized in:
- The project README
- Release notes for significant contributions
- The contributors page on GitHub

---

## Questions?

- 💬 Open a [Discussion](https://github.com/Hive-Academy/ai-orchestration-workflow/discussions)
- 🐛 Open an [Issue](https://github.com/Hive-Academy/ai-orchestration-workflow/issues)
- 📧 Contact maintainers directly for sensitive matters

---

Thank you for helping make AI development workflows better for everyone! 🙏
