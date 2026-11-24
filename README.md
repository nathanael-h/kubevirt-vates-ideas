# KubeVirt with Xen / XCP-ng / Xen Orchestra: feasibility and plan

- **Date:** 2026-11-09, updated 2026-11-16 (pluggable virt-stack VEPs 82, 487 and 515; source links and §6 further reading) 2026-11-18 (Xen L1VH-like option D, §2.3) 2026-11-24 (nested-virtualization diagrams; VEP status refresh: one stack per cluster, admission, VEP 519, v1.10.0; full source review: code line references, Linux commit dates, MSHV/L1VH wording, Direct Virtualization status, `dm_restrict` vs non-root launcher)
- **Author:** Nathanaël Hannebert (Vates), with Claude Code
- **Status:** draft, analysis only. Nothing has been built or run.

## Table of contents

- [Question](#question)
- [Short answer](#short-answer)
- [Background: true nested vs "fake nested" (sibling) virtualization](#background-true-nested-vs-fake-nested-sibling-virtualization)
  - [Generic: true nested (L0 → L1 → L2)](#generic-true-nested-l0--l1--l2)
  - [Generic: fake nested (L1 virtual host and its "L2" sibling side by side)](#generic-fake-nested-l1-virtual-host-and-its-l2-sibling-side-by-side)
  - [Per stack: true nested with KVM (KubeVirt in a KVM VM, e.g. a cloud or OpenStack instance)](#per-stack-true-nested-with-kvm-kubevirt-in-a-kvm-vm-eg-a-cloud-or-openstack-instance)
  - [Per stack: true nested with Xen / XCP-ng (KubeVirt in an XCP-ng VM)](#per-stack-true-nested-with-xen--xcp-ng-kubevirt-in-an-xcp-ng-vm)
  - [Per stack: fake nested with Azure MSHV (Direct Virtualization, KubeVirt `hyperv-direct`)](#per-stack-fake-nested-with-azure-mshv-direct-virtualization-kubevirt-hyperv-direct)
  - [Per stack: fake nested, eventually, with vanilla Xen (hypothetical, §2.3 D2)](#per-stack-fake-nested-eventually-with-vanilla-xen-hypothetical-23-d2)
  - [Per stack: fake nested, eventually, with XCP-ng (hypothetical, §2.3 D1, brokered by XO/xapi)](#per-stack-fake-nested-eventually-with-xcp-ng-hypothetical-23-d1-brokered-by-xoxapi)
- [Sources](#sources)
- [1. What the HAL actually is](#1-what-the-hal-actually-is)
  - [1.1 What `/dev/mshv` (`hyperv-direct`) is](#11-what-devmshv-hyperv-direct-is)
  - [1.2 Upcoming: the pluggable virtualization stack (VEP 82, 487, 515)](#12-upcoming-the-pluggable-virtualization-stack-vep-82-487-515)
  - [1.3 New (2026-11-17): VEP 519, "Split KubeVirt into a VM API and a VM runtime layer"](#13-new-2026-11-17-vep-519-split-kubevirt-into-a-vm-api-and-a-vm-runtime-layer)
- [2. Options](#2-options)
  - [Option A: native `xen` HAL backend (in-tree, Xen nodes, kubelet in dom0)](#option-a-native-xen-hal-backend-in-tree-xen-nodes-kubelet-in-dom0)
  - [2.1 Technical ground truth: vanilla Xen (hypercalls, libxl, xl)](#21-technical-ground-truth-vanilla-xen-hypercalls-libxl-xl)
  - [2.2 Option A′ (recommended for Xen): a Xen virt-stack plugin on VEP 82/487/515](#22-option-a-recommended-for-xen-a-xen-virt-stack-plugin-on-vep-82487515)
  - [2.3 A Xen equivalent of L1VH ("fake nested")? Option D: KubeVirt nodes as XCP-ng VMs](#23-a-xen-equivalent-of-l1vh-fake-nested-option-d-kubevirt-nodes-as-xcp-ng-vms)
  - [Option A″: XCP-ng nodes (xapi/xenopsd as the backend)](#option-a-xcp-ng-nodes-xapixenopsd-as-the-backend)
  - [Option B: virt-launcher as a proxy to XAPI/XO (remote pool)](#option-b-virt-launcher-as-a-proxy-to-xapixo-remote-pool)
  - [Option C: separate operator on top of Xen Orchestra (recommended for XCP-ng)](#option-c-separate-operator-on-top-of-xen-orchestra-recommended-for-xcp-ng)
- [3. Proposed path](#3-proposed-path)
- [4. Doubts (unverified in this analysis)](#4-doubts-unverified-in-this-analysis)
- [5. Open questions](#5-open-questions)
- [6. Further reading](#6-further-reading)

## Question

Since v1.8, KubeVirt has a "Hypervisor Abstraction Layer" (HAL). Could it run VMs on Xen,
XCP-ng or Xen Orchestra instead of QEMU/KVM? Upstream is now designing a **pluggable
virtualization stack**. What is the best path to bring Xen (with or without libvirt) or
XCP-ng into KubeVirt?

## Short answer

- **Today (v1.8–v1.10, v1.10.0 released 2026-11-18): no.** The merged HAL (VEP 97) only swaps
  the **accelerator beneath QEMU** (KVM, MSHV). libvirt `virtqemud` plus QEMU stay mandatory, and backends are in-tree.
- **Upcoming: yes, structurally.** VEP 82 (umbrella, enhancements PR #311) and its children,
  VEP 487 (PR #488, launcher pod rendering) and VEP 515 (PR #516, virt-handler runtime plugin),
  would make the whole virt-stack **pluggable and out-of-tree**:
  - a stack-specific virt-launcher image;
  - a privileged node-local runtime DaemonSet;
  - a pod-rendering plugin.
  - **libvirt becomes an internal detail of the default launcher**, so a Xen stack may use
    libvirt-libxl or plain libxl.
  - That is exactly the "privileged node agent plus thin launcher" split that Xen needs (§2.1).
  - But it is **design-only**: no code in kubevirt/kubevirt yet, no approvals, and the alpha
    target is v1.11.
  - Since 2026-11-17/24 it is **one stack per cluster**. With the feature gate on, the custom
    stack replaces libvirt/QEMU with no fallback, and **brings its own VM/VMI admission
    webhooks** (§1.2). A Xen KubeVirt cluster would be Xen-only.
  - A broader "split KubeVirt into a VM API and a VM runtime layer" tracker (VEP 519, issue
    #525, 2026-11-17) is now under discussion (§1.3).
- **XCP-ng as shipped (xapi) still doesn't fit as a KubeVirt node.** A Xen stack plugin targets
  **upstream Xen with a regular Linux dom0**.
- **No Xen equivalent of Microsoft's L1VH yet** (a domU creating sibling first-level VMs).
  Xen has the device side (stub-domain device models, driver domains) and type-based FLASK
  creation rights. It lacks per-instance ownership and resource delegation (§2.3, option D).

Recommendation:
1. To manage XCP-ng VMs from Kubernetes now: a **separate operator on top of the XO REST API**
   (option C).
2. For Xen under KubeVirt: build a **Xen virt-stack plugin** on the VEP 82/487/515 contracts
   (option A′, §2.2), starting with a PoC on an in-tree HAL fork.
3. Join the VEP reviews now. **Xen is the multi-device, non-QEMU-process case they haven't
   considered** (§1.2, "Gaps").

## Background: true nested vs "fake nested" (sibling) virtualization

Running KubeVirt **inside a VM** (a cloud instance, an XCP-ng VM) means the KubeVirt VMs are
"L2" from the user's point of view. There are two very different ways to provide that:

- **True nested:** the L1 VM runs its own hypervisor on a *virtual* VT-x/AMD-V. Every
  privileged exit of the L2 guest traps to L0 first, then L0 reflects it to the L1 hypervisor
  ("exit multiplication"). It is slower, and L2 resources are carved out of L1.
- **Fake nested (sibling, L1VH):** the L1 VM is a **virtual host**. It asks the L0 hypervisor,
  through a scoped interface, to create a VM that L0 runs as a **first-level sibling** of the
  L1. The "L2" is really an L1: no nested exits. The L1 only provides the device model and
  backends (QEMU, virtio, PV backends), so to the L1 software it still *looks* like its own VM.
  Linux's MSHV code describes it this way: an "L1 Virtual Host (L1VH) — which can create child
  partitions from its own resources. These child partitions are effectively siblings, scheduled
  by the hypervisor's core scheduler" (commit [`4bef6b28bab8`](https://github.com/torvalds/linux/commit/4bef6b28bab8), Linux 7.0).

| | True nested | Fake nested (L1VH / sibling) |
|---|---|---|
| Who runs the L2 vCPUs | the L1 hypervisor, on top of L0 | **L0 directly** |
| Hardware virt seen by L1 | virtual VT-x/AMD-V (nested HVM) | none needed: hypercall interface (`/dev/mshv`, Xen privcmd) |
| VM-exit cost | L2 → L0 → L1 → L0 → L2 | L2 → L0 (→ L1 device model only for emulated I/O) |
| Who must allow it | L0 exposes nested virt to the L1 | L0 grants the L1 a **scoped "create my children" right** |
| Resources of L2 | inside L1's memory and vCPUs | delegated from L1 (MSHV) or from L0's pool (Xen today) |
| Examples | KVM in KVM, KVM in XCP-ng, Xen nested PV (Edera) | Azure Direct Virtualization (MSHV L1VH); Xen: not yet (§2.3) |

Read every diagram **from the bottom (bare metal) to the top**. Colors: grey = bare metal,
blue = L0 hypervisor and its privileged domain, green = L1, amber = L2 or "L2" sibling,
red dashed = missing or unverified piece. Solid upward arrows mean "hosts / runs".
Dotted downward arrows are calls back into L0 (hypercalls, VM exits).

### Generic: true nested (L0 → L1 → L2)

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 330}}}%%
flowchart BT
  HW["Bare metal<br/>CPU with VT-x / AMD-V"]:::hw
  L0["L0 hypervisor<br/>owns the real VT-x"]:::l0
  L1["L1 VM<br/>guest OS + L1 hypervisor<br/>on a virtual VT-x = nested virt"]:::l1
  L2["L2 VM, nested inside L1<br/>its vCPUs are run by the L1 hypervisor"]:::l2
  HW --> L0
  L0 --> L1
  L1 --> L2
  L2 -. "privileged exit: L2 → L0 → L1 → L0 → L2" .-> L0
  classDef hw fill:#e5e7eb,stroke:#374151,color:#111827
  classDef l0 fill:#dbeafe,stroke:#1d4ed8,color:#172554
  classDef l1 fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef l2 fill:#fef3c7,stroke:#b45309,color:#451a03
```

### Generic: fake nested (L1 virtual host and its "L2" sibling side by side)

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 330}}}%%
flowchart BT
  HW["Bare metal"]:::hw
  L0["L0 hypervisor<br/>runs every VM as first-level"]:::l0
  L1VH["L1 VM = virtual host, L1VH<br/>scoped interface: /dev/mshv, Xen privcmd"]:::l1
  VMM["VMM inside the L1VH<br/>device model + I/O backends of the child"]:::l1
  SIB["'L2' VM = in fact an L1 sibling<br/>vCPUs scheduled by L0 directly, no nested exits<br/>devices served by the L1VH VMM"]:::l2
  HW --> L0
  L0 --> L1VH
  L0 --> SIB
  L1VH --> VMM
  VMM -. "create / run / destroy MY child<br/>hypercalls checked by L0" .-> L0
  classDef hw fill:#e5e7eb,stroke:#374151,color:#111827
  classDef l0 fill:#dbeafe,stroke:#1d4ed8,color:#172554
  classDef l1 fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef l2 fill:#fef3c7,stroke:#b45309,color:#451a03
```

### Per stack: true nested with KVM (KubeVirt in a KVM VM, e.g. a cloud or OpenStack instance)

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 330}}}%%
flowchart BT
  HW["Bare metal x86<br/>VT-x / AMD-V"]:::hw
  L0["L0: Linux + KVM<br/>kvm_intel nested=1"]:::l0
  Q1["QEMU process of the L1 VM<br/>exposes vmx/svm to the guest"]:::l0
  L1["L1 VM: Linux + KVM on a virtual VT-x<br/>kubelet = KubeVirt node"]:::l1
  POD["virt-launcher pod inside L1<br/>virtqemud + QEMU = vCPU threads of the L2"]:::l1
  L2["L2 VM: KubeVirt VMI<br/>nested inside L1"]:::l2
  HW --> L0
  L0 --> Q1
  Q1 --> L1
  L1 --> POD
  POD --> L2
  classDef hw fill:#e5e7eb,stroke:#374151,color:#111827
  classDef l0 fill:#dbeafe,stroke:#1d4ed8,color:#172554
  classDef l1 fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef l2 fill:#fef3c7,stroke:#b45309,color:#451a03
```

### Per stack: true nested with Xen / XCP-ng (KubeVirt in an XCP-ng VM)

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 330}}}%%
flowchart BT
  HW["Bare metal x86<br/>VT-x / AMD-V"]:::hw
  XEN["L0: Xen hypervisor<br/>XCP-ng host"]:::l0
  DOM0["dom0<br/>xapi, xenopsd, xenstored<br/>QEMU device model of the L1 VM"]:::l0
  L1["L1 HVM domU, nested HVM enabled<br/>nestedhvm=1 / XO 'nested virtualization'<br/>SUPPORT.md: Experimental<br/>Linux + KVM + kubelet = KubeVirt node"]:::l1
  POD["virt-launcher pod inside L1<br/>QEMU on nested /dev/kvm"]:::l1
  L2["L2 VM: KubeVirt VMI<br/>nested inside L1"]:::l2
  PV["variant: Xen inside the L1<br/>PV-only L2 guests, no VT-x needed<br/>nested PV, Tech Preview, Edera-style"]:::l2
  HW --> XEN
  XEN --> DOM0
  XEN --> L1
  L1 --> POD
  POD --> L2
  L1 -.-> PV
  classDef hw fill:#e5e7eb,stroke:#374151,color:#111827
  classDef l0 fill:#dbeafe,stroke:#1d4ed8,color:#172554
  classDef l1 fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef l2 fill:#fef3c7,stroke:#b45309,color:#451a03
```

### Per stack: fake nested with Azure MSHV (Direct Virtualization, KubeVirt `hyperv-direct`)

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 330}}}%%
flowchart BT
  HW["Azure bare metal"]:::hw
  HV["L0: Microsoft Hypervisor, MSHV<br/>runs L1VH children as first-level siblings"]:::l0
  ROOT["Azure Host OS<br/>root partition"]:::l0
  L1VH["L1VH: Azure VM, mshv_root, /dev/mshv<br/>Linux 6.18+: L1VH support<br/>Linux 7.0+: integrated scheduler<br/>kubelet + KubeVirt, hypervisor: hyperv-direct"]:::l1
  SIB["'L2' partition = sibling of the L1VH<br/>KubeVirt VMI<br/>created from the L1VH's own resources<br/>devices served by QEMU in the L1VH pod"]:::l2
  POD["virt-launcher pod inside the L1VH<br/>virtqemud + QEMU -accel mshv<br/>device model + vCPU run loop"]:::l1
  HW --> HV
  HV --> ROOT
  HV --> L1VH
  HV --> SIB
  L1VH --> POD
  POD -. "/dev/mshv ioctls: create partition,<br/>map L1VH memory, run vCPU" .-> HV
  classDef hw fill:#e5e7eb,stroke:#374151,color:#111827
  classDef l0 fill:#dbeafe,stroke:#1d4ed8,color:#172554
  classDef l1 fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef l2 fill:#fef3c7,stroke:#b45309,color:#451a03
```

### Per stack: fake nested, eventually, with vanilla Xen (hypothetical, §2.3 D2)

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 330}}}%%
flowchart BT
  HW["Bare metal"]:::hw
  XEN["L0: upstream Xen<br/>FLASK policy loaded"]:::l0
  DOM0["dom0: control + hardware domain<br/>libxl, xenstored<br/>introduces new domains in xenstore"]:::l0
  L1["L1 domU = virtual host<br/>FLASK type l1vh_node1_t, privcmd.unrestricted=1<br/>netback / blkback = driver domain for its children<br/>kubelet + KubeVirt Xen plugin"]:::l1
  SIB["'L2' domU = sibling of the L1<br/>FLASK type l2_node1_t, KubeVirt VMI<br/>devices: QEMU + PV backends in the L1"]:::l2
  POD["launcher pod inside the L1<br/>QEMU device model, dm_restrict"]:::l1
  MISS["MISSING in the Xen hypervisor<br/>1. owner relation: manage only MY children, XSM_OWNER<br/>2. resource delegation: memory and vCPUs carved from the L1"]:::missing
  HW --> XEN
  XEN --> DOM0
  XEN --> L1
  XEN --> SIB
  L1 --> POD
  POD -. "domctl createdomain<br/>allowed by create_domain l1vh_node1_t, l2_node1_t" .-> XEN
  XEN -.- MISS
  classDef hw fill:#e5e7eb,stroke:#374151,color:#111827
  classDef l0 fill:#dbeafe,stroke:#1d4ed8,color:#172554
  classDef l1 fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef l2 fill:#fef3c7,stroke:#b45309,color:#451a03
  classDef missing fill:#fee2e2,stroke:#dc2626,stroke-dasharray: 5 5,color:#7f1d1d
```

### Per stack: fake nested, eventually, with XCP-ng (hypothetical, §2.3 D1, brokered by XO/xapi)

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 330}}}%%
flowchart BT
  HW["XCP-ng host, bare metal"]:::hw
  XEN["L0: Xen hypervisor"]:::l0
  DOM0["dom0<br/>xapi, xenopsd, squeezed, xenstored"]:::l0
  XO["XO VM = broker<br/>per-node quota, created-by tags"]:::l0
  L1["L1 VM = Kubernetes node = virtual host<br/>kubelet + KubeVirt Xen plugin<br/>netback / blkback: pod netns + PVCs stay in the node"]:::l1
  SIB["'L2' VM = sibling XCP-ng VM<br/>KubeVirt VMI<br/>devices served by the L1"]:::l2
  POD["launcher pod inside the L1<br/>QEMU device model"]:::l1
  D19["UNVERIFIED D19: xenopsd running a VM whose<br/>device model + backends live in another guest"]:::missing
  HW --> XEN
  XEN --> DOM0
  XEN --> XO
  XEN --> L1
  XEN --> SIB
  L1 --> POD
  POD -. "1. XO REST API → 2. XenAPI on xapi<br/>→ 3. xenopsd → 4. domctl createdomain" .-> XEN
  DOM0 -.- D19
  classDef hw fill:#e5e7eb,stroke:#374151,color:#111827
  classDef l0 fill:#dbeafe,stroke:#1d4ed8,color:#172554
  classDef l1 fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef l2 fill:#fef3c7,stroke:#b45309,color:#451a03
  classDef missing fill:#fee2e2,stroke:#dc2626,stroke-dasharray: 5 5,color:#7f1d1d
```

## Sources

| # | Source | Version / date checked |
|---|---|---|
| S1 | KubeVirt v1.8 release blog: https://kubevirt.io/2026/KubeVirt-v1-8-release.html | published 2026-03-25 |
| S2 | VEP 97 "Hypervisor Abstraction Layer": https://github.com/kubevirt/enhancements/blob/main/veps/sig-compute/97-hypervisor-abstraction/vep.md (PR #98, merged 2025-12-19; local: `~/src/kubevirt-enhancements`) | `679dc69`, 2026-11-03 |
| S3 | KubeVirt source: https://github.com/kubevirt/kubevirt (local: `~/src/kubevirt`) | `61b6cb829`, main, 2026-11-09; plugin status re-checked at `3a1a19f21e`, 2026-11-15 |
| S4 | cluster-api-provider-vates: https://github.com/vatesfr/cluster-api-provider-vates (local: `~/src/cluster-api-provider-vates`) | `af32979`, 2026-11-09; links pinned to `c2f7f1c` (2026-11-16) |
| S5 | "[PATCH v6 00/10] Introduce /dev/mshv root partition driver", Nuno Das Neves (Microsoft): https://lkml.iu.edu/hypermail/linux/kernel/2503.1/09685.html | posted 2025-03-14 |
| S6 | FOSDEM 2026, "Introducing --accel mshv in QEMU", Magnus Kulke (Azure Core Upstream), slides: https://archive.fosdem.org/2026/events/attachments/BFQ8XA-introducing-mshv-accelerator-in-qemu/slides/266752/mshv_qemu_2gzauv1.pdf | 2026-01-31 |
| S7 | libvirt "[PATCH v4 0/9] Enable mshv support for Qemu domains", Praveen K Paladugu (Microsoft): http://www.mail-archive.com/devel@lists.libvirt.org/msg13236.html, plus https://libvirt.org/news.html ("Hyper-V virttype support for Qemu domains") | v4 posted 2025-11-07 |
| S8 | QEMU "[PATCH v2 00/27] Implementing a MSHV (Microsoft Hypervisor) accelerator", Magnus Kulke: https://www.mail-archive.com/qemu-devel@nongnu.org/msg1123811.html | 2025-07 |
| S9 | "[PATCH v2 00/13] mshv: add SEV-SNP support for MSHV root partitions": https://ratatoskr.run/linux-hyperv/2026/08/17391534/t (says mainline still lacks the bare-metal root enablement) | 2026-08 |
| S10 | Xen: https://xenbits.xen.org/gitweb/?p=xen.git, GitHub mirror https://github.com/xen-project/xen (links pinned to `a5c26d0`; local: `~/src/xen`). Files used: `tools/golang/xenlight/`, `tools/libs/light/libxl_{dm,exec,create}.c`, `tools/include/libxl.h`, `tools/include/xen-sys/Linux/privcmd.h`, `SUPPORT.md`, `docs/man/xl.cfg.5.pod.in`, `docs/man/xl.conf.5.pod.in`, `docs/designs/qemu-deprivilege.md` | `a5c26d0`, 2026-11-09, 4.23-unstable |
| S11 | QEMU: https://gitlab.com/qemu-project/qemu, GitHub mirror https://github.com/qemu/qemu (links pinned to `723622b`; local sparse clone: `~/src/qemu`). Files used: `accel/xen/xen-all.c`, `accel/mshv/`, `docs/system/i386/xen.rst`, `docs/system/i386/xenpvh.rst` | `723622b`, 2026-11-09, 11.1.50 |
| S12 | Linux master, single files fetched from https://github.com/torvalds/linux (links pinned to `aebb727`): `drivers/xen/privcmd.c`, `drivers/net/xen-netback/interface.c`, `drivers/block/xen-blkback/xenbus.c` | 2026-11-09 |
| S13 | VEP 82 "Pluggable Virt-Stack Components" (umbrella), PR https://github.com/kubevirt/enhancements/pull/311 (head `82ba9f4`; first read at `2519be5`), with `vep.md` and `virt-stack-coupling-examples.md`. Tracking issue https://github.com/kubevirt/enhancements/issues/82. Closed first draft: PR https://github.com/kubevirt/enhancements/pull/83 | open, `lifecycle/rotten` (bot only), last commit 2026-11-24 |
| S14 | VEP 515 "Virt-Runtime Plugin for Virt-Handler", PR https://github.com/kubevirt/enhancements/pull/516 (head `fb98e8d`; first read at `9f06c6b`) | open, opened 2026-11-09, simplified to one stack per cluster 2026-11-17, ad-hoc meeting proposed for 2026-11-19 |
| S15 | VEP 487 "Pluggable virt-launcher Pod rendering in virt-controller", PR https://github.com/kubevirt/enhancements/pull/488 (head `2a95d81`) | open, opened 2026-10-05, revised 2026-11-23 |
| S16 | VEP 190 "Structured KubeVirt Plugins" (PR #191, merged 2026-04-27; code in kubevirt 1.10: [`pkg/hooks/plugins/v1alpha1/api.proto`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/hooks/plugins/v1alpha1/api.proto)) and `spec.launcherImage`, PR https://github.com/kubevirt/enhancements/pull/436 | plugins shipped in v1.10.0 (2026-11-18); #436 closed as rotten 2026-11-16 |
| S17 | VEP 359 "Public Pod Rendering API", PR https://github.com/kubevirt/enhancements/pull/360 (merged 2026-08-31); code [`pkg/render/render.go:142`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/render/render.go#L142) (`ManifestRenderer`) | code added 2026-10-08 (`b0585b1cb5`, kubevirt PR #19234), shipped in v1.10.0 |
| S18 | VEP 491 "Authenticate virt-launcher command sockets", PR https://github.com/kubevirt/enhancements/pull/493, and VEP 492 "VMI-based launcher discovery", PR https://github.com/kubevirt/enhancements/pull/494 | open, alpha target v1.11 |
| S19 | Prior Xen attempt: kubevirt issue https://github.com/kubevirt/kubevirt/issues/6577 "Kubevirt with type-1 hypervisor (Xen)" (Arm, libvirt-libxl) and https://groups.google.com/g/kubevirt-dev/c/C6cUgzTOsVg | 2021-10-12, auto-closed 2022-03 |
| S20 | Other VMMs: Cloud Hypervisor PoC in KubeVirt, https://github.com/kubevirt/kubevirt/pull/8056 (closed 2023-02-07). Non-KubeVirt stacks: https://github.com/kubeswift-io/kubeswift (active), https://github.com/smartxworks/virtink (dormant) | 2026-11-16 |
| S21 | XCP-ng toolstack: xapi, xenopsd and squeezed, https://github.com/xapi-project/xen-api (local: `~/src/xen-api`), docs https://xapi-project.github.io/ | `660bdb6`, 2026-05-11 |
| S22 | XCP-ng storage manager (SMAPIv1 SR drivers): https://github.com/xapi-project/sm (local: `~/src/sm`). SMAPIv3 IDL: `ocaml/xapi-storage` in S21 | `b4d2d7e`, 2026-08-19 |
| S23 | Xen "L1VH" research (§2.3): Xen code at `a5c26d0` (XSM dummy policy, FLASK macros, dom0less capabilities, `set_target`), Linux privcmd commits `453b8fb68f36`/`1613462be621` + [XSA-482](https://xenbits.xen.org/xsa/advisory-482.html), mshv L1VH commits `f26c9306dff8`/`4bef6b28bab8`; web sources listed in §2.3 and `notes/notes_xen_l1vh.md` | 2026-11-18 |
| S24 | VEP 519 "Split KubeVirt into a VM API and a VM runtime layer", tracking issue https://github.com/kubevirt/enhancements/issues/525 (rthallisey), plus the external [vm-api/vm-api](https://github.com/vm-api/vm-api) project ("Provider-neutral Kubernetes APIs and core controllers for virtual machine lifecycle management", created 2026-10-30) and its [issue #13](https://github.com/vm-api/vm-api/issues/13) | opened 2026-11-17, 10 comments by 2026-11-24, no VEP PR yet |
| S25 | KubeVirt v1.10.0 release: https://github.com/kubevirt/kubevirt/releases/tag/v1.10.0 | released 2026-11-18 |

Working notes with verbatim review quotes, plus VEP snapshots (2026-11-16, and `@<sha>` files for the 2026-11-24 heads):
`notes/notes_vep82.md`, `notes/notes_vep515_family.md`, `notes/notes_impl.md`, `notes/pr311_*.md`, `notes/pr516_*.md`.

The HAL commits landed in S3 between 2025-12 and 2026-03: [`7e87b16f7`](https://github.com/kubevirt/kubevirt/commit/7e87b16f70296df7e3e2a59512fa16878a2ebb04) "Add Hypervisors field to
Kubevirt CR", [`cee1b8c7f`](https://github.com/kubevirt/kubevirt/commit/cee1b8c7f4a6c35cf7de111c502b10f482957c30) "Add ConfigurableHypervisor FG", then the MSHV backend ([kubevirt
PR #16927](https://github.com/kubevirt/kubevirt/pull/16927), merged 2026-03-05).

## 1. What the HAL actually is

From S2 (VEP 97), verbatim:

> In this VEP, the term "Hypervisor" denotes the hardware‑level virtualization engine—such as KVM
> or any component offering similar functionality—that provides CPU, memory, and interrupt
> virtualization beneath the VMM layer (e.g., QEMU).

Scope stated by the VEP: device exposure, libvirt domain XML adjustments, spec validation and
mutation, and runtime adjustments.

Non-goals stated by the VEP:
- multiple hypervisors in the same deployment;
- a per-VMI `hypervisor` field.

Alternatives the VEP considered:
- It evaluated a **plugin model** (out-of-tree backends) and **deferred** it ("we will be better
  positioned to propose a robust plugin-based architecture … in the future"). That plugin model
  is now VEP 82 (§1.2).
- It lists "alternate libvirt transports" as a future enhancement.

What the code does (S3):

- Feature gate `ConfigurableHypervisor`, state Alpha ([`pkg/virt-config/featuregate/active.go:190,383`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/virt-config/featuregate/active.go#L190)).
- `KubeVirt.spec.configuration.hypervisors[].name`, enum `kvm` | `hyperv-direct`
  ([`staging/src/kubevirt.io/api/core/v1/types.go:3423-3434`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/staging/src/kubevirt.io/api/core/v1/types.go#L3423-L3434)).
  The VEP's example (`hypervisor:` with `hypervisorDevice` and `virtType`) differs from the code:
  the field is `hypervisors` with only `name`, and the device and virt type are hard-coded per
  backend.
- Only `hypervisors[0]` is used ([`pkg/virt-config/virt-config.go:552`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/virt-config/virt-config.go#L552)).
- Backends are a `switch hypervisorName` at four seams:

  | Seam | File | Controls |
  |---|---|---|
  | `HypervisorNodeInformation` | [`pkg/hypervisor/hypervisornodeinformation.go`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/hypervisor/hypervisornodeinformation.go) | `/dev/<device>` exposed by the device plugin, libvirt virt type (read by virt-operator for the virt-handler DaemonSet) |
  | `LauncherHypervisorResources` | [`pkg/hypervisor/launcherhypervisorresources.go`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/hypervisor/launcherhypervisorresources.go) | memory overhead of the launcher pod, hypervisor device |
  | `VirtRuntime` | [`pkg/hypervisor/virt-runtime.go`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/hypervisor/virt-runtime.go) | virt-handler housekeeping: vCPU pinning, scheduling, cgroups on QEMU threads |
  | Domain configurator | [`pkg/virt-launcher/virtwrap/converter/converter.go:160`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/virt-launcher/virtwrap/converter/converter.go#L160) | `domain.Spec.Type` in the libvirt XML |

- The libvirt connection is hard-coded to `qemu+unix:///session?socket=…virtqemud-sock`
  ([`cmd/virt-launcher/virt-launcher.go:130`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/cmd/virt-launcher/virt-launcher.go#L130)), and the daemon is `/usr/sbin/virtqemud`
  ([`pkg/virt-launcher/virtwrap/util/libvirt_helper.go:270`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/virt-launcher/virtwrap/util/libvirt_helper.go#L270)).
- The only non-KVM backend, `hyperv-direct` (MSHV), uses the same QEMU and the same libvirt
  driver, `/dev/mshv` instead of `/dev/kvm`, and domain type `hyperv`. The API comment defines
  it as "HyperV with Direct Virtualization support" ([`types.go:3425`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/staging/src/kubevirt.io/api/core/v1/types.go#L3425)).
- [`pkg/hypervisor/kvm`](https://github.com/kubevirt/kubevirt/tree/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/hypervisor/kvm) and [`pkg/hypervisor/mshv`](https://github.com/kubevirt/kubevirt/tree/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/hypervisor/mshv) are near-copies (209/209 lines in
  `hypervisorbackend.go`).
- `grep libxl|virtxend` over S3 finds nothing: there is no Xen code today.
- **Prior art:** the only Xen-in-KubeVirt attempt (S19, 2021, Arm) used libvirt-libxl.
  start/stop/pause/console worked; hotplug and virtio disks didn't. The dom0 model was raised as
  a concern, and the issue was auto-closed. Outside KubeVirt,
  [RunX](https://wiki.xenproject.org/wiki/RunX) is an OCI runtime that starts **containers as Xen
  VMs** ([XCP-ng blog, 2021](https://xcp-ng.org/blog/2021/09/14/runx-next-generation-secured-containers/)).
  It's the Kata-like route, not KubeVirt's VM API.

### 1.1 What `/dev/mshv` (`hyperv-direct`) is

It is **not Windows Server, and no Windows runs on the KubeVirt node.** (On Azure, the
physical host underneath still runs Microsoft's Azure Host OS as root partition, invisible to the
VM.)

- **The hypervisor:** MSHV is the **Microsoft Hypervisor**, the same type-1 hypervisor that sits
  under Hyper-V and Azure ([Hyper-V architecture](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/architecture),
  [TLFS](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/tlfs/tlfs)). It runs directly on the hardware, below an OS.
- **Linux takes the role Windows normally has.**
  - In the bare-metal and nested modes, Linux is the **root partition** (the dom0 role). S6's
    nested-mode diagram labels it "L1 Linux Dom0", above "Azure Host OS" and two MSHV layers.
  - In Direct Virtualization, which is what `hyperv-direct` targets, the Linux VM is **not** the
    root. It is an "L1VH" partition, "very similar to root partition where the mshv_root driver
    can be used to create and manage guest partitions"
    ([`f26c9306dff8`](https://github.com/torvalds/linux/commit/f26c9306dff8), Linux 6.18; the kernel
    logs "Hyper-V: running as L1VH partition").
- **`/dev/mshv`:** the Linux driver `drivers/hv/mshv_root` exposes it, "like dev/kvm: ioctl/fd
  interface to manage guests + resources" (S6). Its "first parts" went upstream in **Linux 6.15**
  (2025, S5, S6): [`drivers/hv/mshv_root_main.c`](https://github.com/torvalds/linux/blob/master/drivers/hv/mshv_root_main.c),
  uAPI [`include/uapi/linux/mshv.h`](https://github.com/torvalds/linux/blob/master/include/uapi/linux/mshv.h).
  Other users: [Cloud Hypervisor on MSHV](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/mshv.md)
  and the [rust-vmm/mshv](https://github.com/rust-vmm/mshv) crates.
- **QEMU:** an `-accel mshv` accelerator, first in **QEMU 10.2**. The
  [ChangeLog](https://wiki.qemu.org/ChangeLog/10.2) describes it as "a new accelerator, MSHV,
  which lets you create VMs from a Hyper-V guest without using nested virtualization" (S6, S8).
- **libvirt:** the QEMU driver maps it to `<domain type='hyperv'>` (S7). It shipped in **libvirt
  v11.10.0** (2025-12-01), "requires Qemu version 10.2.0 or later", and v12.9.0 (2026-11-02)
  enabled vhost-net for MSHV ([libvirt news](https://libvirt.org/news.html)). This is unrelated to libvirt's older `hyperv` driver, which
  drives Windows Hyper-V hosts over WMI ([drvhyperv](https://libvirt.org/drvhyperv.html)).
- **Production use:** Azure's AKS Pod Sandboxing already uses it, with Kata and Cloud Hypervisor
  on Azure Linux (S6).

Deployment modes: S6 (Jan 2026) lists "Baremetal\*, Nested HV\*, or Direct Virtualization",
with "\* Not yet in mainline kernel":

| Mode | What runs where | Mainline Linux? |
|---|---|---|
| Bare metal | MSHV on the hardware, Linux root partition | **no** (out of tree; boot goes through Microsoft's `lxhvloader`, S9) |
| Nested HV | MSHV inside a VM | **no** |
| **Direct Virtualization (L1VH)** | an Azure VM ("L1 Virtual Host") creates **sibling** L2 VMs through the Azure hypervisor, with no nested hypervisor. It avoids the CPU and I/O cost of nested virtualization and supports GPU/NVMe assignment to L2 | **yes**: L1VH detection in Linux 6.18 ([`f26c9306dff8`](https://github.com/torvalds/linux/commit/f26c9306dff8)), integrated scheduler in 7.0 ([`4bef6b28bab8`](https://github.com/torvalds/linux/commit/4bef6b28bab8), [patch thread](http://www.mail-archive.com/linux-hyperv@vger.kernel.org/msg06808.html)). Announced at Ignite in Nov 2025 ([BRK430](https://www.microsoft.com/en-us/research/video/inside-azure-innovations-with-mark-russinovich-microsoft-ignite-2025/)). Mentioned as an "Emerging Technology Preview" in [ACI Sandboxes](https://techcommunity.microsoft.com/blog/azurecompute/aci-sandboxes-a-glimpse-into-the-future-of-agentic-compute/4526576) (June 2026). **Private preview** as of Ignite 2026, with a sign-up form in [Microsoft's 2026-11-16 post](https://techcommunity.microsoft.com/blog/azurecompute/direct-virtualization-a-new-foundation-for-agentic-ai-in-azure/4573925). No public preview or GA date yet |

So **`hyperv-direct` means KubeVirt worker nodes that are Azure VMs with Direct
Virtualization**, so that KubeVirt VMs run there without nested virtualization. This is no longer
just an inference (D10):
- KubeVirt's API comment says "HyperV with Direct Virtualization support".
- QEMU 10.2 describes the accelerator as creating "VMs from a Hyper-V guest without using nested
  virtualization".
- Microsoft's 2026-11-16 post lists "Kubernetes pod sandboxing, via KubeVirt or Kata", and "Red
  Hat OpenShift Virtualization to take advantage of direct virtualization on Azure Red Hat
  OpenShift".

**Why MSHV fits the HAL and Xen doesn't:** QEMU drives MSHV through the same accelerator model as
KVM (S6, slide "QEMU Accelerators": "VMM: maps RAM/MMIO into guest space"):
- QEMU maps guest RAM from its **own process memory**, so the pod memory limit accounts for it.
- QEMU runs each vCPU in **its own thread**, which calls the run-vCPU ioctl.
  - cgroups and pinning on those threads only govern the guest when the L1VH schedules its
    children itself. That is the **integrated scheduler** (Linux 7.0, enabled by the Azure root).
  - Without it, children run on MSHV's core scheduler, and "cgroups, CFS, and cpuset controllers
    can still be used, [but] their effectiveness is unpredictable" (`4bef6b28bab8`).
- QEMU does the device emulation.

Only the ioctl backend changes, which is why KubeVirt needed four small `switch` statements.

Xen has the same type-1 plus Linux dom0 shape. But Xen schedules vCPUs itself, takes guest RAM
from its own heap, and has the domain built by a toolstack (libxl, or xapi on XCP-ng) rather than
by QEMU. That's why option A below has to change much more than the switch statements.

### 1.2 Upcoming: the pluggable virtualization stack (VEP 82, 487, 515)

All three VEPs were written by Harshit Gupta (Microsoft), whose use cases are Cloud Hypervisor,
OpenVMM and MSHV. The main reviewers are from Red Hat: vladikr, jean-edouard, lyarwood,
iholder101, xpivarc, EdDev.

**Status (re-checked 2026-11-24):**
- All three are **open design PRs, none approved**. Latest heads: #311 `82ba9f4` (2026-11-24),
  #516 `fb98e8d` (2026-11-18, no longer marked WIP), #488 `2a95d81` (2026-11-23).
- **Zero code** in kubevirt/kubevirt: no `VirtualizationStackPlugin`, no
  `PluggableVirtualizationStack`, and no implementation PR (searched 2026-11-24).
- **KubeVirt v1.10.0 shipped on 2026-11-18** with the HAL unchanged: `kvm` / `hyperv-direct`,
  `ConfigurableHypervisor` still Alpha. It does ship VEP 190 Structured Plugins (launcher and node
  hooks) and VEP 359 `pkg/render`. The release notes don't use the VEP names: they list the
  "Plugins" feature gate and PR #19234, "Add pkg/render for rendering Pod specs from VM/VMI
  definitions without a running cluster".
- VEP 487 targets alpha in **v1.11**.
- #311's `lifecycle/rotten` label comes from the inactivity bot. The bot closed the PR on
  2026-11-22 ("no activity … for 66 days"). The author reopened it with `/reopen` on 2026-11-24,
  then pushed `82ba9f4`.
- An ad-hoc meeting on VEP 515 was **proposed** for 2026-11-19, 13:30 UTC
  ([kubevirt-dev](https://groups.google.com/g/kubevirt-dev/c/fBuHBwn4zkI), "Nov 19: Ad-Hoc
  Meeting for Plugin Virt-Stack in Virt-Handler"). The thread has no replies, notes or
  recording, so whether it took place and what was decided is unknown.

**What changed between 2026-11-16 and 2026-11-24:**
- **VEP 515 now supports a single virtualization stack per cluster**
  ([#516 commit "Simplify VEP to single virt-stack per cluster"](https://github.com/kubevirt/enhancements/pull/516/commits),
  2026-11-17). Per-VMI stack selection, per-stack availability labels and keeping the default
  libvirt node-labeller alongside a plugin are all gone.
- **VEP 82 now says that with `PluggableVirtualizationStack` enabled, "a custom stack is
  required and there is no default-stack fallback"** (#311 `82ba9f4`). A cluster runs either the
  default libvirt/QEMU stack or one custom stack, never both.
- **Admission is decided: fully pluggable per CRD.** With the feature gate on, virt-operator
  **does not install** KubeVirt's webhooks for VirtualMachineInstance, VirtualMachine,
  VirtualMachine status, VirtualMachineInstanceReplicaSet, VirtualMachinePool and
  VirtualMachineInstancePreset. The cluster admin deploys replacement webhooks or
  ValidatingAdmissionPolicies, and KubeVirt readiness doesn't wait for them.
- **VEP 487:** the renderer plugin must also set `kubevirt.io/memory-overhead-bytes` when the
  `VmiMemoryOverheadReport` feature gate is on.
- **VEP 515 adds two open questions:** a capability-discovery RPC, and plugin-owned **shared
  volumes between the runtime pod and the launcher "for out-of-band management of the running VM
  process"**. That second one is exactly the launcher↔node-agent channel a Xen stack needs.
- `GetInfo` still returns **one** hypervisor device. Both VEPs keep "multiple hypervisor devices
  or device-less runtimes" as an open question.
- `spec.launcherImage` for Structured Plugins (#436) was closed as rotten on 2026-11-16.

**What it would provide (S13, S14, S15):**

| Component | Who provides it | Contract |
|---|---|---|
| `VirtualizationStackPlugin` CRD (`virstackplugin.kubevirt.io/v1alpha1`) | admin registers **the** stack (one per cluster). virt-operator installs the CRD at bootstrap, before the KubeVirt CR | `spec.controller` (CEL or RPC Service), `spec.runtime.socketName` |
| **Controller plugin** (VEP 487) | stack provider: CEL expression or a Deployment plus Service | **input**: the VMI, the **default libvirt/QEMU launcher pod** and a renderer context; **output**: the final launcher pod. RPC `LauncherManifestRenderer{GetPluginInfo, RenderLauncherManifest}`, modes launch / migration-target / provisioning. Core **validates** the result and rejects unauthorized SA, host namespaces, hostPath, privilege, capability, device or security-context escalation. There is no fallback to the default stack |
| **Runtime plugin** (VEP 515) | stack provider: a **privileged DaemonSet**, gRPC on `/var/run/kubevirt/virt-runtime/<socketName>` | `GetInfo` (identity, API versions, **required hypervisor device**), `AdjustVMIResources`, `HandleHousekeepingResources`, `GetNodeLabels`. The plugin finds the launcher through `VMI.Status.ActivePods` and `SO_PEERCRED` on `…/sockets/launcher-sock`. **Launcher and runtime may talk over their own private UNIX socket** ("Launcher and runtime authors agree on the path and protocol") |
| **virt-launcher** (VEP 82, "Design 1": the entire launcher is pluggable) | stack provider: container image | implements the existing **Command and Notify gRPC APIs** (`DomainManager` behind a `CmdServer`), reports `api.Domain` and `DomainStats` through an adapter, and provides console sockets `/run/kubevirt-private/<uid>/{virt-vnc,virt-serial0}`. New: `GetVmmVersion`, guest-agent status in `GetGuestInfo`, and `migrationEndpoints` in `SyncMigrationTarget` (core keeps the TLS proxies). With VEP 491 (S18): **must** implement `CmdAuth` (projected SA token), "no fallback, by design" |
| Admission webhooks | **cluster admin** (decided 2026-11-23) | with the feature gate on, core's VM/VMI/pool/replicaset/preset webhooks are **omitted**, and the admin installs stack-specific webhooks or admission policies |
| Hypervisor device plugin | **core** (virt-handler) | registers the device reported by `GetInfo`. "Every runtime plugin must report a hypervisor device; device-less plugins are not supported" (S14) |

**Key decisions and debates, from the review threads:**
- **libvirt.** The ad-hoc meeting consensus (harshitgupta1337, 2026-10-05, #311) was that
  virt-handler keeps talking to the launcher over Command/Notify, and that libvirt "will remain
  an internal implementation detail for the default launcher". Alternate launchers may skip
  libvirt.
  - Dissent on Design 1 vs Design 2 (keep libvirt as the common layer):
    - jean-edouard (2026-09-21): "the VM lifecycle boundary should remain libvirt. The cost of
      writing a libvirt driver for a new VMM is the correct cost of joining an ecosystem".
    - michalskrivanek (2026-10-16) is in the same camp.
    - andreabolognani (libvirt developer): "Many VMMs have libvirt drivers already".
  - **For Xen, which has a libvirt driver (libxl), both camps are satisfiable.**
- **The v1 API stays libvirt/QEMU-shaped.** lyarwood: "The v1 API is effectively a libvirt
  abstraction". Plugins must interpret fields like `Machine.Type`, `CPU.Model` and `Disk.IO`, or
  reject them.
- **One stack per cluster.** As of 2026-11-17/24, both VEP 82 and VEP 515 support exactly one
  virtualization stack per cluster. With the feature gate on, the custom stack replaces
  libvirt/QEMU everywhere, with no fallback. A **Xen KubeVirt cluster would be Xen-only**, so
  KVM VMs need a separate cluster. Node labels are already prefixed with the stack name "so that
  in the future when multiple plugins on same node/cluster are considered, they don't collide".
  KVM and Xen couldn't share a node anyway: dom0 has no `/dev/kvm`, D15.
- **Out-of-tree ownership.** Alternate stacks live in "additional repositories" and self-certify
  with a conformance suite (as with CSI sanity). Upstream e2e only runs libvirt/QEMU. Alpha
  requires "a second virtualization stack plugin, such as Cloud Hypervisor" to be implemented.
- **Already merged and usable today:**
  - VEP 190 Structured Plugins (S16): launcher hooks `GuestDefinition`, which mutates the full
    libvirt DomainSpec, `PreBoot` and `PreMigrationSource`, plus node hooks such as
    PreVMStart and OnVMStop. They are libvirt-defined, so they **can't swap the VMM**. They
    shipped in v1.10.0. The `spec.launcherImage` proposal (#436) was closed as rotten.
  - VEP 359 `pkg/render` (S17): `ManifestRenderer` is "the primary extension point" where VEP
    487 will attach.

**Gaps that matter for Xen** (none of the threads discuss Xen; it appears once in #311's
motivation text). These are worth raising in review:
1. **Multiple devices.** A Xen device model needs `/dev/xen/{privcmd,hypercall,evtchn,gntdev,gntalloc}`,
   plus xenstore while it starts. Xen's libraries open these nodes themselves
   (`tools/libs/{call,foreignmemory,evtchn,gnttab}/linux.c`). `GetInfo` returns one device. It's still an open question in #311 (`82ba9f4`): "Should
   `GetInfo` eventually support multiple hypervisor devices or device-less runtimes?"
2. **Guest RAM and vCPUs outside the pod.** Both VEPs assume the VMM process holds the VM's
   resources. Xen needs **extended resources** (`xen.org/memory`) published by the runtime and
   requested by the controller plugin. Will core's pod validation (S15) accept new extended
   resources and drop the pod memory sizing? The new `kubevirt.io/memory-overhead-bytes`
   annotation (#488, 2026-11-23) lets a renderer report stack-specific overhead, but it still
   assumes the guest RAM lives in the pod.
3. **A domain outlives the launcher process.** Neither VEP has a runtime RPC for cleaning up
   orphaned VMs, or for lifecycle actions owned by the node agent. A private launcher↔runtime
   socket covers creation. VEP 515's new open question on runtime↔launcher shared volumes "for
   out-of-band management of the running VM process" is the place to make it official. Cleanup
   when a pod dies still needs either a node hook (VEP 190 `OnVMStop` / `PostVMStop`) or the
   runtime's own reconcile loop.
4. **Privilege boundary.** Pod validation forbids "device … escalation". A Xen launcher pod
   should **not** keep unrestricted `/dev/xen/privcmd` (§2.1).
   - The design fits well if the runtime DaemonSet owns privcmd and xenstore and the launcher
     gets nothing (PVH, stubdomain DM).
   - It's harder if a QEMU device model runs in the pod. Xen's libraries have no API to accept
     a pre-restricted fd, so QEMU opens the device nodes itself and restricts them after
     startup. `dm_restrict` then relies on QEMU switching to another uid and chrooting, so it
     can't reopen them (§2.1, D12).
   - The VEPs should say which of these patterns is supported.
5. **Migration.** The `migrationEndpoints` model (UNIX sockets, core TLS proxy) fits libxl's
   single migration stream (`libxl_domain_suspend` → `libxl_domain_create_restore`). But the
   stream comes from the **node agent**, not the launcher, so the endpoint path must be allowed
   to live outside the launcher filesystem.
6. **Admission per stack.** Since core's VM/VMI webhooks are omitted in custom-stack mode, a
   Xen stack must ship **its own VM/VMI admission**: defaults, validation, and rejecting
   QEMU-only fields. That's a sizeable deliverable, and also a chance to validate Xen-specific
   fields properly.


### 1.3 New (2026-11-17): VEP 519, "Split KubeVirt into a VM API and a VM runtime layer"

[Issue #525](https://github.com/kubevirt/enhancements/issues/525), opened by rthallisey
(Red Hat), argues: "If Kubernetes is the kernel, the KubeVirt API can be its libvirt. One stable
VM API. Many runtimes underneath." There is no VEP document yet, just a tracker with no feature
gate or release targets. The discussion so far (S24, notes in
[`notes/issue525_comments_2026-11-24.txt`](notes/issue525_comments_2026-11-24.txt)):

- **vladikr** wants to scope it to making KubeVirt's *own* VM API more VMM-agnostic, building on
  VEP 97/82, "rather than external API efforts".
- **harshitgupta1337** says the v1 API has been enough for Cloud Hypervisor, OpenVMM and MSHV
  (only `vmbus` transport is missing). He distinguishes "runtime = virtualization stack, VM still
  in a pod" from "runtime external to Kubernetes (EC2, vSphere)", where KubeVirt would only be a
  management layer.
- **andreabolognani** (libvirt maintainer) still argues that multi-hypervisor support belongs in
  libvirt.
- **fabiand** and **aruneshpa** point to the external
  **[vm-api](https://github.com/vm-api/vm-api)** project, a provider-neutral VM API whose roadmap
  lists vSphere, KubeVirt and cloud providers. tiraboschi questions its overlap with KubeVirt in
  [vm-api#13](https://github.com/vm-api/vm-api/issues/13).

**Why it matters for Vates:**
- If VEP 519 goes the "runtime external to Kubernetes" way, KubeVirt's VM API could front an
  **XCP-ng pool through XO**. That is option C, or B, with the KubeVirt API on top instead of an
  XO-specific CRD (Q2, Q11).
- If it stays "runtime = virt-stack in a pod", it reinforces A′.
- In both cases the outcome decides whether KubeVirt's API stays the integration point. Worth
  following, and possibly contributing an XCP-ng/XO use case.

## 2. Options

### Option A: native `xen` HAL backend (in-tree, Xen nodes, kubelet in dom0)

The Kubernetes node is a Linux dom0 on upstream Xen. With today's in-tree HAL, the virt-launcher
pod would run the libvirt **libxl driver (`virtxend`)** instead of `virtqemud`. **Since VEP 82,
this in-tree variant is only worth doing as a throw-away PoC fork.** The upstream path is A′
(§2.2), which keeps the same technical content.

Work, in order:

1. API: add `XenHypervisorName = "xen"` (enum and constant).
2. `pkg/hypervisor/xen/`:
   - backend: devices under `/dev/xen/*`, virt type `xen`, memory overhead;
   - `VirtRuntime`: Xen vCPUs aren't dom0 threads, so the cgroup and `sched_setaffinity`
     housekeeping doesn't apply and needs `xl vcpu-pin` or cpupools.
3. Launcher: make the libvirt daemon and URI depend on the backend (`virtxend`, `xen:///system`).
   Add `virtxend`, libxl and xen-tools to the launcher image.
4. Converter: add a `xen` configurator, and gate per backend the QEMU-only compute configurators
   (`qemu:commandline`, memfd backing, iothreads, IOMMUFD, SEV/TDX…). The domain XML has to
   target libxl (HVM/PVH, PV drivers).
5. Device plugin: `PermanentHostDevicePlugins` takes one hypervisor device today (plus `tun`
   and `vhost-net`, [`device_controller.go:111`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/virt-handler/device-manager/device_controller.go#L111)).
   Xen needs `/dev/xen/{privcmd,hypercall,evtchn,gntdev,gntalloc}` plus xenstore.
6. **Memory accounting (the main blocker):** guest RAM comes from the Xen heap, not from dom0.
   The pod memory limit and the node's allocatable memory are meaningless. Needed: an extended
   resource (for example `xen.org/memory`) published from `xl info free_memory`, and the
   template service has to request it.
7. Network: see §2.1, "Network".
8. Storage: see §2.1, "Storage".
9. Migration: libvirt libxl migrates, but [`pkg/virt-handler/migration-source.go`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/virt-handler/migration-source.go) / [`migration-target.go`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/virt-handler/migration-target.go) and the
   migration proxy are QEMU-specific. Leave it to a later phase.
10. Node labeller: it is KVM-caps based ([`pkg/virt-handler/node-labeller/kvm-caps-info-plugin_amd64.go`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/virt-handler/node-labeller/kvm-caps-info-plugin_amd64.go)).
    Add a Xen equivalent.

**XCP-ng caveat:** XCP-ng dom0 is owned by xapi, xenopsd and squeezed. A second toolstack
(libxl through virtxend) would conflict with them over domains, xenstore and memory. Option A
targets **upstream Xen with a regular Linux dom0**, not XCP-ng as shipped.

### 2.1 Technical ground truth: vanilla Xen (hypercalls, libxl, xl)

Checked against Xen `staging` (S10, 4.23-unstable), QEMU master (S11, 11.1.50) and Linux master
(S12). This applies to **both** A and A′.

#### How a Xen domain comes to life, and why that differs from KVM/MSHV

| Layer | KVM / MSHV (what KubeVirt assumes) | Xen |
|---|---|---|
| Creates the VM | QEMU, via `/dev/kvm` or `/dev/mshv` ioctls | the **toolstack** ([choice of toolstacks](https://wiki.xenproject.org/wiki/Choice_of_Toolstacks): libxl, or xenopsd on XCP-ng) through `domctl` hypercalls on `/dev/xen/privcmd`, plus libxenguest to build memory and load the kernel or firmware |
| Runs vCPUs | QEMU threads (`vcpu_run`) inside the pod's cgroup | **Xen's scheduler** ([credit2](https://wiki.xenproject.org/wiki/Xen_Project_Schedulers)) on all pCPUs. QEMU's Xen accelerator has no vCPU threads: `ops->create_vcpu_thread = dummy_start_vcpu_thread` ([`accel/xen/xen-all.c:157`](https://github.com/qemu/qemu/blob/723622bedb0b423de7d1c61ebbe6e7a71934949c/accel/xen/xen-all.c#L157)) |
| Guest RAM | QEMU's own process memory, counted in the pod | the **Xen heap**, outside dom0, so kubelet and cgroups can't see it |
| Device emulation | QEMU | QEMU as a *device model* that **attaches** to an existing domid (`-xen-domid N -xen-attach`, S11 [`docs/system/i386/xenpvh.rst`](https://github.com/qemu/qemu/blob/723622bedb0b423de7d1c61ebbe6e7a71934949c/docs/system/i386/xenpvh.rst)). It is optional: [PVH](https://wiki.xenproject.org/wiki/Linux_PVH) guests can run with **no QEMU at all**, using kernel backends only ([virtualization spectrum](https://wiki.xenproject.org/wiki/Understanding_the_Virtualization_Spectrum)) |
| Paravirtual I/O | virtio in QEMU | netback and blkback in the dom0 kernel ([PV drivers](https://wiki.xenproject.org/wiki/PV_Drivers)), or qdisk in QEMU ([qemu-backends](https://xenbits.xen.org/docs/unstable/misc/qemu-backends.txt)), wired through **[xenstore](https://wiki.xenproject.org/wiki/XenStore)** (one per host) and event channels |
| Lifetime | domain = QEMU process; it dies with the pod | a domain is **not a process**. It outlives its creator, so something must watch it and destroy it |

#### Ways to drive vanilla Xen

| Level | What it is | Pros | Cons | Verdict |
|---|---|---|---|---|
| **A1** libvirt libxl driver ([`drvxen`](https://libvirt.org/drvxen.html), [`virtxend`](https://libvirt.org/manpages/virtxend.html)) | libvirt over libxl | keeps libvirt XML, events and migration. Satisfies the "libvirt is the abstraction" camp (§1.2). libvirt is a **multi-domain host daemon**, so a **node-level** `virtxend` in the runtime DaemonSet is how libvirt is meant to be used | libvirt's libxl driver covers less than its QEMU driver (D4). A libvirt socket means control over **all** domains, so the agent must proxy and authorize per pod | good inside the node agent |
| **A2** [`xl`](https://xenbits.xen.org/docs/unstable/man/xl.1.html) CLI ([`xl.cfg`](https://xenbits.xen.org/docs/unstable/man/xl.cfg.5.html)) | `xl create /run/vm.cfg`, `xl destroy`… | fastest PoC: generate an `xl.cfg` from the VMI | it parses text, `xl create` forks a monitor daemon, and error and event handling is poor | **PoC only** |
| **A3** libxl through the Go bindings [`tools/golang/xenlight`](https://github.com/xen-project/xen/tree/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/tools/golang/xenlight) | Go calling libxl via cgo | no libvirt; native Go like KubeVirt; has `DomainCreateNew`, `DomainDestroy`, `DomainShutdown`, `DomainPause`, `DeviceNicAdd`, `DevicePciAdd`, cpupool APIs, `GetFreeMemory`, `GetPhysinfo` | **Experimental** (S10 [`SUPPORT.md:253`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/SUPPORT.md#L253); the package [README](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/tools/golang/xenlight/README.md#L8) says "only a subset of libxl's API is implemented"). No disk hotplug, save/restore or migration bindings, so we'd have to add them in xen.git | the serious non-libvirt path |
| **A4** raw hypercalls (`privcmd` ioctls, libxenctrl/libxenguest) | our own domain builder | none worth the cost | it reimplements libxl: domain build, xenstore layout, backends, hotplug, PV protocol negotiation. xenopsd does exactly this in OCaml (Option A″) | **reject** |

Vates/XCP-ng has announced work on a **new low-level toolstack in Rust**: "It aims to replace libxl
and be used in XCP-ng (among others)". The same post announces a pure-Rust xenstore
implementation, still "in its early stages"
([XCP-ng blog, 2024-11](https://xcp-ng.org/blog/2024/11/26/making-rust-a-first-class-citizen-for-xen/)).
If that lands, it's a natural A3 replacement for a Xen runtime plugin (Q9).

#### Cross-cutting problems, with what the code says

- **Privilege (the main design constraint).** Creating domains needs **unrestricted**
  `/dev/xen/privcmd`. That fd can issue any domctl and map **any** domain's memory, so it is
  host-root on the node, other tenants' VMs included.
  - `IOCTL_PRIVCMD_RESTRICT` exists, but only restricts an fd to *one* existing domid (S12
    [`drivers/xen/privcmd.c:85`](https://github.com/torvalds/linux/blob/aebb7274476403040d582c61478df8f4a7bf9cd3/drivers/xen/privcmd.c#L85), "DOMID_INVALID implies no restriction"). That works for QEMU, not
    for the toolstack.
  - libxl's `dm_restrict=1` and `device_model_user` use it to deprivilege QEMU
    ([qemu-deprivilege](https://xenbits.xen.org/docs/unstable/features/qemu-deprivilege.html),
    [Xen 4.12 notes](https://xenproject.org/blog/whats-new-in-xen-4-12/)). Status: "Tech
    Preview, with limited support" (S10 [`SUPPORT.md:774`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/SUPPORT.md#L774)). "Each domain MUST have a SEPARATE
    username" ([xl.cfg(5)](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/docs/man/xl.cfg.5.pod.in#L1450)).
  - What `dm_restrict` does: QEMU starts with enough privilege to open the Xen devices, restricts
    the fds (`-xen-domid-restrict`), switches to the per-domain uid (`-runas`) and chroots
    (`-chroot`), so a compromised QEMU can't reopen `/dev/xen/privcmd`
    ([`qemu-deprivilege.md:20-73`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/docs/designs/qemu-deprivilege.md#L20-L73)).
  - → Do **not** put libxl inside the launcher pod. Split it:
    - a **privileged node agent** owns libxl and xenstore, and creates and destroys domains.
      **That is exactly VEP 515's privileged runtime DaemonSet**;
    - the **launcher pod** only runs the restricted QEMU device model for its own domid, plus
      the KubeVirt launcher logic.

    That's the same split as xenopsd (dom0 daemon) and qemu-dm (per VM).
  - Alternatively, Linux **[device-model stubdomains](https://wiki.xenproject.org/wiki/Device_Model_Stub_Domains)** ("Supported, with caveats", S10
    [`SUPPORT.md:259`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/SUPPORT.md#L259)) take QEMU out of dom0 entirely. The pod then holds no VM process at all.
    [Driver domains](https://wiki.xenproject.org/wiki/Driver_Domain) do the same for netback and
    blkback, and [XSM/FLASK](https://wiki.xenproject.org/wiki/Xen_Security_Modules_:_XSM-FLASK)
    can confine the agent itself (Q7).
- **Memory.** Configure dom0 with a fixed `dom0_mem=` ([Xen command line](https://xenbits.xen.org/docs/unstable/misc/xen-command-line.html)) and `autoballoon="off"` ([xl.conf(5)](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/docs/man/xl.conf.5.pod.in#L58)), so
  kubelet's view (dom0 `/proc/meminfo`) stays stable.
  - Guest RAM comes from Xen's free memory (`GetFreeMemory`, `GetPhysinfo`). A device plugin
    publishes it as an extended resource (`xen.org/memory`, in MiB units).
  - The VMI's memory request maps to that resource. The pod's own memory request covers only the
    launcher and QEMU overhead.
  - Use libxl's memory **claims** (`claim_mode`) to avoid races between the scheduler and the
    actual allocation.
- **CPU.** kubelet sees dom0's vCPUs (`dom0_max_vcpus`) as the node's CPUs, but guest vCPUs run
  on Xen's scheduler over **all** pCPUs and compete with dom0.
  - For dedicated CPUs: one **[cpupool](https://wiki.xenproject.org/wiki/Cpupools_Howto)** per tenant class, or `vcpu-pin` (the Go bindings already
    have `Cpupool*`).
  - Publish guest CPU capacity as an extended resource too. The kubelet CPU manager doesn't
    apply.
  - Housekeeping (cgroups, `sched_setaffinity` on QEMU threads) becomes a no-op or cpupool
    moves.
- **Network.** Two paths:
  1. **Keep KubeVirt's pod networking:** QEMU in the pod provides an emulated or virtio NIC on a
     tap device in the pod netns, exactly as KubeVirt does today with KVM. The `xenpvh` machine
     (S11) supports virtio-pci, and HVM can use virtio-net or e1000. It's slower than netback,
     but the existing bridge, masquerade and passt bindings keep working.
  2. **netback (fast PV path):** the `vifD.N` netdev is created by `alloc_netdev_mq` and
     `register_netdev` in dom0's **initial** netns (S12 [`drivers/net/xen-netback/interface.c:498,547`](https://github.com/torvalds/linux/blob/aebb7274476403040d582c61478df8f4a7bf9cd3/drivers/net/xen-netback/interface.c#L498-L547)).
     It does **not** set `netns_immutable` (formerly `NETIF_F_NETNS_LOCAL`; nothing in
     `drivers/net/xen-netback/` mentions netns), so a vif hotplug script can likely
     `ip link set vifD.N netns <pod>` and hand it to KubeVirt's binding (D11). See
     [Xen Networking](https://wiki.xenproject.org/wiki/Xen_Networking) for the vif/bridge model.
- **Storage.**
  - **blkback** opens the disk by **major:minor** written to xenstore `physical-device`
    (`bdev_file_open_by_dev`, S12 [`drivers/block/xen-blkback/xenbus.c:512,730`](https://github.com/torvalds/linux/blob/aebb7274476403040d582c61478df8f4a7bf9cd3/drivers/block/xen-blkback/xenbus.c#L512)). So
    **block-mode PVCs** (device nodes) work no matter which mount namespace they're in.
  - **Filesystem PVCs** (`disk.img`) need either a loop device (the `block` hotplug script,
    [block-scripts](https://xenbits.xen.org/docs/unstable/misc/block-scripts.txt)) or
    the **qdisk** backend, where QEMU in the pod opens the file.
- **xenstore.** There's one per host, and dom0 connections are privileged. Only the node agent
  should talk to it. A `dm_restrict` QEMU (`-xen-domid-restrict`) closes **all** its xenstore
  fds after startup, and restricts its `privcmd` and `evtchn` fds to its own domid
  (`IOCTL_PRIVCMD_RESTRICT`, `IOCTL_EVTCHN_RESTRICT_DOMID`, S10
  [`docs/designs/qemu-deprivilege.md:38-49`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/docs/designs/qemu-deprivilege.md#L38-L49)). So the launcher pod needs the xenstore socket only
  while QEMU starts up.
- **Lifecycle and cleanup.** A domain outlives the launcher pod.
  - The node agent watches domain-death events through libxl and acts as the domain's "parent",
    the job xl's monitor daemon or xenopsd does today.
  - It names domains `<ns>_<vmi>_<uid>` and reconciles: if no pod exists, destroy the domain.
  - KubeVirt's `virt-launcher-monitor` "kill QEMU when the pod dies" no longer guarantees the VM
    is gone.
- **Migration.** libxl streams a domain over an fd: `libxl_domain_suspend` on the source and
  `libxl_domain_create_restore` on the destination ([`tools/include/libxl.h:1919,1834`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/tools/include/libxl.h#L1919)).
  `xl migrate` pipes that over ssh ([Migration](https://wiki.xenproject.org/wiki/Migration)). KubeVirt's migration proxy would carry that stream instead
  of QEMU's. None of it is in the Go bindings yet.
- **Node OS.** Any distro with a Xen dom0 kernel and xen-tools (Debian `xen-system-amd64`, Fedora,
  openSUSE, Alpine) plus kubelet or k3s in dom0. Not XCP-ng (xapi conflict, see above).

#### Side note: the reverse direction (Xen guests on KubeVirt/KVM)

QEMU (since **8.0**, [ChangeLog/8.0](https://wiki.qemu.org/ChangeLog/8.0); [docs](https://www.qemu.org/docs/master/system/i386/xen.html)) can **emulate Xen on KVM** (`-accel kvm,xen-version=0x40011,kernel-irqchip=split`, S11
[`docs/system/i386/xen.rst`](https://github.com/qemu/qemu/blob/723622bedb0b423de7d1c61ebbe6e7a71934949c/docs/system/i386/xen.rst)). It intercepts hypercalls and event channels, and provides xenstore
and the Xen PV block and net backends inside QEMU (ChangeLog/8.0: "Add support for Xen guests
under KVM with Linux v5.12+"). That would let guests built for Xen, such as VMs exported from
XCP-ng with Xen PV drivers and no virtio, boot on **unmodified KubeVirt nodes**, which could
help migrations from XCP-ng to KubeVirt. David Woodhouse's talk
[Virtual Xen (Kernel Recipes 2025)](https://kernel-recipes.org/en/2025/schedule/virtual-xen-using-linux-kvm-to-host-xen-guests-without-them-noticing/)
describes how complete it is.

KubeVirt doesn't expose it today; it would need a `xen-version` knob, still on the KVM backend.
It could even be prototyped **without core changes** through a VEP 190 `GuestDefinition` launcher
hook that adds the libvirt `<xen>` or `qemu:commandline` bits (D14).

### 2.2 Option A′ (recommended for Xen): a Xen virt-stack plugin on VEP 82/487/515

Map §2.1 onto the three plugin components (§1.2). Everything lives out-of-tree, for example in
`vatesfr/kubevirt-xen`.

```mermaid
flowchart LR
  subgraph CP[Control plane]
    VC[virt-controller] -->|RenderLauncherManifest| XC[xen controller plugin<br/>CEL or Service]
  end
  subgraph N[Xen node: Linux dom0 + kubelet]
    VH[virt-handler] -->|GetInfo / GetNodeLabels /<br/>AdjustVMIResources / Housekeeping| XR[xen-runtime DaemonSet<br/>privileged: libxl or virtxend,<br/>xenstore, privcmd]
    VH <-->|Command + Notify + CmdAuth| XL[xen virt-launcher pod<br/>DomainManager adapter,<br/>restricted QEMU DM or none]
    XL <-->|private UNIX socket:<br/>create / destroy / pause / migrate| XR
    XR -->|domctl / libxl| XEN[(Xen hypervisor)]
  end
```

| Component | Xen implementation |
|---|---|
| **Controller plugin** (VEP 487) | Takes the default pod and swaps the image for the `xen-virt-launcher`. Replaces the memory request and limit with **launcher plus QEMU overhead only**, and adds `xen.org/memory: <guest RAM>` (plus optional `xen.org/pcpu`). Drops `libvirt-runtime` volumes, adds the private runtime socket mount and a node selector on the Xen node labels (prefixed with the stack name). Sets `kubevirt.io/memory-overhead-bytes` when `VmiMemoryOverheadReport` is on. Xen devices in the pod: none for PVH or a stubdomain DM; for an in-pod QEMU DM, `/dev/xen/{privcmd,hypercall,evtchn,gntdev}`, which QEMU restricts itself after startup (Gap 4, D12) |
| **Runtime plugin** (VEP 515) | The **node agent** from §2.1, deployed as a privileged DaemonSet with host PID. It owns libxl (**A3**, Go `xenlight`, extended upstream) **or** a node-level `virtxend` (**A1**) **or** `xl` (**A2**, PoC). `GetInfo` returns `xen/privcmd` (D16). `GetNodeLabels` returns Xen version, HVM/PVH support, IOMMU and free memory. `AdjustVMIResources` handles memory claims and cpupool placement. `HandleHousekeepingResources` handles vCPU pinning and cpupools. It also serves `xen.org/memory` as an extended-resource device plugin. It reconciles orphaned domains (domain has no pod → destroy) and runs the netback vif → pod netns hotplug and the blkback `physical-device` plumbing |
| **xen virt-launcher** | Implements Cmd, Notify, `CmdAuth` and `DomainManager` (`SyncVMI`, `KillVMI`, `PauseVMI`, migrations…) by converting the VMI into a libxl `DomainConfig` (or libvirt-libxl XML) and calling the runtime over the private socket. Runs a `dm_restrict` QEMU (HVM) for its domid, or nothing (PVH, stubdomain). Adapts Xen domain state to `api.Domain` and `DomainStats` (from `libxl_domain_info` and xenstat). Bridges xenconsoled's pty to `virt-serial0` and QEMU VNC to `virt-vnc`. Returns `migrationEndpoints` |
| **Admission** | Rejects VMI fields with no Xen meaning (QEMU machine types, `Disk.IO` modes, `qemu:` features, iothreads, KVM-only Hyper-V enlightenments, TDX/SEV), shipped as the stack's **own VM/VMI admission webhooks or policies**, which VEP 82 (`82ba9f4`) now requires in custom-stack mode |
| **Node OS** | Upstream Xen, a Debian/Fedora dom0 with fixed `dom0_mem` and `autoballoon=off`, kubelet/k3s. A **dedicated KubeVirt cluster**: VEP 82/515 now allow one stack per cluster, and dom0 has no `/dev/kvm` anyway |

**"With or without libvirt" becomes an internal choice of our runtime and launcher:**

- **With libvirt (A1):** less code. libvirt XML and migration already exist, and it satisfies
  reviewers who want libvirt as the lifecycle boundary. Downsides: libxl driver coverage (D4),
  a libvirt daemon in the node agent, and a per-pod authorization proxy.
- **Without libvirt (A3):** Go-native and full libxl features, but more code. We must add Go
  bindings upstream for disk hotplug and migration (`libxl_domain_suspend` /
  `libxl_domain_create_restore`).
- **Suggested route:** A2 for the PoC, then A3, keeping A1 as a fallback if review pressure
  requires libvirt.

**Effort:** months. Most of it is ours (out-of-tree), plus upstream contributions to VEP 82/515
(the gaps in §1.2) and to xen.git (the Go bindings). It depends on VEP 487 and 515 landing:
alpha target v1.11, no code yet.

### 2.3 A Xen equivalent of L1VH ("fake nested")? Option D: KubeVirt nodes as XCP-ng VMs

**The idea.** MSHV's Direct Virtualization (§1.1) lets an Azure VM (L1VH) use `/dev/mshv` to
create **sibling** partitions. They look nested to the L1 Linux (QEMU runs in the L1 and serves
their devices), but the hypervisor runs them as first-level VMs, with no nested-virtualization
cost.

The Xen equivalent would let a **domU, for example a KubeVirt node VM running on XCP-ng**,
create real first-level domains. That would be the most natural way to run KubeVirt on an
XCP-ng pool: Kubernetes nodes are ordinary XCP-ng VMs, and KubeVirt VMs are their siblings,
not nested guests.

Research done on 2026-11-18, in code (S10 at `a5c26d0`, Linux) and on the web. Notes are in
[`notes/notes_xen_l1vh.md`](notes/notes_xen_l1vh.md).

**Reference point (Microsoft).**
- Linux [`f26c9306dff8`](https://github.com/torvalds/linux/commit/f26c9306dff8) (authored
  2025-09-02, merged for 6.18), "mshv: Add support for a new parent partition configuration": an
  L1VH partition is "very similar to root partition where the mshv_root driver can be used to
  create and manage guest partitions".
- [`4bef6b28bab8`](https://github.com/torvalds/linux/commit/4bef6b28bab8) (2026-02-18, Linux
  7.0), "mshv: Add support for integrated scheduler": the L1VH "can create child partitions from
  its own resources. These child partitions are effectively siblings, scheduled by the
  hypervisor's core scheduler". The integrated scheduler, "controlled by the root partition",
  then lets the L1VH schedule "its own vCPUs and those of its guests across its 'physical'
  cores".
- So the hypervisor itself ties each child to its L1VH parent, for resources and for CPU
  scheduling. That's exactly what Xen lacks below.

**What Xen has today (verified in code):**

| Building block | Status in Xen / Linux | L1VH role |
|---|---|---|
| **Who may create domains**, default XSM (no FLASK) | every generic domctl, `createdomain` included, falls to `XSM_PRIV`, i.e. `is_control_domain()` = `d->is_privileged` (the few exceptions, such as `getdomaininfo`, the passthrough mappings and `set_target`, have their own hooks) ([`xsm/dummy.h:149-172`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/xen/include/xsm/dummy.h#L149-L172), [`sched.h:1182`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/xen/include/xen/sched.h#L1182)). There is **no public `XEN_DOMCTL_CDF_privileged`** ([`public/domctl.h:49-73`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/xen/include/public/domctl.h#L49-L73)), so a runtime-created domU can't become a control domain | ❌ without FLASK |
| **Several control domains** | boot-time only: dom0less `capabilities` CONTROL/HARDWARE/XENSTORE ([`public/bootfdt.h:12-29`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/xen/include/public/bootfdt.h#L12-L29), [`dom0less-bindings.c:36-62`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/xen/common/device-tree/dom0less-bindings.c#L36-L62)). Commits [`df68a4cb7e`](https://github.com/xen-project/xen/commit/df68a4cb7e) "xen/arm: Add capabilities to dom0less" ("Multiple control domains are possible") and [`b959f3b820`](https://github.com/xen-project/xen/commit/b959f3b820) "introduce hardware domain create flag", both 2025-04-18, Xen 4.21. **Arm/device-tree only.** x86 [Hyperlaunch](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/docs/designs/launch/hyperlaunch.rst) is still design plus RFC series (e.g. [RFC 00/38 domain builder, Apr 2025](https://www.mail-archive.com/xen-devel@lists.xenproject.org/msg189568.html)) | a full control domain is all-powerful, not a scoped L1VH |
| **Scoped creation by a domU**, FLASK | yes, **by type**: the `create_domain(priv, target)` and `manage_domain(priv, target)` macros ([`tools/flask/policy/modules/xen.if:64-165`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/tools/flask/policy/modules/xen.if#L64-L165)) can be granted to any type. Example: `create_domain(l1vh_node1_t, l2_node1_t)`. Shipped policies only grant them to `dom0_t` ([`domU.te:9-23`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/tools/flask/policy/modules/domU.te#L9-L23)) | ✅ possible, but needs **one type pair per L1** and a custom policy |
| **Per-instance ownership** | only `d->target` ([`sched.h:551-552`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/xen/include/xen/sched.h#L551-L552)): **one** target per domain, set by the control domain through `XEN_DOMCTL_set_target`, HVM only ([`domctl.c:494-514`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/xen/common/domctl.c#L494-L514)), checked by `XSM_DM_PRIV` ([`dummy.h:84-96`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/xen/include/xsm/dummy.h#L84-L96)). This exists for stubdom device models. `d->parent` is for VM forks only | ❌ no one-to-many parent→children, no "domains I created" |
| **Resource delegation** | children's memory comes from the **global heap** (parent can only set `max_pages` and claims); cpupools are global sysctls; no domain groups or nested accounting. Closest approximation: dom0 puts an L1 and its children in one cpupool, the counterpart of MSHV's integrated scheduler | ❌ (L1VH carves L2 out of L1's own resources) |
| **Device model in a domU** | yes: [stub domains](https://wiki.xenproject.org/wiki/Device_Model_Stub_Domains). Linux privcmd in a domU is now **locked to its xenstore `target`** ([`453b8fb68f36`](https://github.com/torvalds/linux/commit/453b8fb68f36), "xen/privcmd: restrict usage in unprivileged domU", committed 2026-03-20, Linux 7.0). It fixes [XSA-482 / CVE-2026-31788](https://xenbits.xen.org/xsa/advisory-482.html), "Linux privcmd driver can circumvent kernel lockdown", "discovered by Teddy Astie of Vates". The opt-out `privcmd.unrestricted=1` ([`1613462be621`](https://github.com/torvalds/linux/commit/1613462be621)) is ignored when the kernel is locked down (e.g. by secure boot) | ✅ for **one** child per DM domain; an L1 serving many children needs `unrestricted` plus FLASK |
| **Backends in a domU** | yes: [driver domains](https://wiki.xenproject.org/wiki/Driver_Domain) run netback/blkback for other guests | ✅ the L1 node can serve its children's NICs and disks, so KubeVirt pod networking and PVCs can stay in the node |
| **xenstore** | xenstored no longer assumes dom0 (`priv_domid`/`store_domid`, commits `9947e2ad88` and `c67def341a` of 2025-08, `31778404a1` of 2025-11), but introducing domains and setting their permissions still needs a privileged client | ⚠️ needs a broker or scoped xenstore permissions |
| **Real nesting** (the slow alternative) | [SUPPORT.md:845-865](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/SUPPORT.md#L845-L865): x86 Nested PV **Tech Preview**, Nested HVM **Experimental** | the path L1VH avoids |

**Prior art for "Xen VMs without hardware nesting":**
- **Toolstack-level delegation:** the [Qubes Admin API](https://doc.qubes-os.org/en/latest/developer/services/admin-api.html)
  lets a non-dom0 qube call `admin.vm.Create.*` when policy allows it. Created VMs get a
  `created-by-<caller>` tag that policy can match on. That's per-instance ownership, enforced by
  qubesd in dom0, not by Xen.
- **Dom0 disaggregation research:** DomB ([VEE 2008](https://www.cl.cam.ac.uk/research/srg/netos/papers/2008-murray2008improving.pdf)),
  Xoar ([SOSP 2011](https://dl.acm.org/doi/10.1145/2043556.2043575)), De Graaf's
  [2014 hardware/builder domain split](https://lists.xenproject.org/archives/html/xen-devel/2014-03/msg00314.html),
  and the [unmerged 2025 XSM split series](https://www.mail-archive.com/xen-devel@lists.xenproject.org/msg193255.html)
  (Andryuk/AMD, with Stabellini: "If a user wants to have Dom0 "super powers", they can create an
  optional Control Domain").
- **[Edera](https://docs.edera.dev/technical-overview/architecture/overview/)**
  ([edera-dev/xen](https://github.com/edera-dev/xen), [krata](https://github.com/edera-dev/krata),
  [paper](https://arxiv.org/abs/2501.04580)): a Xen-based Kubernetes pod-isolation runtime whose
  design "avoids the need for nested virtualization, making Edera compatible with nearly all cloud
  instance types". It does that by booting its **own Xen as L1 inside the cloud VM** and running
  zones "through paravirtualization, while falling back to hardware virtualization when
  available" (Xen "Nested PV"). That's true nesting without VT-x, not siblings. Its docs now also
  list a KVM backend and a PV/PVH choice per zone.
- **[AWS Xen-on-Nitro](https://perspectives.mvdirona.com/2021/11/xen-on-nitro-aws-nitro-for-legacy-instances/)**:
  the Nitro hypervisor provides "these Xen interfaces, e.g. event channels, grant tables,
  xenstore" to legacy Xen guests. That's the reverse direction (see the side note in §2.1).
- No xen-devel thread or Xen Summit talk (2023–2026) proposes an L1VH-like model.

**Option D, two ways to get there:**

1. **D1, toolstack-brokered (no Xen code change, but a FLASK-enabled build and policy, D20).**
   - The Kubernetes node is an XCP-ng VM. The Xen runtime plugin (A′, §2.2) inside it asks a
     **broker** (xapi via XO, scoped like Qubes' `created-by` tags) to create a sibling VM.
   - That VM's device model and backends live in the **requesting node VM**: QEMU as a stubdom-style
     DM in the launcher pod, the node as driver domain for netback/blkback. So pod networking and
     PVCs keep working, which is what makes it better than option B.
   - Rights: the broker creates the domain, so the node needs no `create_domain`. It needs
     per-node FLASK type pairs for device-model and `domain_comms` rights over its children.
     The shipped `device_model` macro relabels the guest through the one-shot `set_target`
     ([`xen.if:268`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/tools/flask/policy/modules/xen.if#L268)),
     so children would have to be labelled at creation instead (`seclabel=`,
     [xl.cfg(5)](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/docs/man/xl.cfg.5.pod.in#L556)).
     The non-FLASK alternative, `set_target`, gives a domain a single target
     ([`domctl.c:494-514`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/xen/common/domctl.c#L494-L514)),
     so it doesn't fit a node with many children.
   - Resources: the broker enforces a per-node quota (memory/vCPU), published to Kubernetes as
     extended resources.
   - Unknowns: whether xapi/xenopsd can run a VM whose DM and backends live in *another guest*
     (D19), how XCP-ng would ship a FLASK policy (D20), and the
     `privcmd.unrestricted` vs secure-boot trade-off.
2. **D2, hypervisor-native "Xen L1VH" (upstream Xen feature, Vates could lead it).** Add:
   - an **owner relation**: record the creator domid at `createdomain` and add an XSM hook
     ("XSM_OWNER") so a domain can manage only its own children;
   - **resource delegation**: memory and vCPU budgets carved out of the parent, nested
     accounting;
   - scoped xenstore introduction;
   - x86 support for non-dom0 control capabilities.

   This builds on the 4.21 capabilities split and Hyperlaunch. It's a large, multi-release
   project, but it fits Vates' Xen work (XSA-482 discovery, the Rust toolstack effort,
   §2.1).

**Verdict:**
- D1 is the most XCP-ng-native route to "KubeVirt on XCP-ng without nested virtualization". It
  reuses A′'s plugin design with a broker in place of libxl, at the cost of custom security
  policy and xapi work.
- D2 is the clean long-term answer, but it doesn't exist upstream yet.
- Both are research tracks, not the next step.

### Option A″: XCP-ng nodes (xapi/xenopsd as the backend)

With the whole launcher pluggable, a stack plugin *could* in theory talk to **xenopsd** (XCP-ng's
per-host domain manager under xapi) instead of libxl, with kubelet in XCP-ng dom0.

xenopsd ([`ocaml/xenopsd/`](https://github.com/xapi-project/xen-api/tree/660bdb6181597f7dba9bb96e48e00942d1db4a1f/ocaml/xenopsd), S21) does **not** use libxl. Its `xc` backend
builds domains directly with the OCaml libxenctrl bindings (`Xenctrl.domain_create`,
[`ocaml/xenopsd/xc/domain.ml:527`](https://github.com/xapi-project/xen-api/blob/660bdb6181597f7dba9bb96e48e00942d1db4a1f/ocaml/xenopsd/xc/domain.ml#L527)), and handles devices
itself in [`device.ml`](https://github.com/xapi-project/xen-api/blob/660bdb6181597f7dba9bb96e48e00942d1db4a1f/ocaml/xenopsd/xc/device.ml) (about 133 KB). That is level **A4**
(§2.1), done in production, which also shows how large A4 is.

Memory is ballooned by [squeezed](https://github.com/xapi-project/xen-api/tree/660bdb6181597f7dba9bb96e48e00942d1db4a1f/ocaml/squeezed). Storage goes through SMAPI: v1 SR drivers
in [xapi-project/sm `drivers/`](https://github.com/xapi-project/sm/tree/b4d2d7e3b17f4be4c8f795b461d4f716f502a43f/drivers)
(S22), and the v3 IDL in [`ocaml/xapi-storage`](https://github.com/xapi-project/xen-api/tree/660bdb6181597f7dba9bb96e48e00942d1db4a1f/ocaml/xapi-storage).

References: [XCP-ng architecture](https://docs.xcp-ng.org/project/architecture/),
[xapi toolstack docs](https://xapi-project.github.io/new-docs/toolstack/),
[xenopsd architecture](https://xapi-project.github.io/new-docs/xenopsd/architecture/),
[squeezed architecture](https://xapi-project.github.io/new-docs/squeezed/architecture/),
[XCP-ng storage](https://docs.xcp-ng.org/storage/) (SMAPIv1/v3,
[storage stack explained](https://xcp-ng.org/blog/2022/06/02/understanding-the-storage-stack-in-xcp-ng/),
[SMAPIv3 API](https://xapi-project.github.io/xapi-storage/), [xcp-ng/sm](https://github.com/xcp-ng/sm),
[xcp-ng-xapi-storage](https://github.com/xcp-ng/xcp-ng-xapi-storage)),
[XCP-ng networking (OVS)](https://docs.xcp-ng.org/networking/).

Blockers:
- XCP-ng dom0 is a CentOS-based appliance, not a general Kubernetes node OS.
- xapi owns storage (SRs), networking (OVS) and pool membership, which conflicts with
  kubelet/CNI/CSI ownership.
- It's unsupported by Vates as a product.

Not recommended (D5, Q3).

### Option B: virt-launcher as a proxy to XAPI/XO (remote pool)

The `DomainManager` interface ([`pkg/virt-launcher/virtwrap/manager.go:177`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/virt-launcher/virtwrap/manager.go#L177), about 40 methods) is
the seam. VEP 82 would make such a launcher a **legal plugin** instead of a fork: the controller
plugin renders a tiny pod, and the launcher maps `SyncVMI`, `KillVMI` and the rest to XO.

It still breaks:
- PVCs, since XCP-ng can't attach pod volumes;
- pod networking;
- core's TLS migration proxy;
- console, hotplug and resource accounting: the VM's CPU and RAM aren't on the Kubernetes node
  at all.

**Not recommended.** Option C is the honest version of the same idea.

### Option C: separate operator on top of Xen Orchestra (recommended for XCP-ng)

Bypass KubeVirt. A controller reconciles a VM CRD against the XO REST API (`/rest/v0`,
[docs](https://docs.xen-orchestra.com/automation/restapi), source
[`@xen-orchestra/rest-api`](https://github.com/vatesfr/xen-orchestra/tree/master/@xen-orchestra/rest-api)), modeled
on S4, which already reconciles CAPI machines to XO VMs ([`internal/controller/xomachine/`](https://github.com/vatesfr/cluster-api-provider-vates/tree/c2f7f1c2208c2a609da37006a6581e5398c2d34f/internal/controller/xomachine)). It
fits Vates' existing Kubernetes-on-XCP-ng work:
[xenorchestra-csi-driver](https://github.com/vatesfr/xenorchestra-csi-driver),
[xenorchestra-cloud-controller-manager](https://github.com/vatesfr/xenorchestra-cloud-controller-manager),
the [CAPI provider](https://github.com/vatesfr/cluster-api-provider-vates),
[vates-kube-os](https://github.com/vatesfr/vates-kube-os),
[terraform-provider-xenorchestra](https://github.com/vatesfr/terraform-provider-xenorchestra), and
the [Kubernetes recipe](https://docs.xen-orchestra.com/automation/kubernetes)
([XO 6.5 blog](https://xen-orchestra.com/blog/xen-orchestra-6-5/)).

- CRD: our own `XoVirtualMachine` (simplest). Alternatively, reuse `kubevirt.io/v1 VirtualMachine`
  with a marker so virt-controller ignores it, but see Q2.
- Mapping:
  - template → XO template;
  - disks → VDIs on an SR;
  - networks → XO networks;
  - cloud-init → XO cloud-config drive;
  - status → power state and IPs from the guest tools.
- Reuse the XO client and helpers from S4 instead of rewriting them.

**Effort:** weeks, fully under Vates' control, and it works with existing XCP-ng pools today.

## 3. Proposed path

1. **Now (XCP-ng users):** option C. Extract the XO client and VM reconcile code from capv into
   a small VM operator.
2. **Now (upstream engagement, cheap):** comment on #311 and #516 with the Xen requirements from
   §1.2 "Gaps":
   - a **list** of hypervisor devices;
   - extended resources for guest RAM and CPU outside the pod, and how pod validation treats
     them;
   - a runtime-owned lifecycle and orphan cleanup;
   - a supported "privileged runtime, unprivileged launcher" pattern;
   - migration endpoints served by the runtime.

   - the VEP 515 open question on runtime↔launcher shared volumes for "out-of-band management":
     Xen needs exactly that (domain creation in the runtime, device model in the launcher).

   Offer Xen as a **validation case** for "are `api.Domain` and `DomainStats` general enough?"
   (an open question in #311). Follow VEP 519 (#525) for the API/runtime split and the vm-api
   overlap (§1.3).
3. **PoC, step 1 (A2, no KubeVirt changes):** on a rented bare-metal host (metal-broker), set up
   upstream Xen, a Debian dom0 and k3s. A privileged DaemonSet runs `xl create` with
   `dm_restrict=1`, a block-mode PVC via blkback and a vif moved into a pod netns. This
   validates the memory, network and storage plumbing.
4. **PoC, step 2 (A′ shape on today's code):** fork KubeVirt and put a `xen` backend behind the
   **existing in-tree seams** (`pkg/hypervisor`, the launcher `DomainManager`), but already
   split into a `xen-runtime` DaemonSet and a `xen-launcher`, with the private socket and
   `xen.org/memory`. When VEP 487 and 515 land, port the code to the plugin contracts; most of
   it is reused.
5. **Upstream Go `xenlight` bindings** (disk add/remove, suspend and restore, migrate) in xen.git
   as A3 matures.
6. **Research track (option D, §2.3):** prototype D1 (a node VM as driver domain plus device
   model for a sibling created by a broker, with a FLASK type pair) on an XCP-ng lab host. Raise a
   "Xen L1VH" (owner relation plus resource delegation) discussion on xen-devel / at Xen Summit,
   building on the Hyperlaunch and control-domain split work.
7. **Drop** options A″ and B. D1 replaces B as the "Kubernetes on XCP-ng VMs" route.

## 4. Doubts (unverified in this analysis)

- **D1.** I read the code but did not run it. Behavior is inferred from the source, and the line
  numbers refer to S3 at `61b6cb829`.
- **D2.** "libxl spawns QEMU from the caller, so it stays in the pod" (old option A design) is
  untested. In A′, libxl runs in the runtime DaemonSet, so the QEMU device model would be spawned
  there, **not** in the launcher pod, unless the launcher starts QEMU itself with
  `-xen-domid-restrict`. libxl has no "external device model" mode. A lead to test is
  `device_model_override="PATH"` ([xl.cfg(5)](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/docs/man/xl.cfg.5.pod.in#L2994)):
  libxl would exec a wrapper that starts QEMU inside the launcher pod's namespaces and cgroup.
  Untested.
- **D3.** I haven't verified whether the vif hotplug can move `vifX.Y` into the pod netns while
  netback keeps working. The same goes for whether xenstore and `/dev/xen/*` can be shared
  safely with unprivileged launcher pods (security boundary: privcmd is very powerful).
- **D4.** I assume libvirt's libxl driver covers enough of the domain XML that KubeVirt generates.
  Its feature coverage is narrower than the QEMU driver's, and I didn't quantify the gap. The
  2021 attempt (S19) hit missing hotplug and virtio disks.
- **D5.** "XCP-ng dom0 can't host kubelet plus libxl next to xapi" is an architectural judgment,
  not a tested result.
- **D6.** I haven't measured how much of capv's XO client is reusable as is. I only confirmed
  that it talks to XO (`internal/controller/xomachine/`).
- **D7.** The HAL may move. VEP 97 deferred the plugin model; VEP 82/487/515 now propose it, but
  they are open and unapproved, and the contracts (RPC names, CRD group `virstackplugin`,
  socket dir) will likely change. Between 2026-11-16 and 2026-11-24 alone, VEP 515 dropped
  multi-stack and VEP 82 decided admission. Re-check S13–S15 and S24 before coding against them.
- **D8.** The release blog (S1) links no design document. I identified VEP 97 as the HAL design
  by its title and content.
- **D9.** *(resolved 2026-11-16)* libvirt v11.10.0 shipped `type='hyperv'`. QEMU 10.2 (ChangeLog)
  and Linux 6.15 (`mshv_root_main.c` exists at v6.15, not v6.14) were also verified.
- **D10.** *(mostly resolved 2026-11-24)* That `hyperv-direct` targets Azure Direct
  Virtualization (L1VH) is now backed by three sources (§1.1): KubeVirt's API comment
  ([`types.go:3425`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/staging/src/kubevirt.io/api/core/v1/types.go#L3425)),
  QEMU's 10.2 ChangeLog, and Microsoft's 2026-11-16 post naming KubeVirt.
  - Still unknown: which MSHV mode KubeVirt's CI lane runs on
    ([`automation/test.sh:115`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/automation/test.sh#L115), `*wg-mshv-amd64*`), and whether its L1VH has the integrated
    scheduler. Without it, KubeVirt's CPU pinning and cgroups on QEMU threads are "unpredictable"
    (`4bef6b28bab8`).
  - S6 only says "VMM: maps RAM/MMIO into guest space". That guest RAM is QEMU process memory
    is the generic QEMU accelerator model. I didn't check whether MSHV also takes memory from
    the L1VH for the hypervisor itself.
  - KubeVirt's MSHV memory overhead formula is a copy of the KVM one, `pagetable/512` included.
- **D11.** Moving a netback `vif` into another netns is only inferred from the code: netback
  never sets `netns_immutable` (formerly `NETIF_F_NETNS_LOCAL`). Untested: whether netback keeps
  working, and whether libxl's vif teardown (which runs in the root netns) still finds the
  device.
- **D12.** `dm_restrict` assumes QEMU starts privileged enough to open `/dev/xen/*`, then drops
  to a per-domain uid (`-runas`) and chroots (`-chroot`), so it can't reopen privcmd
  ([`qemu-deprivilege.md:20-73`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/docs/designs/qemu-deprivilege.md#L20-L73)).
  - KubeVirt's non-root launcher runs as one uid (107), with `allowPrivilegeEscalation: false`
    and only `CAP_NET_BIND_SERVICE`
    ([`rendercontainer.go:213-227,292-301`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/pkg/virt-controller/services/rendercontainer.go#L213-L227)).
    A QEMU that can open privcmd at startup could therefore reopen it after a compromise.
  - The pod needs either a uid switch (`CAP_SETUID`, `CAP_SYS_CHROOT`, which pod validation may
    reject as escalation) or a QEMU started outside the pod by the runtime. Untested.
  - The doc's own "restrictions still to do" list ([`qemu-deprivilege.md:206+`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/docs/designs/qemu-deprivilege.md#L206))
    shows the feature is incomplete, and it is Tech Preview.
- **D13.** I haven't checked the claims (`claim_mode`) and memory-race mitigation for concurrent
  domain creation from one node agent, nor how libxl's per-domain locks behave when driven
  through the Go bindings from a long-lived process.
- **D14.** I didn't verify how the Xen-on-KVM emulation (side note in §2.1) performs, how
  completely it supports real XCP-ng guests (for example Windows with XenServer/XCP-ng PV
  drivers), or whether libvirt exposes it so a `GuestDefinition` hook could enable it.
- **D15.** *(resolved 2026-11-24 for x86)* "KVM and Xen can't coexist on one node": Xen marks
  VMX and SVM `h`, i.e. HVM-HAP guests only, opt-in
  ([`cpufeatureset.h:119,159`](https://github.com/xen-project/xen/blob/a5c26d0e73d4cde7c4620ea43cbd82ba7b2af02e/xen/include/public/arch-x86/cpufeatureset.h#L119)).
  A PV dom0 never sees them, so `kvm_intel`/`kvm_amd` can't load. A PVH dom0 would only see
  them with nested HVM, which SUPPORT.md rates Experimental. Since 2026-11-17, VEP 515 also
  rules out several stacks in one *cluster*, so KVM and Xen KubeVirt need separate clusters, at
  least for alpha.
- **D16.** VEP 515 requires exactly one reported hypervisor device. A QEMU device model also
  needs `hypercall`, `evtchn` and `gntdev`, which Xen's libraries open themselves. Whether core's
  device plugin can expose them without counting as "device escalation" under VEP 487's pod
  validation is unknown.
- **D17.** The review-thread summaries (affiliations, consensus, quotes) come from reading the
  GitHub threads on 2026-11-16 (see `notes/`). Affiliations are taken from GitHub
  profiles where shown and may be incomplete.
- **D18.** The external links (§6, `notes/links.md`) were checked for HTTP 200 on 2026-11-16.
  Blogs and wikis move, and links to `master`/`main` (not pinned) can drift.
  Two of them fail plain curl but load in a browser: Kernel Recipes (incomplete TLS chain) and
  Microsoft's Ignite video page (bot block). On 2026-11-24, I re-checked against the sources
  every code line reference (KubeVirt `61b6cb829`, Xen `a5c26d0`, QEMU `723622b`, Linux
  `aebb727`, xen-api `660bdb6`), the commit dates, the VEP PR states and the quoted web claims.
  `wiki.qemu.org` now sits behind a bot wall, so it was read through `?action=raw`.
- **D19.** I don't know whether xapi/xenopsd can create a VM whose device model and PV backends
  live in another (non-dom0) guest. XenServer's driver-domain support is limited, and I haven't
  checked whether xenopsd tolerates domains it didn't create.
- **D20.** XCP-ng ships without FLASK enforcement as far as I know (unverified). Option D needs a
  maintained FLASK policy plus `privcmd.unrestricted=1`, which conflicts with Linux lockdown
  under secure boot (S12, XSA-482).
- **D21.** The claim that "no upstream L1VH-like proposal exists" comes from a web/archive search
  (2026-11-18). Private or in-person discussions (Xen Summit hallway, Vates internal) may exist.

## 5. Open questions

- **Q1.** Is the goal to manage **existing XCP-ng pools** from Kubernetes (→ C), or to make
  **Xen the hypervisor under KubeVirt** on Kubernetes nodes (→ A′)? Both?
- **Q2.** Is KubeVirt API compatibility required (virtctl, OpenShift Virtualization / KubeVirt UI,
  CDI for disk import), or is an XO-specific CRD acceptable for C?
- **Q3.** For A′: is a non-xapi Xen node (upstream Xen plus Debian dom0) acceptable to Vates, or
  must the node be XCP-ng (→ A″, a much larger project)?
- **Q4.** For C: which XO API surface should it target (REST `/rest/v0` vs JSON-RPC), and what is
  the minimum supported XO version?
- **Q5.** Storage for C: should PVCs map to XCP-ng SRs (via xenorchestra-csi-driver), or are VM
  disks managed only through the CRD?
- **Q6.** Is there appetite to engage upstream now, by commenting on #311, #488 and #516 and
  possibly joining sig-compute calls? VEP 82's alpha needs "a second virtualization stack
  plugin". Microsoft is driving Cloud Hypervisor and OpenVMM; Xen would be a third, independent
  validation.
- **Q7.** For A′, is a privileged runtime DaemonSet with unrestricted privcmd (root over all
  guests on the node) acceptable? Or must the trust model go further, with device-model
  stubdomains and XSM/FLASK policies?
- **Q8.** Is the Xen-on-KVM path (Xen guests on unmodified KubeVirt, §2.1 side note) interesting
  as a migration path from XCP-ng to KubeVirt?
- **Q9.** With or without libvirt for A′: does Vates prefer libxl directly (A3, more code, plus
  Go binding work in xen.git) or libvirt-libxl (A1, aligned with the libvirt-first reviewers but
  limited by driver coverage)?
- **Q10.** Is "KubeVirt nodes as XCP-ng VMs with sibling VMs" (option D) the actual product
  goal? If so, D1 (brokered) vs D2 (hypervisor L1VH upstream) is a strategic Xen-roadmap decision
  for Vates, not a KubeVirt one.
- **Q11.** Does Vates want to take part in VEP 519 / vm-api (§1.3), for example to argue for
  an "external runtime" model where KubeVirt's VM API fronts XCP-ng pools through XO?

## 6. Further reading

These links were checked on 2026-11-16. The full annotated list (about 136 links) is in
[`notes/links.md`](notes/links.md).

**KubeVirt**
- [User guide: architecture](https://kubevirt.io/user-guide/architecture/) ·
  [hook sidecars](https://kubevirt.io/user-guide/user_workloads/hook-sidecar/) ·
  [release notes](https://kubevirt.io/user-guide/release_notes/)
- In-repo [`docs/architecture.md`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/docs/architecture.md)
  and [`docs/components.md`](https://github.com/kubevirt/kubevirt/blob/61b6cb829f9d7784a44afe9e2f4d4d8342edad27/docs/components.md)
- [VEP process](https://github.com/kubevirt/enhancements/blob/main/README.md) ·
  [SIG Compute charter](https://github.com/kubevirt/community/blob/main/sig-compute/charter.md) ·
  [SIG list and meetings](https://github.com/kubevirt/community/blob/main/sig-list.md) ·
  [kubevirt-dev](https://groups.google.com/g/kubevirt-dev)
- [v1.10.0 release](https://github.com/kubevirt/kubevirt/releases/tag/v1.10.0) (2026-11-18) ·
  [VEP 519 / #525 API vs runtime split](https://github.com/kubevirt/enhancements/issues/525) ·
  [vm-api](https://github.com/vm-api/vm-api) ([#13](https://github.com/vm-api/vm-api/issues/13)) ·
  [2026-11-19 VEP 515 meeting post](https://groups.google.com/g/kubevirt-dev/c/fBuHBwn4zkI)
- VEPs: [97](https://github.com/kubevirt/enhancements/issues/97) (HAL) ·
  [82](https://github.com/kubevirt/enhancements/issues/82) / [#311](https://github.com/kubevirt/enhancements/pull/311) (pluggable stack) ·
  [487](https://github.com/kubevirt/enhancements/pull/488) (pod rendering) ·
  [515](https://github.com/kubevirt/enhancements/pull/516) (runtime plugin) ·
  [190](https://github.com/kubevirt/enhancements/issues/190) (structured plugins)
- MSHV backend: [kubevirt#16927](https://github.com/kubevirt/kubevirt/pull/16927),
  backport [#17050](https://github.com/kubevirt/kubevirt/pull/17050) ·
  [CNCF v1.8 announcement](https://www.cncf.io/blog/2026/03/25/announcing-the-release-of-kubevirt-v1-8/)

**Xen Project**
- [Software overview](https://wiki.xenproject.org/wiki/Xen_Project_Software_Overview) ·
  [Dom0](https://wiki.xenproject.org/wiki/Dom0) ·
  [choice of toolstacks](https://wiki.xenproject.org/wiki/Choice_of_Toolstacks) ·
  [virtualization spectrum (PV/HVM/PVH)](https://wiki.xenproject.org/wiki/Understanding_the_Virtualization_Spectrum) ·
  [PVH ABI](https://xenbits.xen.org/docs/unstable/misc/pvh.html)
- Man pages: [xl(1)](https://xenbits.xen.org/docs/unstable/man/xl.1.html) ·
  [xl.cfg(5)](https://xenbits.xen.org/docs/unstable/man/xl.cfg.5.html) ·
  [xl.conf(5)](https://xenbits.xen.org/docs/unstable/man/xl.conf.5.html) ·
  [Xen command line](https://xenbits.xen.org/docs/unstable/misc/xen-command-line.html) ·
  [SUPPORT.md](https://xenbits.xen.org/docs/unstable/SUPPORT.html)
- Isolation: [QEMU deprivilege](https://xenbits.xen.org/docs/unstable/features/qemu-deprivilege.html) ·
  [stub domains](https://wiki.xenproject.org/wiki/Device_Model_Stub_Domains) ·
  [driver domains](https://wiki.xenproject.org/wiki/Driver_Domain) ·
  [XSM/FLASK](https://wiki.xenproject.org/wiki/Xen_Security_Modules_:_XSM-FLASK)
- Scheduling and memory: [schedulers](https://wiki.xenproject.org/wiki/Xen_Project_Schedulers) ·
  [cpupools](https://wiki.xenproject.org/wiki/Cpupools_Howto)
- I/O: [xenstore](https://wiki.xenproject.org/wiki/XenStore)
  ([protocol](https://xenbits.xen.org/docs/unstable/misc/xenstore.txt)) ·
  [PV drivers](https://wiki.xenproject.org/wiki/PV_Drivers) ·
  [networking](https://wiki.xenproject.org/wiki/Xen_Networking) ·
  [QEMU backends](https://xenbits.xen.org/docs/unstable/misc/qemu-backends.txt) ·
  [block scripts](https://xenbits.xen.org/docs/unstable/misc/block-scripts.txt) ·
  [migration](https://wiki.xenproject.org/wiki/Migration)
- Go: [xenlight on pkg.go.dev](https://pkg.go.dev/xenbits.xenproject.org/git-http/xen.git/tools/golang/xenlight)
- Containers and Arm: [RunX](https://wiki.xenproject.org/wiki/RunX) ·
  [dom0less](https://xenbits.xen.org/docs/unstable/features/dom0less.html)
- [Xen Project blog](https://xenproject.org/blog/) · [xen-devel archives](https://lists.xenproject.org/archives/html/xen-devel/)

**libvirt**
- [Xen/libxl driver](https://libvirt.org/drvxen.html) ·
  [virtxend(8)](https://libvirt.org/manpages/virtxend.html) ·
  [daemons](https://libvirt.org/daemons.html) ·
  [drivers](https://libvirt.org/drivers.html) ·
  [domain XML](https://libvirt.org/formatdomain.html) ·
  [Cloud Hypervisor driver](https://libvirt.org/drvch.html)

**XCP-ng, xapi, SMAPI**
- [XCP-ng docs](https://docs.xcp-ng.org/): [architecture](https://docs.xcp-ng.org/project/architecture/),
  [storage](https://docs.xcp-ng.org/storage/), [networking](https://docs.xcp-ng.org/networking/),
  [releases](https://docs.xcp-ng.org/releases/), [XO API](https://docs.xcp-ng.org/management/manage-at-scale/xo-api/)
- [xapi docs](https://xapi-project.github.io/new-docs/): [toolstack](https://xapi-project.github.io/new-docs/toolstack/),
  [xenopsd](https://xapi-project.github.io/new-docs/xenopsd/architecture/),
  [squeezed](https://xapi-project.github.io/new-docs/squeezed/architecture/),
  [XenAPI reference](https://xapi-project.github.io/new-docs/xen-api/),
  [design docs](https://xapi-project.github.io/new-docs/design/),
  [SMAPIv3 (xapi-storage)](https://xapi-project.github.io/xapi-storage/)
- Code: [xapi-project/xen-api](https://github.com/xapi-project/xen-api) ·
  [xapi-project/sm](https://github.com/xapi-project/sm) ·
  [xcp-ng/sm](https://github.com/xcp-ng/sm) ·
  [xcp-ng/xcp-ng-xapi-storage](https://github.com/xcp-ng/xcp-ng-xapi-storage) ·
  [github.com/xcp-ng](https://github.com/xcp-ng)
- Blog: [storage stack](https://xcp-ng.org/blog/2022/06/02/understanding-the-storage-stack-in-xcp-ng/) ·
  [SMAPIv3 devblog](https://xcp-ng.org/blog/2019/09/19/xcp-ng-devblog-smapiv3/) ·
  [first SMAPIv3 driver](https://xcp-ng.org/blog/2024/04/19/first-smapiv3-driver-is-available-in-preview/) ·
  [Rust for Xen / new toolstack](https://xcp-ng.org/blog/2024/11/26/making-rust-a-first-class-citizen-for-xen/) ·
  [Rust guest tools](https://xcp-ng.org/blog/2023/10/12/updates-on-the-rust-guest-tools/)
  ([xen-guest-agent](https://gitlab.com/xen-project/xen-guest-agent)) ·
  [RunX](https://xcp-ng.org/blog/2021/09/14/runx-next-generation-secured-containers/)

**Xen Orchestra and Vates Kubernetes**
- [XO docs](https://docs.xen-orchestra.com/): [architecture](https://docs.xen-orchestra.com/architecture),
  [REST API](https://docs.xen-orchestra.com/automation/restapi),
  [Kubernetes recipe](https://docs.xen-orchestra.com/automation/kubernetes)
  ([Vates docs mirror](https://docs.vates.tech/devops-tools/kubernetes/))
- Code: [vatesfr/xen-orchestra](https://github.com/vatesfr/xen-orchestra)
  ([`@xen-orchestra/rest-api`](https://github.com/vatesfr/xen-orchestra/tree/master/@xen-orchestra/rest-api),
  [`@xen-orchestra/lite`](https://github.com/vatesfr/xen-orchestra/tree/master/@xen-orchestra/lite)) ·
  [CSI driver](https://github.com/vatesfr/xenorchestra-csi-driver) ·
  [CCM](https://github.com/vatesfr/xenorchestra-cloud-controller-manager) ·
  [CAPI provider](https://github.com/vatesfr/cluster-api-provider-vates) ·
  [vates-kube-os](https://github.com/vatesfr/vates-kube-os) ·
  [Terraform provider](https://github.com/vatesfr/terraform-provider-xenorchestra)
- Blog: [XO 6.5 (CSI, CAPI)](https://xen-orchestra.com/blog/xen-orchestra-6-5/) ·
  [VirtOps#6 Kubernetes in minutes](https://xen-orchestra.com/blog/virtops-6-create-a-kubernetes-cluster-in-minutes/) ·
  [DevBlog #5](https://xen-orchestra.com/blog/devblog-5-kubernetes-clutser-on-xo/) ·
  [CSI forum thread](https://xcp-ng.org/forum/topic/11526/xen-orchestra-container-storage-interface-csi-for-kubernetes)

**Other VMMs on Kubernetes**
- [Cloud Hypervisor](https://github.com/cloud-hypervisor/cloud-hypervisor) ·
  [kubeswift](https://github.com/kubeswift-io/kubeswift) ·
  [virtink](https://github.com/smartxworks/virtink) ·
  KubeVirt Cloud Hypervisor PoC [#8056](https://github.com/kubevirt/kubevirt/pull/8056)
