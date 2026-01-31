# Kubernetes Documentation Generation Benchmark

Evaluates AI coding agents on documentation generation tasks for the Kubernetes codebase. Tests whether agents with MCP access produce more accurate documentation than agents limited to local code.

Part of [CodeContextBench](https://github.com/sjarmak/CodeContextBench).

## Overview

| Attribute | Value |
|-----------|-------|
| **Tasks** | 5 |
| **Source Repository** | [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) |
| **Language** | Go (code), Markdown (output) |
| **Task Type** | Documentation generation from undocumented code |
| **Difficulty** | Medium to Very High |
| **Evaluation** | LLM judge comparison against ground truth |
| **MCP Expected Value** | High to Very High |

## Hypothesis

Agents with access to Sourcegraph code intelligence tools (Deep Search, keyword search, NLS search) will produce more accurate and comprehensive documentation than baseline agents, because MCP tools can discover related context from other packages, KEPs, and community documentation.

## How It Works

1. **Strip documentation** from target Kubernetes packages (remove `doc.go`, `README.md`, KEPs)
2. **Baseline agent** sees only undocumented source code
3. **MCP agent** sees undocumented code + can search the Sourcegraph index for related documentation, KEPs, and design patterns
4. **LLM judge** scores generated documentation against original ground truth

```
Baseline Agent                    MCP Agent
─────────────                     ─────────
Local files only:                 Local + Sourcegraph:
┌─────────────────┐               ┌─────────────────┐
│ Target Package  │               │ Target Package  │
│ (STRIPPED)      │               │ (STRIPPED)      │
│ - No doc.go     │               │ - No doc.go     │
│ - No README     │               │ - No README     │
└─────────────────┘               └────────┬────────┘
                                           │
                                  ┌────────┴────────┐
                                  │ Sourcegraph MCP │
                                  └────────┬────────┘
                                           │
                            ┌──────────────┼──────────────┐
                            ▼              ▼              ▼
                  ┌──────────────┐ ┌────────────┐ ┌────────────┐
                  │ Related KEPs │ │ API Docs   │ │ Framework  │
                  │ (preserved)  │ │ (preserved)│ │ Docs       │
                  └──────────────┘ └────────────┘ └────────────┘
```

## Task Categories

| Task ID | Category | Target | Difficulty | MCP Value |
|---------|----------|--------|------------|-----------|
| `api-doc-001` | API Feature Docs | Server-Side Apply | Hard | High |
| `ctrl-doc-001` | Controller Deep-Dive | Garbage Collector | Very High | Very High |
| `kubelet-doc-001` | Kubelet Resource Mgr | Topology Manager | Very High | Very High |
| `pkg-doc-001` | Package Documentation | kubelet/cm | Medium | High |
| `sched-doc-001` | Scheduler Plugin Docs | PodTopologySpread | High | Very High |

## Task Structure

```
api-doc-001/
├── task.yaml           # Task metadata (YAML format)
├── TASK.md             # Human-readable task description
├── CLAUDE.md           # Search constraints and guidelines
├── test.sh             # Validation script
├── Dockerfile          # Container setup
└── ground_truth/       # Original documentation for LLM judge comparison
```

## Evaluation Metrics

Scored by LLM judge on four criteria:

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Technical Accuracy | 35% | Are the technical details correct? |
| Completeness | 25% | Does it cover all major components? |
| Clarity | 20% | Is it well-organized and readable? |
| Ground Truth Similarity | 20% | Does it align with official docs? |

## Running Tasks

```bash
# Baseline agent (no MCP)
harbor run \
  --path ccb-kubernetes-docs/pkg-doc-001 \
  --agent-import-path agents.claude_baseline_agent:BaselineClaudeCodeAgent \
  --model anthropic/claude-haiku-4-5-20251001

# MCP agent
harbor run \
  --path ccb-kubernetes-docs/pkg-doc-001 \
  --agent-import-path agents.mcp_variants:StrategicDeepSearchAgent \
  --model anthropic/claude-haiku-4-5-20251001
```

## Design Constraint: Deep Search Filtering

Sourcegraph's Deep Search is an AI that internally queries the index. It cannot be filtered to exclude documentation from its internal searches. Two approaches are supported:

1. **Self-hosted Sourcegraph** with a stripped Kubernetes fork (fully deterministic)
2. **Accept limitation** and measure whether MCP produces better docs regardless

See the `scripts/` directory for tools to create stripped forks and extract ground truth.

## Ground Truth Sources

- **KEPs** (Kubernetes Enhancement Proposals) from `kubernetes/enhancements`
- **Existing `doc.go` files** from `pkg/*/doc.go`
- **API reference documentation** from `staging/src/k8s.io/api/`
- **Community documentation** from `kubernetes/community`

## License

Task definitions are licensed under Apache-2.0. Kubernetes is licensed under Apache-2.0.
