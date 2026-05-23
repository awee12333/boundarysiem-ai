# BoundarySIEM — Cognitive Security Monitoring for Distributed AI & Blockchain Systems

## Executive Summary

**Tagline:** AI-native SIEM that thinks like a security analyst, built for blockchain infrastructure.

**One-liner:** BoundarySIEM deploys 8 specialized agents to ingest, correlate, detect, investigate, and respond to security threats across distributed AI and blockchain systems — consuming 20M tokens/day with 143+ detection rules.

**Domain:** AI Security Monitoring (SIEM)
**Token Target:** 20M tokens/day
**Agents:** 8 (3 Deterministic + 5 LLM)

---

## Problem Statement

### The Problem
Traditional SIEMs (Splunk, Elastic) are designed for Web2 infrastructure. They lack understanding of blockchain-specific threats (validator compromise, bridge exploits, token mapping attacks) and AI system threats (prompt injection, model poisoning, agent hijacking). The convergence of AI + blockchain creates a new attack surface that no existing tool monitors comprehensively.

### Target Users
- Blockchain infrastructure operators (validators, bridges, L2s)
- AI/ML platform operators running multi-agent systems
- DeFi protocols needing real-time security monitoring
- Security Operations Centers (SOCs) managing hybrid Web2/Web3 infrastructure
- Compliance teams requiring audit trails for on-chain operations

### Current Limitations
1. Traditional SIEMs don't understand blockchain event semantics
2. No correlation between on-chain and off-chain security events
3. AI agent systems lack security monitoring entirely
4. Alert fatigue — too many false positives without context
5. No automated investigation or response for blockchain threats

---

## Architecture Design

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      BoundarySIEM Pipeline                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  [Blockchain Nodes] [AI Agents] [APIs] [Logs] [Network]                │
│         │               │         │      │        │                     │
│         ▼               ▼         ▼      ▼        ▼                     │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                   │
│  │   Agent 1    │ │   Agent 2    │ │   Agent 3    │ INGESTION         │
│  │ Event        │ │ Normalizer   │ │ Correlation  │ (Deterministic)   │
│  │ Collector    │ │ & Enricher   │ │ Engine       │                   │
│  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘                   │
│         │                │                │                             │
│  ───────┼────────────────┼────────────────┼─────────────────────────  │
│         ▼                ▼                ▼                             │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                   │
│  │   Agent 4    │ │   Agent 5    │ │   Agent 6    │ DETECTION         │
│  │ Threat       │ │ Anomaly      │ │ Attack Chain │ (LLM)            │
│  │ Classifier   │ │ Investigator │ │ Reconstructor│                   │
│  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘                   │
│         │                │                │                             │
│         └────────────────┼────────────────┘                             │
│                          ▼                                              │
│              ┌──────────────┐ ┌──────────────┐                         │
│              │   Agent 7    │ │   Agent 8    │ RESPONSE (LLM)         │
│              │ Incident     │ │ Automated    │                         │
│              │ Reporter     │ │ Responder    │                         │
│              └──────────────┘ └──────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Data Flow
1. Agent 1 collects events from blockchain nodes, AI agents, APIs, logs, network
2. Agent 2 normalizes events into unified schema and enriches with context
3. Agent 3 correlates events across sources using time-window rules
4. Agent 4 classifies threats using 143+ blockchain-specific detection rules
5. Agent 5 investigates anomalies with deep contextual analysis
6. Agent 6 reconstructs multi-step attack chains from correlated events
7. Agent 7 generates incident reports with evidence and timeline
8. Agent 8 executes automated response actions (block, isolate, alert)

---

## Agent Specifications

### Agent 1: Event Collector (Deterministic)

**Purpose:** Ingest security events from multiple sources — blockchain nodes, AI agent logs, API gateways, system logs, and network traffic.

**Input Model:**
```python
class EventSource(BaseModel):
    source_type: str  # "blockchain", "ai_agent", "api", "syslog", "network"
    endpoint: str
    protocol: str  # "websocket", "http", "syslog", "grpc"
    filters: Dict[str, Any]
    batch_size: int
```

**Output Model:**
```python
class RawEvent(BaseModel):
    event_id: str
    source: str
    source_type: str
    timestamp: datetime
    raw_data: Dict[str, Any]
    metadata: Dict[str, str]
    size_bytes: int
```

**Token Consumption:** 0 (deterministic collection)
**Throughput:** 500,000 events/day

---

### Agent 2: Normalizer & Enricher (Deterministic)

