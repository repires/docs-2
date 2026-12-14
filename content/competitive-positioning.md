# KubeStellar: Positioning and Comparison Guide

This document helps engineers evaluate KubeStellar in the context of the broader multi-cluster ecosystem. It is intended to reduce evaluation friction and answer the most common question we hear: *"How does KubeStellar compare to [Karmada / Liqo / OCM / ArgoCD]?"*

## TL;DR

KubeStellar is a **policy-driven workload propagation engine** for Kubernetes. It answers the question: *"Given a desired state and a set of clusters, which objects should go where, and how should I know they arrived?"*

It is **not** a cluster provisioner, a GitOps engine, or a service mesh. It is most naturally used **alongside** those tools, not instead of them.

## Core Concepts (2-minute primer)

| Concept | What it is |
|---------|-----------|
| **WDS** (Workload Description Space) | A Kubernetes API server where you define workloads and propagation policies |
| **ITS** (Internal Transport System) | The mechanism that carries objects from WDS to WECs; defaults to Open Cluster Management |
| **WEC** (Workload Execution Cluster) | A downstream cluster where workloads actually run |
| **BindingPolicy** | A KubeStellar CRD that says "propagate objects matching X to clusters matching Y" |

## AI-Native Positioning

KubeStellar is designed as the **foundation for AI-native multi-cluster orchestration**. When combined with kubestellar-mcp (natural-language cluster operations via Claude/Cursor/Windsurf) and Console's LLM-d monitoring cards, it enables end-to-end AI inference infrastructure management:

- **kubestellar-mcp** provides natural-language interface to KubeStellar's multi-cluster orchestration
- **Console LLM-d cards** monitor GPU/ML workloads and provide AI-powered insights
- Together, they form an **AI-native stack** for managing complex AI workloads across multiple clusters

This positioning differentiates KubeStellar from other multi-cluster tools:

| Tool | Primary Focus | AI-Native Positioning |
|------|---------------|------------------------|
| **KubeStellar** | Policy-driven workload propagation | **AI-native foundation** - natural language cluster ops via kubestellar-mcp |
| **Karmada** | Federated cluster management | No AI-native positioning - traditional GitOps workflow |
| **Liqo** | Cluster linking and federation | No AI-native positioning - academic research focus |
| **OPA/OCM** | Policy enforcement and cluster management | No AI-native positioning - infrastructure management focus |
| **ArgoCD** | GitOps application delivery | No AI-native positioning - declarative GitOps workflow |

## Comparison with Other Tools

### vs Karmada

KubeStellar and Karmada serve complementary roles in the multi-cluster ecosystem:

- **Karmada** focuses on cluster federation and workload distribution across clusters
- **KubeStellar** focuses on policy-driven workload propagation from a single control plane to multiple execution clusters

KubeStellar builds on top of OCM rather than competing with it, providing a more flexible workload propagation mechanism that works alongside GitOps tools like ArgoCD.

### vs Liqo

Liqo is designed for cluster-to-cluster replication and federation, while KubeStellar provides policy-driven workload propagation from a single source of truth to multiple execution clusters. KubeStellar's BindingPolicy model is more flexible than Liqo's replication approach.

### vs OCM (Open Cluster Management)

KubeStellar complements OCM rather than replacing it. OCM manages cluster membership and basic workload distribution, while KubeStellar provides advanced policy-driven workload propagation with detailed control over which objects go to which clusters based on sophisticated BindingPolicy rules.

### vs ArgoCD

ArgoCD focuses on GitOps application delivery and cluster synchronization, while KubeStellar provides workload propagation based on custom policies. KubeStellar can work alongside ArgoCD to provide multi-cluster deployment capabilities without requiring changes to GitOps workflows.

## AI-Native Stack Example

Here's how KubeStellar fits into an AI-native infrastructure:

1. **kubestellar-mcp** enables natural language cluster operations via AI assistants (Claude, Cursor, Windsurf)
2. **Console LLM-d monitoring cards** provide real-time monitoring of GPU/ML workloads
3. **KubeStellar** provides policy-driven workload propagation across multiple clusters
4. **WEC clusters** run the actual AI inference workloads

This creates an end-to-end AI-native infrastructure where:
- Developers can ask "Where should I deploy this model?" and get automated cluster recommendations
- AI assistants can manage cluster resources through natural language
- Monitoring provides AI-powered insights into workload performance and resource utilization

## kubestellar-mcp Integration

kubestellar-mcp extends KubeStellar's capabilities by providing AI-native cluster operations:

- **Natural language interface** to KubeStellar's multi-cluster orchestration
- **AI agent tooling** for Claude, Cursor, Windsurf, and VS Code
- **End-to-end AI infrastructure management** when combined with Console's LLM-d monitoring

This positions kubestellar-mcp as the **AI-native control plane** for KubeStellar's multi-cluster capabilities, enabling natural language interactions with complex multi-cluster infrastructure.

## Getting Started

For a complete picture of how KubeStellar fits into the AI-native ecosystem, see:

- [kubestellar-mcp installation guide](https://github.com/kubestellar/kubestellar-mcp#installation)
- [Console LLM-d monitoring documentation](https://console.kubestellar.io)
- [KubeStellar policy documentation](https://docs.kubestellar.io/latest/Getting-Started/quickstart/)

## Contributing

We welcome contributions to improve this positioning guide. Please follow the [docs contributing guide](docs/content/contributing/guide.md) for details on how to add or update this document.