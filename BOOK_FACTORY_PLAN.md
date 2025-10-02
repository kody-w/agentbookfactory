# Book Factory Agent System - Implementation Plan

## Executive Summary

This plan merges three book factory implementations into a cohesive Claude Code agent-based system with **auditable JSON checkpoints** between every handoff, ensuring workflow health and deliverable verification at each stage.

---

## Analysis of Three Implementations

### Implementation 1: Compressed Book Factory
**Strengths:**
- Clean CLI-style interface
- Pause/Resume/Abort controls
- State persistence (localStorage)
- Import/Export functionality
- Real-time progress tracking
- Phase-based workflow

**Patterns to Adopt:**
- Overseer with visible thought stream
- Phase tracking with status indicators
- Worker status dots (ok/warn/err)
- Memory counting system
- Chapter progress bars with word counts

---

### Implementation 2: Book Factory World (3D Visualization)
**Strengths:**
- Core memory system with formation tracking
- Memory formation threshold (references before becoming core)
- Dynamic quality assessment (coherence, character, pacing, theme, originality)
- Worker collaboration patterns
- Rich transcript system with memory formation flags
- Complete world state export/import
- GUID tracking for all workers
- Three.js 3D visualization of worker interactions

**Patterns to Adopt:**
- Core memory formation system
- Quality metrics per chapter (5-dimension assessment)
- Worker GUIDs for tracking
- Memory formation triggers ("learn this to your long term memory")
- Transcript entries with isMemoryFormation flags
- Detailed world state structure
- Worker-specific quality metric focus areas

---

### Implementation 3: Visual Pipeline (Azure Function)
**Strengths:**
- **Overseer → Planner → Worker pipeline with strict contracts**
- JSON-first communication between agents
- Explicit approval gates (QA and Publisher)
- Revision loops with structured feedback
- Azure Function integration for real Claude API
- Milestone and step tracking
- Definition of done per milestone
- Cycle-based iteration with max cycles

**Patterns to Adopt:**
- Overseer scoping phase (objectives, risks, stakeholders, JSON contract)
- Planner strict JSON output (milestones, steps, constraints, chapters)
- Quality gates with APPROVE/REVISE decisions
- Structured feedback loops (status, reasons, actions)
- Multi-cycle improvement with Publisher approval
- Dependency tracking in steps
- Real API integration pattern

---

## Merged Architecture: Claude Code Agent System

### Core Principles

1. **Agent-based execution** - Each role is a Claude Code sub-agent
2. **JSON checkpoints** - Every handoff produces auditable JSON
3. **Memory formation** - Core memories tracked with thresholds
4. **Quality gates** - Explicit approval points with structured feedback
5. **Cycle-based refinement** - Iterative improvement until Publisher approval
6. **State persistence** - Complete world state export/import

---

## Agent Roles & Responsibilities

### 1. **Overseer Agent** (`overseer-agent.md`)
**Purpose:** Strategic coordinator and contract architect

**Responsibilities:**
- Analyze user requirements
- Define objectives, constraints, stakeholders, risks
- Create JSON contract for downstream agents
- Track core memories across all agents
- Monitor workflow health
- Make go/no-go decisions

**Checkpoint Output:**
```json
{
  "agent": "overseer",
  "timestamp": "ISO-8601",
  "phase": "scope_definition",
  "deliverable": {
    "objectives": ["string"],
    "constraints": ["string"],
    "stakeholders": [{"role": "string", "needs": "string"}],
    "risks": [{"risk": "string", "mitigation": "string"}],
    "required_artifacts": ["string"],
    "json_contract": {
      "target_chapters": "number",
      "words_per_chapter": "number",
      "house_style": "string",
      "quality_thresholds": {
        "coherence": "number",
        "character": "number",
        "pacing": "number",
        "theme": "number",
        "originality": "number"
      }
    }
  },
  "next_agent": "planner",
  "status": "complete"
}
```

---

### 2. **Planner Agent** (`planner-agent.md`)
**Purpose:** Project structure architect

**Responsibilities:**
- Create milestones with definitions of done
- Define workflow steps with dependencies
- Generate chapter structure
- Set per-chapter targets and themes
- Output strict JSON only

**Checkpoint Output:**
```json
{
  "agent": "planner",
  "timestamp": "ISO-8601",
  "phase": "planning",
  "deliverable": {
    "milestones": [
      {
        "id": "M1",
        "title": "Complete Manuscript",
        "owner": "Pipeline",
        "definition_of_done": "All chapters QA approved and Publisher approved"
      }
    ],
    "steps": [
      {
        "id": "S1",
        "depends_on": [],
        "title": "Research chapter",
        "owner": "researcher",
        "inputs": ["user_goal", "chapter_outline"],
        "outputs": ["research_brief"]
      }
    ],
    "chapters": [
      {
        "id": "C1",
        "title": "Chapter Title",
        "target_words": 1200,
        "focus_theme": "theme_keyword",
        "tension_level": "rising|building|peak|resolution",
        "act": 1
      }
    ],
    "constraints": ["Follow house style", "Target word counts"]
  },
  "next_agent": "researcher",
  "status": "complete"
}
```

