---
type: research-source
item_id: 4171
title: "SBox: System Call Interposition for User-Space Sandboxing"
source: "openalex"
published: "2026-12-23"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.39046"
url: "https://arxiv.org/abs/2612.39046"
generated_by: codex-research-db
aliases:
  - "SBox: System Call Interposition for User-Space Sandboxing"
topics:
  - "cloud-infrastructure"
---

# SBox: System Call Interposition for User-Space Sandboxing

[원문 열기](https://arxiv.org/abs/2612.39046)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`4KBXEPTH`)
- 발행일: 2026-12-23
- 저자: Miguel Lourenço, Rudi Horn, Matthias Neugschwandtner, Nuno Santos, Rodrigo Bruno
- 식별자: `doi:10.48550/arxiv.2612.39046`

## 요약·초록

User-space sandboxes such as gVisor isolate untrusted code in multi-tenant clouds to support workloads from serverless functions to AI agents. Sandboxes rely on a system call interception layer which must be fast, secure, and support a wide range of unmodified applications. Yet, existing interception mechanisms face a fundamental trade-off between security and performance, while recent efforts to achieve both fall short of application support, precluding applications written in languages such as Go and JavaScript. We present SBox, the first system call interception mechanism that provides all three. SBox routes system calls through a user-space call gate that attaches a secret token to each system call. An in-kernel BPF validator authenticates system call requests and rejects the ones without a valid token. We demonstrate how a single CPU register holding the secret token is enough to root the security properties of the system call interposition layer. As a result, SBox requires no kernel modifications, MPK, or SUD, and supports unmodified binaries, JIT-compiled code, and the full Linux system call interface. We use SBox to sandbox FaaS workloads and integrate it into three user-space sandboxes: PKRU-Safe, mbox, and gVisor. Results show that SBox outperforms the best existing secure system call interception mechanism by up to 1.63x in FaaS, 2.12x in mbox, 3.65x in gVisor, and 4.41x in PKRU-Safe.

## 내 메모
