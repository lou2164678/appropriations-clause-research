---
deliverable-type: classification-chart
proposition: P2
status: not-started
format: markdown-table
priority: critical
---

# P2 DELIVERABLE: Statutory Classification Chart

## DELIVERABLE REQUIREMENTS

**Output**: A side-by-side statutory chart with GAO Red Book annotations showing no appropriation for face-value releases.

**Purpose**: Inventory all potentially relevant statutes and classify each under GAO standards to demonstrate none appropriates for FRN face-value releases  
**Format**: Markdown table with columns for statute, text, GAO category, and analysis

---

## WORKFLOW: HOW TO COMPILE THIS DELIVERABLE

### Step 1: Inventory All Potentially Relevant Statutes

**Required Statute Categories**:

#### Category A: BEP Funding Statutes
- [ ] BEP revolving/enterprise fund authorization → [[sources/statutes/bep-fund]]
- [ ] Annual BEP "Salaries and Expenses" appropriations → [[sources/statutes/bep-salaries]]
- [ ] BEP reimbursement provisions → [[sources/statutes/[relevant]]]
- [ ] [Others discovered]

#### Category B: Federal Reserve Act §16 Framework (Currency Provisions)
- [ ] 12 U.S.C. §411 - FRN issuance authority → [[sources/statutes/12-usc-411]]
- [ ] 12 U.S.C. §412 - Collateral requirements → [[sources/statutes/12-usc-412]]
- [ ] 12 U.S.C. §413 - Distinctive letter and serial number → [[sources/statutes/12-usc-413]]
- [ ] 12 U.S.C. §414 - Obligation to furnish notes → [[sources/statutes/12-usc-414]]
- [ ] 12 U.S.C. §415 - Reduction of liability → [[sources/statutes/12-usc-415]]
- [ ] 12 U.S.C. §416 - Withdrawal and cancellation → [[sources/statutes/12-usc-416]]
- [ ] 12 U.S.C. §417 - Custody of notes → [[sources/statutes/12-usc-417]]
- [ ] 12 U.S.C. §418 - Printing → [[sources/statutes/12-usc-418]]
- [ ] 12 U.S.C. §419 - Interest on notes → [[sources/statutes/12-usc-419]]
- [ ] [Others in §16 framework]

#### Category C: Potential Standing/Permanent Appropriations
- [ ] Search for "there is hereby appropriated" in Federal Reserve Act
- [ ] Search for permanent indefinite appropriations related to currency
- [ ] Search for continuing appropriations that could cover issuance
- [ ] [Document all findings, even if not applicable]

#### Category D: Related Treasury/Monetary Statutes
- [ ] 31 U.S.C. §5115 - United States currency notes authority
- [ ] 31 U.S.C. §5302 - Obligations of US
- [ ] Any seigniorage statutes
- [ ] [Others]

**Research Command**:
```
Search Westlaw/Lexis: "12 U.S.C. § 41!" AND "appropriat!"
Search Westlaw/Lexis: "Federal Reserve" AND "is hereby appropriated"
Review: GAO Red Book chapters for cited currency statutes
```

---

### Step 2: Extract Exact Statutory Language

**For Each Statute**:
1. Create source entity file if not exists
2. Quote the FULL relevant text (not just summary)
3. Note effective date and any amendments
4. Identify key operative language:
   - "is authorized"
   - "may issue"
   - "there is hereby appropriated"
   - "shall be paid from"
   - "to remain available"

**Critical Language to Flag**:
- ✅ **Appropriations language**: "there is hereby appropriated," "such sums as necessary"
- ⚠️ **Authorization language**: "is authorized," "may," "the Secretary may issue"
- ❌ **Procedural language**: "shall furnish," "shall be redeemed"

---

### Step 3: Classify Using GAO Red Book Standards

**GAO Categories** (from Red Book):

#### 1. **Authorization**
- Statute permits activity but does not provide funds
- Language: "is authorized," "may undertake"
- Example: "The Secretary may issue currency notes..."
- **Does NOT satisfy Appropriations Clause**

#### 2. **Appropriation by Amount**
- Specific dollar figure
- Language: "there is appropriated $X"
- Example: "$500,000,000 for salaries"
- **Satisfies Appropriations Clause IF covers the specific expenditure**

#### 3. **Appropriation by Formula**
- Calculable amount based on statutory formula
- Language: "such sums as necessary," "not to exceed"
- Example: "Sums necessary to pay interest on public debt"
- **Satisfies Appropriations Clause IF covers the specific expenditure**

