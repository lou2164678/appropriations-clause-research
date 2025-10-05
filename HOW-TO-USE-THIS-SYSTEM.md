# How to Use Your Research System (Beginner's Guide)

**For**: Someone who doesn't know coding but has everything already installed  
**What you have**: Claude Desktop with mem-agent MCP server connected to this research folder

---

## 🎯 What This System Does (Simple Version)

Think of this like having a super-smart research assistant named "Claude" who:
- Remembers everything you research
- Organizes all your notes automatically
- Finds information instantly when you ask
- Helps you write your legal memos

**Your job**: Tell Claude what research you're doing  
**Claude's job**: Organize it, remember it, and help you use it later

---

## 📁 Where Everything Lives

Your research folder is here:
```
/Users/louissergiacomi/Desktop/appropriations-clause-research/
```

Inside, you'll see:
- `memory/` folder ← This is where ALL your research gets stored
- `HOW-TO-USE-THIS-SYSTEM.md` ← This file you're reading now

**Important**: Don't delete the `memory/` folder! That's your entire research system.

---

## 🚀 Getting Started (Do This First)

### Step 1: Open Claude Desktop

1. Find "Claude" app on your computer (should be in Applications on Mac)
2. Double-click to open it
3. You'll see a chat window (looks like ChatGPT or iMessage)

### Step 2: Check That Mem-Agent is Connected

In the Claude chat, type:
```
Can you see my appropriations-clause-research memory folder?
```

**If Claude says YES**: ✅ You're ready to go!  
**If Claude says NO**: ❌ Ask the person who installed it to reconnect mem-agent

### Step 3: Open Your Research Dashboard

In Claude chat, type:
```
Open my research dashboard (user.md) and show me what's there
```

Claude will read your dashboard and show you:
- What propositions you're working on
- How much progress you've made
- What you should do next

**This dashboard is your command center.** Check it every day!

---

## 📚 Daily Research Workflow (The Simple Way)

### MORNING: Start Your Research Day

**1. Ask Claude what to work on today:**
```
What should I focus on today? Check my dashboard.
```

Claude will look at your progress and suggest: "Work on Proposition 1 - you need 5 more Supreme Court cases"

**2. Pick a proposition:**
```
I'm working on Proposition 1 today. What sources do I need to find?
```

Claude will list: "You need Reeside v. Walker, Cincinnati Soap case, GAO Red Book chapter on obligations..."

---

### DURING THE DAY: When You Find a Source

Let's say you just read a court case called "Reeside v. Walker"

**Tell Claude about it like this:**
```
I found a new case: Reeside v. Walker, 52 U.S. 272 (1850)

Key holding: "The Secretary's obligation bound the United States"

Relevant quote: "When the Secretary commits funds, that commitment binds the Treasury" (page 291)

This supports Proposition 1 (draw definition).
```

**What Claude does automatically:**
1. Creates a file for this case in the right folder
2. Saves the citation, holding, and quote
3. Links it to Proposition 1
4. Updates your dashboard progress

**That's it!** You just "told Claude" your research, and Claude organized it.

---

### EVENING: Check Your Progress

**Ask Claude:**
```
Update my dashboard. How much did I accomplish today?
```

Claude will show:
- "Proposition 1: Was 30%, now 45% complete"
- "You collected 3 new sources today"
- "5 more sources needed to finish P1"

---

## 🔍 How to Ask Claude to Find Your Research Later

### When You Need Information

Instead of scrolling through files, just ask Claude in plain English:

**Example 1: Finding a specific case**
```
What did the Reeside case say about draws from Treasury?
```

Claude searches your research files and responds:
> "According to your notes on Reeside v. Walker (page 291), the case states: 'When the Secretary commits funds, that commitment binds the Treasury.' You tagged this as supporting Proposition 1."

**Example 2: Finding all sources on a topic**
```
Show me all sources I have about "Treasury custody" or "collateral"
```

Claude lists:
> "You have 5 sources on this topic:
> 1. Reeside v. Walker (case) - talks about Treasury obligations
> 2. 12 USC § 412 (statute) - collateral requirements
> 3. GAO Red Book Chapter 2 - definitions of custody
> 4. GAO Decision B-12345 - collateral swaps
> 5. OMB Circular A-11 - accounting treatment"

