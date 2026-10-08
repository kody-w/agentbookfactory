<!-- retired-notice:start -->
> **Archived.** No longer maintained; kept public for reference.
<!-- retired-notice:end -->

# Agent Book Factory

An autonomous book production system built on Claude Code sub-agents with auditable JSON checkpoints between every handoff.

## Overview

The Agent Book Factory coordinates 12 specialized Claude Code agents to produce complete, high-quality book manuscripts through a structured, multi-stage pipeline with quality gates and revision cycles.

### Key Features

- **12 Specialized Agents**: Each agent handles a specific role (research, writing, editing, QA, etc.)
- **JSON Checkpoints**: Every agent handoff produces an auditable JSON checkpoint
- **Quality Gates**: QA and Publisher agents enforce quality thresholds with APPROVE/REVISE decisions
- **Memory Formation**: Core memories track important elements across the entire workflow
- **Revision Cycles**: Iterative improvement until quality thresholds met (max 3 cycles)
- **Workflow Health Monitoring**: Continuous validation and progress tracking
- **Complete Auditability**: Full production history preserved in checkpoints

## Architecture

### The 12 Agents

1. **Overseer** - Strategic coordinator, creates JSON contract
2. **Planner** - Project architect, defines structure and workflow
3. **Researcher** - Gathers context and sources for chapters
4. **Outliner** - Creates narrative beats and structure
5. **Writer** - Drafts chapter prose
6. **Editor** - Refines clarity, flow, and style
7. **Fact Checker** - Verifies accuracy and corrects errors
8. **QA** - Quality gate with 5-dimension scoring (APPROVE/REVISE)
9. **Compiler** - Assembles complete manuscript
10. **Publisher** - Final approval gate (SHIP/REVISE)
11. **Memory Manager** - Tracks core memory formation
12. **Workflow Monitor** - Validates checkpoints and health

### Quality Dimensions

Each chapter is scored (0-100) across five dimensions:

- **Coherence**: Narrative flow and logical consistency
- **Character**: Development/depth (fiction) or Voice/authority (non-fiction)
- **Pacing**: Rhythm and engagement
- **Theme**: Thematic integration
- **Originality**: Creative and unique elements

**Thresholds:**
- Chapter approval: Overall ≥75%, all dimensions ≥70%
- Manuscript approval: Overall ≥80%

## Getting Started

### Prerequisites

- Claude Code CLI installed
- Git for version control

### Directory Structure

```
agentbookfactory/
├── .claude/
│   └── agents/
│       ├── overseer.md
│       ├── planner.md
│       ├── researcher.md
│       ├── outliner.md
│       ├── writer.md
│       ├── editor.md
│       ├── fact-checker.md
│       ├── qa.md
│       ├── compiler.md
│       ├── publisher.md
│       ├── memory-manager.md
│       ├── workflow-monitor.md
│       └── orchestrator.md
├── checkpoints/           (created during workflow)
├── manuscript.md          (created during workflow)
├── BOOK_FACTORY_PLAN.md   (architecture documentation)
├── CLAUDE.md              (Claude Code guidance)
└── README.md              (this file)
```

### Quick Start

1. **Clone or navigate to the repository:**
   ```bash
   cd agentbookfactory
   ```

2. **Start a book project by invoking the Orchestrator:**
   ```bash
   # In Claude Code, invoke the orchestrator agent with your book description:
   ```

   Then provide your book description, for example:

   > "Write 'The Remote Leader's Playbook' - a practical guide for managing distributed teams. Include frameworks, case studies, and tools. Target 8 chapters, approximately 1200 words each. Audience: managers of remote teams. Tone: professional, actionable, with concrete examples. House style: clear active voice, short paragraphs, specific examples."

3. **The orchestrator will:**
   - Create checkpoint directories
   - Invoke Overseer to analyze requirements
   - Invoke Planner to create structure
   - Run chapter production pipeline for each chapter
   - Compile manuscript
   - Submit to Publisher for approval
   - Run revision cycles if needed

4. **Monitor progress:**
   - Check `/checkpoints/workflow-state.json` for current status
   - Check `/checkpoints/workflow-health.json` for health scores
   - View individual chapter checkpoints in `/checkpoints/cycle_N/chapters/`

5. **Final outputs:**
   - `/manuscript.md` - Complete formatted manuscript
   - `/checkpoints/` - Complete audit trail
   - `/PRODUCTION_REPORT.md` - Final production report