**Purpose:** Transform raw events into unified schema (ECS-compatible) and enrich with threat intelligence.

**Input Model:**
```python
class NormalizerInput(BaseModel):
    raw_event: RawEvent
    enrichment_sources: List[str]  # ["threat_intel", "geo", "reputation"]
```

**Output Model:**
```python
class NormalizedEvent(BaseModel):
    event_id: str
    timestamp: datetime
    category: str  # "blockchain", "authentication", "network", "ai_agent"
    subcategory: str  # "bridge_transfer", "validator_slash", "prompt_injection"
    severity_hint: int  # 1-10
    source_ip: Optional[str]
    destination: Optional[str]
    actor: Optional[str]  # address, user, agent_id
    action: str
    outcome: str  # "success", "failure", "unknown"
    chain_id: Optional[int]
    tx_hash: Optional[str]
    enrichments: Dict[str, Any]  # threat_intel, geo, reputation
    tags: List[str]
```

**Token Consumption:** 0 (deterministic mapping + API lookups)
**Throughput:** 500,000 events/day

---

### Agent 3: Correlation Engine (Deterministic)

**Purpose:** Correlate events across sources using time-window rules, sequence detection, and statistical baselines.

**Input Model:**
```python
class CorrelationInput(BaseModel):
    events: List[NormalizedEvent]  # time-window batch
    rules: List[CorrelationRule]
    baselines: Dict[str, Baseline]
    active_incidents: List[str]
```

**Output Model:**
```python
class CorrelationResult(BaseModel):
    correlated_sequences: List[EventSequence]
    baseline_deviations: List[BaselineDeviation]
    rule_matches: List[RuleMatch]
    new_incident_candidates: List[IncidentCandidate]
    updated_incidents: List[str]
```

**Token Consumption:** 0 (deterministic rule evaluation)
**Pass Rate:** ~5% of events trigger correlation matches (25,000/day)

---

### Agent 4: Threat Classifier (LLM)

**Purpose:** Classify correlated events using 143+ blockchain-specific detection rules with contextual understanding.

**Detection Rule Categories:**
- Bridge Security (8 rules): Cross-chain replay, signature validation, token mapping
- Validator Security (12 rules): Slashing events, key compromise, MEV extraction
- DeFi Exploits (18 rules): Flash loan attacks, oracle manipulation, reentrancy
- Token Security (10 rules): Rug pulls, honeypots, mint authority abuse
- AI Agent Security (15 rules): Prompt injection, agent hijacking, data exfiltration
- Access Control (12 rules): Privilege escalation, unauthorized admin actions
- Network Security (20 rules): DDoS, eclipse attacks, Sybil detection
- Compliance (15 rules): Sanctions screening, AML patterns, regulatory violations
- Smart Contract (18 rules): Upgrade attacks, proxy manipulation, storage collision
- Operational (15 rules): Key rotation failures, backup issues, config drift

**Input Model:**
```python
class ClassifierInput(BaseModel):
    correlation_result: CorrelationResult
    event_context: List[NormalizedEvent]  # surrounding events
    threat_intel: Dict[str, Any]
    historical_incidents: List[Dict]
```

**Output Model:**
```python
class ThreatClassification(BaseModel):
    event_sequence_id: str
    threat_type: str
    threat_category: str
    rule_id: str
    confidence: float
    severity: int  # 1-10
    mitre_mapping: List[str]  # ATT&CK techniques
    iocs: List[str]  # indicators of compromise
    affected_assets: List[str]
    requires_investigation: bool
```

**Prompt Template:**
```
You are a blockchain security analyst with expertise in on-chain threats and AI system attacks.

Correlated Event Sequence: {correlation_result}
Surrounding Context (±5 min): {event_context}
Threat Intelligence: {threat_intel}
Historical Similar Incidents: {historical_incidents}

Detection Rules Triggered: {triggered_rules}

Classify this threat:
1. Threat type and category (from 143 rule categories)
2. Confidence level (0-1)
3. Severity (1-10)
4. MITRE ATT&CK mapping
5. Indicators of Compromise (IOCs)
6. Affected assets (addresses, contracts, agents)
7. Whether deep investigation is needed
8. Initial assessment and reasoning
```

**Token Consumption:** ~2,500 tokens/call × 4,000 calls/day = **10M tokens/day**
**Actual:** ~5M tokens/day

---

### Agent 5: Anomaly Investigator (LLM)

**Purpose:** Deep investigation of classified threats — trace attack paths, identify root cause, assess blast radius.

