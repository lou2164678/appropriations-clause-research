# Sources Directory

This directory stores **entity files** for all source materials collected during research. Each source gets its own markdown file following standardized templates.

## CRITICAL PRINCIPLE: Entity-First Workflow

❌ **NEVER** paste research directly into deliverables  
✅ **ALWAYS** create source entity first, then link to it from propositions/deliverables

**Why?**
- **Reusability**: One source supports multiple propositions
- **Accuracy**: Single source of truth - update once, propagates everywhere
- **Traceability**: Wikilinks show what supports what
- **Quality**: Forces citation verification before use

---

## Directory Structure

```
sources/
├── cases/              Supreme Court, Circuit, District cases
├── statutes/           Federal statutes (USC, Federal Reserve Act, etc.)
├── gao/
│   ├── red-book/       GAO Red Book chapters
│   └── decisions/      Individual GAO decisions/opinions
├── omb/                OMB Circulars (A-11, A-136, etc.)
├── treasury/           Treasury orders, manuals, guidance
└── frb/                Federal Reserve Board regulations, circulars
```

---

## How to Create a Source Entity

### Step 1: Find a Source During Research
Example: You're researching P1 and find *Reeside v. Walker* case

### Step 2: Create Entity File
Navigate to appropriate subdirectory:
- Cases → `sources/cases/`
- Statutes → `sources/statutes/`
- GAO → `sources/gao/red-book/` or `sources/gao/decisions/`

### Step 3: Use Template
Copy the relevant template (see below) and fill in:
- Full citation (Bluebook format)
- Holding/key language
- Relevant excerpts with pinpoints
- Tags for searchability

### Step 4: Link to Propositions
In the entity file, add wikilinks to propositions this source supports:
```markdown
**Supports**: [[propositions/p1-draw-definition]], [[propositions/p2-no-statutory-appropriation]]
```

### Step 5: Link FROM Propositions
Open the proposition file, add wikilink to this source:
```markdown
- [ ] [[sources/cases/reeside-v-walker]] - Executive obligations binding Treasury
```

---

## Source Entity Templates

### CASE TEMPLATE

```markdown
---
source-type: case
court: [Supreme Court / D.C. Circuit / etc.]
citation: [Bluebook citation]
year: [YYYY]
status: analyzed
tags: [tag1, tag2, tag3]
relevant-to: [p1, p2, etc.]
---

# [Case Name]

## Citation
[Full Bluebook citation]

## Court & Year
[Court name], [Year]

## Holding
[Precise holding - what did the court actually decide?]

## Relevant Language

### [Topic/Section 1]
> "[Exact quote with citation to page]" - [Case], [Volume] [Reporter] at [Page].

**Analysis**: [Why this language matters for our research]

### [Topic/Section 2]
> "[Quote]" - [Pinpoint].

**Analysis**: [Relevance]

## Application to Our Propositions

**Supports**: [[propositions/p#-name]]
**Reasoning**: [How this case supports the proposition]

**Contradicts/Complicates**: [If any]
**Why**: [Explanation]

## Counterarguments from This Case
[Language opponent might cite]
[Our rebuttal]

## Subsequent History / Treatment
- [ ] Shepardized: [Date]
- [ ] Still good law: Yes/No
- [ ] Cited by: [Key subsequent cases]

## Notes
[Research notes, questions, cross-references]

---

**Created**: [Date]  
**Last Updated**: [Date]  
**Status**: Complete / Needs Shepardizing / Needs Further Analysis
```

---

### STATUTE TEMPLATE

```markdown
---
source-type: statute
citation: [USC citation]
title: [Statute title]
status: analyzed
tags: [tag1, tag2, tag3]
relevant-to: [p1, p2, etc.]
---

# [Statute Short Name]

## Citation
[Full citation: 12 U.S.C. § 411]

## Full Text
[Copy complete relevant statutory text - use official source]

## Effective Date & Amendments
- **Original enactment**: [Date, Public Law]
- **Key amendments**: [Dates and changes]
- **Current version**: [Date verified]

## Operative Language

### Authorization vs. Appropriation Analysis
**Language type**: [Authorization / Appropriation / Neither]
**Key words**: ["may issue" / "is hereby appropriated" / etc.]
**GAO Category**: [From Red Book - see [[sources/gao/red-book/authorization-vs-appropriation]]]

### Relevant Provisions
**§ [subsection]**: [Quote]
- **Meaning**: [Interpretation]
- **Authority**: [Cases/GAO interpreting this]

## Application to Propositions

**Supports**: [[propositions/p#-name]]
**How**: [Explanation]

**Related statutes**: [[sources/statutes/[other-statute]]]

## Legislative History
[If relevant: Committee reports, floor debates, amendments]

## Implementing Regulations
[Link to Treasury orders, FRB circulars implementing this statute]

## Case Law Interpreting This Statute
- [[sources/cases/[case-name]]] - [Brief description of interpretation]

## Notes
[Research notes]

---

**Created**: [Date]  
**Last Updated**: [Date]  
**Source**: [Westlaw / Cornell LII / GPO]
```

