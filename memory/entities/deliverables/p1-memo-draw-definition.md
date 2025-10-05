---
deliverable-type: doctrinal-memo
proposition: P1
status: not-started
target-length: 15-20 pages
priority: critical
---

# P1 DELIVERABLE: Memo Defining "Draw" Under Art. I, §9, cl. 7

## DELIVERABLE REQUIREMENTS

**Output**: A memorandum with record citations defining "draw" as used in the Appropriations Clause and applying it to the FRN release sequence.

**Target Audience**: Appellate counsel  
**Format**: Legal memorandum  
**Length**: 15-20 pages  
**Citation Style**: Bluebook

---

## WORKFLOW: HOW TO COMPILE THIS DELIVERABLE

### Step 1: Gather All Relevant Research Entities

**Required Source Categories**:
- Supreme Court cases on Appropriations Clause scope
- Lower court precedents on "draw from Treasury"
- GAO Red Book definitions
- OMB Circular A-11/A-136 definitions
- 12 U.S.C. §§411-419 statutory text
- Treasury orders/regulations on FRN release

**Entity Collection Command**:
```
Search: [[sources/cases]] WHERE tags CONTAINS "appropriations-clause" OR "draw-from-treasury"
Search: [[sources/gao/red-book]] WHERE tags CONTAINS "obligations" OR "expenditures" OR "outlays"
Search: [[sources/omb]] WHERE tags CONTAINS "definitions"
Search: [[sources/statutes]] WHERE citation CONTAINS "12 U.S.C. §§ 411-419"
```

**Wikilink all collected sources here**:
- [ ] Reeside v. Walker → [[sources/cases/reeside-v-walker]]
- [ ] Cincinnati Soap → [[sources/cases/cincinnati-soap]]
- [ ] OPM v. Richmond → [[sources/cases/opm-v-richmond]]
- [ ] GAO Red Book obligations chapter → [[sources/gao/red-book/obligations]]
- [ ] GAO Red Book expenditures chapter → [[sources/gao/red-book/expenditures]]
- [ ] OMB A-11 → [[sources/omb/circular-a11]]
- [ ] OMB A-136 → [[sources/omb/circular-a136]]
- [ ] 12 U.S.C. §411 → [[sources/statutes/12-usc-411]]
- [ ] 12 U.S.C. §412 → [[sources/statutes/12-usc-412]]
- [ ] [Add others as discovered]

---

### Step 2: Extract Key Holdings & Definitions

**For Each Case Entity**:
1. Open the entity file
2. Extract the precise holding on what constitutes a "draw" or "expenditure"
3. Note the pinpoint citation
4. Identify any limiting language
5. Record below with format: `[Case] at [pin] - "[quote]" → [interpretation]`

**Holdings to Extract**:

#### Constitutional Framework
- [ ] Art. I, §9, cl. 7 text: "No Money shall be drawn from the Treasury, but in Consequence of Appropriations made by Law"
- [ ] Original meaning of "drawn from Treasury" (if available from cases/historical sources)

#### Supreme Court Interpretations
- [ ] Reeside: [holding on executive obligations binding Treasury]
- [ ] Cincinnati Soap: [holding on when expenditure is proper]
- [ ] OPM v. Richmond: [holding on payment despite no appropriation]
- [ ] [Other SCOTUS cases]

#### GAO/OMB Definitions
- [ ] GAO Red Book definition of "obligation"
- [ ] GAO Red Book definition of "expenditure"
- [ ] GAO Red Book definition of "outlay"
- [ ] OMB A-11 definition of "draw"
- [ ] OMB A-136 treatment of currency issuance

---

### Step 3: Map FRN Release Custody Chain

**Required Information from Entity Files**:
- [ ] Who has legal custody of unissued FRNs? (BEP vaults? Treasury? FRB?)
- [ ] What statutory steps trigger release? (link to 12 USC §§411-419)
- [ ] Who orders the delivery? (Treasury Secretary? FRB?)
- [ ] What is the collateral requirement? (§412 analysis)
- [ ] When does legal incidence shift from federal asset to circulating currency?

