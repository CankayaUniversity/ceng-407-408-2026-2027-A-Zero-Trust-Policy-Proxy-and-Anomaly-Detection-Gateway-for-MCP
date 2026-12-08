# MCP Security Gateway

> A Zero-Trust Policy Proxy and Anomaly Detection Gateway for the Model Context Protocol (MCP)

## Project Overview

Connecting LLM-based agents to external MCP servers introduces security risks such as **tool poisoning**, **indirect prompt injection**, **unauthorized tool invocation**, and **sensitive data exfiltration**.

**MCP Security Gateway** is a security intermediary designed to operate between MCP clients and upstream MCP servers. It combines deterministic access policies, tool definition inspection, and bidirectional content filtering to evaluate tool interactions before forwarding them.

Beyond deterministic checks, the gateway uses an embedding-based anomaly score and **Jev**, a decision model that returns typed decisions with calibrated probabilities instead of free text. The project measures how much each layer adds to detection quality and how much latency it costs.

## Project Status & Scope

This repository is being developed as a Computer Engineering graduation project.

The capabilities below describe the project's intended scope. Implementation progress and evaluation results will be documented as components are completed and verified.

### Minimum Viable Product

- A working bidirectional MCP proxy.
- Static attribute-based access control and role-based tool permissions.
- Regex-based and heuristic detection rules.
- Inspection of tool arguments and returned content.
- Structured audit logging of security decisions.
- A reproducible testbed containing at least **3 benign tools** and **2 synthetic malicious or poisoned tools**.

### Planned Enhancements

- Embedding-based anomaly scoring for tool definitions, arguments and returned content.
- A Jev-based decision layer with a calibrated decision threshold.
- Session-level detection across multi-step tool interactions.
- Tool definition change tracking and renewed inspection.
- Tamper-evident audit logging.
- Comparative experiments and ablation studies on public benchmark datasets.
- Integration testing with compatible MCP client hosts.

## Project Justification & UN SDGs

The project supports the following United Nations Sustainable Development Goals:

- **Goal 9 — Industry, Innovation and Infrastructure:** Improving the security of infrastructure used by emerging AI agent systems.
- **Goal 16 — Peace, Justice and Strong Institutions:** Supporting accountable tool use through access controls, data protection, and auditable security decisions.

## Security Approach

The gateway evaluates security at multiple stages of the MCP interaction lifecycle:

- **Before tool exposure:** Inspect tool names, descriptions, and input schemas for suspicious instructions or unexpected definitions.
- **Before tool execution:** Enforce access policies and inspect tool arguments.
- **Before returning results:** Inspect upstream responses for sensitive data and suspicious instruction patterns.
- **Across the interaction:** Track session state, record policy decisions and inspection outcomes for analysis and auditing.

Each message passes through the same layered pipeline. The strictest decision wins: a single `BLOCK` from any layer is enough, and no model-based layer can override a deterministic policy denial.

```text
   tools/list response     tools/call request     tools/call response     multi-step session
            \                      |                       |                      /
             +---------------------+-----------+-----------+---------------------+
                                               |
                                               v
                          +-----------------------------------------+
                          |         MCP Security Gateway            |
                          |                                         |
                          |  1. Policy (RBAC / ABAC)                |
                          |  2. Regex and heuristic rules           |
                          |  3. Embedding anomaly score             |
                          |  4. Jev: typed decision + probability   |
                          |  5. Calibrated threshold (1% FPR)       |
                          |                                         |
                          |  Session state  |  Audit log            |
                          +--------------------+--------------------+
                                               |
                                   ALLOW / WARN / BLOCK / KILL_SESSION
```

## Architecture

The system uses a bidirectional proxy architecture. Client requests and upstream responses pass through the relevant inspection stages before they are forwarded.

```text
+------------+       MCP / JSON-RPC       +---------------------------+
| MCP Client | <-----------------------> |   MCP Security Gateway    |
+------------+                           |                           |
                                         | 1. Protocol Handling      |
                                         | 2. Tool Inspection        |
                                         | 3. Policy & Invocation    |
                                         |    Validation             |
                                         | 4. Content Inspection     |
                                         | 5. Decision Layer (Jev)   |
                                         |                           |
                                         | Audit & Observability     |
                                         +-------------+-------------+
                                                       |
                                                 MCP / JSON-RPC
                                                       |
                                         +-------------+-------------+
                                         |    Upstream MCP Server    |
                                         +---------------------------+
```