---

### 3. **Researcher Agent** (`researcher-agent.md`)
**Purpose:** Gather context and sources for each chapter

**Responsibilities:**
- Research key points for chapter topic
- Find relevant citations and sources
- Identify pitfalls to avoid
- Keep briefs under 350 words

**Checkpoint Output:**
```json
{
  "agent": "researcher",
  "timestamp": "ISO-8601",
  "phase": "research",
  "chapter_id": "C1",
  "deliverable": {
    "key_points": ["string"],
    "sources": [
      {
        "type": "citation|reference|example",
        "content": "string",
        "relevance": "string"
      }
    ],
    "pitfalls": ["string"],
    "brief_text": "markdown formatted brief under 350 words",
    "word_count": 342
  },
  "next_agent": "outliner",
  "status": "complete"
}
```

---

### 4. **Outliner Agent** (`outliner-agent.md`)
**Purpose:** Create chapter structure and beats

**Responsibilities:**
- Transform research into narrative beats
- Create 6-12 bullet outline
- Include hook, key beats, examples, transitions
- Map to tension arc

**Checkpoint Output:**
```json
{
  "agent": "outliner",
  "timestamp": "ISO-8601",
  "phase": "outlining",
  "chapter_id": "C1",
  "deliverable": {
    "beats": [
      {
        "sequence": 1,
        "type": "hook|argument|example|transition|closing",
        "description": "string",
        "purpose": "string"
      }
    ],
    "outline_markdown": "6-12 bullet points in markdown",
    "tension_mapping": {
      "start": "number 1-10",
      "peak": "number 1-10",
      "end": "number 1-10"
    }
  },
  "next_agent": "writer",
  "status": "complete"
}
```

---

### 5. **Writer Agent** (`writer-agent.md`)
**Purpose:** Create chapter prose

**Responsibilities:**
- Write full chapter based on outline
- Hit word count targets (90-110% of target)
- Follow house style
- No placeholders
- Track which themes/memories referenced

**Checkpoint Output:**
```json
{
  "agent": "writer",
  "timestamp": "ISO-8601",
  "phase": "writing",
  "chapter_id": "C1",
  "deliverable": {
    "chapter_markdown": "full chapter text",
    "word_count": 1234,
    "target_word_count": 1200,
    "variance_percent": 2.8,
    "themes_referenced": ["theme1", "theme2"],
    "writing_notes": "any deviations from outline with rationale"
  },
  "memory_formation_candidates": [
    {
      "type": "narrative_element",
      "content": "excerpt that should become core memory",
      "reason": "establishes key theme/character/plot point"
    }
  ],
  "next_agent": "editor",
  "status": "complete"
}
```

---

### 6. **Editor Agent** (`editor-agent.md`)
**Purpose:** Refine and improve chapter quality

**Responsibilities:**
- Improve clarity, flow, style
- Fix grammar and consistency
- Provide unified diff of changes
- Output cleaned chapter

**Checkpoint Output:**
```json
{
  "agent": "editor",
  "timestamp": "ISO-8601",
  "phase": "editing",
  "chapter_id": "C1",
  "deliverable": {
    "diff": "unified diff format showing changes",
    "final_markdown": "edited chapter",
    "word_count": 1245,
    "changes_summary": [
      {
        "type": "clarity|grammar|style|consistency",
        "count": 5,
        "examples": ["example change"]
      }
    ],
    "improvements": ["string descriptions of major improvements"]
  },
  "next_agent": "fact-checker",
  "status": "complete"
}
```

---

### 7. **Fact Checker Agent** (`fact-checker-agent.md`)
**Purpose:** Verify accuracy and flag issues

**Responsibilities:**
- Identify questionable statements
- Provide corrections when needed
- Flag unverifiable claims
- Output corrected chapter if changes made

**Checkpoint Output:**
```json
{
  "agent": "fact-checker",
  "timestamp": "ISO-8601",
  "phase": "fact_checking",
  "chapter_id": "C1",
  "deliverable": {
    "issues_found": [
      {
        "severity": "critical|warning|suggestion",
        "statement": "original text",
        "issue": "description of problem",
        "correction": "corrected text or null",
        "source": "citation or rationale"
      }
    ],
    "final_markdown": "corrected chapter (or same as input if no changes)",
    "verification_notes": "overall assessment"
  },
  "next_agent": "qa",
  "status": "complete"
}
```