## Workflow Phases

### Phase 1: Initialization
1. Overseer analyzes requirements → JSON checkpoint
2. Planner creates structure → JSON checkpoint
3. Memory Manager initializes

### Phase 2: Chapter Production (per chapter)
1. Researcher → research brief → checkpoint
2. Outliner → beat structure → checkpoint
3. Writer → draft prose → checkpoint + memory candidates
4. Editor → refined prose → checkpoint
5. Fact Checker → verified prose → checkpoint
6. QA → APPROVE/REVISE → checkpoint
   - If REVISE: revision loop back to Writer (max 2 loops)
   - If APPROVE: next chapter

### Phase 3: Compilation
1. Compiler assembles all approved chapters → checkpoint
2. Creates formatted manuscript → `/manuscript.md`

### Phase 4: Publication Gate
1. Publisher evaluates manuscript → APPROVE/REVISE → checkpoint
   - If APPROVE: Workflow complete
   - If REVISE and cycles < max: Start new cycle
   - If REVISE and cycles = max: End with report

### Phase 5: Revision Cycle (if needed)
1. Parse Publisher feedback
2. Re-run pipeline for flagged chapters
3. Return to compilation
4. Resubmit to Publisher

## Checkpoint System

Every agent outputs a JSON checkpoint following this structure:

```json
{
  "agent": "agent_name",
  "timestamp": "ISO-8601",
  "phase": "phase_name",
  "chapter_id": "C1",
  "deliverable": {
    // Agent-specific outputs
  },
  "next_agent": "next_agent_name",
  "status": "complete"
}
```

### Checkpoint Locations

```
/checkpoints/
  overseer.json
  planner.json
  workflow-state.json
  workflow-health.json
  memory-manager.json
  /cycle_1/
    compiler.json
    publisher.json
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
  /cycle_2/    (if revisions needed)
    ...
```

## Memory Formation System

The Memory Manager tracks important elements throughout production:

**Memory Types:**
- Project parameters
- Quality patterns
- Narrative elements
- Concept definitions
- Structural patterns
- Style elements

**Formation Criteria:**
- Reference count ≥ 3 across chapters → automatic promotion
- Importance = "high" + references ≥ 2 → automatic promotion
- Explicit trigger: "learn this to your long term memory"
- Quality marker: Chapter QA score ≥ 85

**Memory Structure:**
```json
{
  "id": "mem_001",
  "type": "narrative_element",
  "content": "Key element content",
  "reference_count": 5,
  "referenced_by": ["C1", "C2", "C5"],
  "promotion_reason": "Referenced 5 times across 4 chapters"
}
```

## Configuration

### Overseer Contract Parameters

The Overseer creates a JSON contract that controls the workflow:

```json
{
  "target_chapters": 8,
  "words_per_chapter": 1200,
  "house_style": "Clear, active voice. Short paragraphs. Concrete examples.",
  "quality_thresholds": {
    "coherence": 75,
    "character": 75,
    "pacing": 75,
    "theme": 75,
    "originality": 70,
    "overall_minimum": 75
  },
  "max_cycles": 3
}
```

You can adjust these by modifying your initial prompt to the orchestrator.

## Agent Invocation

### Manual Agent Invocation

You can invoke individual agents for testing or specific tasks:

```bash
# In Claude Code, type the agent name to invoke it:
```

**Examples:**

- Invoke Overseer with a book concept
- Invoke Planner with an overseer checkpoint
- Invoke Writer with an outliner checkpoint
- Invoke QA with a fact-checked chapter

### Orchestrator Invocation

For full automated workflow:

```bash
# Invoke orchestrator with complete book description
```

The orchestrator handles the entire pipeline automatically.

## Quality Gates

### Chapter QA Gate

**Evaluation:**
- 5 quality dimensions scored 0-100
- Each dimension must meet minimum (typically 70)
- Overall average must meet threshold (typically 75)
- All constraints must be met

**Decision:**
- APPROVE → chapter complete, continue to next
- REVISE → revision loop with specific actions

**Revision Loop:**
- Max 2 loops per chapter
- After max, escalate to Publisher

### Manuscript Publisher Gate

**Evaluation:**
- Overall quality across all chapters
- Manuscript coherence and completeness
- Constraint compliance
- Market readiness assessment