---

### GAO DECISION TEMPLATE

```markdown
---
source-type: gao-decision
decision-number: [B-XXXXXX]
date: [YYYY-MM-DD]
status: analyzed
tags: [tag1, tag2, tag3]
relevant-to: [p1, p2, etc.]
---

# GAO Decision [Number]

## Citation
[GAO Decision Number], [Date], [Subject Line]

## Subject
[What this decision addressed]

## Holding / Conclusion
[What GAO decided]

## Relevant Analysis

### [Topic 1]
> "[Quote from decision]"

**Significance**: [Why this matters]

### [Topic 2]
> "[Quote]"

**Significance**: [Relevance to propositions]

## Legal Standards Applied
[What GAO Red Book chapters / prior decisions cited]

## Factual Scenario
[Brief description - for analogy purposes]

## Application to Our Research

**Supports**: [[propositions/p#-name]]
**Analogy**: [How this decision's facts/law apply to FRN issue]

**Distinguishable**: [Any differences to note]

## Related GAO Materials
- [[sources/gao/red-book/[chapter]]] - Red Book chapter cited
- [[sources/gao/decisions/[other-decision]]] - Related decision

## Notes
[Research notes]

---

**Created**: [Date]  
**Last Updated**: [Date]  
**Source**: [GAO website URL]
```

---

### OMB CIRCULAR TEMPLATE

```markdown
---
source-type: omb-circular
circular-number: [A-11 / A-136 / etc.]
section: [Section number if applicable]
status: analyzed
tags: [tag1, tag2, tag3]
relevant-to: [p1, p2, etc.]
---

# OMB Circular [Number]

## Full Title
[Official title of circular]

## Relevant Sections

### Section [X]: [Title]
**Text**:
[Quote relevant text]

**Definitions**:
- **[Term]**: [Definition from circular]
- **[Term]**: [Definition]

### Application to FRN Research
**Issue**: [What question this circular addresses]
**Answer**: [What the circular says]
**Implications**: [How this affects propositions]

## Budget Treatment of Currency Operations
[Specific guidance on how OMB treats currency issuance, if covered]

## Relationship to GAO Red Book
[How OMB circular aligns/differs from GAO standards]

## Application to Propositions

**Supports**: [[propositions/p#-name]]
**How**: [Explanation]

## Notes
[Research notes]

---

**Created**: [Date]  
**Last Updated**: [Date]  
**Source**: [OMB.gov URL]
**Version**: [Year/version number]
```

---

## Tagging Strategy

Use consistent tags for easy searching:

**By Topic**:
- `appropriations-clause`
- `draw-from-treasury`
- `expenditure`
- `obligation`
- `authorization`
- `collateral`
- `frn-issuance`
- `fiscal-agent`
- `historical-practice`

**By Source Strength**:
- `scotus` (Supreme Court)
- `circuit` (Circuit court)
- `gao-authority` (GAO binding)
- `persuasive` (Secondary authority)

**By Position**:
- `supports-us`
- `adverse-authority`
- `neutral`

---

## Quality Checklist

Before marking any source entity "Complete":
- [ ] Full citation in Bluebook format
- [ ] Exact quotes with pinpoint pages
- [ ] Tags added for searchability
- [ ] Linked to relevant propositions
- [ ] Linked FROM relevant propositions (bidirectional)
- [ ] Shepardized (for cases) or version-checked (for regs/statutes)
- [ ] Analysis section explains relevance

---

## When to Create vs. When to Link

**Create NEW entity** when:
- This is the first time you've encountered this source
- No entity file exists for it yet

**Link to EXISTING entity** when:
- You discover a source supports another proposition
- Add wikilink from new proposition to existing source entity
- Update existing source entity to note new proposition support

---

## Searching Existing Entities

Before creating a new entity, check if it already exists:

```bash
# In sources/ directory
grep -r "Reeside v. Walker" .
# Or use file browser search
```

Or use mem-agent query:
```
Query: "Show all case entities with name containing 'Reeside'"
```

---

## Next Steps

1. **When you find your first source**: Copy the relevant template above
2. **Create entity file** in appropriate subdirectory
3. **Fill in all sections** with citation, holding, relevant language
4. **Link to propositions** this source supports
5. **Update proposition file** to link back to this source

**Example first source**: [[sources/cases/reeside-v-walker]] (for P1 research)

---

**Last Updated**: 2025-10-02  
**Status**: Templates created; no sources collected yet
