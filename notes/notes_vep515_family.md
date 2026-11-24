# VEP 515 family: notes (kubevirt/enhancements), gathered 2026-11-16

Raw dumps (bodies, VEP files at head, issue/review/inline comments): /tmp/veps/raw/
Alternative-hypervisor keyword search (Xen, libxl, XCP-ng, Cloud Hypervisor, Firecracker, OpenVMM, MSHV) across every PR body, VEP file and comment below: the **only** hits are OpenVMM/MSHV in VEP 487 (#488) YAML examples (`name: openvmm-mshv`, `socketName: openvmm-mshv.sock`). **Xen, libxl and XCP-ng are not mentioned anywhere.**

---
## PR #516 — VEP 515: Virt-Runtime Plugin for Virt-Handler
- OPEN (WIP), created 2026-11-09, author **harshitgupta1337** (also author of #311, #314, #488). Child of VEP #311 / tracking issue #82. Suggested approver: xpivarc.
- File: veps/sig-compute/515-virt-handler-runtime-plugin/vep.md @ 9f06c6ba.
- Body: "all the virtualization-stack related functionality that lives in-tree in the `virt-handler` is to be moved to the plugin" (privileged ops for running VMs + node capabilities).
- **Discussion: none.** Only kubevirt-prow (approval notifier) and coderabbitai (review skipped) bot comments; 0 inline comments, 0 reviews as of 2026-11-16.

---
## PR #488 — VEP 487: Pluggable virt-launcher Pod rendering in virt-controller
- OPEN, created 2026-10-05, author **harshitgupta1337**. Suggested approver iholder101. Head b2568b46. Alpha target v1.11.0. Feature gate `PluggableVirtualizationStack`.
- History in VEP: 2026-10-02 drafted; 2026-10-14 "Changed the plugin contract to complete Pod construction over RPC only"; 2026-11-15 "Restore CEL alongside RPC and pass the default-rendered launcher Pod, VMI, and renderer context to plugins".
- PR body (stale vs file) still describes "stack-neutral base Pod" model; the file now uses "default Libvirt/QEMU/KVM Pod -> plugin -> final Pod".

### Contract (current head)
- Logical transform: `VirtualMachineInstance + default launcher Pod + renderer context -> final launcher Pod`.
- Go: `LauncherManifestRenderer.Render(ctx, *LauncherManifestRenderRequest) (*corev1.Pod, error)`; request = {VMI, Pod, RendererContext{Configuration *KubeVirtConfiguration, Mode}}.
- gRPC `service LauncherManifestRenderer { GetPluginInfo; RenderLauncherManifest }`; `RenderLauncherManifestRequest{api_version, vmi, pod, renderer_context}` -> `{pod}`. Modes enum: LAUNCH, MIGRATION_TARGET, PROVISIONING.
- CRD: `apiVersion: virstackplugin.kubevirt.io/v1alpha1, kind: VirtualizationStackPlugin`, `spec.controller.renderer.{apiVersion, cel.expressions[] | rpc.service{namespace,name,port}, timeout}`, `spec.runtime.socketName` (e.g. `openvmm-mshv.sock`). Exactly one of cel/rpc.
- Plugin is a cluster Service (provider-owned Deployment); sidecar to virt-controller rejected.
- Plugin may: set compute image/command/args, env, volumes/mounts, hypervisor resources and resource claims, replace memory overhead, add node selectors (those today from node-labeller), CPU model/machine type/firmware/CC scheduling constraints.
- Validation (core, plugin output untrusted): compute container structurally complete; VMI identity/ownerRefs/namespace/generateName; "no unauthorized service account, host namespace, host path, privilege, capability, device, or security-context escalation"; permitted host devices vs cluster policy; size limits. No automatic fallback to default stack.
- Non-goals: VMI->stack selection (parent VEP), removing libvirt/QEMU semantics from KubeVirt v1 API ("much bigger work ... in the future"), webhooks/virt-handler/node labeling.
- Rejected alternative: parent VEP's fine-grained RPCs `GetLauncherImage`, `GetLauncherCommand`, `GetAdditionalVolumes`, `GetLauncherCapabilities`, `GetRunAsUserGroup`, `GetNodeSelectors`.
- Relationship to VEP 359: sequenced — VEP 359 `ManifestRenderer`/`RenderConfig` first, then virt-controller uses them, then plugin adapter.
- Open questions: protobuf repr of k8s objects preserving unknown fields; RPC timeouts/concurrency; who issues mTLS certs; which VMI condition for render failures pre-pod.
- Beta requires "At least two non-default RPC stack implementations have exercised the contract"; conformance suite for out-of-tree plugins.

### Discussion
- **vladikr 2026-10-06** https://github.com/kubevirt/enhancements/pull/488#issuecomment-6025802905 — against base-pod+patch: "a hypervisor/virt stack needs to change far more than that. The launcher image is stack-specific already, memory overhead is computed from the VMI's memory and the hypervisor's own accounting ... Devices and volume mounts are entirely stack specific." Proposes: "let the plugin render the full Pod spec. then virt-controller will validate the core against an explicit allowlist of fields it owns like nodeSelector, affinity, tolerations, security". Against sidecar: "A sidecar shares virt-controller's process space ... A plugin update requires a virt-controller rollout". "KubeVirt already has this pattern. virt-handler talks to virt-launcher over gRPC. VEP 82's stack abstraction is already RPC shaped." Open to a shared Unix socket.
- **harshitgupta1337 2026-10-07** https://github.com/kubevirt/enhancements/pull/488#issuecomment-6039022425 — agrees full-pod render is cleaner; concern "plugin developers will have to duplicate logic to construct the parts of `virt-launcher` spec that is not virtualization-specific"; uneasy with shared socket for control plane ("Is there a precedent?").
- **harshitgupta1337 2026-10-07** https://github.com/kubevirt/enhancements/pull/488#issuecomment-6039056938 — asks @vladikr @xpivarc @iholder101 whether CEL is still viable for full pod rendering. (No answer on PR; 11-15 revision restored CEL with default-pod-in model, a compromise: plugin gets full default pod and returns full pod.)
- Mentions of an "ad-hoc call" — some discussion offline. No inline comments/reviews.

---
## PR #314 — Refactor Node Labelling logic to be pluggable
- CLOSED (not merged) 2026-07-23; created 2026-05-17; author **harshitgupta1337**; sub-VEP of #311 / tracking #82. File veps/sig-compute/pluggable-node-labeller.md.
- **Why closed: auto-closed by kubevirt-bot for inactivity** (stale 2026-07-02, rotten 2026-07-16, closed 2026-07-23). Zero reviews and inline comments; only human comment is `lyarwood /cc` (2026-05-18). No technical rejection. Scope appears absorbed by VEP 515 (node capabilities in the virt-handler plugin).
- Proposal: `service NodeLabeller { GetHypervFeatures; GetSupportedMachineTypes; GetSupportedCpuModels; GetHostCpuModelInfo; GetSupportedCpuFeatures; GetNodeTscInfo; GetNodeSevFeatures }` — note QEMU/x86-centric capability set (Hyper-V enlightenments, machine types, TSC, SEV).
- Device-plugin-style registration over well-known UNIX socket in virt-handler; labels prefixed by virtstack ID; KubeVirtConfiguration list of virtstacks (ID, plugin image, **required hypervisor device e.g. `/dev/kvm`**); virt-operator reconciles one DaemonSet per virtstack, mounting the device as hostPath CharDevice; validating webhook for unique IDs.
- Constraint implied: every stack declares a hypervisor char device (for Xen that would be e.g. /dev/xen/privcmd — not discussed).

---
## PR #360 — VEP-359: Public Pod Rendering API for Standalone VM Execution
- MERGED 2026-08-31 (created 2026-06-29); author **vladikr**. Approved by xpivarc (/approve 2026-08-31, with "/hold Allow to close the discussion"), lgtm Barakmor1, iholder101, fossedihelm; approvals lyarwood (2026-07-24), EdDev (2026-08-27 after CHANGES_REQUESTED 08-18). Late questions by asafbennatan.
- Alpha target v1.10. Module `kubevirt.io/render` (staging/src/kubevirt.io/render, at GA; pkg/render for alpha).
- API: `PodFromVM(vm, Options)`, `PodFromVMI(vmi, Options)`, `VMIFromVM(vm, Options)`; `Options{LauncherImage (required), FeatureGates, DisabledFeatureGates, ExportImage, RunAsUser (default 107, "the standard qemu user")}`. Interfaces `RenderConfig`, `ManifestRenderer{RenderLaunchManifest(vmi) (*corev1.Pod, error)}`.
- What it enables: offline rendering of the **exact KubeVirt (libvirt/QEMU) virt-launcher pod** from a VM/VMI without cluster; use case kubevirt-vm-to-pod (Podman/edge/CI). It is NOT a way to run a VM under KubeVirt control outside virt-controller; non-goals: migration, hotplug, live-cluster features, cross-version compat. A third party could call it to get a base pod and then modify it (that is exactly what VEP 487 builds on), but the output is libvirt-launcher-specific (UID 107, launcher image, libvirt dirs). Long-term "ManifestRenderer interface as the primary extension point" and "positions it for future hypervisor abstraction work" (VEP-97).
- Quotes:
  - vladikr 2026-07-15 https://github.com/kubevirt/enhancements/pull/360#discussion_r3589190455 "we will need to continue extracting... it's a lot of work, but will give us a clean separation and I think it would be better for VEP97 as well."
  - fossedihelm 2026-07-15 https://github.com/kubevirt/enhancements/pull/360#discussion_r3589336028 "The template service is the main component for pod rendering. This is coupled to tons of modules."
  - xpivarc 2026-08-31 review https://github.com/kubevirt/enhancements/pull/360#pullrequestreview-5066667291 "I like this but I am concerned about the cross component interaction that now needs to collapse to one pkg"
  - asafbennatan 2026-08-31 https://github.com/kubevirt/enhancements/pull/360#discussion_r3894975389 — standalone needs the defaulted VMI attached as `STANDALONE_VMI` env "since there is no API watch"; and r3894975397: "`RenderLaunchManifest` looks up every PVC" — how to supply without informer? (unanswered before merge)
  - EdDev 2026-08-18: no feature gate needed (pure library); harden Options via builder funcs.

---
## VEP 190 Structured Plugins (merged PR #191) and PR #436 (spec.launcherImage)
### #191
- MERGED 2026-04-27 (created 2026-01-29); author **iholder101**. /approve vladikr 2026-04-17; lgtm Acedus 2026-04-23. Reviewers: lyarwood, Acedus, dankenigsberg, bgartzi, jean-edouard (/cc), enp0s3, michalskrivanek, mhenriks. Feature gate `Plugins`. Alpha 1 v1.9 (impl PRs #191, #358 per history; kubevirt/kubevirt#17790, #17897), Alpha 2 v1.10.
- Main (current) design: `Plugin` CRD (`plugin.kubevirt.io/v1alpha1`) with `condition` (CEL on VMI), `failureStrategy` Fail/Ignore, `timeout`, and:
  - `launcherHooks` (renamed from `domainHooks` in Alpha 2): mode `cel` (one `hookPoint`) or `sidecar` (`socketPath`, `permittedHooks`), running inside virt-launcher pod.
    - `GuestDefinition`: "Domain XML in, mutated domain XML out" — operates on the **full libvirt DomainSpec from libvirt-go** (iholder101 2026-05-25 https://github.com/kubevirt/enhancements/pull/191#discussion_r3297919732), fires after domain XML generation, before handed to libvirt.
    - `PreBoot`: sidecar-only, fires inside `startDomain()` after artifacts (cloud-init ISO, NVRAM, firmware) are generated, before `CreateWithFlags`; filesystem via shared emptyDir.
    - `PreMigrationSource` (launcher): sidecar-only, fires just before `MigrateToURI3`; can modify flags (`VIR_MIGRATE_PARALLEL`, `VIR_MIGRATE_COMPRESSED`) and params.
  - `nodeHooks`: gRPC from virt-handler to plugin DaemonSet via socket; points PreVMStart, PostVMStart, OnVMStop (was PreVMStop), PostVMStop, PreMigrationSource, PreMigrationTarget, PostMigrationTarget; "Node hooks cannot modify `DomainSpec` or XML directly but can influence runtime behavior."
  - References to Mutating/Validating Admission Policies and webhooks (tracked for readiness; pod/VMI mutation happens at API server).
  - NodeReconcile hook considered and dropped from Alpha 2.
- **Can it swap the VMM? No.** Every launcher hook point is defined in terms of libvirt (DomainSpec, startDomain/CreateWithFlags, MigrateToURI3). The compute container still runs virt-launcher + virtqemud; hooks only mutate inputs to libvirt. Node hooks are side-effect callbacks, cannot replace domain management. A pod MAP could change the image (and #436 adds `launcherImage`), but the replacement image must still speak virt-launcher's cmd gRPC to virt-handler and produce api.Domain — hooks don't provide that abstraction. Non-goal: "Allowing arbitrary, unvalidated XML modifications."
- Quotes:
  - iholder101 2026-03-24 https://github.com/kubevirt/enhancements/pull/191#discussion_r2980781706 "we do have a concern about this coupling us to libvirt. This is a strong argument for keeping everything string-based."
  - iholder101 2026-03-26 https://github.com/kubevirt/enhancements/pull/191#issuecomment-4135433882 (on migration-param hook): "one of the problems with such a possible hook is that it couples us to libvirt." (Later added anyway as PreMigrationSource in Alpha 2.)
  - vladikr 2026-04-17 https://github.com/kubevirt/enhancements/pull/191#discussion_r3097310396 "I think this is especially critical in light of the ongoing multi-hypervisor work ... we need this extensibility mechanism to be backend aware and safe by design ... The platform must have the final say on whether a configuration is valid and migratable." (refs PR #122)
  - vladikr 2026-04-17 approve https://github.com/kubevirt/enhancements/pull/191#issuecomment-4264640680 "Structured DomainSpec modification which are backend-aware".
  - Acedus 2026-03-17 https://github.com/kubevirt/enhancements/pull/191 (rc) "I think a plugin DS has to be privileged" -> design changed so plugin DaemonSet executes node operations itself (iholder101 2026-03-24 r2981261611).
  - mhenriks 2026-04-14 https://github.com/kubevirt/enhancements/pull/191#issuecomment-4245348889 — capabilities chain virt-launcher-monitor -> virt-launcher -> virtqemud hard-coded to CAP_NET_BIND_SERVICE; plugins can't add caps.

### #436 — VEP 190: add spec.launcherImage
- OPEN (labelled stale 2026-10-30, rotten 2026-11-13; will auto-close ~2026-11-20 unless refreshed); created 2026-08-24; author **lyarwood**; needs rebase (branch predates Alpha-2 launcherHooks rename). Suggested approver iholder101.
- Proposal: `PluginSpec.launcherImage`; virt-controller evaluates each Plugin's `spec.condition` against VMI at render time; first match in alphabetical plugin name wins; substitutes compute image. "No admission webhook, no TLS, no DaemonSet." Use case: kubevirt-aie (GPU passthrough needing IOMMUFD-capable libvirt/QEMU). Related discussion PR #407.
- Discussion:
  - michalskrivanek 2026-08-27 https://github.com/kubevirt/enhancements/pull/436#issuecomment-5438151216 "I like it ... requires only minimal changes on kubvirt side".
  - harshitgupta1337 2026-09-15 https://github.com/kubevirt/enhancements/pull/436#issuecomment-5683303616 "something we are proposing in #311 as well" — node-labeller uses default launcher image so "the capabilities advertised by node labeler might not match the ones that the custom launcher could actually serve"; cluster-wide override exists via virt-operator `VIRT_LAUNCHER_IMAGE` env.
  - lyarwood 2026-09-15 https://github.com/kubevirt/enhancements/pull/436#issuecomment-5686376560 "there are numerous foot guns here but my understanding is that the assumption with plugins is that the author knows best"; "In my specific kubevirt-aie use case the capabilities should match but the runtime behaviour is vastly different."
- Relevance: image swap only; replacement image must remain protocol-compatible virt-launcher (cmd socket, api.Domain, libvirt-based migration). Pod security context (UID 107 etc.) unchanged.

---
## PR #493 — VEP-491: Authenticate virt-launcher command sockets
- OPEN, created 2026-10-09, author **jean-edouard**. No human comments (reviews happened on #494; author asks to prioritise #493 on 2026-11-09). Alpha v1.11, gate `LauncherSocketAuthentication` (shared with 492).
- Contract: new gRPC service `CmdAuth` with single RPC `Authenticate` on the launcher's existing gRPC server (alongside `Cmd`, `CmdInfo`); returns projected SA token from `/var/run/secrets/tokens/cmd-auth-token`, audience `kubevirt.io/cmd-auth`, 1h expiry. virt-launcher pod gets projected token volume and `serviceAccountName: default` **unconditionally** (ungated). virt-handler: TokenReview -> check audience -> `authentication.kubernetes.io/pod-uid` == UID in socket path `/pods/<podUID>/volumes/kubernetes.io~empty-dir/sockets/launcher-sock` -> pod UID in `VMI.Status.ActivePods`. New RBAC tokenreviews/create for virt-handler.
- **"A virt-launcher that does not serve `CmdAuth` is rejected. There is no fallback, by design."** Unimplemented => hard reject.
- Third-party implication: any alternative launcher talking to virt-handler over the launcher socket must implement `CmdAuth.Authenticate`, mount the projected token, sit at the standard socket path, and be in ActivePods (i.e. created by virt-controller with ownerRef). A non-KubeVirt launcher/agent on the node would be rejected once the gate is on (beta = on by default per VEP-229). Also "generic enough to be reused for other handler-launcher channels" (notify pipe deferred).

## PR #494 — VEP-492: Replace ghost record cache with VMI-based launcher discovery
- OPEN, created 2026-10-09, author **jean-edouard**. Reviewers: alancaldelas (detailed), vladikr, xpivarc (/cc, capacity in Nov), fanzhangio (/cc).
- Replace on-disk `GhostRecordStore` with iteration of `VMI.Status.ActivePods` (node filter + socket existence) -> CmdAuth -> `CmdInfo.Info` -> `Cmd.GetDomain` -> domain informer event. "virt-handler never reads VMI-related info from disk." Non-goal: "Changing the gRPC command channel protocol. The existing `Cmd`, `CmdInfo`, and `CmdAuth` services remain unchanged."
- Discussion:
  - vladikr 2026-10-20 https://github.com/kubevirt/enhancements/pull/494#issuecomment-6281228544 "since the early days, we followed least privilege for KubeVirt components ... virt-handler only manages the VMI. It should not need to interact with the cluster-level components ... That's why ghost records were needed." Objects to pod informer and API-server dependency; asks for caching; "Pod delete cannot mean VMI cleanup" during migration.
  - vladikr 2026-10-19 https://github.com/kubevirt/enhancements/pull/494#discussion_r4319874097 "any namespace that can create a Pod can set kubevirt.io=virt-launcher. The label is not a capability." -> requires ActivePods/ownerRef check (adopted into 491).
  - jean-edouard 2026-10-20 https://github.com/kubevirt/enhancements/pull/494#issuecomment-6297759862 "Agreed, no pod informer. The updated VEP uses the existing VMI informers and `VMI.Status.ActivePods`."
  - alancaldelas 2026-10-19/11-02: rollback of checkpoint files, `handleStaleSocketConnections`, auth failures must stay recoverable (not IrrecoverableError), TokenReview RBAC, List ordering vs VMI informer sync. All marked addressed 2026-11-09.
- Third-party implication: the cmd-socket protocol (Cmd/CmdInfo/CmdAuth, GetDomain returning api.Domain) is entrenched as the virt-handler<->launcher contract; discovery is bound to the fixed socket path inside the launcher pod's emptyDir and to ActivePods. A third-party stack keeping a virt-launcher-compatible shim inherits these; one replacing the handler-side logic (VEP 515 plugin) would need its own equivalent auth.

---
## Cross-cutting constraints for a third-party (e.g. Xen/XCP-ng) stack
1. Launcher pod: rendered from default libvirt pod (UID 107 "qemu user" default in VEP 359 Options), then plugin may rewrite (VEP 487); core validation forbids unauthorized hostPath/privilege/device/SA escalation — a Xen launcher needing /dev/xen/* or host access must be allowed by "effective cluster policy" (undefined).
2. Launcher protocol to virt-handler: Cmd/CmdInfo/CmdAuth gRPC on `/pods/<uid>/volumes/kubernetes.io~empty-dir/sockets/launcher-sock`, GetDomain -> api.Domain; CmdAuth mandatory, no fallback (VEP 491/492). VEP 515 is the proposed escape (move stack-specific virt-handler logic to plugin) but has no review yet.
3. Node capabilities: QEMU/x86-shaped RPC set (Hyper-V features, machine types, CPU models, TSC, SEV) in #314; hypervisor char device declared per stack (`/dev/kvm` example); per-stack DaemonSet by virt-operator.
4. Structured plugins (VEP 190): libvirt-bound hooks (DomainSpec from libvirt-go, CreateWithFlags, MigrateToURI3); cannot swap VMM. Maintainers (vladikr) want hooks "backend aware" given multi-hypervisor work.
5. No Xen/libxl/XCP-ng mention anywhere in these PRs; OpenVMM/MSHV is the only named alternative stack (VEP 487 examples).
