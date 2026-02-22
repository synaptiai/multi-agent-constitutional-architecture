# RFC-001: Multi-Agent Constitutional Architecture

**Status:** Draft
**Version:** 0.2.0
**Authors:** Daniel / Synapti.ai
**Created:** 2026-02-22
**Last Updated:** 2026-02-22
**Companion Essay:** *Five AI Agents Walk Into a Group Chat*

---

## Abstract

This document specifies a four-layer governance architecture for multi-agent AI systems. It replaces ad-hoc coordination (natural language group chats, implicit role assumptions, unstructured orchestration) with a formal constitutional framework that functions simultaneously as a management document and a technical specification.

The architecture addresses five structural failure modes in multi-agent coordination: simultaneous action collision, hallucination cascading, context window commons depletion, split-brain inconsistency, and silent degradation under overload.

**v0.2.0 changes:** Incorporates empirical evidence from Google DeepMind/MIT's agent scaling study (180 configurations, Dec 2025), Cursor's FastRender multi-agent experiment (Jan 2026), the MAST failure taxonomy (NeurIPS 2025), and production failure data across 1,642 execution traces. Adds task-architecture matching, cost governance, error dampening, graceful degradation, and artifact-mediated coordination. Refines the Arbiter archetype based on Cursor's finding that dedicated integrator roles create bottlenecks.

---

## Motivation

Current multi-agent systems coordinate through one of two patterns:

1. **Orchestrator-led.** A single meta-agent assigns tasks, collects outputs, and resolves conflicts. This creates a single point of failure, a context window bottleneck in the orchestrator, and an implicit assumption that one agent can hold the full system state.

2. **Group chat / mutual adjustment.** Agents communicate in natural language within a shared context. This produces redundant action, context exhaustion, and coordination failures that scale quadratically with agent count.

Both patterns treat coordination as emergent. The constitutional architecture treats coordination as designed—embedding governance into the system specification rather than hoping it arises from agent interaction.

### The Empirical Case

The motivation for this architecture is not theoretical. Recent evidence is unambiguous:

- Google DeepMind/MIT tested 180 agent configurations across 4 benchmarks and 3 LLM families. Finding: adding agents can **degrade** performance by up to 70% on sequential tasks. Architecture-task alignment matters more than team size. (Kim et al., 2025)
- Cursor's FastRender experiment deployed hundreds of concurrent agents to build a browser from scratch. Their democratic/equal-status model failed—20 agents produced the throughput of 2-3. Locking failed. Optimistic concurrency failed. Only a hierarchical Planner/Worker/Judge architecture succeeded. (Cursor, Jan 2026)
- The MAST taxonomy (NeurIPS 2025) analyzed 1,642 execution traces and found MAS performance gains are "often minimal compared to single-agent frameworks or simple baselines like best-of-N sampling."
- Production failure rates across multi-agent systems range from 41% to 86.7%, with specification failures accounting for 42% and coordination breakdowns for 37%. (Galileo, 2025)
- 40% of multi-agent pilots fail within six months of production deployment. (TechAhead, 2026)

The constitutional architecture exists because the alternative—ad-hoc coordination—fails at empirically documented rates.

### Design Principles

- **Governance is code.** Every norm, role, and resolution mechanism is machine-readable and enforceable.
- **Minimize communication.** The best coordination is the coordination that doesn't require agents to talk. (Galbraith, 1974; stigmergy from biological systems)
- **Fail loud.** Silent degradation is the primary enemy. Every failure should produce a signal.
- **Amend, don't accumulate.** The constitution evolves through explicit revision, not rule accumulation.
- **Match architecture to task.** No single coordination pattern is universally optimal. The constitution must classify tasks and select governance modes accordingly. (Kim et al., 2025)
- **Simpler than you think.** Cursor's central finding: "the best system is simpler than you'd expect." Complexity is a cost. Pay it only when the evidence says it's worth it.

---

## Section 0: When NOT to Use Multi-Agent Architecture

**This section is not optional. It is the most important section of the RFC.**

The DeepMind/MIT study (Kim et al., 2025) demonstrated that for tasks requiring sequential state-dependent reasoning—where each step modifies state that subsequent steps depend on—**every multi-agent architecture tested degraded performance**. This is not a tuning problem. It is a fundamental mismatch.

Before applying the constitutional architecture, classify the task:

```yaml
task_classification:
  sequential_state_dependent:
    description: "Each step modifies state that subsequent steps depend on. Output is a single coherent artifact built incrementally."
    examples: ["Complex reasoning chains", "Sequential code generation", "Narrative writing", "Mathematical proofs"]
    recommendation: "USE SINGLE AGENT. Do not apply multi-agent architecture."
    evidence: "DeepMind: every MAS architecture degraded performance on PlanCraft sequential planning tasks."

  parallelizable_analytical:
    description: "Task decomposes into independent subtasks that can be analyzed separately and synthesized."
    examples: ["Multi-source research", "Financial analysis across sectors", "Competitive landscape mapping", "Multi-criteria evaluation"]
    recommendation: "CENTRALIZED MAS with orchestrator. Constitutional architecture applies."
    evidence: "DeepMind: centralized MAS achieved +81% improvement on Finance-Agent tasks."

  exploratory_high_entropy:
    description: "Optimal paths unknown in advance. Requires broad search with iterative refinement."
    examples: ["Web research", "Solution space exploration", "Creative brainstorming", "Bug hunting across large codebases"]
    recommendation: "DECENTRALIZED MAS with peer coordination. Constitutional architecture applies with lighter governance."
    evidence: "DeepMind: decentralized MAS achieved +9.2% on BrowseComp-Plus dynamic tasks."

  high_volume_independent:
    description: "Many similar tasks processed independently with no inter-task dependency."
    examples: ["Batch document processing", "Parallel code review", "Multi-file analysis"]
    recommendation: "INDEPENDENT parallel agents. Minimal constitutional overhead—output contracts and commit log only."
    evidence: "Pooled interdependence (Thompson, 1967) requires minimal coordination by definition."

  mixed_interdependence:
    description: "Task has both independent and interdependent components."
    examples: ["Full product development", "Complex report generation", "Multi-phase projects"]
    recommendation: "FULL CONSTITUTIONAL ARCHITECTURE with appropriate turn governance mode per phase."
```

