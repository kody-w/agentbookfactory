# Meta-Book Project: Document Index

This index guides you through all planning documents for "Agent Book Factory: A Vibe Coder's Guide to Building Autonomous AI Systems."

---

## Quick Start

**Want to start production now?**
→ Read: `OVERSEER_INPUT_META_BOOK.md`
→ Action: Pass to Overseer agent to begin

**Want a quick overview?**
→ Read: `META_BOOK_SUMMARY.md` (10 min read)

**Want to understand the journey?**
→ Read: `META_BOOK_PROGRESSION.md` (15 min read)

**Want comprehensive details?**
→ Read: `META_BOOK_PLAN.md` (30 min read)

---

## Document Overview

### 📋 META_BOOK_PLAN.md (26KB)
**Purpose:** Comprehensive 360° planning document
**Audience:** Orchestrator, detailed reviewers, anyone wanting full context
**Contents:**
- Complete chapter-by-chapter breakdown with themes and learning outcomes
- Pedagogical principles for "vibe coders"
- House style guide with do's and don'ts
- Quality goals and success metrics
- Risk assessment and mitigation strategies
- Memory formation strategy
- Production notes for each agent
- Validation checklist

**When to use:**
- Before starting production (full understanding)
- During production (reference for agents)
- When questions arise (comprehensive answers)
- For stakeholder review (complete vision)

**Key sections:**
- Chapter breakdowns (pages 1-12)
- House Style Guide (pages 13-15)
- Pedagogical Principles (pages 16-17)
- Quality Goals (page 18)
- Overseer Contract Specification (page 19)

---

### 🚀 OVERSEER_INPUT_META_BOOK.md (9.6KB)
**Purpose:** Concise, actionable input for Overseer agent
**Audience:** Overseer agent (directly), Orchestrator (when initiating)
**Contents:**
- Book concept and title
- Target audience definition
- Book parameters (chapters, words, structure)
- House style (condensed rules)
- Quality thresholds (with JSON)
- Chapter structure with themes
- Success criteria
- Special constraints
- Production configuration

**When to use:**
- To start production (pass to Overseer)
- As reference during Overseer phase
- When restarting or adjusting production
- For contract validation

**How to use:**
```
1. Invoke Orchestrator agent
2. Reference this file: "See OVERSEER_INPUT_META_BOOK.md"
3. Orchestrator passes to Overseer
4. Overseer creates contract
5. Production begins
```

---

### 📊 META_BOOK_SUMMARY.md (8.9KB)
**Purpose:** Quick reference guide
**Audience:** Anyone needing fast orientation
**Contents:**
- Concept in 3 paragraphs
- Chapter structure table
- Learning arc diagram
- Three-part chapter structure
- House style in 10 rules
- Quality thresholds table
- Key "Vibe" statements per chapter
- Critical success factors
- Meta-nature explanation
- Risk mitigation table
- Quick start command

**When to use:**
- First orientation to project
- Quick refresher before meetings
- When explaining to others
- As a cheat sheet during production
- For progress tracking

**Best for:**
- 10-minute overview
- Sharing with team members
- Reference during writing
- Progress check-ins

---

### 🗺️ META_BOOK_PROGRESSION.md (23KB)
**Purpose:** Visual journey map showing build progression
**Audience:** Readers of the final book, agents needing context
**Contents:**
- Chapter-by-chapter build visualization
- What gets built at each stage
- Confidence level progression
- Mindset shifts per chapter
- "You Are Here" markers
- Agent count progression
- Milestone achievements
- The complete journey visualized
- Meta-proof explanation

**When to use:**
- Understanding the reader's journey
- Seeing how complexity builds progressively
- Checking milestone achievements
- Visualizing agent accumulation
- Understanding the learning arc
- As inspiration for writing

**Best for:**
- Visual learners
- Understanding pedagogy
- Tracking build-along flow
- Celebrating progress
- Seeing the "big picture" journey

