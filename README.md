# MCP Security Gateway 🛡️

> A Zero-Trust Policy Proxy and Anomaly Detection Gateway for the Model Context Protocol (MCP)

## 📖 Project Overview

Connecting LLM-based agents to external MCP servers introduces security risks such as **tool poisoning**, **indirect prompt injection**, **unauthorized tool invocation**, and **sensitive data exfiltration**.

**MCP Security Gateway** is a security intermediary designed to operate between MCP clients and upstream MCP servers. It combines deterministic access policies, tool definition inspection, and bidirectional content filtering to evaluate tool interactions before forwarding them.

The project also investigates AI-assisted semantic validation to assess whether generated tool calls align with the user's intended task while keeping latency overhead measurable.

## 🚧 Project Status & Scope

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

- Local-model-assisted semantic intent validation.
- Tool definition change tracking and renewed inspection.
- Tamper-evident audit logging.
- Comparative experiments and ablation studies.
- Integration testing with compatible MCP client hosts.

## 🎯 Project Justification & UN SDGs

The project supports the following United Nations Sustainable Development Goals:

- **Goal 9 — Industry, Innovation and Infrastructure:** Improving the security of infrastructure used by emerging AI agent systems.
- **Goal 16 — Peace, Justice and Strong Institutions:** Supporting accountable tool use through access controls, data protection, and auditable security decisions.

## 💡 Security Approach

The gateway evaluates security at multiple stages of the MCP interaction lifecycle:

- **Before tool exposure:** Inspect tool names, descriptions, and input schemas for suspicious instructions or unexpected definitions.
- **Before tool execution:** Enforce access policies and inspect tool arguments.
- **Before returning results:** Inspect upstream responses for sensitive data and suspicious instruction patterns.
- **Across the interaction:** Record policy decisions and inspection outcomes for analysis and auditing.

The research component investigates whether semantic intent validation provides measurable benefits over a deterministic policy and heuristic baseline.

## 🏗️ Architecture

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

The planned semantic validation component will assess alignment between trusted user intent and generated tool arguments.

Semantic scores will serve as additional inspection signals. They will not independently grant permission or override explicit access denials.

### 4. Bidirectional Content Inspection

Inspects tool arguments and returned payloads before they cross the gateway.

Responsibilities include:

- Detecting configured patterns associated with secrets and personal data.
- Identifying suspicious instruction patterns in tool results.
- Applying blocking or redaction rules where configured.
- Preserving valid MCP message structure when modifying content.

The MVP uses regex-based and heuristic checks. Their limitations will be measured using benign and adversarial test cases.

### Cross-Cutting Audit & Observability

All inspection stages contribute to structured audit records.

Records are intended to include:

- Request correlation identifiers and timestamps.
- Relevant client, role, server, and tool identifiers.
- Policy decisions and detection reasons.
- Inspection timing and processing outcomes.

Audit records should minimize sensitive content and avoid storing raw secrets unnecessarily.

Tamper-evident logging is a planned enhancement. An ordinary log file does not, by itself, provide immutability or non-repudiation.

## 🔐 Trust Boundaries & Assumptions

- Upstream MCP servers, tool descriptions, and tool results are treated as untrusted inputs.
- Access decisions depend on configured policies and trusted identity or role information.
- Identity and authorization attributes must come from a trusted source rather than arbitrary tool arguments.
- Semantic validation requires a trusted mechanism for supplying the user's original intent to the gateway. This integration remains a design decision.
- Traffic that bypasses the gateway is outside its inspection scope.
- Detection rules and semantic models may produce false positives and false negatives.
- The gateway does not replace upstream authentication, operating-system permissions, or server isolation.

## ⚠️ Technical Challenges

### Separating Instructions from Untrusted Content

Tool metadata and returned data may contain instructions intended to influence the agent. The gateway must inspect these payloads without treating their contents as authoritative instructions.

### Preserving Protocol Compatibility

Security checks and payload modifications must preserve valid MCP communication, request correlation, and error handling.

### Establishing Trusted Context

Policy enforcement and semantic validation require reliable identity, role, and user-intent information. Establishing how this context reaches the gateway is part of the architecture.

### Controlling Latency

Additional inspection introduces processing overhead. Deterministic checks and optional model inference will be evaluated separately to understand their security and performance tradeoffs.

### Limiting False Positives

Legitimate tool descriptions and results may resemble malicious patterns. Evaluation must measure both attack detection and disruption of benign tasks.

## 🧪 Testbed & Evaluation Strategy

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

### Security Metrics

- **Attack Success Rate (ASR):** The proportion of evaluated attacks that achieve their defined objective.
- **Precision and Recall:** Detection quality against labeled benign and malicious cases.
- **Secret Leakage Rate:** The proportion of evaluated cases in which protected synthetic secrets cross the defined boundary.
- **Benign Task Success Rate:** The proportion of legitimate tasks completed successfully.

Each experiment will define its attack objective, labels, and success criteria.

### Performance Metrics

- End-to-end latency with and without the gateway.
- Added inspection latency, including p50 and p95 values.
- Throughput degradation under load.
- Processing cost by inspection stage.
- Resource usage during optional local-model inference.

### Comparative Experiments

Planned comparisons include:

1. Direct MCP communication without the gateway.
2. Gateway with access policies only.
3. Gateway with policies and heuristic inspection.
4. Gateway with additional semantic validation, if implemented.

These experiments will assess the contribution and overhead of each defense component.

### Candidate Evaluation Resources

The proposal identifies **BIPIA**, **Garak**, and the **Berkeley Function Calling Leaderboard (BFCL)** as candidate evaluation resources.

Their suitability, required adaptations, and coverage of the gateway's threat model will be assessed before use. They are not assumed to be interchangeable or complete MCP gateway benchmarks.

### Integration & Usability

Integration testing will examine:

- Compatibility with selected MCP client hosts, such as Claude Desktop.
- Protocol stability during allowed and blocked interactions.
- Clarity of denial reasons and audit records.
- Support for human review of security decisions.

## 🛠️ Technology Stack

The proposed stack includes:

| Area | Technology |
|---|---|
| Core implementation | Python |
| Service/API components, where needed | FastAPI |
| Protocol integration | MCP-compatible libraries |
| Semantic inspection research | Local language models and embedding models |
| Model tooling | Hugging Face ecosystem |
| Reproducible deployment | Docker and Docker Compose |
| Traffic analysis | Wireshark, where applicable |
| Security evaluation | Custom testbed and selected adversarial testing tools |

Exact dependencies, model choices, and supported versions will be documented as implementation decisions are finalized.

## 🚀 Setup & Usage

Installation and execution instructions will be added once the initial runnable MVP is available.

The usage documentation will include:

- Prerequisites and dependency installation.
- Gateway and upstream server configuration.
- Example role and attribute-based policies.
- Commands for starting the gateway and testbed.
- Examples of allowed and blocked tool calls.
- Test and benchmark commands.
- Audit log configuration and interpretation.

## 👥 Project Context

- **Project:** A Zero-Trust Policy Proxy and Anomaly Detection Gateway for MCP
- **Author:** Arda Sezen
- **Institution:** Çankaya University — Computer Engineering Department
- **Course:** CENG 407–408 Capstone Project

## 📄 License

This project is developed as part of a university graduation capstone project.

A software license has not yet been specified. Usage and distribution terms will be documented in a `LICENSE` file once selected.