**Example 3: Checking what's done vs. what's missing**
```
For Proposition 2, what sources do I still need to find?
```

Claude checks your files:
> "Proposition 2 needs 10 statutes. You have 6/10:
> ✅ Have: 12 USC §411, §412, §413, BEP Fund statute, etc.
> ❌ Missing: 12 USC §417, §418, annual BEP appropriations, etc."

---

## ✍️ How to Create Different Types of Research Notes

### For a Court Case

Tell Claude:
```
New case: [Case Name], [citation]
Holding: [What the court decided]
Quote: "[Exact quote]" (page [#])
Tags: [appropriations-clause, draw-from-treasury]
Supports: Proposition [#]
```

### For a Statute

Tell Claude:
```
New statute: [Citation like "12 USC § 411"]
Text: [Copy the relevant part]
This is an authorization statute (not an appropriation)
Supports: Proposition 2
```

### For a GAO Decision

Tell Claude:
```
New GAO decision: [Number like "B-12345"], [date]
Topic: [What it's about]
Holding: [What GAO decided]
Supports: Proposition 3 (collateral analysis)
```

---

## 📝 When It's Time to Write a Memo

### Instead of staring at a blank page...

**Tell Claude:**
```
I need to write the Proposition 1 memo now. 
Help me compile all the sources I've collected.
```

**Claude will:**
1. Gather all sources linked to Proposition 1
2. Organize them by category (cases, statutes, GAO)
3. Show you the key holdings and quotes from each
4. Provide an outline for your memo

**Then you say:**
```
Using these sources, draft the "Definition of Draw" section of my memo.
```

Claude writes:
> "Based on your research:
> 
> The term 'draw from the Treasury' under Art. I, §9, cl. 7 encompasses any transaction where federal assets leave federal custody. Reeside v. Walker, 52 U.S. 272, 291 (1850) establishes that 'when the Secretary commits funds, that commitment binds the Treasury.' This principle extends to..."

**You then edit and refine** - Claude gives you the first draft using YOUR research.

---

## 🔧 Common Tasks (Copy & Paste These)

### Check Overall Progress
```
Show me my research dashboard. What's my overall progress across all 9 propositions?
```

### Find Sources for a Specific Argument
```
What sources do I have that support [topic/argument]? List them with key quotes.
```

### Add a New Source
```
New [case/statute/GAO decision]:
[Name/citation]
[Key information]
Supports Proposition [#]
```

### See What's Missing
```
For Proposition [#], what research am I still missing?
```

### Prepare to Write a Deliverable
```
I'm ready to write [P1 memo / P2 chart / etc.]. Gather all my sources and show me what I have.
```

### Check Citation Format
```
Is this citation in correct Bluebook format: [your citation]?
```

### Find Counterarguments
```
Do any of my sources present arguments AGAINST my position? Show me potential counterarguments.
```

### Daily Log Update
```
Add to my daily log:
Today I worked on Proposition [#]
Found sources: [list]
Key findings: [notes]
Tomorrow I'll: [plan]
```

---

## 🎨 Understanding the File Structure (Don't Need to Touch These)

Claude organizes everything automatically into folders:

```
memory/
├── user.md                    ← Your dashboard (Claude reads this)
└── entities/
    ├── propositions/          ← Your 9 arguments
    ├── sources/
    │   ├── cases/             ← Court cases
    │   ├── statutes/          ← Laws (USC sections)
    │   ├── gao/               ← GAO decisions
    │   └── omb/               ← OMB circulars
    ├── deliverables/          ← Memos, charts you'll create
    ├── counterarguments/      ← Arguments against you
    └── research-notes/        ← Your daily logs
```

**You never need to open these folders yourself!** Just tell Claude what you found, and Claude files it correctly.

---

## 💡 Pro Tips for Using Claude as Your Research Assistant

### 1. **Be Conversational**
You don't need formal commands. Claude understands natural language:

❌ Don't: `execute query sources WHERE tag=appropriations`  
✅ Do: `Show me sources about appropriations`

