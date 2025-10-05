---
deliverable-type: multiple
propositions: P5, P6, P7, P8, P9, Section-B
status: not-started
note: Combined workflow file for remaining deliverables
---

# REMAINING DELIVERABLES: P5-P9 & Section B

## P5: HISTORICAL PRACTICE APPENDIX

### Requirements
**Output**: Short historical appendix showing no appropriation was enacted for face-value issuance despite repeated statutory revisions

**Length**: 6-8 pages

### Compilation Workflow

**Step 1: Collect Historical Sources**
- [ ] Federal Reserve Act 1913 - Original §16 language → [[sources/statutes/fra-1913]]
- [ ] 1945 amendments - Collateral requirement changes
- [ ] 1978 Full Employment Act - Fed/Treasury relationship
- [ ] All subsequent §16 amendments
- [ ] Link: [[sources/statutes/[amendment-years]]]

**Step 2: Research "Gloss" Doctrine Limits**
- [ ] Youngstown Sheet & Tube - Jackson concurrence → [[sources/cases/youngstown]]
- [ ] NLRB v. Noel Canning - Limits of historical practice → [[sources/cases/noel-canning]]
- [ ] Zivotofsky - Practice doesn't override text
- [ ] Cases rejecting gloss in spending context (distinguish foreign affairs/war powers)

**Step 3: Compile Appendix**
```markdown
# APPENDIX A: HISTORICAL PRACTICE AND THE APPROPRIATIONS CLAUSE

## I. LEGISLATIVE HISTORY OF FRN ISSUANCE (1913-Present)
[Timeline of Federal Reserve Act §16 amendments]
[Table showing each amendment - none added appropriation language]

## II. EXECUTIVE/ADMINISTRATIVE PRACTICE
[Treasury/FRB operating procedures over time]
[Acknowledgment: 111 years of issuance without explicit appropriation]

## III. CONGRESSIONAL SILENCE
[Evidence of congressional awareness]
[No appropriation enacted despite multiple §16 revisions]

## IV. LIMITS OF HISTORICAL GLOSS
[Youngstown/Noel Canning framework]
[Why practice cannot override categorical constitutional text]
[Distinction: Gloss applies to ambiguous powers, not express prohibitions]

## V. CONCLUSION
[Longstanding practice does not substitute for appropriation]
```

**Agent Commands**:
```
Query: "Show all statutes tagged 'historical' OR 'fra-amendment'"
Query: "Find cases rejecting historical gloss in spending context"
```

---

## P6: OBLIGATIONS RECONCILIATION MEMO

### Requirements
**Output**: Synthesis memo reconciling §411 "obligations of US" with FRB balance-sheet treatment and fiscal-agent status

**Length**: 6-8 pages

### Compilation Workflow

**Step 1: Collect §411 Authorities**
- [ ] 12 U.S.C. §411 text → [[sources/statutes/12-usc-411]]
- [ ] 18 U.S.C. §8 - Defines "obligation of US" for criminal purposes
- [ ] Cases citing FRNs as "obligations of United States"

**Step 2: Collect FRB Status Authorities**
- [ ] Lewis v. United States - FRBs not federal agencies → [[sources/cases/lewis-v-us]]
- [ ] 12 U.S.C. §391 - FRBs as fiscal agents and depositaries
- [ ] FRB accounting standards - FRNs as liabilities on FRB books
- [ ] Treasury accounting - How FRNs appear (if at all)

**Step 3: Synthesize the Paradox**
```markdown
# MEMORANDUM: FRN STATUS RECONCILIATION

## I. THE DUAL CHARACTERIZATION
A. FRNs as "Obligations of the United States" (§411, §8)
B. FRNs as FRB Liabilities (balance sheet treatment)
C. The Apparent Contradiction

## II. RECONCILIATION THROUGH FISCAL AGENT DOCTRINE
A. §391: FRBs Act as Fiscal Agents of Treasury
B. When Acting as Fiscal Agents, FRB Actions = Treasury Actions
C. Cases Applying Fiscal Agent Doctrine
D. Result: FRB issuance = Treasury draw when FRB acts as agent

## III. IMPLICATIONS FOR APPROPRIATIONS CLAUSE
A. "Obligations of US" Triggers Appropriations Requirement
B. Fiscal Agent Status Means Issuance Is Treasury Action
C. Therefore: Appropriations Clause Applies
```

