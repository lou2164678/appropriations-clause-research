---
deliverable-type: visual-diagram
proposition: P1
status: not-started
format: flowchart
priority: critical
---

# P1 DELIVERABLE: Custody & Controls Flowchart

## DELIVERABLE REQUIREMENTS

**Output**: A custody-and-controls flowchart with pinpoint authorities showing the path from FRN printing through circulation.

**Purpose**: Visual representation of when physical/legal custody shifts and where "draw" occurs  
**Format**: Flowchart diagram (Mermaid, Graphviz, or similar)  
**Annotations**: Each step must cite statutory/regulatory authority

---

## WORKFLOW: HOW TO COMPILE THIS DELIVERABLE

### Step 1: Map Each Custody Stage

**Required Information from Sources**:

For each stage, identify:
1. **Actor** (who has control?)
2. **Location** (where is the physical note?)
3. **Legal Status** (asset? liability? obligation?)
4. **Authority** (statute, regulation, Treasury order, FRB circular)
5. **Trigger** (what causes transition to next stage?)

**Stages to Document**:

#### Stage 1: Printing
- [ ] **Actor**: Bureau of Engraving and Printing (BEP)
- [ ] **Location**: BEP facility
- [ ] **Legal Status**: Unissued currency (federal asset? not yet liability?)
- [ ] **Authority**: [[sources/statutes/bep-statute]] + [[sources/treasury/bep-orders]]
- [ ] **Output**: Physical notes printed per FRB order
- [ ] **Trigger for next stage**: Completion of print run

#### Stage 2: Vault Storage
- [ ] **Actor**: Treasury / BEP custody
- [ ] **Location**: Treasury vault or BEP vault
- [ ] **Legal Status**: Still unissued; federal property
- [ ] **Authority**: [[sources/statutes/[relevant]]]
- [ ] **Trigger for next stage**: FRB requisition

#### Stage 3: FRB Requisition
- [ ] **Actor**: Federal Reserve Bank requests delivery
- [ ] **Location**: Still in Treasury/BEP vault
- [ ] **Legal Status**: Requested but not released
- [ ] **Authority**: 12 U.S.C. §§411-414 → [[sources/statutes/12-usc-411]]
- [ ] **Form of request**: [Document type from FRB operating circulars]
- [ ] **Trigger for next stage**: Treasury Secretary approval

#### Stage 4: Treasury Secretary Delivery Order
- [ ] **Actor**: Treasury Secretary authorizes release
- [ ] **Location**: Still in vault awaiting transfer
- [ ] **Legal Status**: Authorized for release
- [ ] **Authority**: 12 U.S.C. §411 ("shall be issued...under the direction of the Secretary")
- [ ] **Form of order**: [Treasury order/directive]
- [ ] **Trigger for next stage**: Collateral posting

#### Stage 5: Collateral Posting (CRITICAL STEP)
- [ ] **Actor**: Federal Reserve Bank deposits collateral
- [ ] **Location**: Notes still in Treasury custody; collateral received by Treasury
- [ ] **Legal Status**: Swap in progress
- [ ] **Authority**: 12 U.S.C. §412 → [[sources/statutes/12-usc-412]]
- [ ] **Collateral types**: [Gold certificates, SDR certificates, Treasury securities, eligible paper]
- [ ] **Accounting treatment**: [How recorded on Treasury vs FRB books]
- [ ] **⚠️ POTENTIAL "DRAW" MOMENT**: When collateral accepted and notes committed for release?
- [ ] **Trigger for next stage**: Collateral accepted; release authorized

#### Stage 6: Physical Transfer to FRB
- [ ] **Actor**: FRB takes possession
- [ ] **Location**: FRB cash office/vault
- [ ] **Legal Status**: FRB liability; obligation of US (§411)
- [ ] **Authority**: 12 U.S.C. §411 ("shall be redeemed in lawful money")
- [ ] **⚠️ POTENTIAL "DRAW" MOMENT**: When physical custody transfers?
- [ ] **Trigger for next stage**: FRB places into circulation

#### Stage 7: Circulation to Banks/Public
- [ ] **Actor**: FRB distributes to member banks
- [ ] **Location**: Banking system / public
- [ ] **Legal Status**: Legal tender; circulating currency
- [ ] **Authority**: 12 U.S.C. §411 ("legal tender")
- [ ] **Accounting**: FRB liability; public asset
- [ ] **Trigger for next stage**: Use in commerce; potential return for redemption

---

### Step 2: Identify the Constitutional "Draw" Moment

**Analysis Questions**:

For each stage transition, ask:
1. Does a federal asset leave federal control? → Potential draw
2. Is the asset replaced by a different asset (collateral)? → Potential expenditure/draw
3. Does the legal incidence change from "federal property" to "obligation of US"? → Potential draw
4. Is this the moment that requires appropriation?

**Mark Potential Draw Moments**:
- [ ] Stage 1→2: Printing complete? (Probably NO - still in federal custody)
- [ ] Stage 2→3: Requisition filed? (Probably NO - just a request)
- [ ] Stage 3→4: Delivery ordered? (Possibly - commitment made)
- [ ] Stage 4→5: Collateral posted? (LIKELY - federal asset swapped for collateral)
- [ ] Stage 5→6: Physical transfer? (LIKELY - notes leave federal custody)
- [ ] Stage 6→7: Circulation? (Probably NO - already drawn at earlier stage)