#### 4. **Permanent/Indefinite Appropriation**
- No fiscal year limit; continues until repealed
- Language: "to remain available," "without fiscal year limitation"
- Example: Interest on debt appropriations
- **Satisfies Appropriations Clause IF covers the specific expenditure**

#### 5. **Neither Authorization Nor Appropriation**
- Procedural, definitional, or structural provisions
- Language: "shall be legal tender," "shall be redeemed"
- Example: Legal tender designation
- **Does NOT satisfy Appropriations Clause**

**Required GAO Sources**:
- [ ] [[sources/gao/red-book/appropriations-law-chapter]] - Definitions
- [ ] [[sources/gao/red-book/authorization-vs-appropriation]] - Distinction
- [ ] GAO decisions classifying similar statutes → [[sources/gao/decisions/[relevant]]]

---

### Step 4: Create Classification Table

**Table Format**:

| Statute | Relevant Text | GAO Category | Analysis | Covers Face-Value Release? |
|---------|---------------|--------------|----------|---------------------------|
| [Citation] | [Quote] | [Category 1-5] | [Why] | ✅ Yes / ❌ No |

**Example Row**:

| Statute | Relevant Text | GAO Category | Analysis | Covers Face-Value Release? |
|---------|---------------|--------------|----------|---------------------------|
| 12 U.S.C. §411 | "Federal reserve notes...shall be issued at the discretion of the Board of Governors...under the direction of the Secretary of the Treasury" | Authorization (Category 1) | Uses permissive "may" language (via "discretion"); no language appropriating funds or authorizing specific expenditure amount. Authorizes issuance but does not appropriate for face-value advancement. | ❌ No - Authorization only |

---

### Step 5: Analyze Each Statute Against Face-Value Release

**Key Question for Each Statute**:
"Does this statute appropriate funds to cover the face-value advancement of FRNs from Treasury custody to FRBs?"

**Analysis Framework**:

#### For BEP Statutes:
- Question: Does BEP printing-cost appropriation cover face-value release?
- Answer: Likely NO - printing costs ≠ face-value liability
- Distinguish: Appropriation for ink/paper vs appropriation for $100 face value
- Authority: [[sources/gao/[relevant decisions]]]

#### For Federal Reserve Act §16:
- Question: Does §411's "shall be issued" language constitute appropriation?
- Answer: Likely NO - authorization to issue ≠ appropriation of funds
- Authority: GAO Red Book on authorization vs appropriation distinction
- Comparison: Analogous statutes classified as authorization-only by GAO

#### For 31 U.S.C. §5115:
- Question: Does "may issue United States currency notes" appropriate?
- Answer: Likely NO - permissive language without amount/formula
- Authority: GAO decisions requiring clear appropriations language

#### For Collateral Provisions (§412):
- Question: Does FRB collateral posting constitute "appropriation"?
- Answer: NO - collateral is FRB asset, not congressional appropriation
- Authority: Appropriations must be "by law" (congressional act), not private swap

---

### Step 6: Document "Missing" Appropriation

**Final Analysis Section**:

After classifying all statutes, document what's MISSING:

**Required for Compliance**:
"An appropriation that authorizes the Treasury to advance FRNs with face value of $X or such sums as necessary for FRN releases, by amount or calculable formula, pursuant to Art. I, §9, cl. 7."