**Agent Commands**:
```
Query: "Show all sources with tags 'obligations' OR 'fiscal-agent'"
Query: "Find cases discussing Lewis v. United States limits"
```

---

## P7: ADVERSE AUTHORITY ANSWER SHEET

### Requirements
**Output**: Two-page adverse authority answer sheet for Knox, Juilliard, Norman, and other likely citations

**Format**: Quick-reference table

### Compilation Workflow

**Step 1: Identify Adverse Cases**
- [ ] Knox v. Lee → [[sources/cases/knox-v-lee]]
- [ ] Juilliard v. Greenman → [[sources/cases/juilliard]]
- [ ] Norman v. B&O Railroad → [[sources/cases/norman]]
- [ ] Any adverse GAO decisions
- [ ] North Dakota v. US (if cited for gloss/immunity)

**Step 2: For Each Case, Extract**
- Precise holding (what court actually decided)
- Why it doesn't control (different issue, dicta, distinguishable facts)
- Affirmative framing (how to use case to support our position)

**Step 3: Create Table**
```markdown
# ADVERSE AUTHORITY ANSWER SHEET

| Case | Gov't Will Argue | Our Distinction | Affirmative Use |
|------|------------------|-----------------|-----------------|
| Knox v. Lee, 79 U.S. 457 (1871) | "Congress determines appropriation purposes" (dicta at 545) | (1) Dicta - currency power case, not appropriations; (2) "Congress determines" supports us - legislative power; (3) Superseded by Cincinnati Soap direct holding | Knox affirms congressional control over monetary policy - supports requiring appropriation |
| Juilliard v. Greenman, 110 U.S. 421 (1884) | Congress has plenary currency power | Holding: Congress may authorize paper money. Doesn't address whether issuance requires appropriation. Authorization ≠ appropriation (P2) | Juilliard's separation of authorization from execution supports our position |
| [Continue for each case] | | | |
```

**Agent Commands**:
```
Query: "Show all cases tagged 'adverse-precedent'"
Query: "Extract holdings from Knox, Juilliard, Norman entities"
```

---

## P8: STATE OVERLAY BRIDGE SECTION

### Requirements
**Output**: Concise section linking §650's "money" element to FRN throughput and federal defect

**Length**: 3-5 pages

### Compilation Workflow

**Step 1: Verify §650 Exists**
- [ ] **CRITICAL**: Confirm New York Penal Law §650 exists and contains "money" element
- [ ] If statute doesn't exist: Document this; reduce deliverable to 2-page memo noting non-existence

**Step 2: If Statute Exists - Analyze Elements**
- [ ] Extract exact statutory language
- [ ] Identify "money" element
- [ ] Determine if "money" must be "lawful" or just "any currency"
- [ ] Research NY case law interpreting §650

**Step 3: Link to Federal Defect**
```markdown
## SECTION: STATE LAW LINKAGE

### A. §650's "Money" Element Requires Proof of Currency
[Element analysis; jury instructions; verdict form]

### B. People's Proof Relied Exclusively on FRNs
[Record citations to evidence]

### C. FRN Invalidity Defeats "Money" Element
[If FRNs unlawfully issued under Art. I, §9, cl. 7...]
[...then not "money" for §650 purposes]

### D. State Surety/Reserve Scheme Aggravates Federal Defect
[Bond/reserve obligations tied to FRN throughput]
[State effectively liens instruments issued without appropriation]
```

**Agent Commands**:
```
Query: "Verify existence of NY Penal Law §650"
Query: "Show trial record entities with tags 'money-element' OR 'frn-evidence'"
```

---

## P9: PRESERVATION COMPENDIUM

### Requirements
**Output**: Preservation compendium with tabs showing issue squarely preserved in JMOL/oppositions/transcripts

**Format**: Appendix with record excerpts

### Compilation Workflow

**Step 1: Locate Preservation Points**
- [ ] JMOL motion - Search for "Appropriations Clause," "Art. I, §9, cl. 7"
- [ ] Trial objections - Transcript search
- [ ] Post-trial motions
- [ ] Appellate notices/filings

**Step 2: Create Excerpt Compendium**
```markdown
# PRESERVATION COMPENDIUM

## TAB A: JMOL MOTION (Date)
[Excerpt with page citations]
"Defendant moved to dismiss on grounds that Federal Reserve Notes..."

## TAB B: OPPOSITION TO PEOPLE'S RESPONSE (Date)
[Excerpt with page citations]

## TAB C: TRIAL TRANSCRIPT (Date - Page)
[Objection raising issue]

## TAB D: [Additional filings]

## CONCLUSION
Issue preserved under NY CPL [cite provision]; federal question reviewable
```