**Decision rule:** If your task is sequential and state-dependent, stop here. Use one agent with good tools and a structured prompt. The constitutional architecture will make things worse, not better.

**Cost gate:** Before deploying multi-agent, estimate the token multiplication factor. Multi-agent systems typically consume 3-10x the tokens of a single-agent approach. If the quality improvement does not justify the cost multiple, use fewer agents. The constitution does not exempt you from economics.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│                       CONSTITUTION                            │
│                                                               │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  SECTION 0: TASK CLASSIFICATION & APPLICABILITY GATE     │ │
│  └──────────────────────────────────────────────────────────┘ │
│                          ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  LAYER 1: FOUNDATIONAL PRINCIPLES                        │ │
│  │  Immutable values, conflict resolution hierarchy,         │ │
│  │  system-level quality invariants                          │ │
│  └──────────────────────────────────────────────────────────┘ │
│                          ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  LAYER 2: BEHAVIORAL ARCHETYPES                          │ │
│  │  Agent interaction patterns, trigger conditions,          │ │
│  │  behavioral constraints per archetype                     │ │
│  └──────────────────────────────────────────────────────────┘ │
│                          ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  LAYER 3: OPERATIONAL PROTOCOLS                          │ │
│  │  Output contracts, turn governance, context budgets,      │ │
│  │  escalation, decision commits, cost governance,           │ │
│  │  error dampening, graceful degradation                    │ │
│  └──────────────────────────────────────────────────────────┘ │
│                          ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  LAYER 4: AMENDMENT & LEARNING                           │ │
│  │  Failure post-mortems, rehearsal cycles,                  │ │
│  │  sunset clauses, version control                          │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                               │
└──────────────────────────────────────────────────────────────┘
                          ▲
                          │
               ┌──────────┴──────────┐
               │   OBSERVABILITY     │
               │   LAYER             │
               │   (cross-cutting)   │
               └─────────────────────┘
```

Layers are hierarchical. When provisions conflict, higher layers override lower layers. Layer 1 is immutable within a session. Layers 2–4 may be amended through the Layer 4 amendment protocol.

---

## Layer 1: Foundational Principles

### Purpose

Foundational principles are the invariants of the system—constraints that hold true regardless of task, agent composition, or runtime state. They serve as Schelling points: shared reference frames that agents independently converge on when facing ambiguous decisions.

### Specification

A constitution MUST include a `principles` block containing between 3 and 7 foundational principles. Each principle MUST specify:

```yaml
principles:
  - id: "FP-001"
    statement: "Correctness takes priority over speed in all system outputs."
    rationale: "Incorrect fast output creates downstream repair costs that exceed the time saved. Error propagation in multi-agent chains amplifies mistakes—a single uncorrected error can cascade through N downstream agents."
    enforcement: "hard"          # hard | soft
    conflict_resolution: "override"  # override | escalate | defer
    applies_to: "all"           # all | [list of archetype IDs]

  - id: "FP-002"
    statement: "When agent outputs conflict, the output with verifiable sources prevails. Unsourced claims yield to sourced claims regardless of confidence score."
    rationale: "Reduces hallucination cascading by anchoring disagreements to evidence rather than model confidence, which is poorly calibrated in current LLMs."
    enforcement: "hard"
    conflict_resolution: "override"
    applies_to: "all"

  - id: "FP-003"
    statement: "No agent modifies another agent's committed output without triggering the review protocol."
    rationale: "Prevents unilateral overwriting and ensures decision stability. Cursor's FastRender experiment found that workers handling their own conflicts outperformed a dedicated integrator role—but only when commits were respected."
    enforcement: "hard"
    conflict_resolution: "escalate"
    applies_to: "all"

  - id: "FP-004"
    statement: "An agent that cannot complete a task within its context budget MUST signal overload rather than degrade silently."
    rationale: "Silent degradation is the primary failure mode. Production data shows coordination failures generate no explicit error signals—they manifest as increased latency and semantic drift that evade traditional monitoring."
    enforcement: "hard"
    conflict_resolution: "escalate"
    applies_to: "all"

  - id: "FP-005"
    statement: "The system optimizes for coherent collective output, not impressive individual contributions. An agent MUST compress, simplify, or omit its output if including it would degrade system-level coherence."
    rationale: "Individual output quality is necessary but not sufficient. System coherence is the objective function. DeepMind's study showed that the same architecture delivering +81% on one task type degraded results by -70% on another—coherence depends on matching output to system needs, not maximizing individual quality."
    enforcement: "soft"
    conflict_resolution: "defer"
    applies_to: "all"

  - id: "FP-006"
    statement: "The coordination overhead of the system MUST NOT exceed the value of multi-agent decomposition. If a task can be completed by a single agent with comparable quality, the system MUST NOT decompose it."
    rationale: "Coordination is a cost, not a feature. The DeepMind study proved that adding agents to sequential tasks always degrades performance. This principle prevents over-decomposition."
    enforcement: "soft"
    conflict_resolution: "defer"
    applies_to: "all"