**Key visualizations:**
- Act structure (5 acts)
- Confidence progression (★ ratings)
- Agent build timeline
- Milestone markers
- Mindset shift statements

---

## How These Documents Work Together

```
┌─────────────────────────────────────────────────────────┐
│                  Document Flow                          │
└─────────────────────────────────────────────────────────┘

PLANNING PHASE:
    META_BOOK_PLAN.md (comprehensive)
            ↓
    META_BOOK_SUMMARY.md (distilled)
            ↓
    OVERSEER_INPUT_META_BOOK.md (actionable)

PRODUCTION PHASE:
    OVERSEER_INPUT → Overseer Agent
            ↓
    META_BOOK_PLAN → Reference for agents
            ↓
    META_BOOK_PROGRESSION → Context for structure
            ↓
    META_BOOK_SUMMARY → Quick reference

REVIEW PHASE:
    META_BOOK_SUMMARY → Quick checks
    META_BOOK_PLAN → Validation against goals
    META_BOOK_PROGRESSION → Journey completeness
```

---

## By Role: Which Documents Do You Need?

### You Are: The Orchestrator Agent
**You need:**
1. `OVERSEER_INPUT_META_BOOK.md` - Primary input
2. `META_BOOK_SUMMARY.md` - Quick reference during execution
3. `META_BOOK_PLAN.md` - When details needed

**Your workflow:**
1. Read OVERSEER_INPUT_META_BOOK.md
2. Pass to Overseer agent
3. Monitor against META_BOOK_SUMMARY.md checkpoints
4. Reference META_BOOK_PLAN.md for edge cases

---

### You Are: The Overseer Agent
**You need:**
1. `OVERSEER_INPUT_META_BOOK.md` - Your primary input
2. `META_BOOK_PLAN.md` - For comprehensive context (objectives, risks, stakeholders)

**Your task:**
1. Analyze OVERSEER_INPUT_META_BOOK.md
2. Reference META_BOOK_PLAN.md for pedagogical principles
3. Create JSON contract
4. Output overseer checkpoint

---

### You Are: The Planner Agent
**You need:**
1. Overseer's JSON contract (from checkpoint)
2. `META_BOOK_PLAN.md` - Chapter breakdowns section
3. `META_BOOK_PROGRESSION.md` - Build progression flow

**Your task:**
1. Receive contract from Overseer
2. Use chapter structures from META_BOOK_PLAN.md
3. Map build progression from META_BOOK_PROGRESSION.md
4. Create detailed 12-chapter plan
5. Output planner checkpoint

---

### You Are: A Content Agent (Researcher, Outliner, Writer, Editor, Fact Checker)
**You need:**
1. Your specific chapter checkpoint (from previous agent)
2. `META_BOOK_PLAN.md` - "Production Notes for Agents" section
3. `META_BOOK_SUMMARY.md` - House Style in 10 Rules
4. `META_BOOK_PROGRESSION.md` - Current chapter's context

**Your task:**
1. Read previous checkpoint
2. Follow house style from META_BOOK_SUMMARY.md
3. Apply agent-specific guidance from META_BOOK_PLAN.md
4. Consider chapter context from META_BOOK_PROGRESSION.md
5. Output your checkpoint

---

### You Are: QA or Publisher Agent
**You need:**
1. Content to evaluate
2. `META_BOOK_PLAN.md` - Quality Goals section
3. `META_BOOK_SUMMARY.md` - Quality Thresholds table
4. `META_BOOK_PLAN.md` - Validation Checklist

**Your task:**
1. Evaluate against quality thresholds
2. Check validation checklist
3. Focus on accessibility (primary goal)
4. Make APPROVE/REVISE decision
5. Output checkpoint with detailed reasoning

---

### You Are: Memory Manager Agent
**You need:**
1. `META_BOOK_PLAN.md` - Memory Formation Strategy section
2. `META_BOOK_SUMMARY.md` - Memory Formation Targets

