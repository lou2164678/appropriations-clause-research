# Appropriations Clause Legal Research System

A mem-agent powered research management system for complex legal research projects. Uses Claude Desktop + MCP (Model Context Protocol) to organize 100+ sources across 9 propositions and produce 11 deliverables.

---

## 📋 What This Is

A markdown-based knowledge management system that uses **mem-agent** (via Claude Desktop MCP) to:
- Organize legal research sources (cases, statutes, GAO decisions, etc.)
- Track progress across 9 research propositions
- Link sources bidirectionally to arguments
- Enable AI-powered retrieval and synthesis
- Generate deliverables (memos, charts, briefs) from organized research

**Use Case**: Multi-week legal research project with 100+ sources, complex interdependencies, and multiple deliverable formats.

---

## 🚀 Quick Start

### For End Users (Researchers)
1. Someone already set up this system for you
2. Open **`START-HERE.md`** for 5-minute guide
3. Open **`HOW-TO-USE-THIS-SYSTEM.md`** for complete instructions

### For Technical Setup (DevOps/IT)
See **`INSTALLATION.md`** for complete setup instructions

---

## 📦 What's Included

```
appropriations-clause-research/
├── README.md                          ← You are here
├── START-HERE.md                      ← End user quick start
├── HOW-TO-USE-THIS-SYSTEM.md          ← End user complete guide
├── INSTALLATION.md                    ← Technical setup guide
├── .gitignore                         ← Git ignore rules
├── claude_desktop_config.json.example ← MCP config template
└── memory/
    ├── user.md                        ← Research dashboard (command center)
    └── entities/
        ├── propositions/              ← 9 research arguments
        ├── sources/                   ← Cases, statutes, GAO, OMB, etc.
        ├── deliverables/              ← Workflow files for memos/charts
        ├── counterarguments/          ← Opposing arguments
        └── research-notes/            ← Daily logs, questions, citations
```

---

## 🔧 Requirements

### Software Prerequisites
- **macOS** 10.15+ (or Windows 10+, Linux)
- **Claude Desktop** (free download from anthropic.com)
- **Git** (for cloning this repository)
- **Node.js** 18+ (for mem-agent MCP server)

### Optional (Recommended)
- **Obsidian** (for markdown editing with backlinks)
- **VS Code** (alternative markdown editor)

---

## 🎯 Key Features

### 1. **Entity-First Architecture**
- One file per source (case, statute, GAO decision)
- Prevents duplication and ensures single source of truth
- Bidirectional wikilinks create knowledge graph

### 2. **Mem-Agent Integration**
- Claude Desktop acts as research assistant
- Natural language queries retrieve relevant sources
- RAG (Retrieval-Augmented Generation) for memo drafting

### 3. **Progress Tracking Dashboard**
- Real-time status across 9 propositions
- Source counts, deliverable completion, metrics
- Phase milestones and weekly goals

### 4. **Quality Control Systems**
- Citation verification queue
- Counterargument tracking
- Daily research logs
- Escalation protocols for issues

### 5. **Deliverable Workflows**
- Step-by-step compilation instructions
- Not templates, but processes for gathering entities → synthesizing → drafting
- 11 deliverables supported (memos, charts, flowcharts, appendices)

---

## 📚 Documentation

| Document | Audience | Purpose |
|----------|----------|---------|
| `README.md` | Everyone | Project overview |
| `START-HERE.md` | End users | 5-minute quick start |
| `HOW-TO-USE-THIS-SYSTEM.md` | End users | Complete user guide |
| `INSTALLATION.md` | Tech setup | Setup instructions |
| `memory/user.md` | End users | Daily dashboard |
| `memory/entities/sources/README.md` | End users | How to create source entities |
| `memory/entities/deliverables/README.md` | End users | How to compile deliverables |

---

## 🏗️ Architecture Overview

### Data Flow
```
Research Sources
    ↓
Create Entity Files (markdown)
    ↓
Tag & Link to Propositions
    ↓
Mem-Agent Indexes (MCP)
    ↓
Claude Desktop Retrieves
    ↓
Compile into Deliverables
```