**Step 3: Verify Exact Language**
- [ ] Confirm "Appropriations Clause" or "Art. I, §9, cl. 7" actually appears
- [ ] If not explicit: Research "mode of proceedings" exception for constitutional issues
- [ ] If not preserved: Document this; advise on preservation limits

**Agent Commands**:
```
Query: "Search trial-record entities for 'appropriations' OR 'article I'"
Query: "List all entities tagged 'preservation' OR 'jmol'"
```

---

## SECTION B: LITIGATION STRATEGY MEMO

### Requirements
**Output**: 3-5 page strategy memo addressing "too broad/distraction" concern

**Purpose**: Demonstrate Appropriations Clause argument is element-dispositive and remedy-controlling

### Compilation Workflow

**Step 1: Collect Structural-Issue Cases**
- [ ] Cases where courts reached structural federal issues despite narrower paths
- [ ] Leslie Miller line (intergovernmental immunity in criminal cases) → [[sources/cases/leslie-miller]]
- [ ] Supremacy Clause defenses in criminal prosecutions
- [ ] Bond v. US (structural limits raised by private parties)

**Step 2: Frame as Necessity, Not Distraction**
```markdown
# LITIGATION STRATEGY MEMORANDUM

## I. EXECUTIVE SUMMARY
The Appropriations Clause argument is element-dispositive, not a policy attack. Courts routinely reach structural federal questions when necessary to dispose of criminal counts.

## II. ARGUMENT STRUCTURE IN BRIEF

### A. Three Tiers of Arguments
1. **Section I**: State law merits (primary path)
2. **Section II**: Supremacy Clause preemption (alternative)
3. **Section III**: Appropriations Clause (additional ground)

### B. Signal to Court: Judicial Economy Available
"We present three independent grounds. The Court may reverse on narrower state-law grounds (Section I) or reach the federal questions only if necessary."

## III. WHY THIS IS NOT A DISTRACTION

### A. Element-Dispositive
§650 requires "money" element. People's proof used FRNs. If FRNs unlawfully issued, element fails. This is Burks insufficiency, not policy debate.

### B. Remedy-Controlling
Burks reversal with prejudice only follows if element missing. Other grounds (Sections I-II) may result in remand/retrial. Section III forecloses reprosecution.

### C. Courts Reach Structural Issues When Dispositive
[Cases: Leslie Miller, Bond, etc.]

## IV. ADDRESSING "SOVEREIGN CITIZEN" CONCERN

### A. Distinguish Frivolous Theories
[This argument cites Supreme Court precedent, GAO authority, constitutional text]
[Not UCC/redemption/tax-protester theory]

### B. Present Soberly with Limiting Language
"We acknowledge this argument's breadth and propose narrow as-applied remedy..."

## V. RECOMMENDED PRESENTATION

### A. Brief Structure
Place Section III after Sections I-II. Include "narrower grounds available" language.

### B. Oral Argument
Only argue if panel asks. Otherwise focus on Sections I-II.

### C. Proposed Judicial-Economy Paragraph
[Draft language for brief]

## VI. CONCLUSION
Appropriations Clause argument is element-dispositive and appropriate for appellate review.
```

**Agent Commands**:
```
Query: "Show all cases tagged 'structural-issue' OR 'criminal-defense'"
Query: "Find Leslie Miller progeny and intergovernmental immunity cases"
```

---

## OVERALL COMPLETION CHECKLIST

**P5**: [ ] Historical appendix complete  
**P6**: [ ] Reconciliation memo complete  
**P7**: [ ] Adverse authority sheet complete  
**P8**: [ ] Bridge section complete (or non-existence documented)  
**P9**: [ ] Preservation compendium complete  
**Section B**: [ ] Strategy memo complete

**Final Verification**:
- [ ] All deliverables cite-checked
- [ ] All wikilinks functional
- [ ] All integrated with P1-P4
- [ ] Ready for incorporation into brief

---

## STATUS TRACKING

**Last Updated**: 2025-10-02  
**Status**: All workflow files created; no deliverables complete  
**Next**: Begin research on priority propositions (P1-P2 recommended)