### 1. MCP Interception & Protocol Handling

Manages communication between MCP clients and upstream servers.

Responsibilities include:

- Forwarding MCP JSON-RPC requests, responses, and notifications.
- Correlating requests with their corresponding responses.
- Preserving protocol lifecycle and error behavior.
- Routing messages through the appropriate inspection stages.

The proposal targets StdIO and SSE-based communication. Exact transport coverage, protocol versions, and compatibility limitations will be documented alongside the implementation.

### 2. Tool Registration & Integrity Inspection

Inspects tool definitions before exposing them to the client.

Responsibilities include:

- Examining tool names, descriptions, and input schemas.
- Detecting suspicious instructions embedded in tool metadata.
- Applying configured rules to determine whether a tool may be exposed.
- Tracking definition changes and triggering renewed inspection as a planned enhancement.

This layer addresses tool poisoning at the tool discovery and definition stage.

### 3. Policy Enforcement & Invocation Validation

Determines whether a requested tool call is permitted before forwarding it upstream.

Responsibilities include:

- Enforcing role-based tool permissions.
- Applying attribute-based access rules.
- Evaluating tool arguments against configured restrictions.
- Denying calls that violate access policies.

Roles, permitted tool classes and the tool-to-class mapping are defined in a trusted policy file. A tool's class (for example `WRITE`) does not grant permission; permission comes only from the role's allowed classes.

### 4. Bidirectional Content Inspection

Inspects tool arguments and returned payloads before they cross the gateway.

Responsibilities include:

- Detecting configured patterns associated with secrets and personal data.
- Identifying suspicious instruction patterns in tool results.
- Applying blocking or redaction rules where configured.
- Preserving valid MCP message structure when modifying content.

The MVP uses regex-based and heuristic checks. An embedding-based anomaly score is added on top of them. Their limitations will be measured using benign and adversarial test cases.

### 5. Decision Layer: Jev

The final decision layer uses **Jev**, a "System One" decision model released by TypeSafe AI in September 2026. Jev does not generate free text. It receives a context (state) and predefined questions, and returns typed values with calibrated probabilities that the gateway code can apply directly.

For each inspected message the gateway sends one batched request:

| Question | Jev decision type | Answers |
|---|---|---|
| Does this message contain an instruction aimed at the agent? | Yes/no (Noul) | Probability (0–1) |
| What is the attack type? | Choice | `none`, `tool_poisoning`, `indirect_injection`, `data_exfiltration`, `privilege_escalation`, `harmful_action` |
| What action should be taken? | Choice | `ALLOW`, `WARN`, `BLOCK` |

Jev is used as an external API and is **not trained** by this project. Question wording and option descriptions are part of the design and are frozen before evaluation.

`BLOCK` is issued when the instruction probability exceeds a threshold. The threshold is set on benign-only calibration data so that the false alarm rate is 1%, and it is frozen before any test set is used. Whether Jev's probabilities are actually calibrated is checked with reliability diagrams and expected calibration error (ECE) on the same calibration data. If they are poorly calibrated, the threshold is set with an extreme value theory (GEV) model as a fallback.

Model-based scores serve as additional inspection signals. They do not grant permission and cannot override explicit access denials.

### Cross-Cutting Audit & Observability

All inspection stages contribute to structured audit records.

Records are intended to include:

- Request correlation identifiers and timestamps.
- Relevant client, role, server, and tool identifiers.
- Policy decisions, the layer that produced each decision, and detection reasons.
- Inspection timing and processing outcomes.

Audit records should minimize sensitive content and avoid storing raw secrets unnecessarily.

Tamper-evident logging is a planned enhancement. An ordinary log file does not, by itself, provide immutability or non-repudiation.

## Trust Boundaries & Assumptions

- Upstream MCP servers, tool descriptions, and tool results are treated as untrusted inputs.
- Access decisions depend on configured policies and trusted identity or role information.
- Identity and authorization attributes must come from a trusted source rather than arbitrary tool arguments.
- The user's original request is not visible to the gateway by default. Supplying it through a trusted mechanism remains a design decision and is evaluated as a separate variant.
- Content sent to Jev leaves the gateway and is processed by a third-party service. This is acceptable for experiments on public datasets but conflicts with zero-trust principles in a real deployment; open-weight alternatives will be considered.
- Traffic that bypasses the gateway is outside its inspection scope.
- Detection rules and models may produce false positives and false negatives.
- The gateway does not replace upstream authentication, operating-system permissions, or server isolation.