**What Exists Instead**:
- Authorizations to print (BEP)
- Authorizations to issue (Federal Reserve Act)
- Reimbursement for printing costs (BEP fund)
- Collateral requirements (§412) [but collateral is FRB's, not congressional appropriation]

**What's Missing**:
- No statute saying "there is hereby appropriated such sums as necessary for face-value releases of FRNs"
- No statute appropriating a specific dollar amount for FRN releases
- No formula-based appropriation tied to FRN volume

**GAO Red Book Standard**:
Quote GAO Red Book language requiring clear appropriations (link to [[sources/gao/red-book/clear-statement-rule]])

---

### Step 7: Address Counterarguments

**Anticipated Counterarguments**:

#### Counter 1: "BEP fund appropriation is sufficient"
**Rebuttal**:
- BEP fund covers printing costs (ink, paper, labor)
- Face-value release is separate transaction: $1 printing cost vs $100 face value
- GAO distinguishes cost appropriations from liability appropriations
- Authority: [[counterarguments/bep-fund-sufficient]] → [[sources/gao/[decision]]]

#### Counter 2: "FRB reimbursement structure satisfies Clause"
**Rebuttal**:
- FRB reimbursement is post-hoc; doesn't constitute prior appropriation
- Appropriations must be "made by Law" (congressional act), not agency reimbursement
- Authority: [[counterarguments/frb-reimbursement]] → [[sources/cases/[relevant]]]

#### Counter 3: "12 USC §411 language is sufficient appropriation"
**Rebuttal**:
- §411 uses "shall be issued" - command to issue, not appropriation of funds
- GAO Red Book distinguishes authorization (permission) from appropriation (funding)
- No "hereby appropriated" language or amount/formula
- Authority: [[sources/gao/red-book/authorization-vs-appropriation]]

**Add Row to Table for Each Counter**:
Include counterargument statutes in chart, classify them, show why insufficient

---

### Step 8: Citation Verification

**For Each Table Row**:
- [ ] Statute citation in Bluebook format
- [ ] Quoted text is exact (verified against statute)
- [ ] GAO category assignment supported by Red Book citation
- [ ] Analysis column cites to specific GAO decision or Red Book page
- [ ] Conclusion (Yes/No) logically follows from analysis

**Source Entity Cross-Check**:
- [ ] Every statute in chart has corresponding entity file
- [ ] Entity file contains full text + analysis
- [ ] Wikilinks from chart to entities work

---

## DELIVERABLE OUTPUT FORMAT

**Primary Table** (markdown):
```markdown
# Statutory Appropriation Analysis: Federal Reserve Note Issuance

## Summary
This chart inventories all federal statutes potentially relevant to FRN issuance and classifies each under GAO Appropriations Law standards. **Conclusion**: No statute appropriates funds for face-value releases from Treasury custody to Federal Reserve Banks.

## Classification Chart

[Insert table here]

## GAO Category Definitions
1. **Authorization**: [Definition + Red Book cite]
2. **Appropriation by Amount**: [Definition + Red Book cite]
3. **Appropriation by Formula**: [Definition + Red Book cite]
4. **Permanent/Indefinite**: [Definition + Red Book cite]
5. **Procedural/Definitional**: [Definition + Red Book cite]

## Analysis
### Appropriations for Printing Costs ≠ Appropriations for Face-Value Releases
[Explanation]

### Authorization to Issue ≠ Appropriation of Funds
[Explanation]

### FRB Collateral ≠ Congressional Appropriation
[Explanation]

## Conclusion
[Summary showing no appropriation exists]
```

---

## INTEGRATION WITH OTHER PROPOSITIONS

**This chart supports**:
- [[p1-memo-draw-definition]] - Shows no appropriation for the identified "draw"
- [[p3-memo-collateral]] - Collateral swap is not an appropriation
- Section III of brief - Demonstrates element #2 of Appropriations Clause violation

**Source dependencies**:
- [[sources/gao/red-book/authorization-vs-appropriation]] - Critical authority
- All Federal Reserve Act statute entities (§§411-419)
- BEP funding statute entities

---

## AGENT COMMANDS FOR COMPILATION

**Retrieve all statute entities**:
```
Query: "List all entities in sources/statutes/ with tags 'frn' OR 'bep' OR 'appropriation'"
```

**Generate table rows**:
```
For each statute entity:
  Extract: citation, relevant_text, gao_category, analysis
  Format: | [citation] | [text] | [category] | [analysis] | [yes/no] |
```

**Verify GAO classifications**:
```
Query: "Show all gao/red-book entities with observations containing 'authorization' OR 'appropriation'"
Cross-check: Does classification match Red Book standards?
```

---

## NOTES & RESEARCH QUESTIONS

### Open Questions:
- [ ] Are there any permanent appropriations for currency operations?
- [ ] Historical appropriations for gold/silver certificate issuance?

### Sources Still Needed:
- [ ] Complete BEP funding history (revolving fund statutes)
- [ ] Legislative history of Federal Reserve Act §16 amendments
- [ ] GAO decisions on similar authorization/appropriation questions

---

## STATUS TRACKING

**Last Updated**: 2025-10-02  
**Status**: Not Started  
**Assigned To**: [Researcher Name]  
**Target Completion**: [Date]  
**Dependencies**: GAO Red Book research must be complete

**Progress Log**:
- 2025-10-02: Workflow file created
- [Add updates as work progresses]