---

### 8. **QA Agent** (`qa-agent.md`)
**Purpose:** Quality gate for each chapter

**Responsibilities:**
- Evaluate against all constraints
- Assess quality metrics (coherence, character, pacing, theme, originality)
- Make APPROVE or REVISE decision
- Provide actionable feedback if revision needed

**Checkpoint Output:**
```json
{
  "agent": "qa",
  "timestamp": "ISO-8601",
  "phase": "qa_gate",
  "chapter_id": "C1",
  "deliverable": {
    "status": "APPROVE|REVISE",
    "quality_metrics": {
      "coherence": 85,
      "character": 78,
      "pacing": 82,
      "theme": 90,
      "originality": 75,
      "overall": 82
    },
    "constraint_compliance": [
      {
        "constraint": "Follow house style",
        "compliant": true,
        "notes": "Active voice maintained throughout"
      }
    ],
    "reasons": ["why approved or why revision needed"],
    "actions": ["specific revision actions if REVISE"]
  },
  "next_agent": "writer|compiler",
  "status": "complete"
}
```

---

### 9. **Compiler Agent** (`compiler-agent.md`)
**Purpose:** Assemble full manuscript

**Responsibilities:**
- Compile all approved chapters
- Create table of contents
- Format final manuscript
- Calculate overall statistics

**Checkpoint Output:**
```json
{
  "agent": "compiler",
  "timestamp": "ISO-8601",
  "phase": "compilation",
  "deliverable": {
    "manuscript_markdown": "full formatted manuscript",
    "title": "Book Title",
    "chapters": [
      {
        "id": "C1",
        "title": "Chapter Title",
        "word_count": 1245,
        "quality_score": 82
      }
    ],
    "total_word_count": 12450,
    "average_quality": 84,
    "table_of_contents": "formatted TOC"
  },
  "next_agent": "publisher",
  "status": "complete"
}
```

---

### 10. **Publisher Agent** (`publisher-agent.md`)
**Purpose:** Final approval gate

**Responsibilities:**
- Evaluate complete manuscript against all constraints
- Calculate overall quality metrics
- Make ship/revise decision
- Provide cycle-level feedback if revision needed

**Checkpoint Output:**
```json
{
  "agent": "publisher",
  "timestamp": "ISO-8601",
  "phase": "publish_gate",
  "cycle": 1,
  "deliverable": {
    "status": "APPROVE|REVISE",
    "overall_quality": {
      "coherence": 85,
      "character": 80,
      "pacing": 83,
      "theme": 88,
      "originality": 76,
      "overall": 82.4
    },
    "manuscript_assessment": {
      "strengths": ["string"],
      "weaknesses": ["string"],
      "market_readiness": "assessment"
    },
    "reasons": ["why approved or why revision needed"],
    "actions": ["global revision actions if REVISE"],
    "recommendation": "SHIP|REVISE_CHAPTERS|REVISE_MANUSCRIPT"
  },
  "next_agent": "done|cycle_coordinator",
  "status": "complete"
}
```

---

### 11. **Memory Manager Agent** (`memory-manager-agent.md`)
**Purpose:** Track and manage core memories

**Responsibilities:**
- Monitor memory formation triggers across agents
- Track reference counts
- Promote memories when threshold reached
- Provide memory context to agents
- Export memory graph

**Checkpoint Output:**
```json
{
  "agent": "memory-manager",
  "timestamp": "ISO-8601",
  "phase": "memory_management",
  "deliverable": {
    "core_memories": [
      {
        "id": "mem_001",
        "type": "project_parameters|quality_pattern|narrative_element",
        "content": "memory content",
        "source_agent": "writer",
        "formation_time": "ISO-8601",
        "reference_count": 5,
        "referenced_by": ["C1", "C2", "C5"]
      }
    ],
    "memory_formation_events": [
      {
        "chapter_id": "C1",
        "agent": "writer",
        "trigger": "learned_fact",
        "content": "what was learned"
      }
    ],
    "total_core_memories": 12
  },
  "status": "continuous"
}
```

---

### 12. **Workflow Health Monitor Agent** (`workflow-monitor-agent.md`)
**Purpose:** Validate checkpoint health and track progress

**Responsibilities:**
- Validate JSON structure at each checkpoint
- Check deliverable completeness
- Track workflow dependencies
- Alert on missing or malformed checkpoints
- Generate health reports