**Decision:**
- APPROVE → Workflow complete, manuscript published
- REVISE (cycles < max) → Start new cycle with targeted revisions
- REVISE (cycles = max) → End with report, manual intervention needed

## Revision Cycles

**Cycle Behavior:**
- Start cycle 1 with all chapters
- If Publisher requests revisions:
  - Increment cycle number
  - Re-run pipeline for flagged chapters
  - Apply global revisions if specified
  - Recompile and resubmit to Publisher
- Continue until APPROVE or max_cycles reached

**Cycle Limit:**
- Default: 3 cycles
- Prevents infinite loops
- At limit: workflow ends with detailed report even if not approved

## Output Files

### /manuscript.md

Complete formatted manuscript with:
- Title and metadata
- Table of contents
- All chapters in sequence
- Production notes

### /checkpoints/

Complete audit trail:
- All agent checkpoints
- Workflow state
- Workflow health
- Memory formation history

### /PRODUCTION_REPORT.md

Final summary with:
- Quality metrics
- Timeline
- Cycles executed
- Memory formation summary
- Recommendations

## Troubleshooting

### Workflow Stalled

Check `/checkpoints/workflow-health.json` for:
- Critical alerts
- Blocked dependencies
- Validation failures

### Quality Scores Too Low

- Review QA checkpoint for specific issues
- Check if house style is too restrictive
- Consider adjusting quality thresholds in Overseer contract
- Review revision actions for guidance

### Infinite Revision Loop

Built-in protections:
- Max 2 revision loops per chapter at QA level
- Max 3 cycles at Publisher level
- Workflow Monitor alerts on unusual patterns

### Missing Checkpoints

- Check agent completed successfully
- Verify file permissions
- Check Workflow Monitor for validation errors

### Memory Not Forming

- Ensure agents output memory candidates
- Check reference counts in memory-manager.json
- Verify importance levels set correctly
- Confirm promotion thresholds

## Advanced Usage

### Custom Quality Thresholds

Adjust in your initial prompt:

> "Use quality thresholds of 80% for overall, with minimum 75% per dimension"

### Custom House Style

Be specific in your prompt:

> "House style: conversational tone, second person, questions to engage reader, examples in every section, max 3 sentences per paragraph"

### Selective Chapter Revision

The Publisher can specify which chapters need revision:

```json
{
  "priority_chapters": [1, 3, 5],
  "actions": ["Specific revision guidance per chapter"]
}
```

### Memory Context Injection

Memory Manager automatically provides relevant memories to agents as they work on later chapters.

## Development

### Adding New Agents

1. Create new agent file in `.claude/agents/[agent-name].md`
2. Follow the standard agent template:
   - Frontmatter with name, description, tools, model, color
   - Purpose section
   - Instructions section
   - Best Practices section
   - Checkpoint output format
   - Response format
3. Update Orchestrator to invoke new agent in workflow
4. Update Workflow Monitor to validate new checkpoint type

### Modifying Workflow

Edit `.claude/agents/orchestrator.md` to change:
- Agent invocation sequence
- Revision loop logic
- Cycle management
- Phase structure

### Testing

Test individual agents:
1. Create mock checkpoint files
2. Invoke agent with mock input
3. Verify checkpoint output structure
4. Check Workflow Monitor validation

## Architecture Documentation

See `BOOK_FACTORY_PLAN.md` for comprehensive architecture documentation including:
- Analysis of source implementations
- Detailed agent responsibilities
- Checkpoint schemas
- Quality assessment framework
- Memory formation rules
- Implementation phases

## Contributing

To contribute to the Agent Book Factory:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with a sample book project
5. Submit a pull request

### Guidelines

- Follow existing agent template structure
- Maintain checkpoint schema compatibility
- Document any new configuration options
- Update README if adding features
- Test full workflow before submitting

## License

[Specify your license]

## Support

For issues, questions, or contributions:
- GitHub Issues: [repository URL]
- Documentation: See BOOK_FACTORY_PLAN.md and CLAUDE.md

## Acknowledgments

This system merges optimal patterns from three book factory implementations:
1. Compressed Book Factory - CLI interface and state management
2. Book Factory World - Core memory system and quality assessment
3. Visual Pipeline - Contract-based workflow and quality gates

---

**Version:** 1.0
**Last Updated:** 2025-10-02