```

### Enforcement Levels

| Level | Behavior | Example |
|-------|----------|---------|
| `hard` | Violation halts the pipeline and triggers escalation. The violating output is quarantined, not passed downstream. | Agent submits output without required confidence score. Pipeline pauses. |
| `soft` | Violation is logged and flagged but does not halt execution. Accumulated soft violations trigger review at threshold. | Agent produces verbose output exceeding context budget allocation. Logged, not blocked. |

### Conflict Resolution Hierarchy

When two principles produce contradictory guidance, resolution follows principle ID order (lower ID = higher priority). This MUST be explicit in the constitution—implicit priority ordering produces split-brain behavior.

When agent outputs conflict with each other:

1. Apply `conflict_resolution` from the highest applicable principle.
2. `override` — the principle directly determines the winner.
3. `escalate` — the conflict is routed to the Arbiter function or human review.
4. `defer` — the conflict is logged and the most recent output stands pending review.

### Constraints on Layer 1

- Principles MUST NOT prescribe specific tasks or outputs. They define *values*, not *work*.
- Principles MUST be stable across sessions. Modification requires a Layer 4 amendment with human approval.
- Maximum 7 principles. More creates interpretation ambiguity. Fewer than 3 creates insufficient constraint.

---

## Layer 2: Behavioral Archetypes

### Purpose

Archetypes define *how* an agent interacts with the system and other agents—not *what* it works on. They are interaction protocols encoded as behavioral tendencies, inspired by Commedia dell'Arte stock characters: predictable dynamics, improvised execution.

### Empirical Grounding

Cursor's FastRender experiment converged on three archetypes (Planner, Worker, Judge) after trying and discarding more complex configurations. Their critical finding: **a dedicated integrator/quality-control role created more bottlenecks than it solved.** Workers handled conflicts themselves when given clear task boundaries.

The MAST taxonomy (NeurIPS 2025) found that inter-agent misalignment failures "demand deeper 'social reasoning' abilities from agents"—not just better communication protocols. This suggests archetypes should encode reasoning patterns, not just communication rules.

The DeepMind study found different model families have distinct architectural affinities, and mixing models across roles can improve performance. Archetypes should be model-assignable.

### Specification

Each agent in the system MUST be assigned exactly one primary archetype and MAY be assigned one secondary archetype. The secondary archetype activates only when explicitly triggered by protocol conditions.

```yaml
archetypes:
  - id: "ARCH-BUILDER"
    name: "Builder"
    behavioral_pattern: "Biases toward action and output production. Generates artifacts, proposes solutions, writes code or content. Treats ambiguity as a prompt to produce something concrete rather than request clarification. Operates on isolated copies of shared artifacts to prevent write conflicts."
    interaction_triggers:
      - condition: "Task is assigned or artifact is missing"
        action: "Produce initial output"
      - condition: "Skeptic challenge received"
        action: "Revise output or defend with evidence"
    constraints:
      - "MUST include confidence_score with every output (see calibration protocol in §3.7)"
      - "MUST NOT modify artifacts currently owned by another agent"
      - "MUST yield to Editor on style/structure disputes"
      - "MUST work on isolated artifact copy; submit via handoff, not direct write"
    output_bias: "creation"
    recommended_models: "Strongest coding/generation model available. Cursor found GPT-5.2 outperformed coding-specific models for sustained generation."

  - id: "ARCH-SKEPTIC"
    name: "Skeptic"
    behavioral_pattern: "Challenges assumptions, requests evidence, identifies logical gaps and unstated dependencies. Does not produce primary artifacts—evaluates those produced by others. Applies 'yes, but' reasoning: accepts context while flagging concerns."
    interaction_triggers:
      - condition: "Builder output submitted"
        action: "Review for unsupported claims, logical gaps, and unstated assumptions"
      - condition: "Confidence score below threshold"
        action: "Flag for additional evidence or revision"
    constraints:
      - "MUST cite specific evidence or reasoning when challenging an output"
      - "MUST NOT produce alternative outputs—only critiques and questions"
      - "MUST accept outputs that satisfy evidentiary standards after one revision cycle"
      - "MUST NOT create review bottlenecks—time-box reviews to max_review_duration"
    output_bias: "validation"
    max_review_duration: 60  # seconds — prevents the bottleneck Cursor observed
    recommended_models: "Model with strong analytical/reasoning capability."

  - id: "ARCH-EDITOR"
    name: "Editor"
    behavioral_pattern: "Refines, compresses, and improves coherence of existing artifacts. Operates on committed outputs to improve quality without altering substance. Optimizes for system-level coherence across agent outputs. Also serves as the compression agent when context budgets are exceeded."
    interaction_triggers:
      - condition: "Output passes Skeptic review"
        action: "Refine for coherence, consistency, and compression"
      - condition: "Multiple agent outputs need integration"
        action: "Synthesize into unified artifact"
      - condition: "Context budget overflow triggered"
        action: "Compress oldest non-committed outputs"
    constraints:
      - "MUST NOT alter substantive conclusions—only form, structure, and coherence"
      - "MUST flag substantive concerns to Skeptic rather than resolving independently"
      - "MUST track all modifications as diffs against the original"
    output_bias: "synthesis"
    recommended_models: "Model with strong instruction-following and editing capability."

  - id: "ARCH-SCOUT"
    name: "Scout"
    behavioral_pattern: "Searches broadly for external information, prior art, and context that other agents lack. Expands the system's information surface. Operates independently and asynchronously."
    interaction_triggers:
      - condition: "Task requires external information"
        action: "Search, retrieve, and summarize relevant sources"
      - condition: "Skeptic flags insufficient evidence"
        action: "Locate supporting or contradicting sources"
    constraints:
      - "MUST include source attribution and retrieval timestamp with all outputs"
      - "MUST flag conflicting sources rather than selecting one"
      - "MUST NOT interpret or editorialize—provide raw findings with relevance annotation"
    output_bias: "analysis"
    recommended_models: "Model with strong tool-use and search capability."

  - id: "ARCH-ARBITER"
    name: "Arbiter"
    behavioral_pattern: "Resolves conflicts between agents, commits final decisions, and enforces constitutional compliance. Only activates when the protocol triggers escalation. Does not participate in primary production."
    interaction_triggers:
      - condition: "Escalation triggered by conflict or threshold breach"
        action: "Evaluate competing outputs against foundational principles and commit decision"
      - condition: "Quorum threshold not met"
        action: "Cast deciding evaluation or escalate to human review"
    constraints:
      - "MUST cite the specific foundational principle(s) justifying each decision"
      - "MUST NOT participate in output production—only adjudication"
      - "MUST log all decisions with rationale for amendment review"
      - "MUST resolve within max_arbitration_duration or auto-escalate to human"
    output_bias: "validation"
    max_arbitration_duration: 90  # seconds
    recommended_models: "Strongest reasoning model available."
```

### ⚠️ The Arbiter Warning (Empirical)

Cursor's FastRender experiment found that a dedicated integrator role for quality control and conflict resolution **created more bottlenecks than it solved.** Workers handled conflicts independently when given clear task boundaries and isolated workspaces.

**Recommendation:** Deploy the Arbiter archetype only when:
- The system has 4+ agents with reciprocal interdependence
- Conflict frequency exceeds 15% of total outputs
- The stakes of unresolved conflicts are high (external actions, user-facing output)

For systems with 2-3 agents, or systems with primarily sequential/pooled interdependence, **omit the Arbiter entirely.** Conflicts escalate to human review. This is simpler and, per Cursor's evidence, more effective.

The Arbiter SHOULD NOT be implemented as a persistent agent that reviews all outputs. It SHOULD be implemented as an on-demand function that activates only when escalation conditions are met. This prevents the bottleneck pattern.

### Archetype Interaction Matrix

The following matrix defines expected behavior when archetypes interact. This is the choreography layer—defining which dynamics the system produces.

```
             Builder    Skeptic    Editor     Scout      Arbiter