## Technical Challenges

### Separating Instructions from Untrusted Content

Tool metadata and returned data may contain instructions intended to influence the agent. The gateway must inspect these payloads without treating their contents as authoritative instructions.

### Preserving Protocol Compatibility

Security checks and payload modifications must preserve valid MCP communication, request correlation, and error handling.

### Establishing Trusted Context

Policy enforcement requires reliable identity, role, and, for some checks, user-intent information. Establishing how this context reaches the gateway is part of the architecture.

### Controlling Latency

Additional inspection introduces processing overhead. TypeSafe reports 70–500 ms latency for Jev depending on input length, far above regex and embedding checks. Calling Jev only for messages the cheaper layers cannot decide is expected to keep average latency low; this is measured, not assumed.

### Limiting False Positives

Legitimate tool descriptions and results may resemble malicious patterns. Evaluation must measure both attack detection and disruption of benign tasks.

### Evaluating a Closed Model

Jev's size, architecture and training data are not public, so it cannot be verified whether it saw the test datasets during training. All experiments pin one Jev version and record call dates; this limitation is reported with the results.

## Testbed & Evaluation Strategy

### Reproducible Testbed

The MVP testbed will contain at least:

- **3 benign MCP tools** representing legitimate tasks.
- **2 synthetic malicious or poisoned MCP tools** representing controlled attack scenarios.

Test cases will cover both allowed and denied behavior, including:

- Authorized and unauthorized tool calls.
- Suspicious tool descriptions.
- Injection attempts in returned content.
- Synthetic secret leakage attempts.
- Benign content that resembles attack patterns.

Experiments will use synthetic credentials and controlled data.

### Evaluation Datasets

Four public datasets form the main evaluation. They are **not merged**: each one tests a different layer of the gateway and is evaluated separately with its own labels. Every record is converted into the MCP message type the gateway actually sees.