**Checkpoint Output:**
```json
{
  "agent": "workflow-monitor",
  "timestamp": "ISO-8601",
  "phase": "health_check",
  "deliverable": {
    "checkpoint_validations": [
      {
        "checkpoint_id": "overseer_checkpoint",
        "valid": true,
        "completeness": 100,
        "issues": []
      }
    ],
    "workflow_status": {
      "current_phase": "writing",
      "chapters_complete": 3,
      "chapters_in_progress": 1,
      "chapters_pending": 4,
      "blocked_dependencies": []
    },
    "health_score": 95,
    "alerts": ["any issues or warnings"]
  },
  "status": "continuous"
}
```

---

## Workflow Execution Pattern

### Initialization Phase
1. User provides book requirements
2. **Overseer** analyzes and creates contract → JSON checkpoint
3. **Workflow Monitor** validates overseer checkpoint

### Planning Phase
4. **Planner** receives contract, outputs plan → JSON checkpoint
5. **Workflow Monitor** validates planner checkpoint
6. **Memory Manager** initializes project memories

### Chapter Production Loop (per chapter, per cycle)
7. **Researcher** → JSON checkpoint
8. **Workflow Monitor** validates
9. **Outliner** → JSON checkpoint
10. **Workflow Monitor** validates
11. **Writer** → JSON checkpoint + memory formation candidates
12. **Memory Manager** processes candidates
13. **Workflow Monitor** validates
14. **Editor** → JSON checkpoint
15. **Workflow Monitor** validates
16. **Fact Checker** → JSON checkpoint
17. **Workflow Monitor** validates
18. **QA** → APPROVE/REVISE decision checkpoint
19. **Workflow Monitor** validates
20. If REVISE, loop back to Writer with feedback

### Compilation Phase
21. **Compiler** assembles manuscript → JSON checkpoint
22. **Workflow Monitor** validates

### Publication Gate
23. **Publisher** makes final decision → JSON checkpoint
24. **Workflow Monitor** validates
25. If REVISE and cycles remain, coordinator triggers new cycle
26. If APPROVE, workflow complete

### Export Phase
27. **Memory Manager** exports memory graph
28. **Workflow Monitor** generates final health report
29. System exports complete world state with all checkpoints

---

## Checkpoint Storage Structure

```
/checkpoints/
  /cycle_1/
    overseer.json
    planner.json
    /chapters/
      /C1/
        researcher.json
        outliner.json
        writer.json
        editor.json
        fact-checker.json
        qa.json
      /C2/
        ...
    compiler.json
    publisher.json
  /cycle_2/
    ...
  memory-manager.json
  workflow-health.json
  world-state.json
```

---

## Memory Formation Rules

1. **Explicit triggers**: Agent output contains "learn this to your long term memory"
2. **Reference threshold**: Element referenced 3+ times across chapters
3. **Quality markers**: QA score >85 creates memory candidate
4. **Core elements**: Project parameters, successful patterns, narrative anchors

---

## Quality Assessment Framework

Each chapter receives scores (0-100) in five dimensions:

1. **Coherence**: Narrative flow and internal consistency
2. **Character**: Character development and depth
3. **Pacing**: Rhythm and tension management
4. **Theme**: Thematic integration and resonance
5. **Originality**: Creative and unique elements

Overall quality = average of five dimensions

Quality gates:
- Chapter approval threshold: >75 overall
- Manuscript approval threshold: >80 overall

---

## Cycle Management

- **Max cycles**: Configurable (default 3)
- **Cycle triggers**: Publisher REVISE decision
- **Cycle actions**: Apply global revisions, re-run failed chapters
- **Cycle completion**: Publisher APPROVE or max cycles reached

---

## Implementation Steps

### Phase 1: Agent Creation
1. Use meta-agent to generate all 12 agent config files
2. Define tools each agent needs
3. Set model tier per agent (haiku for simple, sonnet for complex, opus for critical)

### Phase 2: Checkpoint System
1. Create checkpoint validation schemas
2. Implement checkpoint writing at each handoff
3. Build workflow monitor validation logic

### Phase 3: Memory System
1. Implement memory formation detection
2. Build reference counting
3. Create memory context injection for agents

### Phase 4: Orchestration
1. Build cycle coordinator
2. Implement revision loops
3. Create progress tracking UI

### Phase 5: Testing & Refinement
1. Test with sample book project
2. Validate all checkpoints
3. Refine agent prompts based on output quality

---

## Success Metrics

1. **Checkpoint completeness**: 100% of handoffs have valid JSON
2. **Quality scores**: Average chapter quality >80
3. **Cycle efficiency**: <2 cycles average for approval
4. **Memory formation**: 10-15 core memories per book
5. **Workflow health**: >90% health score throughout

---

## Next Steps

1. Generate all 12 agent configuration files using meta-agent
2. Create checkpoint validation schemas
3. Build orchestrator script to coordinate agent execution
4. Implement checkpoint storage and retrieval
5. Test end-to-end with simple book project