### 2. **Ask Claude to Explain the System**
Anytime you're confused:
```
How does this research system work? Explain it simply.
```

### 3. **Let Claude Check Your Work**
```
I'm about to cite Reeside v. Walker for [proposition]. 
Is this the right case for that point?
```

Claude will check your research files and confirm or suggest a better source.

### 4. **Use Claude for Citation Verification**
```
Here are my citations for this section:
1. Reeside v. Walker, 52 U.S. 272 (1850)
2. 12 USC § 411

Are these in correct Bluebook format? Do the page numbers match my notes?
```

### 5. **Ask for Summaries**
```
Summarize all my research on Proposition 3 in 3 bullet points.
```

### 6. **Request To-Do Lists**
```
Based on my progress, what are my top 3 priorities for tomorrow?
```

---

## 🚨 Troubleshooting (What If Something Goes Wrong?)

### "Claude says it can't access my memory folder"

**Fix**: The mem-agent connection broke. Ask the person who installed it to:
1. Check Claude Desktop settings → MCP Servers
2. Verify mem-agent is pointing to: `/Users/louissergiacomi/Desktop/appropriations-clause-research/memory`
3. Restart Claude Desktop

### "I can't find a source I know I added"

**Ask Claude**:
```
Search all my files for "Reeside" - where did I save that?
```

If Claude can't find it, you might not have told Claude to save it. Re-add it.

### "My dashboard shows 0% progress but I've done work"

**Tell Claude**:
```
Update my dashboard to reflect all the sources I've added.
```

Claude will scan your files and recalculate progress.

### "I accidentally told Claude wrong information"

**Just correct it**:
```
Earlier I said Reeside was page 291, but it's actually page 281. 
Update that source file.
```

Claude will fix it.

---

## 📅 Sample Week Using This System

### Monday
**Morning**: 
```
What should I work on this week? Check my dashboard.
```
Claude: "Focus on finishing Proposition 1 - you need 3 more cases"

**Afternoon**: Find and add 2 cases by telling Claude about them

**Evening**: 
```
Update my progress. How close am I to finishing P1?
```

### Tuesday
**Morning**: 
```
Show me all sources for P1. Are there any gaps?
```

**Afternoon**: Find the missing case, add it to Claude

**Evening**: 
```
I'm ready to start writing the P1 memo. Gather my sources.
```

### Wednesday
**All day**: Draft P1 memo with Claude's help

**Ask Claude**: 
```
Using my P1 sources, draft the section on "Definition of Draw from Treasury"
```

### Thursday
**Morning**: 
```
Check my citations in the P1 memo. Are they all accurate?
```

**Afternoon**: Revisions based on Claude's verification

### Friday
**Morning**: 
```
P1 memo is done. Update dashboard to show 100% complete. 
What's next - should I start P2?
```

**Afternoon**: Begin P2 research following same process

---

## 🎓 The Golden Rule

**Think of Claude as your research librarian:**

- You bring Claude the books (sources) → Claude organizes them
- You ask Claude for books on a topic → Claude retrieves them
- You ask Claude to help write → Claude uses your organized research

**The more you tell Claude during research, the more Claude can help you during writing.**

---

## 📞 Quick Reference Card (Print This Out)

### Daily Commands

**Start of day**:
```
What should I work on today?
```

**Found a source**:
```
New case: [name], [citation]
Holding: [summary]
Quote: "[exact text]" (page #)
Supports Proposition [#]
```

**End of day**:
```
Update my dashboard with today's progress.
What did I accomplish?
```

**Need info**:
```
Show me sources about [topic]
```

**Ready to write**:
```
Help me compile sources for [deliverable name]
```

---

## 🎉 You're Ready!

**Remember**: 
1. Claude is your research assistant
2. Just talk to Claude naturally about what you find
3. Claude organizes everything automatically
4. When you need something, ask Claude to find it
5. Check your dashboard daily

**First step right now**:
```
Open my research dashboard and show me what I should work on first.
```

Good luck with your research! 🚀

---

**Questions?** Ask Claude:
```
I don't understand [something about the system]. Explain it simply.
```

Claude will help you!