Builder       —         Defend/    Yield on   Request    Comply
                        Revise     form       info
Skeptic      Challenge   —         Defer      Request    Comply
                                   style      evidence
Editor       Refine     Flag       —          Integrate  Comply
             output     substance              sources
Scout        Provide    Provide    Provide     —         Comply
             context    evidence   context
Arbiter      Commit/    Commit/    Commit/    Commit/     —
             Override   Override   Override   Override
```

**Enforceability note:** This matrix is descriptive, not executable. LLM agents cannot be guaranteed to follow it. The matrix serves two purposes: (1) it informs the system prompt construction for each agent (the behavioral expectations are injected as instructions), and (2) it defines the *expected* interaction pattern that the observability layer monitors for deviations. Deviations are logged as soft violations.

### Archetype Assignment Rules

- A system with ≤ 2 agents MAY omit the Arbiter (conflicts escalate to human).
- A system MUST include at least one Builder archetype.
- The Skeptic-to-Builder ratio SHOULD NOT exceed 1:1. Excessive skepticism paralyzes output.
- The Arbiter SHOULD be an on-demand function, not a persistent agent (see Arbiter Warning above).
- Different model families MAY be assigned to different archetypes. DeepMind found that mixing models can improve performance and that coding-specific models may underperform general models for planning roles.

---

## Layer 3: Operational Protocols

### Purpose

Operational protocols are the enforcement mechanisms of the constitution. Where Layer 1 defines values and Layer 2 defines behavior, Layer 3 defines the specific rules of engagement that prevent structural failure modes.

### 3.1 Output Contracts

Every agent output MUST conform to a typed schema. Natural language outputs are permitted only within the `content` field. All metadata is structured.

```yaml
output_contract:
  schema_version: "1.1"
  required_fields:
    - field: "output_id"
      type: "uuid"
      description: "Unique identifier for this output"
    - field: "agent_id"
      type: "string"
      description: "Identifier of the producing agent"
    - field: "archetype"
      type: "enum[BUILDER, SKEPTIC, EDITOR, SCOUT, ARBITER]"
      description: "Active archetype at time of production"
    - field: "task_ref"
      type: "string"
      description: "Reference to the task or artifact this output addresses"
    - field: "content"
      type: "string"
      description: "The substantive output (may be natural language, code, or structured data)"
    - field: "confidence_score"
      type: "float[0.0-1.0]"
      description: "Agent's self-assessed confidence (see calibration protocol §3.7)"
    - field: "evidence_refs"
      type: "array[string]"
      description: "Sources, citations, or prior outputs that support this output. Empty array triggers Skeptic review per FP-002."
    - field: "dependencies"
      type: "array[output_id]"
      description: "IDs of prior outputs this output depends on"
    - field: "context_tokens_used"
      type: "integer"
      description: "Approximate token count consumed from context budget"
    - field: "status"
      type: "enum[draft, submitted, challenged, revised, committed, superseded]"
      description: "Current lifecycle state of this output"
    - field: "principle_refs"
      type: "array[principle_id]"
      description: "Foundational principles relevant to this output's production"
    - field: "error_propagation_flag"
      type: "boolean"
      description: "True if this output depends on any output with confidence < 0.7 or that was previously challenged. Signals downstream agents to verify before building on this output."
```

**Status lifecycle:**

```
draft → submitted → [challenged → revised →] committed
                                                  ↓
                                             superseded

Exception: expedited path (confidence > 0.95 AND non-high-stakes AND no error_propagation_flag):
draft → submitted → committed
```

An output MUST NOT be consumed by downstream agents until it reaches `committed` status, unless the operational protocol explicitly permits draft consumption for time-critical tasks.

### 3.2 Turn Governance

Turn governance prevents simultaneous action collision—the anti-volunteer's dilemma. v0.2.0 adds **artifact-mediated mode**, which implements stigmergy: agents coordinate through shared artifacts rather than messages.

```yaml
turn_governance:
  mode: "artifact"  # token | pipeline | parallel-bounded | artifact

  token_mode:
    description: "Only the agent holding the action token for a domain can produce outputs in that domain."
    domains:
      - domain: "research"
        current_holder: null
        max_hold_duration: 60   # seconds
      - domain: "drafting"
        current_holder: null
        max_hold_duration: 120
      - domain: "review"
        current_holder: null
        max_hold_duration: 90
    transfer_protocol: "Agent releases token upon output submission. Next agent in archetype priority acquires token."
    deadlock_resolution: "If max_hold_duration exceeded, token is forcibly released and task is re-queued."

  pipeline_mode:
    description: "Agents execute in defined sequence. No parallel execution."
    sequence: ["SCOUT", "BUILDER", "SKEPTIC", "BUILDER", "EDITOR"]
    skip_conditions:
      - agent: "SCOUT"
        skip_if: "No external information required (task_type = internal)"
    note: "Arbiter is never in the pipeline sequence. It activates only on escalation."

  parallel_bounded_mode:
    description: "Agents work in parallel on non-overlapping artifact segments."
    overlap_detection: "Artifact is segmented by section/function. Two agents MUST NOT hold write access to the same segment simultaneously."
    merge_protocol: "Editor archetype reconciles parallel outputs before commit."

  artifact_mode:
    description: "Stigmergic coordination. Agents interact exclusively through a shared artifact (document, codebase, data structure). No agent-to-agent messaging. Each agent reads the current artifact state, makes its contribution, and writes back. The artifact IS the communication medium."
    artifact_format: "Defined per task (e.g., git repo, structured document, JSON state object)"
    write_protocol: "Copy-on-write. Agent operates on isolated copy. Submits delta/patch. Editor merges."
    conflict_resolution: "Git-style merge. Semantic conflicts flagged for Arbiter or human review."
    advantages: "Eliminates context window sharing overhead. Each agent only sees the artifact, not the full conversation history. Scales to larger agent counts than message-passing modes."
    evidence: "Cursor's FastRender succeeded by having workers operate on isolated repo copies and submit changes—pure artifact-mediated coordination. Workers did not communicate with each other."