**Input Model:**
```python
class InvestigationInput(BaseModel):
    threat: ThreatClassification
    full_event_timeline: List[NormalizedEvent]  # 24h window
    on_chain_data: Dict[str, Any]  # relevant tx history
    agent_logs: List[Dict]  # AI agent execution logs
    network_topology: Dict[str, List[str]]
```

**Output Model:**
```python
class InvestigationResult(BaseModel):
    threat_id: str
    root_cause: str
    attack_vector: str
    entry_point: str
    lateral_movement: List[str]
    blast_radius: str  # "isolated", "service", "infrastructure", "ecosystem"
    data_compromised: List[str]
    funds_at_risk: float
    attacker_profile: Dict[str, Any]
    timeline: List[TimelineEntry]
    evidence: List[Evidence]
    confidence: float
```

**Prompt Template:**
```
You are a senior incident investigator specializing in blockchain and AI system attacks.

Classified Threat: {threat}
Full Event Timeline (24h): {full_event_timeline}
On-chain Transaction History: {on_chain_data}
AI Agent Execution Logs: {agent_logs}
Network Topology: {network_topology}

Investigate:
1. Root cause of the incident
2. Attack vector used
3. Initial entry point
4. Lateral movement path
5. Blast radius assessment
6. Data or funds compromised
7. Attacker profile (sophistication, tools, origin)
8. Complete timeline reconstruction
9. Evidence chain for each conclusion
10. Confidence in findings
```

**Token Consumption:** ~4,000 tokens/call × 2,000 calls/day = **8M tokens/day**
**Actual:** ~5M tokens/day

---

### Agent 6: Attack Chain Reconstructor (LLM)

**Purpose:** Reconstruct multi-step attack chains from individual events, mapping to known attack patterns.

**Input Model:**
```python
class AttackChainInput(BaseModel):
    investigation: InvestigationResult
    related_events: List[NormalizedEvent]
    known_attack_patterns: List[AttackPattern]
    kill_chain_stage: Optional[str]
```

**Output Model:**
```python
class AttackChain(BaseModel):
    chain_id: str
    stages: List[AttackStage]
    kill_chain_mapping: Dict[str, str]
    technique_ids: List[str]  # MITRE ATT&CK
    total_duration: timedelta
    sophistication: str
    attribution_hints: List[str]
    prediction_next_steps: List[str]
    prevention_points: List[str]
```

**Token Consumption:** ~3,000 tokens/call × 1,000 calls/day = **3M tokens/day**
**Actual:** ~2.5M tokens/day

---

### Agent 7: Incident Reporter (LLM)

**Purpose:** Generate comprehensive incident reports with executive summary, technical details, and remediation steps.

**Input Model:**
```python
class ReportInput(BaseModel):
    investigation: InvestigationResult
    attack_chain: AttackChain
    affected_systems: List[str]
    business_impact: Dict[str, Any]
    compliance_requirements: List[str]
```

**Output Model:**
```python
class IncidentReport(BaseModel):
    report_id: str
    title: str
    executive_summary: str
    severity: str
    timeline: List[TimelineEntry]
    technical_analysis: str
    impact_assessment: str
    remediation_steps: List[str]
    lessons_learned: List[str]
    compliance_notes: List[str]
    appendix: Dict[str, Any]
```

**Token Consumption:** ~3,500 tokens/call × 1,000 calls/day = **3.5M tokens/day**
**Actual:** ~3M tokens/day

---

### Agent 8: Automated Responder (LLM)

**Purpose:** Execute automated response actions based on threat severity and playbook rules.

**Input Model:**
```python
class ResponseInput(BaseModel):
    threat: ThreatClassification
    investigation: InvestigationResult
    available_actions: List[ResponseAction]
    playbook_rules: List[PlaybookRule]
    current_state: Dict[str, Any]
```

**Output Model:**
```python
class ResponsePlan(BaseModel):
    actions: List[ExecutedAction]
    containment_steps: List[str]
    eradication_steps: List[str]
    recovery_steps: List[str]
    communication_plan: List[str]
    escalation_needed: bool
    post_incident_tasks: List[str]
```

**Token Consumption:** ~2,000 tokens/call × 1,500 calls/day = **3M tokens/day**
**Actual:** ~2.5M tokens/day

---

## Token Consumption Plan

### Per-Agent Breakdown