**Your task:**
1. Monitor memory formation triggers
2. Track reference counts
3. Follow formation rules from META_BOOK_PLAN.md
4. Maintain target memories from META_BOOK_SUMMARY.md
5. Output memory checkpoint

---

### You Are: Workflow Monitor Agent
**You need:**
1. All checkpoints from other agents
2. `META_BOOK_PLAN.md` - Success Metrics section
3. `META_BOOK_SUMMARY.md` - Critical Success Factors

**Your task:**
1. Validate checkpoint structure
2. Check deliverable completeness
3. Monitor against success metrics
4. Alert on issues
5. Output health checkpoint

---

### You Are: A Human Stakeholder / Reviewer
**Start with:**
1. `META_BOOK_SUMMARY.md` - 10 min orientation
2. `META_BOOK_PROGRESSION.md` - 15 min journey understanding

**Then review:**
3. `META_BOOK_PLAN.md` - Comprehensive details
4. `OVERSEER_INPUT_META_BOOK.md` - Production parameters

**Your questions answered:**
- "What is this?" → META_BOOK_SUMMARY.md
- "How does it progress?" → META_BOOK_PROGRESSION.md
- "What are the details?" → META_BOOK_PLAN.md
- "How do we start?" → OVERSEER_INPUT_META_BOOK.md

---

## Key Information Locations

### Book Title
- All documents: First page

### Target Audience ("Vibe Coders")
- OVERSEER_INPUT: Page 1
- SUMMARY: "Target Audience: Vibe Coders" section
- PLAN: "Target Audience Definition" section

### Chapter Structure
- OVERSEER_INPUT: "Chapter Structure and Themes"
- SUMMARY: Table on page 1
- PLAN: "Chapter-by-Chapter Breakdown" (pages 1-12)
- PROGRESSION: Individual chapter visualizations

### House Style
- SUMMARY: "House Style in 10 Rules"
- PLAN: "House Style Guide" (comprehensive)
- OVERSEER_INPUT: "House Style" (condensed)

### Quality Thresholds
- All documents: JSON or table format
- OVERSEER_INPUT: JSON ready to use
- SUMMARY: Table format
- PLAN: Context and rationale

### Success Criteria
- OVERSEER_INPUT: "Success Criteria"
- SUMMARY: "Critical Success Factors"
- PLAN: "Quality Goals" and "Success Metrics"

### Pedagogical Approach
- PLAN: "Key Pedagogical Principles" section
- PROGRESSION: Demonstrated throughout
- SUMMARY: "The Three Understanding Levels"

### Memory Formation
- PLAN: "Memory Formation Strategy"
- SUMMARY: "Memory Formation Targets"
- PROGRESSION: Shows when memories form

### Production Configuration
- OVERSEER_INPUT: "Production Configuration"
- PLAN: "Overseer Contract Specification"
- SUMMARY: "Production Configuration"

---

## Production Workflow Reference

```
START
  ↓
1. Read OVERSEER_INPUT_META_BOOK.md
  ↓
2. Invoke Orchestrator with reference to OVERSEER_INPUT
  ↓
3. Orchestrator invokes Overseer with OVERSEER_INPUT
  ↓
4. Overseer creates contract (references PLAN for context)
  ↓
5. Planner creates structure (references PLAN chapter breakdowns)
  ↓
6. For each chapter:
     ├─ Content agents reference SUMMARY for style
     ├─ Content agents reference PLAN for agent-specific notes
     └─ Content agents reference PROGRESSION for chapter context
  ↓
7. QA/Publisher reference PLAN validation checklist
  ↓
8. Memory Manager references PLAN formation strategy
  ↓
9. Workflow Monitor references PLAN success metrics
  ↓
10. Compilation and final review
  ↓
COMPLETE
```

---

## Document Maintenance

**If you need to update:**

**Concept changes → Update all**
- Start with META_BOOK_PLAN.md (source of truth)
- Propagate to META_BOOK_SUMMARY.md (distilled)
- Update OVERSEER_INPUT_META_BOOK.md (actionable)
- Adjust META_BOOK_PROGRESSION.md (if journey changes)

