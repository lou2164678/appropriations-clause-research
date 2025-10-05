# Deliverables Directory

This directory contains workflow files for all research deliverables. Each file provides **compilation instructions** rather than templates - showing how to gather research from entity files and synthesize into the final deliverable format.

## How to Use These Files

1. **Start research** on a proposition ([[propositions/p1-draw-definition]], etc.)
2. **Create entity files** for each source you find (cases, statutes, GAO decisions)
3. **Link entities** to propositions using wikilinks
4. **When ready to compile**, open the deliverable workflow file
5. **Follow the step-by-step instructions** to pull from entities and create final output

## Deliverable Index

### Proposition 1: Draw Definition
- [[p1-memo-draw-definition]] - Memo defining "draw" with record citations
- [[p1-flowchart-custody]] - Custody & controls flowchart

### Proposition 2: No Statutory Appropriation
- [[p2-chart-statutory]] - Statutory classification chart

### Proposition 3: Collateral = Expenditure
- [[p3-memo-collateral]] - Doctrinal memo on collateral

### Proposition 4: Standing & Remedies
- [[p4-memo-remedies]] - Remedies/justiciability brief section

### Proposition 5: Historical Practice
- [[p5-appendix-historical]] - Historical practices appendix

### Proposition 6: Obligations Reconciliation
- [[p6-memo-synthesis]] - Synthesis memo

### Proposition 7: Adverse Precedent
- [[p7-adverse-authority-sheet]] - Two-page answer sheet

### Proposition 8: State Overlay
- [[p8-bridge-section]] - State/federal linkage section

### Proposition 9: Preservation
- [[p9-preservation-compendium]] - Preservation compendium

### Section B: Litigation Strategy
- [[b-strategy-memo]] - Litigation strategy memo (3-5 pages)

## Workflow Principles

### The Three-Step Process
1. **Sources** → Create entity files for raw materials
2. **Entities** → Link and organize into knowledge graph
3. **Deliverables** → Synthesize using workflow instructions

### Never Skip the Entity Step
❌ **Don't do this**: Research → Paste directly into deliverable  
✅ **Do this**: Research → Create entity → Link to proposition → Compile deliverable

### Why Entity-First Approach?
- **Reusability**: Same source supports multiple propositions
- **Accuracy**: Single source of truth; update once, propagates everywhere
- **Traceability**: Wikilinks show which sources support which conclusions
- **Quality**: Forces verification before incorporation into deliverable

## Deliverable Types

### Memos
- **Format**: Standard legal memo structure
- **Length**: 8-20 pages depending on proposition
- **Citations**: Bluebook format with pinpoint pages
- **Workflow files**: p1-memo, p3-memo, p4-memo, p6-memo

### Charts/Tables
- **Format**: Markdown tables
- **Purpose**: Organize multiple sources for comparison
- **Annotations**: Each row cites authority
- **Workflow files**: p2-chart

### Visual Diagrams
- **Format**: Flowcharts (Mermaid or similar)
- **Purpose**: Illustrate processes/relationships
- **Annotations**: Each node cites authority
- **Workflow files**: p1-flowchart

### Appendices
- **Format**: Organized source collection
- **Purpose**: Supporting materials for brief
- **Annotations**: Editorial notes + citations
- **Workflow files**: p5-appendix, p9-compendium

### Brief Sections
- **Format**: Argument-ready prose
- **Purpose**: Drop directly into appellate brief
- **Style**: Persuasive, concise, citation-heavy
- **Workflow files**: p4-memo, p8-bridge, b-strategy

## Quality Standards

### Before Marking Any Deliverable "Complete"
- [ ] Every factual assertion has citation to entity
- [ ] Every entity wikilink works when clicked
- [ ] All quotes verified against original source
- [ ] Bluebook formatting correct
- [ ] Counterarguments addressed
- [ ] Self-review checklist completed
- [ ] Integration with related propositions confirmed

## Compilation Commands

### Using Mem-Agent to Compile
Most workflow files include "Agent Commands" sections showing how to:
- Query for all relevant entities
- Extract information programmatically
- Generate citation lists
- Verify completeness

### Manual Compilation
If not using automation:
1. Open workflow file
2. Follow Step 1: Gather entities (click wikilinks)
3. Follow Step 2: Extract information from entities
4. Follow Step 3-N: Synthesize per instructions
5. Complete verification steps

## Cross-Proposition Dependencies

Some deliverables depend on others being complete first:

**Critical Path**:
- P1 deliverables → P2 deliverables (must define "draw" before showing no appropriation)
- P1 + P2 → P3 (collateral analysis builds on draw definition)
- P1-P3 → P4 (remedy depends on establishing violation)

**Independent**:
- P5, P6, P7 can be researched in parallel
- P9 can start early (preservation verification)

## Status Tracking

Check [[user.md]] for current status of all deliverables.

Update deliverable status as:
- 🔴 Not Started - No research begun
- 🟡 In Progress - Research underway, entities being created
- 🟢 Draft Complete - Deliverable compiled, needs review
- ✅ Final - Verified, citation-checked, ready for use

## Getting Help

If workflow instructions are unclear:
1. Check the specific deliverable's workflow file
2. Review related proposition file for context
3. Examine similar completed deliverables as examples
4. Escalate questions to [[research-notes/questions]]

---

**Last Updated**: 2025-10-02  
**Status**: All workflow files created, no deliverables complete yet  
**Next Action**: Begin research on P1 or P2