**Document Custody Flow**:
1. [Step 1: BEP prints notes] → Authority: [[source]]
2. [Step 2: Notes stored in vault] → Authority: [[source]]
3. [Step 3: FRB requests delivery] → Authority: [[source]]
4. [Step 4: Treasury Secretary issues delivery order] → Authority: [[source]]
5. [Step 5: FRB deposits collateral] → Authority: [[source]]
6. [Step 6: Notes physically transferred] → Authority: [[source]]
7. [Step 7: Notes enter circulation] → Authority: [[source]]

---

### Step 4: Apply Legal Definitions to FRN Release

**Analytical Framework**:

For each element of "draw from Treasury," determine if FRN release satisfies it:

#### Element 1: "Money"
- [ ] Are FRNs "money" under the Clause? → [[sources/cases/[relevant]]]
- [ ] Statutory designation: 12 U.S.C. §411 "obligations of the United States" → [[sources/statutes/12-usc-411]]

#### Element 2: "Drawn"
- [ ] Does physical transfer = "drawn"? → [[sources/cases/[relevant]]]
- [ ] Does custody shift = "drawn"? → [[sources/gao/[relevant]]]
- [ ] Does collateralization = "drawn"? → [[sources/gao/[relevant]]]

#### Element 3: "From the Treasury"
- [ ] Are unissued FRNs "in the Treasury"? → [[sources/statutes/[relevant]]]
- [ ] If FRBs hold physical custody, are they still "Treasury" for purposes of Clause? → [[sources/cases/[fiscal-agent-doctrine]]]

#### Conclusion:
- [ ] Synthesize: Does FRN release = "draw from Treasury"?

---

### Step 5: Address Counterarguments

**Required Counterargument Entities**:
Link all counterarguments identified during research:

- [ ] [[counterarguments/currency-nonbudgetary]] - "Currency issuance is nonbudgetary"
- [ ] [[counterarguments/frns-frb-liabilities]] - "FRNs are FRB liabilities, not Treasury"
- [ ] [[counterarguments/bep-reimbursed]] - "BEP is reimbursed, no Treasury money spent"
- [ ] [Others discovered during research]

**For Each Counterargument**:
1. Open the counterargument entity file
2. Extract the opposing argument
3. Identify supporting authority (if any)
4. Extract your rebuttal with supporting authority
5. Incorporate into memo Section IV (Counterarguments)

---

### Step 6: Compile Memo Using Standard Legal Memo Format

**Outline Structure** (adapt as needed):

```markdown
# MEMORANDUM

TO: [Appellate Counsel]
FROM: [Researcher]
RE: Definition of "Draw from Treasury" Under Art. I, §9, cl. 7 and Application to Federal Reserve Note Issuance
DATE: [Date]

---

## I. INTRODUCTION

[Brief overview: Issue presented, conclusion, roadmap]

## II. CONSTITUTIONAL FRAMEWORK

### A. Text of the Appropriations Clause
[Quote Art. I, §9, cl. 7 + cite]

### B. Purpose and Original Understanding
[Historical background from sources]

### C. Judicial Interpretation
[Supreme Court cases defining scope]

## III. DEFINITION OF "DRAW FROM TREASURY"

### A. "Money"
[Analysis of what constitutes "money" under the Clause]
[Authority: cases, GAO, OMB]

### B. "Drawn"
[Analysis of what actions constitute a "draw"]
[Authority: cases, GAO decisions on obligations/expenditures]

### C. "From the Treasury"
[Analysis of what is "in the Treasury"]
[Authority: statutes, custody analysis]

## IV. APPLICATION TO FEDERAL RESERVE NOTE ISSUANCE

### A. Custody Chain Analysis
[Present flowchart findings with statutory citations]

### B. Legal Incidence at Moment of Release
[When does Treasury relinquish control?]
[When does federal asset position change?]

### C. Collateralization Step Under §412
[Does collateral swap = expenditure/draw?]
[Link to P3 research if available]

## V. COUNTERARGUMENTS AND REBUTTALS

### A. "Currency Issuance is Non-Budgetary"
[Present counterargument]
[Rebuttal with authority]

### B. "FRNs are FRB Liabilities, Not Treasury"
[Present counterargument]
[Rebuttal with authority]

### C. "BEP Reimbursement Model"
[Present counterargument]
[Rebuttal with authority]

## VI. CONCLUSION

[Summary: FRN release from Treasury custody = "draw" requiring appropriation]
[Pinpoint statutory moments where draw occurs]
[Transition to P2: Need to show no appropriation exists for this draw]

---

## APPENDIX A: Custody & Controls Flowchart
[Embed or reference: [[p1-flowchart-custody]]]
```