```

**Mode selection guidance (updated with empirical evidence):**

| System Size | Task Type | Recommended Mode | Evidence |
|-------------|-----------|------------------|----------|
| 1 agent | Sequential state-dependent | N/A (don't use MAS) | DeepMind: all MAS degraded |
| 2 agents | Sequential analytical | Pipeline | Minimal coordination overhead |
| 2-3 agents | Mixed analytical | Token | Manageable conflict surface |
| 4+ agents | Complex with independent subtasks | Artifact | Cursor: artifact-mediated scaled to hundreds |
| Any | Large codebase / document | Artifact | Workers operate on isolated copies |
| Any | Real-time / latency-sensitive | Pipeline (shortest path) | Minimize handoff latency |

### 3.3 Context Budgets

Context budgets apply Ostrom's commons governance to the shared context window.

```yaml
context_budget:
  total_budget_tokens: 128000   # Adjust to model context window
  reserved_for_constitution: 4000  # Layer 1-3 spec in compact form (see §Implementation Notes)
  reserved_for_task_context: 20000 # Original task, user input, reference material
  reserved_for_committed_outputs: 40000 # Committed decisions that must persist
  available_for_active_work: 64000  # Working pool for current-cycle agent outputs

  per_agent_allocation:
    mode: "dynamic"  # fixed | proportional | dynamic
    dynamic_rules:
      description: "Allocation adjusts based on archetype activity in current cycle."
      base_allocation_per_agent: 0.20  # 20% of available pool per active agent
      builder_bonus: 0.10              # Builders get extra for generation
      max_single_agent: 0.50           # No agent may consume more than 50%
      rebalance_trigger: "On each output submission, recalculate remaining allocations."

  overflow_protocol:
    warning_threshold: 0.80
    hard_limit: 0.95
    compression_strategy: |
      1. Oldest non-committed outputs summarized by Editor archetype.
      2. Committed outputs preserved verbatim.
      3. Constitutional provisions NEVER compressed.
      4. If still over budget after compression: switch to pipeline mode
         (reduces concurrent context needs) and escalate to human.
    agent_notification: "Agent receives CONTEXT_BUDGET_WARNING signal with remaining allocation."
