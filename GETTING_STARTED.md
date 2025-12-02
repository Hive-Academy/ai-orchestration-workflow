# 🚀 Getting Started Guide

This guide will walk you through setting up the AI Orchestration Workflow in your project.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Your First Workflow](#your-first-workflow)
5. [Customization](#customization)
6. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### For Claude Code
- [Claude Code](https://claude.ai/code) CLI installed and configured
- A project with existing codebase (the system learns from your code!)

### For GitHub Copilot
- [GitHub Copilot](https://github.com/features/copilot) subscription
- VS Code with Copilot extension installed
- A project with existing codebase

### General Requirements
- Git initialized in your project
- Basic understanding of your project's architecture

---

## Installation

### Option 1: Copy Required Folders

#### For Claude Code Only
```bash
# Navigate to this template repository
cd ai-orchestration-workflow

# Copy .claude folder to your project
cp -r .claude /path/to/your/project/

# Create task tracking folder
mkdir -p /path/to/your/project/task-tracking
```

#### For GitHub Copilot Only
```bash
# Copy .github folder to your project
cp -r .github /path/to/your/project/

# Create task tracking folder
mkdir -p /path/to/your/project/task-tracking
```

#### For Both (Recommended)
```bash
# Copy both folders for maximum flexibility
cp -r .claude /path/to/your/project/
cp -r .github /path/to/your/project/

# Create task tracking folder
mkdir -p /path/to/your/project/task-tracking
```

### Option 2: Clone and Merge

```bash
# Clone this repository
git clone https://github.com/Hive-Academy/ai-orchestration-workflow.git

# Copy relevant folders to your project
cp -r ai-orchestration-workflow/.claude /path/to/your/project/
cp -r ai-orchestration-workflow/.github /path/to/your/project/
```

### Option 3: Use as Template (GitHub)

Click "Use this template" on GitHub to create a new repository with all the workflow files included.

---

## Configuration

### Step 1: Create Task Registry

Create a `task-tracking/registry.md` file in your project:

```markdown
# Task Registry

| Task ID | Description | Status | Created | Completed |
|---------|-------------|--------|---------|-----------|
| --- | --- | --- | --- | --- |
```

This file tracks all tasks created by the orchestration workflow.

### Step 2: Customize Copilot Instructions (GitHub Copilot)

Edit `.github/copilot-instructions.md` to match your project:

```markdown
# Your Project - AI Coding Instructions

## 🏗️ Architecture Overview

[Describe your project's architecture here]

## 📋 Project-Specific Conventions

### Coding Standards
- [Your coding standards]

### Import Patterns
- [Your import patterns]

### Framework Standards
- [Your framework-specific rules]
```

### Step 3: Customize Agent Personas (Optional)

Each agent can be customized for your project's needs:

#### For Claude Code
Edit files in `.claude/agents/`:
- Add your project's specific patterns
- Reference your codebase structure
- Include your naming conventions

#### For GitHub Copilot
Edit files in `.github/chatmodes/`:
- Add your project's specific patterns
- Reference your codebase structure
- Include your naming conventions

---

## Your First Workflow

### Using Claude Code

1. **Open your project** in Claude Code

2. **Start the orchestration**:
   ```
   /orchestrate "Add a user profile feature with avatar upload"
   ```

3. **Follow the workflow**:
   - The orchestrator will analyze your task
   - Project Manager creates requirements
   - **YOU VALIDATE**: Reply "APPROVED" or provide feedback
   - Software Architect creates implementation plan
   - **YOU VALIDATE**: Reply "APPROVED" or provide feedback
   - Team Leader decomposes into tasks
   - Developers implement
   - QA phase (your choice: tester, reviewer, both, or skip)

4. **Check your artifacts**:
   ```bash
   ls task-tracking/TASK_2025_001/
   # You'll see: context.md, task-description.md, implementation-plan.md, tasks.md, etc.
   ```

### Using GitHub Copilot

1. **Open your project** in VS Code

2. **Open Copilot Chat** (Ctrl+Shift+I or Cmd+Shift+I)

3. **Select the Workflow Orchestrator chatmode** (if available)

4. **Start the orchestration**:
   ```
   /orchestrate "Add a user profile feature with avatar upload"
   ```

5. **Follow the prompts** - the workflow will guide you through each phase

---

## Customization

### Adding New Agent Personas

#### For Claude Code
Create a new file in `.claude/agents/your-agent.md`:

```markdown
---
name: your-agent
description: Description of what this agent does
---

# Your Agent Name

You are an expert in [domain] who [responsibility].

## Core Responsibilities
- [Responsibility 1]
- [Responsibility 2]

## Quality Standards
- [Standard 1]
- [Standard 2]

## What You NEVER Do
- [Anti-pattern 1]
- [Anti-pattern 2]
```

#### For GitHub Copilot
Create a new file in `.github/chatmodes/your-agent.chatmode.md`:

```markdown
---
description: Description of what this agent does
tools: ['edit', 'search', 'runCommands', ...]
model: Claude Opus 4.5 (Preview) (copilot)
---

# Your Agent Name

You are an expert in [domain] who [responsibility].

[Same structure as Claude Code agent]
```

### Customizing Workflow Strategies

Edit `.claude/commands/orchestrate.md` or `.github/prompts/orchestrate.prompt.md`:

```markdown
## Execution Strategies

### YOUR_CUSTOM_STRATEGY

```
[your-custom-agent-1] → USER VALIDATES
↓
[your-custom-agent-2] → implementation
↓
[qa-phase]
```

**When to use**: [Describe when this strategy applies]
```

### Adding Project-Specific Patterns

Add to your agent files:

```markdown
## Project-Specific Patterns

### Pattern: [Your Pattern Name]
**Evidence**: [file path where this pattern is used]
**Usage**: [How to apply this pattern]

### Anti-Pattern: [What to Avoid]
**Why**: [Explanation]
```

---

## Troubleshooting

### "Task ID not incrementing"

**Problem**: New tasks get the same ID or restart from 001

**Solution**: Check your `task-tracking/registry.md` file:
- Ensure it exists
- Ensure it has the correct table format
- The orchestrator reads this to find the next ID

### "Agent doesn't follow my project conventions"

**Problem**: AI generates code that doesn't match your standards

**Solution**: 
1. Add explicit patterns to `.github/copilot-instructions.md`
2. Include file:line citations to existing code examples
3. Add to relevant agent files in `.claude/agents/` or `.github/chatmodes/`

### "Verification fails even when code is correct"

**Problem**: Team Leader reports files don't exist

**Solution**: 
- Ensure paths are absolute
- Check for OS-specific path separators
- Verify the file was actually written (not just proposed)

### "Workflow stops unexpectedly"

**Problem**: The workflow doesn't continue to the next phase

**Solution**:
1. Check if validation is required (look for "USER VALIDATION" checkpoints)
2. Reply with "APPROVED" to continue or provide feedback
3. For continuation, use `/orchestrate TASK_2025_XXX` with your task ID

### "Git commits not created"

**Problem**: Team Leader says commits exist but `git log` shows nothing

**Solution**:
- Team Leader creates commits, but only after code-logic-reviewer approval
- Check if there were rejection reasons
- Verify the developer actually created the files (not stubs)

---

## Best Practices

### 1. Start Small
Begin with a simple feature to understand the workflow before tackling complex tasks.

### 2. Provide Clear Requirements
The more specific your initial request, the better the results:
```
❌ "Add authentication"
✅ "Add JWT-based authentication with email/password login, supporting refresh tokens and logout"
```

### 3. Validate Thoroughly
Don't just approve everything - review the requirements and architecture carefully. Corrections at the planning stage save hours of rework.

### 4. Keep Your Codebase Clean
The system learns from your existing code. Good patterns in your codebase = good patterns in generated code.

### 5. Use Task Continuation
If a workflow gets interrupted:
```
/orchestrate TASK_2025_003
```
This resumes from where you left off.

### 6. Review Generated Artifacts
All deliverables are in `task-tracking/TASK_ID/`. These documents:
- Provide audit trail
- Help onboard new team members
- Can be used as templates for similar tasks

---

## Next Steps

1. ⭐ Star this repository
2. 🔧 Customize for your project
3. 🚀 Run your first workflow
4. 📖 Check the [full documentation](README.md)
5. 🤝 [Contribute](CONTRIBUTING.md) improvements back!

---

## Need Help?

- 📚 [Full Documentation](README.md)
- 🐛 [Report Issues](https://github.com/Hive-Academy/ai-orchestration-workflow/issues)
- 💬 [Discussions](https://github.com/Hive-Academy/ai-orchestration-workflow/discussions)
- 📺 [Video Tutorial](#) (Coming soon)