---

### Step 7: Citation Verification Protocol

**Before Finalizing Memo**:
- [ ] Every case cite has pinpoint page
- [ ] Every quote verified against original source
- [ ] All Bluebook formatting correct
- [ ] No broken wikilinks to source entities
- [ ] All counterarguments properly cited
- [ ] GAO/OMB cites include document numbers and dates

**Use This Checklist**:
```
For each citation:
1. Open source entity file
2. Verify quote is exact (including punctuation)
3. Verify pinpoint is correct
4. Check Bluebook format
5. Confirm source supports the proposition cited for
6. Mark as verified: [✓]
```

---

### Step 8: Quality Control

**Self-Review Questions**:
- [ ] Does the memo clearly define "draw from Treasury"?
- [ ] Is the definition supported by controlling authority?
- [ ] Is the FRN custody chain accurately described with citations?
- [ ] Have I applied the definition to each step of the custody chain?
- [ ] Have I addressed the most likely counterarguments?
- [ ] Do all wikilinks work when clicked?
- [ ] Is the conclusion dispositive (sets up P2)?

**Peer Review** (if available):
- [ ] Have second researcher review for logical flow
- [ ] Verify no gaps in reasoning
- [ ] Check for overclaimed authority

---

## INTEGRATION WITH OTHER PROPOSITIONS

**This deliverable supports**:
- [[p2-no-statutory-appropriation]] - Must first establish what "draw" means before showing no appropriation
- [[p3-collateral-expenditure]] - Custody analysis informs when collateral swap occurs
- [[p6-obligations-reconciliation]] - FRN status as "obligations of US" reinforces draw analysis

**This deliverable depends on**:
- None (foundational proposition)

---

## NOTES & RESEARCH QUESTIONS

### Open Questions to Resolve:
- [ ] [List any unresolved research questions]

### Sources Still Needed:
- [ ] [List any gaps in source collection]

### Potential Issues:
- [ ] [Flag any weaknesses in the argument]

---

## AGENT COMMANDS FOR COMPILATION

**When ready to compile, use mem-agent to**:

1. **Retrieve all linked sources**:
   ```
   Query: "Show all entities linked from p1-memo-draw-definition"
   ```

2. **Check for contradictory authority**:
   ```
   Query: "Search entities tagged 'appropriations-clause' for observations containing 'not a draw' OR 'not an expenditure'"
   ```

3. **Generate citation list**:
   ```
   Query: "List all case entities linked from p1-memo-draw-definition with citations"
   ```

4. **Verify counterarguments addressed**:
   ```
   Query: "Show all counterargument entities related to 'draw definition' or 'currency issuance'"
   ```

---

## STATUS TRACKING

**Last Updated**: 2025-10-02  
**Status**: Not Started  
**Assigned To**: [Researcher Name]  
**Target Completion**: [Date]  
**Actual Completion**: N/A

**Progress Log**:
- 2025-10-02: Workflow file created
- [Add entries as work progresses]