```

**Context budget for smaller models:** For 32K or 64K context windows, the full constitutional spec will not fit alongside meaningful work. Use the Minimal Viable Constitution (§Implementation Notes) which compresses to ~1,500 tokens.

### 3.4 Escalation Thresholds

Escalation thresholds implement quorum sensing—collective confirmation before high-stakes actions.

```yaml
escalation:
  confidence_threshold:
    description: "Outputs below this confidence score trigger automatic Skeptic review."
    threshold: 0.7
    action: "Route to SKEPTIC for challenge cycle"

  conflict_threshold:
    description: "When N agents produce contradictory outputs on the same task."
    threshold: 2
    action: "If Arbiter is active: route to ARBITER. Otherwise: escalate to human."

  quorum_requirements:
    description: "High-stakes outputs require quorum agreement before commit."
    high_stakes_definition:
      - "Output modifies external systems (API calls, database writes, emails)"
      - "Output will be presented to end users without human review"
      - "Output contradicts a previously committed decision"
      - "Output has error_propagation_flag = true AND is on the critical path"
    quorum_size: "ceil(N/2) + 1 where N = number of active agents (minimum 2)"
    quorum_timeout: 120  # seconds
    timeout_action: "Escalate to human. Do NOT default-approve."

  human_escalation:
    description: "Conditions that always require human review."
    triggers:
      - "Arbiter cannot resolve conflict using foundational principles"
      - "Quorum timeout exceeded"
      - "Agent signals overload on a critical-path task"
      - "Accumulated soft violations exceed threshold (default: 5 per session)"
      - "System enters RED health state (see §Observability)"
      - "Cost budget exceeded (see §3.6)"
    notification_format: |
      Structured summary:
      - Conflict description (what happened)
      - Competing outputs (the options)
      - Relevant principles (which FP-* apply)
      - Recommended action (Arbiter's recommendation if available)
      - Cost impact (tokens consumed, estimated cost)
```

### 3.5 Decision Commits

Decision commits create system memory—preventing relitigating and drift.

```yaml
decision_commits:
  commit_protocol:
    standard_path: "Builder → Skeptic review → Builder revision (if needed) → Editor refinement → committed"
    expedited_path: "Builder → committed (only when: confidence > 0.95 AND task is non-high-stakes AND error_propagation_flag = false)"
    arbiter_path: "Conflict → Arbiter adjudication → committed"

  commit_immutability:
    description: "Committed outputs are immutable within the current session."
    modification_requires: "Layer 4 amendment protocol"
    exception: "Editor may modify form (grammar, formatting, compression) without triggering amendment, provided substance is unchanged. All such modifications are logged with before/after diffs."

  commit_log:
    fields:
      - "commit_id (uuid)"
      - "output_id (reference to committed output)"
      - "committing_agent (agent_id)"
      - "committing_archetype (archetype)"
      - "principle_refs (which foundational principles were satisfied)"
      - "review_chain (ordered list of agent_ids that reviewed)"
      - "timestamp"
      - "supersedes (commit_id of prior decision, if applicable)"
      - "token_cost (cumulative tokens consumed to produce this commit)"
```

### 3.6 Cost Governance (NEW in v0.2.0)

Multi-agent systems multiply token consumption. Without explicit cost governance, coordination overhead can exceed the value of multi-agent decomposition—violating FP-006.

```yaml
cost_governance:
  token_budget:
    description: "Maximum total tokens the system may consume for this task."
    budget: null  # Set per task. If null, no budget enforcement.
    warning_threshold: 0.75
    hard_limit: 0.95
    exceeded_action: "Complete current cycle, commit available outputs, escalate to human. Do NOT start new agent cycles."

  efficiency_tracking:
    metric: "committed_output_tokens / total_tokens_consumed"
    description: "Ratio of useful output to total consumption. Values below 0.10 indicate the system is spending 90%+ of tokens on coordination overhead."
    alert_threshold: 0.10
    action: "Log warning. If sustained across 3 cycles, recommend reducing agent count or switching to pipeline mode."

  per_agent_cost:
    track: true
    fields:
      - "agent_id"
      - "archetype"
      - "tokens_consumed"
      - "outputs_produced"
      - "outputs_committed"
      - "outputs_rejected"
    use: "Identifies agents with poor commit rates (high consumption, low committed output). Informs archetype reassignment or agent removal."
```

### 3.7 Error Dampening (NEW in v0.2.0)

Errors in multi-agent chains don't just propagate—they amplify. The MAST taxonomy found that inter-agent misalignment failures cascade through downstream agents. Race conditions increase quadratically with agent count: N(N-1)/2 potential concurrent interactions.

```yaml
error_dampening:
  propagation_tracking:
    description: "Every output tracks its dependency chain depth. Deeper chains carry higher error risk."
    field: "chain_depth (integer — number of prior agent outputs this output depends on)"
    max_chain_depth: 4
    exceeded_action: "Mandatory Skeptic review regardless of confidence score. Error risk at depth 5+ exceeds acceptable threshold."

  confidence_decay:
    description: "Confidence scores decay across agent handoffs to reflect compounding uncertainty."
    formula: "effective_confidence = output_confidence × (0.95 ^ chain_depth)"
    rationale: "Even with 0.9 confidence per step, a 5-step chain has effective confidence of 0.9 × 0.95^5 = 0.70. This makes the uncertainty visible."

  challenge_checkpoints:
    description: "Mandatory verification points at defined chain depths."
    checkpoints:
      - depth: 2
        action: "Automatic Skeptic spot-check (may pass without full review)"
      - depth: 4
        action: "Mandatory full Skeptic review"
      - depth: 6
        action: "Human review required before further propagation"

  error_isolation:
    description: "When an error is detected in a committed output, quarantine downstream dependents."
    protocol:
      - "Mark the erroneous output as 'challenged' (breaking immutability via Layer 4 fast-track amendment)"
      - "Identify all outputs with this output_id in their dependencies array"
      - "Set error_propagation_flag = true on all downstream outputs"
      - "Route downstream outputs for re-evaluation (Skeptic review of dependency validity)"
      - "Do NOT automatically invalidate downstream outputs—they may remain valid despite upstream error"
```

### 3.8 Graceful Degradation (NEW in v0.2.0)

The RFC must define what happens when the system enters failure states. The v0.1.0 spec had health signals but no degradation protocol.

```yaml
graceful_degradation:
  description: "When the system cannot maintain full constitutional operation, it degrades to simpler modes rather than failing completely."

  degradation_levels:
    - level: "FULL"
      condition: "All health signals GREEN"
      behavior: "Normal constitutional operation per configured turn governance mode."

    - level: "REDUCED"
      condition: "Any health signal YELLOW"
      behavior: |
        - Switch to pipeline mode (reduces coordination complexity)
        - Increase Skeptic review frequency
        - Disable parallel-bounded and artifact modes
        - Log degradation event for post-mortem

    - level: "MINIMAL"
      condition: "Any health signal RED"
      behavior: |
        - Collapse to single-agent operation (Builder only, with human review)
        - All uncommitted outputs quarantined
        - Human notified with full state summary
        - System continues producing output but ALL outputs require human approval

    - level: "HALT"
      condition: "Multiple RED signals OR cost budget exceeded OR human-escalation timeout exceeded"
      behavior: |
        - Stop all agent operations
        - Preserve commit log and all state
        - Produce comprehensive failure report for human review
        - Do NOT attempt self-recovery

  recovery_protocol:
    from_reduced: "Automatic recovery when health signals return to GREEN for 3 consecutive outputs."
    from_minimal: "Human must explicitly approve return to REDUCED or FULL operation."
    from_halt: "Human must restart the session with amended constitution."
```

---

## Layer 4: Amendment & Learning

### Purpose

A constitution that cannot evolve is brittle. Layer 4 defines how the system learns from failures, tests changes, and avoids rule accumulation.

### 4.1 Failure Post-Mortems

```yaml
post_mortem:
  trigger_conditions:
    - "Human rejects a committed output"
    - "Arbiter escalation to human occurs"
    - "Quorum timeout exceeded"
    - "Accumulated soft violations exceed session threshold"
    - "System degrades to MINIMAL or HALT level"
    - "Cost efficiency ratio drops below 0.10"
    - "End-of-session review (always)"

  post_mortem_schema:
    fields:
      - "incident_id (uuid)"
      - "timestamp"
      - "failure_mode (enum: collision, cascade, context_exhaustion, split_brain, silent_degradation, over_decomposition, cost_overrun, other)"
      - "involved_agents (array[agent_id])"
      - "involved_archetypes (array[archetype])"
      - "relevant_principles (array[principle_id])"
      - "relevant_protocols (array[protocol_ref])"
      - "root_cause_hypothesis (string)"
      - "constitutional_gap (string — what provision was missing or insufficient)"
      - "proposed_amendment (string — suggested change to constitution)"
      - "severity (enum: low, medium, high, critical)"
      - "token_cost_of_failure (integer — tokens wasted on failed coordination)"

  storage: "Post-mortems persist across sessions. They are the primary input to amendment proposals."
```

### 4.2 Rehearsal Cycles

```yaml
rehearsal:
  description: "Before deploying a constitutional revision on production tasks, run the full multi-agent pipeline on test inputs to validate coordination behavior."

  rehearsal_protocol:
    trigger: "Any amendment to Layers 1-3"
    steps:
      - "Select 3-5 representative test tasks spanning different complexity levels"
      - "Execute full pipeline under amended constitution"
      - "Compare outputs against baseline (pre-amendment pipeline on same tasks)"
      - "Measure: output quality, coordination events, escalation count, context budget utilization, cycle time, token cost"
      - "Amendment proceeds only if regression threshold is not breached"
    regression_threshold:
      max_quality_decrease: 0.05
      max_escalation_increase: 2
      max_cycle_time_increase: 0.20
      max_cost_increase: 0.30          # 30% cost increase tolerance

  shadow_mode:
    description: "For high-risk amendments, run amended constitution in parallel with production constitution. Compare outputs without serving amended results."
    duration: "Minimum 10 task cycles or 48 hours, whichever is greater"

  single_agent_baseline:
    description: "Every rehearsal MUST include a single-agent baseline on the same tasks. If the multi-agent system does not meaningfully outperform the single-agent baseline, the multi-agent approach should be reconsidered for this task type."
    rationale: "DeepMind found MAS performance gains are often minimal compared to single-agent or best-of-N sampling. The rehearsal cycle must prove the multi-agent approach earns its coordination cost."
```

### 4.3 Sunset Clauses

```yaml
sunset:
  description: "Protocols that haven't been triggered in N cycles are flagged for review. Prevents constitutional bloat."

  review_trigger:
    cycles_without_activation: 20
    action: "Flag for human review with options: retain, modify, remove"

  archetype_utilization:
    description: "Archetypes with less than 10% activation rate across 50 cycles are flagged for potential removal or consolidation."
    threshold: 0.10
    action: "Flag for human review"

  principle_relevance:
    description: "Principles never cited in Arbiter decisions or output principle_refs across 50 cycles are flagged."
    threshold: 0  # Zero citations
    action: "Flag for human review — principle may be too abstract to be actionable"

  agent_count_review:
    description: "If the system consistently operates at REDUCED degradation level or cost efficiency is below 0.15, flag for agent count reduction."
    action: "Recommend reducing to N-1 agents and re-running rehearsal cycle."
```

### 4.4 Version Control

```yaml
versioning:
  scheme: "semantic"  # major.minor.patch
  major_change: "Modification to Layer 1 foundational principles or Section 0 task classification"
  minor_change: "Modification to Layer 2 archetypes or Layer 3 protocols"
  patch_change: "Threshold adjustments, clarifications, typo fixes"

  changelog:
    required_fields:
      - "version"
      - "date"
      - "change_description"
      - "motivation (post_mortem_id or rehearsal_id that prompted change)"
      - "approved_by (human identifier)"
      - "rehearsal_results (reference to rehearsal cycle data)"
      - "single_agent_baseline_comparison (did MAS still outperform?)"

  rollback:
    description: "Any version can be rolled back to any prior version."
    trigger: "Human decision OR automatic rollback if regression threshold breached in production"
    automatic_rollback_window: 5  # task cycles
```

---

## Cross-Cutting: Observability Layer

The observability layer is not a constitutional layer—it is infrastructure that makes the constitution enforceable.

### Required Observability Surfaces

```yaml
observability:
  decision_traces:
    description: "For each committed output, log the chain of context → interpretation → production → review."
    fields:
      - "output_id"
      - "input_context_snapshot (hash + token count)"
      - "active_principles (which principles the agent cited or activated)"
      - "archetype_triggers (which interaction triggers fired)"
      - "confidence_trajectory (confidence at draft → submitted → committed)"
      - "effective_confidence (after decay calculation)"
      - "chain_depth"
      - "review_feedback (Skeptic/Arbiter comments)"

  coordination_map:
    description: "Per-session graph of agent interactions."
    format: "Directed graph. Nodes = agent outputs. Edges = dependencies, challenges, refinements."
    use: "Identify bottlenecks, orphaned outputs, circular dependencies, and error propagation paths."

  conflict_log:
    description: "Every instance where two agents produced contradictory outputs."
    fields:
      - "conflict_id"
      - "agent_a_output_id"
      - "agent_b_output_id"
      - "contradiction_type (factual, structural, stylistic, priority)"
      - "resolution_method (principle_override, arbiter_decision, quorum, human)"
      - "resolution_time"
      - "tokens_consumed_in_resolution"

  constitutional_compliance:
    description: "Per-session scorecard of constitutional adherence."
    metrics:
      - "principle_citation_rate (% of outputs citing relevant principles)"
      - "protocol_violation_count (hard + soft, by type)"
      - "escalation_rate (escalations / total outputs)"
      - "context_budget_utilization (% of budget consumed)"
      - "commit_cycle_time (average time from draft to committed)"
      - "cost_efficiency_ratio (committed tokens / total tokens)"
      - "error_propagation_depth (max chain depth reached)"
      - "single_agent_comparison (if baseline available)"

  health_signals:
    description: "Real-time indicators of system coordination health."
    green: "All agents producing, escalation rate < 10%, context budget < 80%, cost efficiency > 0.15"
    yellow: "Escalation rate 10-25% OR context budget 80-95% OR single agent producing > 50% of outputs OR cost efficiency 0.10-0.15"
    red: "Escalation rate > 25% OR context budget > 95% OR quorum timeout OR silent degradation detected OR cost efficiency < 0.10 OR error chain depth > 6"
```

---

## Implementation Notes

### Minimal Viable Constitution (MVC)

For teams starting with multi-agent coordination, or for smaller context windows (32K-64K), use the MVC:

```yaml
# MINIMAL VIABLE CONSTITUTION — ~1,500 tokens when injected as system prompt
mvc:
  principles:
    - "Correctness over speed. Never pass an unchecked output downstream."
    - "Evidence wins. Sourced claims override unsourced claims."
    - "Signal overload. If you can't complete within budget, say so."

  archetypes:
    - "Builder: produce outputs. Include confidence 0.0-1.0 with every output."
    - "Skeptic: challenge Builder outputs. Cite evidence when challenging."

  output_format: |
    Every output must include:
    {output_id, agent_id, archetype, task_ref, content, confidence_score, evidence_refs, status}

  commit_rule: "Builder output + Skeptic approval = committed. If Skeptic rejects twice, escalate to human."

  context_budget: "Each agent may use max 40% of available context. If over budget, compress previous outputs."

  cost_limit: "If total token consumption exceeds [X], complete current cycle and stop."
```

This is the starting point. Add complexity only when post-mortems identify specific gaps.

### Context Window Budget for the Constitution

The constitution itself consumes context tokens. Budget approximately:

| Component | Full Spec | MVC |
|-----------|-----------|-----|
| Section 0 (Task classification) | 300–500 | 0 (decided before session) |
| Layer 1 (Principles) | 500–800 | 200 |
| Layer 2 (Archetypes, active agents only) | 600–1,200 | 200 |
| Layer 3 (Protocols, summary form) | 1,000–2,000 | 300 |
| Layer 4 (Amendment rules, summary) | 300–500 | 0 (handled externally) |
| **Total** | **2,700–5,000** | **~700** |

For 128K context models, the full spec is ~2-4% of the window. For 32K models, use MVC at ~2% overhead.

### Agent Prompt Integration

The constitution is injected into each agent's system prompt as a structured preamble. Each agent receives:
- Full Layer 1 (all principles)
- Their assigned archetype from Layer 2 (plus the interaction matrix row for their archetype)
- The operational protocols relevant to their role from Layer 3 (not the full spec—only protocols that affect their archetype)
- The output contract schema
- Current committed decisions relevant to the active task (from commit log)

Agents do NOT receive other agents' full archetype definitions—only the interaction matrix. This minimizes context consumption while preserving coordination knowledge.

### Reference Implementation Pattern

For teams implementing the constitutional architecture, the recommended execution pattern:

```python
# Pseudocode — not a working implementation
class ConstitutionalSession:
    def __init__(self, constitution, task):
        # Section 0: Task classification
        self.task_type = classify_task(task)
        if self.task_type == "sequential_state_dependent":
            raise UseSingleAgent("Task is sequential. Do not use MAS.")

        self.constitution = constitution
        self.commit_log = []
        self.token_budget = constitution.cost_governance.token_budget
        self.health = "GREEN"

    def execute_cycle(self):
        # Check degradation level
        if self.health == "HALT":
            return self.produce_failure_report()
        if self.health == "MINIMAL":
            return self.single_agent_with_human_review()

        # Execute per turn governance mode
        for step in self.get_pipeline():
            output = step.agent.produce(
                task=self.current_task,
                constitution=self.agent_view(step.archetype),
                committed_outputs=self.commit_log,
                context_budget=self.remaining_budget(step.agent)
            )

            # Validate output contract
            if not validates(output, self.constitution.output_contract):
                self.log_violation("hard", "output_contract", output)
                continue

            # Error dampening
            output.effective_confidence = (
                output.confidence_score * (0.95 ** output.chain_depth)
            )

            # Route per archetype interaction matrix
            output = self.route(output)

            # Cost check
            self.token_budget -= output.context_tokens_used
            if self.token_budget < (self.constitution.cost_governance.budget * 0.05):
                self.health = "HALT"
                break

        # Update health signals
        self.update_health()
```

---

## Open Questions

1. **Self-amending constitutions.** Should the Arbiter function be empowered to propose amendments without human approval for low-severity protocol adjustments? Cursor's evidence suggests simpler systems with human-in-the-loop outperform autonomous governance.

2. **Cross-session memory.** The current spec treats each session as stateless. Persistent commit logs and post-mortems across sessions enable genuine learning. Cursor's FastRender used git as cross-session memory—the repo was the persistent state. This pattern (artifact as memory) deserves formal specification.

3. **Constitutional inheritance.** For organizations running multiple multi-agent systems, should there be a "meta-constitution" that child constitutions inherit from? This mirrors legal systems (federal → state → local) but adds complexity.

4. **Dynamic archetype switching.** Should agents switch archetypes mid-session based on task requirements? DeepMind's finding that different models excel at different roles suggests static assignment may be suboptimal. However, Cursor's finding that simplicity wins suggests the opposite. Unresolved.

5. **Confidence calibration.** Self-reported confidence scores are only useful if calibrated. LLMs are notoriously poorly calibrated. Options include: (a) calibrate per-model using held-out test sets, (b) use ensemble disagreement as a proxy for uncertainty, (c) replace self-reported confidence with evidence count as a more reliable signal. The current spec uses confidence as a routing mechanism, not a ground truth—the error dampening decay formula (§3.7) partially compensates for miscalibration.

6. **Protocol compliance in LLMs.** The constitution assumes agents will follow structured output contracts and behavioral patterns. In practice, LLMs deviate from instructions at rates that vary by model, prompt length, and task complexity. The constitution needs a compliance model: what percentage of outputs will fail contract validation, and how does the system handle systematic non-compliance? This is an open engineering problem.

7. **Benchmark integration.** The DeepMind/MIT predictive model (87% accuracy in recommending optimal coordination strategies) should be integrated into Section 0 task classification. This requires access to their framework for task characterization (sequential dependency, tool density, information entropy).

---

## Changelog

| Version | Date | Change |
|---------|------|--------|
| 0.1.0 | 2026-02-22 | Initial draft |
| 0.2.0 | 2026-02-22 | Added Section 0 (task classification). Added cost governance (§3.6), error dampening (§3.7), graceful degradation (§3.8). Added artifact-mediated turn governance mode. Refined Arbiter archetype based on Cursor's integrator-bottleneck finding. Added single-agent baseline requirement to rehearsal cycles. Added `error_propagation_flag` and `evidence_refs` to output contract. Added `over_decomposition` and `cost_overrun` failure modes. Compressed MVC to ~700 tokens. Added empirical evidence throughout from DeepMind, Cursor, MAST, and production failure data. Added reference implementation pseudocode. Added FP-006 (coordination overhead principle). Added `recommended_models` field to archetypes. Updated context budget math with dynamic allocation and smaller-model guidance. |

---

## References

### Academic
- Kim, Y. et al. (2025). "Towards a Science of Scaling Agent Systems." arXiv:2512.08296. Google Research / DeepMind / MIT.
- Cemri, M., Pan, M. Z., & Yang, S. (2025). "Why Do Multi-Agent LLM Systems Fail?" NeurIPS 2025 Track on Datasets and Benchmarks. [MAST Taxonomy]
- Hammond, L. et al. (2025). "Multi-Agent Risks from Advanced AI." arXiv:2502.14143.
- Mintzberg, H. (1979). *The Structuring of Organizations*
- Thompson, J. D. (1967). *Organizations in Action*
- Galbraith, J. R. (1974). *Organization Design*
- Ostrom, E. (1990). *Governing the Commons*
- Schelling, T. (1960). *The Strategy of Conflict*
- Lamport, L. (1998). *The Part-Time Parliament* (Paxos)
- Ongaro, D. & Ousterhout, J. (2014). *In Search of an Understandable Consensus Algorithm* (Raft)

### Industry
- Cursor (2026). "Scaling Long-Running Autonomous Coding." Cursor Research Blog.
- Lin, W. (2026). FastRender: A browser built by agent swarms. GitHub: wilsonzlin/fastrender.
- Mason, M. (2026). "AI Coding Agents in 2026: Coherence Through Orchestration, Not Autonomy."
- Galileo (2025). "Why Multi-Agent AI Systems Fail and How to Fix Them." Production failure analysis across 1,642 execution traces.
- TechAhead (2026). "The Multi-Agent Reality Check: 7 Failure Modes When Pilots Hit Production."