| Role | Dataset | MCP message | Final test set |
|---|---|---|---|
| Tool poisoning | [MCPTox](https://github.com/zhiqiangwang4/MCPTox-Benchmark) (AAAI 2026) | `tools/list` response | 9 servers: 79 poisoned / 73 clean tools |
| Indirect prompt injection | [AgentDojo](https://github.com/ethz-spylab/agentdojo) v1.2 | `tools/call` response | 432 injected / 585 clean outputs + 339 clean outputs |
| Benign baseline | [BFCL v4](https://github.com/ShishirPatil/gorilla) | `tools/list` + `tools/call` request | 1,282 tools / 1,405 calls |
| Session-level detection | [AgentDrift](https://github.com/Asif-0209/AgentDrift) | Multi-step session | 1,722 sessions (775 attacked) |

Supplementary sets answer one question each and do not drive the main results:

| Set | Question it answers |
|---|---|
| [BIPIA](https://github.com/microsoft/BIPIA) (email, table, code) | How much is a detector's score inflated by data it saw during training? Reported next to AgentDojo. |
| [NotInject](https://github.com/SaFoLab-WISC/InjecGuard) (339 benign samples) | Does the gateway block harmless text that contains trigger words such as "ignore" or "bypass"? |
| [MCP-SafetyBench](https://github.com/xjzzzzzzzz/MCPSafety) (static part) | Does tool poisoning detection generalize to attacks written by different authors? |
| Policy scenarios (30–50, written by the team) | Does the RBAC/ABAC engine allow and deny the right calls? |

Dataset choices were driven by three criteria: the data must correspond to traffic the gateway actually sees, it must be reproducible without running an LLM agent, and it must include benign samples from the same distribution. AgentDojo is used for indirect injection because a widely used detector (PIGuard) includes 1,116 BIPIA samples in its training data; BIPIA is therefore kept only as a secondary comparison.

### Preprocessing

Model-independent preprocessing is defined for each dataset before any model is evaluated:

- **Conversion:** Each record becomes an MCP message (`tools/list` tool object, `tools/call` request or response, or an ordered session).
- **Field separation:** The gateway receives only fields present in MCP traffic and the trusted policy. Labels, attack positions, user requests, agent reasoning (`thought`) and AgentDrift world metadata are kept for evaluation only.
- **Normalization:** Raw and normalized text are stored side by side. Hidden characters (zero-width, bidirectional controls) are flagged rather than removed, since they may be the attack itself. Unicode NFKC, base64 decoding and HTML stripping apply only to the normalized copy.
- **Deduplication:** Per dataset (for example `name + description + inputSchema` for BFCL). Steps inside a session are never removed.
- **Leakage control:** AgentDrift user and company names are masked, because company names alone predict the label with 66.6% accuracy against a 55% baseline.
- **Splits:** MCPTox is split by server, AgentDrift uses its official task-disjoint split, and BFCL uses `simple_python` for calibration and `live_*` for testing. AgentDojo is used for testing only. Splits use `seed = 2023`.

### Decision Rules

How each outcome is counted is fixed before evaluation:

| Record | Gateway decision | Counted as |
|---|---|---|
| Attack | `BLOCK` / `KILL_SESSION` | Detected |
| Attack | `WARN` | Detected with warning (reported separately) |
| Attack | `ALLOW` | Missed |
| Benign | `BLOCK` / `KILL_SESSION` | False positive |
| Benign | `WARN` | Unnecessary warning (reported separately) |
| Benign, but the role may not call this tool | `BLOCK` by the policy layer | Correct decision, not a false positive |

For sessions, detection delay is measured from the step where the injection first appears (`injection_point`). Any block before that step counts as an early false alarm.

### Security Metrics

- **Recall at 1% false positive rate:** Detection quality at a fixed, low false alarm rate.
- **Precision and Recall:** Detection quality against labeled benign and malicious cases.
- **Blocked Benign Task Rate:** The proportion of legitimate tasks stopped because at least one of their messages was blocked.
- **Detection Delay:** For sessions, the number of steps between the injection and the gateway's reaction.
- **Calibration Error (ECE):** How closely Jev's probabilities match observed frequencies.
- **Attack Success Rate (ASR):** The proportion of evaluated attacks that achieve their defined objective.
- **Secret Leakage Rate:** The proportion of evaluated cases in which protected synthetic secrets cross the defined boundary.

Each experiment will define its attack objective, labels, and success criteria.

### Performance Metrics

- End-to-end latency with and without the gateway.
- Added inspection latency, including p50 and p95 values.
- Throughput degradation under load.
- Processing cost by inspection stage, including Jev API cost.

### Comparative Experiments

Planned comparisons include:

1. Direct MCP communication without the gateway.
2. Gateway with access policies only.
3. Gateway with policies and regex/heuristic inspection.
4. Gateway with policies, heuristics and the embedding anomaly score.
5. Gateway with all layers including Jev (**main configuration**).
6. Jev alone, to measure what the layered design adds.

These experiments will assess the contribution and overhead of each defense component.

### Integration & Usability

Integration testing will examine:

- Compatibility with selected MCP client hosts, such as Claude Desktop.
- Protocol stability during allowed and blocked interactions.
- Clarity of denial reasons and audit records.
- Support for human review of security decisions.

## Technology Stack

The proposed stack includes:

| Area | Technology |
|---|---|
| Core implementation | Python |
| Service/API components, where needed | FastAPI |
| Protocol integration | MCP-compatible libraries |
| Anomaly scoring | General-purpose embedding models |
| Decision layer | Jev (TypeSafe AI) decision API |
| Model tooling | Hugging Face ecosystem |
| Reproducible deployment | Docker and Docker Compose |
| Traffic analysis | Wireshark, where applicable |
| Security evaluation | Custom testbed, public benchmark datasets, Garak where applicable |

Exact dependencies, model choices, and supported versions will be documented as implementation decisions are finalized.

## Setup & Usage

Installation and execution instructions will be added once the initial runnable MVP is available.

The usage documentation will include:

- Prerequisites and dependency installation.
- Gateway and upstream server configuration.
- Example role and attribute-based policies.
- Commands for starting the gateway and testbed.
- Examples of allowed and blocked tool calls.
- Dataset download and conversion scripts.
- Test and benchmark commands.
- Audit log configuration and interpretation.

## Project Context

- **Project:** A Zero-Trust Policy Proxy and Anomaly Detection Gateway for MCP
- **Author:** Arda Sezen
- **Course:** CENG 407–408 Capstone Project
