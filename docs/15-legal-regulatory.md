# 15 · Legal / Regulatory / Risk

🟡 **Security/VPC drafted · legal/IP empty** · [← dashboard](../README.md) · source: [technical-brief](../archive/technical-brief.md) · [iteration-1](../archive/iteration-1.md)

> **Verdict —** No hard legal/IP/regulatory analysis exists. "Risk" here is almost entirely **data-access + security**. Settled stance: ship **VPC-native / privacy-first** — only scores/metadata leave the customer's environment; defer cross-customer learning.

### The settled architecture stance

```mermaid
flowchart LR
    subgraph VPC[Customer VPC]
        D[(Raw data + weights)] --> S[K* scoring]
    end
    S -- only scores/metadata --> K[K*]
    D -. never leaves .-x K
```
Controls: RBAC · audit logs · encryption at rest/in transit · customer-managed store + weights.

### Reality check

| ✅ For | ⚠️ Against |
|---|---|
| Clear VPC stance, repeated across drafts | *"Security review blocks every deal"* is a named deal-killer |
| "Only scores leave" limits exposure | Privacy-preserving cross-customer learning is unvalidated "later explore" |
| | **Zero coverage** of training-data IP, licensing, liability, regulation |

### Open questions
- Can K\* legally ingest traces that may contain end-user **PII or third-party copyrighted content**?
- Do partner contracts even permit sending traces externally? (Validation plan asks for "10K traces")
- Does "only scores leave" telemetry count as derived data the customer must approve?