**Style changes → Update:**
- META_BOOK_PLAN.md (House Style Guide section)
- META_BOOK_SUMMARY.md (House Style in 10 Rules)
- OVERSEER_INPUT_META_BOOK.md (House Style section)

**Quality threshold changes → Update:**
- OVERSEER_INPUT_META_BOOK.md (JSON)
- META_BOOK_SUMMARY.md (Table)
- META_BOOK_PLAN.md (Quality Goals)

**Chapter changes → Update:**
- META_BOOK_PLAN.md (Chapter breakdown)
- META_BOOK_PROGRESSION.md (Journey visualization)
- OVERSEER_INPUT_META_BOOK.md (Chapter structure)
- META_BOOK_SUMMARY.md (Table)

---

## Other Project Documents

### BOOK_FACTORY_PLAN.md
**Purpose:** Architecture of the Agent Book Factory system itself
**Contents:** 12-agent architecture, checkpoint schemas, workflow patterns
**Relationship:** The system that will produce this book

### README.md
**Purpose:** Getting started guide for the Agent Book Factory
**Contents:** Installation, quick start, workflow phases, troubleshooting
**Relationship:** How to use the factory once built

### CLAUDE.md
**Purpose:** Claude Code guidance for this repository
**Contents:** Meta-agent system, sub-agent configuration structure, development workflow
**Relationship:** How Claude should work within this project

---

## Version History

**Version 1.0** - 2025-10-02
- Initial comprehensive planning
- Four documents created:
  - META_BOOK_PLAN.md (comprehensive)
  - OVERSEER_INPUT_META_BOOK.md (actionable)
  - META_BOOK_SUMMARY.md (quick reference)
  - META_BOOK_PROGRESSION.md (journey visualization)
- All documents aligned and cross-referenced
- Ready for Overseer initialization

---

## Next Steps

**Immediate:**
1. Review documents (you're doing this now ✓)
2. Approve concept and structure
3. Pass OVERSEER_INPUT_META_BOOK.md to Orchestrator
4. Begin production

**During Production:**
- Reference META_BOOK_SUMMARY.md for quick checks
- Use META_BOOK_PLAN.md for detailed guidance
- Track progress against META_BOOK_PROGRESSION.md
- Monitor checkpoints

**After Production:**
- Compare final book to META_BOOK_PLAN.md goals
- Validate against success criteria
- Generate production report
- Update documents with learnings

---

## FAQs

**Q: Which document should I read first?**
A: META_BOOK_SUMMARY.md for quick orientation, then META_BOOK_PROGRESSION.md to understand the journey.

**Q: Which document do I pass to start production?**
A: Reference OVERSEER_INPUT_META_BOOK.md when invoking the Orchestrator.

**Q: Where are the comprehensive details?**
A: META_BOOK_PLAN.md has everything.

**Q: How do I see the reader's journey?**
A: META_BOOK_PROGRESSION.md visualizes chapter-by-chapter progression.

**Q: What if I need to change something?**
A: Update META_BOOK_PLAN.md first (source of truth), then propagate changes.

**Q: Where are the quality thresholds?**
A: All documents have them - OVERSEER_INPUT has JSON ready to use.

**Q: How do agents know what to do?**
A: OVERSEER_INPUT → Overseer creates contract → Planner creates structure → Agents receive checkpoints + reference SUMMARY for style + PLAN for specific guidance.

**Q: Where's the validation checklist?**
A: META_BOOK_PLAN.md at the end, used by Publisher agent.

**Q: What's the meta-nature of this?**
A: The book factory builds a book about building the book factory. See PROGRESSION for the "meta-proof."

---

**Status:** Complete and ready for production
**Created:** 2025-10-02
**Maintained by:** Project team
**Version:** 1.0

---

**The Vibe:** "You have a complete plan. Now let's build a book about building the system that builds this book. Meta, but manageable."
