# Contributing to This Research System

Thank you for your interest in improving this legal research management system!

---

## 🎯 Types of Contributions Welcome

### 1. **Bug Reports**
Found something broken? Please report:
- Steps to reproduce
- Expected vs actual behavior
- Your setup (OS, Claude Desktop version, mem-agent version)

### 2. **Documentation Improvements**
- Clarifying confusing instructions
- Adding examples
- Fixing typos
- Translating to other languages

### 3. **New Features**
- Additional entity templates (for different source types)
- Automation scripts
- Better visualizations
- Alternative MCP server configurations

### 4. **Adaptations for Other Research Domains**
- Scientific research
- Historical research
- Business/market research
- Academic literature reviews

---

## 🛠️ How to Contribute

### Reporting Issues

**Create an issue with**:
- Clear title: "Can't connect mem-agent on Windows 11"
- Description of problem
- Steps to reproduce
- Screenshots if applicable
- Your environment details

### Suggesting Features

**Open an issue with**:
- Clear use case: "As a researcher, I need X because Y"
- Proposed solution
- Examples of similar features elsewhere

### Contributing Code/Documentation

1. **Fork the repository**
2. **Create a branch**: `git checkout -b feature/your-feature-name`
3. **Make changes**:
   - Follow existing file structure
   - Update relevant documentation
   - Add examples if creating new features
4. **Test your changes**:
   - Install on fresh system
   - Verify instructions work
   - Check all links in markdown files
5. **Submit pull request**:
   - Describe what changed and why
   - Link to related issue if applicable

---

## 📝 Style Guidelines

### Markdown Documentation
- Use clear headers (`##`, `###`)
- Include code blocks with language tags: ` ```bash ` 
- Add emojis for visual navigation (sparingly)
- Keep line length under 120 characters
- Include examples for complex concepts

### File Naming
- Lowercase with hyphens: `source-template.md`
- Descriptive names: `p1-memo-draw-definition.md` not `memo1.md`
- Consistent extensions: `.md` for all markdown

### Directory Structure
```
memory/entities/
├── [category]/           ← Plural category name
│   ├── README.md         ← Always include category guide
│   └── [entity-name].md  ← Individual entities
```

### YAML Frontmatter Format
```yaml
---
type: [case|statute|gao-decision|etc]
status: [not-started|in-progress|complete]
tags: [tag1, tag2, tag3]
relevant-to: [p1, p2]
---
```

---

## 🧪 Testing Checklist

Before submitting changes:

- [ ] Fresh clone works on your machine
- [ ] Installation instructions are accurate
- [ ] All markdown links resolve (no 404s)
- [ ] Claude Desktop can access memory folder
- [ ] mem-agent creates/retrieves entities correctly
- [ ] User guide examples are copy-paste ready
- [ ] No sensitive research content committed

---

## 🌍 Adapting for Other Domains

Want to use this system for non-legal research? Great!

**What to modify**:

1. **Proposition files** → Replace with your research questions/hypotheses
2. **Source categories** → Replace `cases/`, `statutes/`, `gao/` with your source types
3. **Deliverable workflows** → Adapt to your output formats (papers, reports, etc.)
4. **User dashboard** → Update milestones and metrics
5. **Templates** → Create source templates for your domain

**What to keep**:
- Entity-first architecture
- Bidirectional linking strategy
- mem-agent MCP integration
- Quality control systems

**Share your adaptation!** We'd love to see how this system works in other fields.

---

## 🎓 Documentation Standards

### For End Users (Non-Technical)
- Plain English, no jargon
- Step-by-step instructions
- Copy-paste commands
- Screenshots or examples
- Troubleshooting sections

### For Technical Setup
- Assume basic command-line knowledge
- Include OS-specific instructions
- Provide troubleshooting for common errors
- Link to external documentation

### For Developers
- Architecture diagrams
- Data flow explanations
- API documentation (if applicable)
- Testing procedures

---

## 🐛 Known Issues & Limitations

Before reporting bugs, check if it's a known limitation:

1. **mem-agent requires Node.js 18+** - Won't work on older versions
2. **Windows path format** - Requires double backslashes or forward slashes
3. **Case-sensitive filesystems** - Wikilinks must match filename case exactly
4. **Large files** - mem-agent may slow down with 1000+ entity files

---

## 📦 Pull Request Process

1. **Create descriptive PR title**: "Add example entity files for P1-P3"
2. **Fill out PR template** (if provided)
3. **Link to issue**: "Closes #123"
4. **Request review** from maintainers
5. **Address feedback** if changes requested
6. **Maintainers will merge** if approved

### What Makes a Good PR?
- ✅ Single focused change (not 10 unrelated fixes)
- ✅ Clear commit messages
- ✅ Updated documentation
- ✅ Tested on at least one platform
- ✅ No breaking changes (or clearly documented)

---

## 💬 Community Guidelines

- **Be respectful** - This is a collaborative space
- **Be patient** - Maintainers may be busy with research
- **Be constructive** - Critique ideas, not people
- **Be helpful** - Answer questions from other users

---

## 🙏 Recognition

Contributors will be:
- Listed in README.md
- Credited in release notes
- Mentioned in documentation they improve

Significant contributions may result in:
- Maintainer status
- Decision-making input on project direction

---

## 📞 Questions?

Not sure if your idea fits? **Open an issue** to discuss before coding!

Prefer email? Contact: [project-maintainer-email]

---

## 🎯 Priority Areas

We especially need help with:

1. **Windows testing** - Most development on macOS, need Windows validation
2. **Example entities** - Completed sample cases, statutes, memos
3. **Automation scripts** - Source creation, link checking, index generation
4. **Alternative visualizations** - Graph view, timeline view, dependency maps
5. **Video tutorials** - Screen recordings for complex setup steps

---

**Thank you for contributing to better research workflows!** 🚀