### Technology Stack
- **Storage**: Markdown files (plain text, version-controllable)
- **Links**: Wikilinks `[[entity-name]]` format
- **Metadata**: YAML frontmatter
- **AI**: Claude 3.5 Sonnet via Claude Desktop
- **MCP Server**: mem-agent (Qwen3-4B-Thinking model)
- **Interface**: Natural language chat

---

## 🎓 Workflow Example

### Adding a Source
**Researcher tells Claude**:
```
I found: Reeside v. Walker, 52 U.S. 272 (1850)
Holding: "The Secretary's obligation binds the Treasury"
Quote: "When the Secretary commits funds..." (page 291)
Supports Proposition 1
```

**Mem-agent creates**:
- `/memory/entities/sources/cases/reeside-v-walker.md`
- Links it to `/memory/entities/propositions/p1-draw-definition.md`
- Updates dashboard progress

### Retrieving Information
**Researcher asks Claude**:
```
What do my sources say about Treasury draws?
```

**Mem-agent returns**:
- Reeside v. Walker: "Secretary's obligation binds Treasury" (page 291)
- GAO Red Book: "Draw = diminishment of federal resources"
- 12 USC §411: "Notes issued under Secretary's direction"

### Compiling a Deliverable
**Researcher asks Claude**:
```
Help me compile the Proposition 1 memo
```

**Mem-agent**:
1. Gathers all sources linked to P1
2. Extracts holdings and quotes
3. Organizes by memo section
4. Drafts sections using researcher's sources

---

## 🔒 Security & Privacy

- **All data stored locally** on user's machine
- **No cloud sync** of research materials
- **Mem-agent runs locally** via MCP
- **Claude API calls**: Only for text generation, not data storage
- Perfect for **confidential legal research**

---

## 📊 Use Cases

This system is designed for:
- ✅ **Multi-week research projects** (4-12 weeks)
- ✅ **100+ source documents** across multiple types
- ✅ **Complex interdependencies** between arguments
- ✅ **Multiple deliverables** in different formats
- ✅ **Team collaboration** (via git)
- ✅ **Citation accuracy requirements** (legal, academic)

Not ideal for:
- ❌ One-off research tasks
- ❌ Projects with <20 sources
- ❌ Simple note-taking
- ❌ Non-technical users without setup support

---

## 🤝 Contributing

This is a **template system** designed for the Appropriations Clause research project but adaptable to any complex research workflow.

**To adapt for your project**:
1. Fork/clone this repository
2. Modify proposition files (`memory/entities/propositions/`)
3. Update deliverable workflows (`memory/entities/deliverables/`)
4. Customize source categories in `memory/entities/sources/`
5. Update dashboard (`memory/user.md`)

**Improvements welcome**:
- Additional entity templates
- Automation scripts
- Better visualizations
- Alternative MCP server configurations

---

## 📝 License

MIT License - Free to use, modify, and distribute.

---

## 🙏 Acknowledgments

Built using:
- **Anthropic Claude** (3.5 Sonnet) - AI assistant
- **mem-agent** - MCP server for local knowledge graph
- **Model Context Protocol (MCP)** - Anthropic's standard for AI-tool integration

Inspired by:
- **Zettelkasten** method (Niklas Luhmann)
- **Obsidian** knowledge management
- **Legal research workflows** (Bluebook, GAO Red Book)

---

## 📞 Support

**For setup issues**: See `INSTALLATION.md`  
**For usage questions**: See `HOW-TO-USE-THIS-SYSTEM.md`  
**For technical bugs**: Check Claude Desktop + mem-agent logs

---

## 🔄 Version

**Current Version**: 1.0.0  
**Last Updated**: October 2025  
**Compatible with**: Claude Desktop 0.7.0+, mem-agent MCP server

---

## 🚦 Status

- ✅ Core architecture complete
- ✅ All deliverable workflows created
- ✅ User documentation complete
- ✅ Installation guide complete
- ⏳ Example entities (in progress)
- ⏳ Automation scripts (planned)

---

**Ready to start?** Open `START-HERE.md` or `INSTALLATION.md` depending on your role!