**Consult Source Entities for Authority**:
- [ ] [[sources/gao/red-book/obligations]] - When does obligation arise?
- [ ] [[sources/gao/red-book/expenditures]] - When does expenditure occur?
- [ ] [[sources/omb/circular-a11]] - Outlay definitions
- [ ] [[p1-memo-draw-definition]] - Apply "draw" definition from memo

**Conclusion**:
[Identify the precise moment(s) constituting a "draw from Treasury"]

---

### Step 3: Create Visual Flowchart

**Recommended Format**: Mermaid Markdown (renders in most viewers)

**Template Structure**:
```mermaid
flowchart TD
    A[Stage 1: BEP Printing<br/>Authority: [statute]] --> B[Stage 2: Vault Storage<br/>Authority: [statute]]
    B --> C[Stage 3: FRB Requisition<br/>Authority: 12 USC §411]
    C --> D[Stage 4: Treasury Approval<br/>Authority: 12 USC §411]
    D --> E[Stage 5: Collateral Posting<br/>Authority: 12 USC §412]
    E --> F[Stage 6: Physical Transfer<br/>Authority: [regulation]]
    F --> G[Stage 7: Circulation<br/>Authority: 12 USC §411]
    
    E -.->|POTENTIAL DRAW #1| H[Asset Swap: FRNs for Collateral]
    F -.->|POTENTIAL DRAW #2| I[Custody Transfer: Treasury to FRB]
    
    style E fill:#ffcccc
    style F fill:#ffcccc
    H fill:#ff9999
    I fill:#ff9999
```

**Customization Instructions**:
1. Replace `[statute]` placeholders with actual pinpoint citations
2. Add `[Legal Status: ...]` under each stage box
3. Highlight the "draw" moment(s) in red
4. Add decision diamonds if custody path branches
5. Include collateral types in Stage 5 box

---

### Step 4: Add Authority Annotations

**For Each Stage Box**:
- Include full citation below stage name
- Format: `12 U.S.C. § 411 ("shall be issued...")`
- Link to source entity: `[[sources/statutes/12-usc-411]]`

**For Each Arrow**:
- Label with trigger event
- Example: "FRB deposits collateral per §412"

**For Highlighted "Draw" Moments**:
- Add sidebar annotation box explaining why this is a draw
- Cite to GAO/OMB/case authority supporting characterization
- Example: "GAO Red Book: Asset swap = expenditure [cite]"

---

### Step 5: Create Companion Legend/Key

**Include**:
- Color coding explanation (red = draw moment, yellow = potential draw, grey = no draw)
- Abbreviations key (FRB, BEP, FRN, etc.)
- Legal status definitions (asset, liability, obligation of US)
- Citation format note

---

### Step 6: Verification Steps

**Accuracy Checks**:
- [ ] Every stage has statutory/regulatory citation
- [ ] Citations verified against source entities
- [ ] Custody chain is complete (no gaps)
- [ ] Legal status transitions are accurate
- [ ] "Draw" identification is supported by memo analysis
- [ ] Collateral types match §412 requirements
- [ ] Flowchart renders correctly in viewer

**Cross-Reference Check**:
- [ ] Does this flowchart align with [[p1-memo-draw-definition]] analysis?
- [ ] Are the same statutes cited in both deliverables?
- [ ] Does the identified "draw" moment make sense legally?

---

## INTEGRATION WITH OTHER DELIVERABLES

**This flowchart supports**:
- [[p1-memo-draw-definition]] - Visual representation of custody analysis in memo
- [[p3-memo-collateral]] - Shows where collateral swap occurs
- [[p6-memo-synthesis]] - Illustrates when FRB acts as fiscal agent

**Source dependencies**:
- All 12 U.S.C. §§411-419 statute entities must be created first
- Treasury orders/FRB circulars must be located
- Accounting treatment research must be complete

---

## AGENT COMMANDS FOR COMPILATION

**Retrieve custody-related sources**:
```
Query: "Show all statute entities with tags 'custody' OR 'frn-issuance' OR 'collateral'"
```

**Verify all stages have authority**:
```
Query: "List observations from p1-flowchart-custody containing 'Authority:'"
Check: Each stage has citation
```

**Generate citation list**:
```
Query: "Extract all citations from p1-flowchart-custody"
Output: Appendix to flowchart
```

---

## DELIVERABLE OUTPUT FORMAT

**Provide two versions**:

1. **Mermaid Markdown** (for embedding in briefs/memos)
   - Raw .mmd or markdown code block
   - Can be rendered by GitHub, Obsidian, VS Code, etc.

2. **PDF/PNG Image** (for printing/attachments)
   - High-resolution export
   - Annotations readable at print size
   - Include legend/key on same page

---

## NOTES & RESEARCH QUESTIONS

### Open Questions:
- [ ] [Where exactly are unissued FRNs stored - Treasury vaults or BEP?]
- [ ] [What is the specific Treasury order process for authorizing release?]

### Sources Still Needed:
- [ ] FRB Operating Circular on currency ordering procedures
- [ ] Treasury manual on FRN custody and release
- [ ] Accounting guidance on balance sheet treatment

---

## STATUS TRACKING

**Last Updated**: 2025-10-02  
**Status**: Not Started  
**Assigned To**: [Researcher Name]  
**Target Completion**: [Date]  
**Dependencies**: P1 memo research must be substantially complete

**Progress Log**:
- 2025-10-02: Workflow file created
- [Add updates as work progresses]