| Agent | Type | Calls/Day | Tokens/Call | Daily Tokens |
|-------|------|-----------|-------------|--------------|
| Agent 1: Event Collector | Deterministic | 500,000 | 0 | 0 |
| Agent 2: Normalizer | Deterministic | 500,000 | 0 | 0 |
| Agent 3: Correlation Engine | Deterministic | 500,000 | 0 | 0 |
| Agent 4: Threat Classifier | LLM | 4,000 | 2,500 | 5,000,000 |
| Agent 5: Anomaly Investigator | LLM | 2,000 | 4,000 | 5,000,000 |
| Agent 6: Attack Chain Reconstructor | LLM | 1,000 | 3,000 | 2,500,000 |
| Agent 7: Incident Reporter | LLM | 1,000 | 3,500 | 3,000,000 |
| Agent 8: Automated Responder | LLM | 1,500 | 2,000 | 2,500,000 |
| **TOTAL** | | | | **~20,000,000** |

### Projections

| Period | Tokens | Notes |
|--------|--------|-------|
| Daily | 20M | Full infrastructure monitoring |
| Weekly | 140M | 24/7 coverage |
| Monthly | 600M | All threat categories |
| Yearly | 7.3B | Continuous operation |

---

## Technical Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Language | Python 3.11+ | Core runtime |
| CLI | Click + Rich | Terminal interface |
| API | FastAPI + WebSocket | REST + real-time |
| Database | SQLite + ClickHouse | Token tracking + event store |
| LLM Client | OpenAI SDK (MiMo) | Agent reasoning |
| Event Bus | Redis Streams | Event routing |
| Correlation | Custom engine | Rule evaluation |
| Threat Intel | MISP + OTX | IOC feeds |
| Testing | pytest | Test suite |
| Dashboards | Grafana | Visualization |

---

## Implementation Roadmap

### Phase 1: Ingestion Layer (Week 1-2)
- [ ] Event collector (blockchain, syslog, API)
- [ ] Normalizer with ECS schema
- [ ] Correlation engine with time-window rules
- [ ] 143 detection rule definitions

### Phase 2: Detection Layer (Week 3-4)
- [ ] Agent 4: Threat classifier with MiMo
- [ ] Agent 5: Anomaly investigator
- [ ] Agent 6: Attack chain reconstruction
- [ ] Token tracking

### Phase 3: Response Layer (Week 5-6)
- [ ] Agent 7: Incident reporting
- [ ] Agent 8: Automated response
- [ ] Playbook engine
- [ ] Integration tests

### Phase 4: Production (Week 7-8)
- [ ] Grafana dashboards
- [ ] Alert routing (PagerDuty, Slack)
- [ ] Performance tuning
- [ ] Demo and grant submission

---

## Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Detection Rate | >90% | Known threats caught |
| False Positive Rate | <10% | Manual verification |
| MTTD (Mean Time to Detect) | <60 seconds | Event to alert |
| MTTR (Mean Time to Respond) | <5 minutes | Alert to action |
| Token Consumption | 20M/day | SQLite tracking |
| Rule Coverage | 143+ rules | All categories |

---

## Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Alert fatigue | Missed real threats | Confidence thresholds, deduplication |
| LLM hallucination | False investigations | Evidence-based reasoning, validation |
| Event volume spikes | Pipeline lag | Backpressure, priority queuing |
| Novel attack types | Missed detection | LLM reasoning + continuous rule updates |
| Response automation errors | Collateral damage | Human approval for critical actions |
| Data retention costs | Storage overflow | Tiered retention, compression |

---

## Grant Narrative

### Why BoundarySIEM Deserves MiMo Tokens

**New Attack Surface:** The convergence of AI agents and blockchain creates threats that no existing SIEM understands. BoundarySIEM is purpose-built for this intersection.

**143+ Detection Rules:** Comprehensive coverage across bridge security, validator operations, DeFi exploits, AI agent attacks, and compliance — all requiring LLM reasoning to evaluate in context.

**Token Consumption is Real:** 20M tokens/day reflects continuous monitoring of 500K+ events/day with deep investigation of flagged incidents. Each LLM agent processes rich context (event timelines, on-chain data, agent logs) requiring substantial token budgets.

**MiMo Powers the Cognition:** Traditional SIEMs use static rules. BoundarySIEM uses MiMo to:
- Understand blockchain event semantics
- Investigate novel attack patterns
- Reconstruct multi-step attack chains
- Generate actionable incident reports
- Make automated response decisions

**Production Architecture:** Built on proven SIEM patterns (ECS schema, correlation rules, playbooks) enhanced with multi-agent LLM reasoning.

---

*Built for MiMo 100T Token Grant — Cognitive Security Monitoring for AI & Blockchain*
