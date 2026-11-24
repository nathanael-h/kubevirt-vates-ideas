# Implementation status: plugin-based virt stack (VEP 82/487/515/359/190) + Xen — kubevirt/kubevirt
Checked 2026-11-16. Local clone ~/src/kubevirt at origin/main 3a1a19f21e (2026-11-15). Raw data: /tmp/veps/raw_search.txt, pr_details.txt, repos.txt

## VEP tracking issues (kubevirt/enhancements)
- enh#82 OPEN (2025-08-11, harshitgupta1337) "Plugin-based generalization of KubeVirt's virtualization stack" — label lifecycle/rotten; umbrella PR enh#311 "Pluggable Virt-Stack Components" open (2026-05-14); original PR enh#83 closed.
- enh#487 OPEN (2026-10-05, harshitgupta1337) "Pluggable virt-launcher Pod rendering in virt-controller"; design PR enh#488 open.
- enh#515 OPEN (2026-11-09, harshitgupta1337) "Virt-Runtime Plugin for Virt-Handler"; design PR enh#516 open.
- enh#359 OPEN (2026-06-29, vladikr) "Public Pod Rendering API for Standalone VM Execution (pkg/render)".
- enh#190 OPEN (2026-01-29, iholder101) "Structured KubeVirt Plugins"; enh#407 merged (Alpha 2 for v1.10: PreBoot/PreMigrationSource); enh#436 open (lyarwood, 2026-08-24) "spec.launcherImage for plugin-driven launcher image selection"; enh#448 closed (Runtime Domain Reconciliation).
- enh#97 OPEN (2025-10-08, vyta) "Introduce abstraction to enable alternative hypervisors" (the merged mshv work).

## GitHub search results (kubevirt/kubevirt)
Zero hits (PRs and issues): VirtualizationStackPlugin, PluggableVirtualizationStack, pluggable launcher, openvmm, xcp-ng, GetVmmVersion, migrationEndpoints, "hypervisor plugin", "VEP 487", "VEP 515", "VEP 82".
"virt-runtime" hits are all unrelated full-text noise. => VEP 82/487/515 have NO code PRs in kubevirt/kubevirt yet (harshitgupta1337's PR list has nothing after #17670, closed 2026-05).

### VEP 97 multi-hypervisor abstraction (merged, harshitgupta1337 unless noted)
- #16326 merged 2025-12-10 Add HypervisorConfigurations field to KubeVirtConfiguration CR (FG ConfigurableHypervisor, Alpha)
- #16635 merged 2026-02-14 Decouple virt-launcher rendering from KVM w/ LauncherResourceRenderer interface under pkg/hypervisor (+845/-526)
- #16818 merged 2026-02-11 Decouple Node Labeler from KVM
- #16836 merged 2026-02-13 Decouple virt-handler from KVM
- #16905 merged 2026-03-04 Decouple virt-launcher from KVM (MakeDomainBuilder) (+623/-426)
- #16927 merged 2026-03-05 Implement HyperV-Direct (mshv) backend (+1310/-31); backported #17050 release-1.8
- #17224 merged Decouple functests infra from KVM; #17223 hypervisor-aware migration-target overhead
- #17069 merged 2026-03 (dasionov) common domain builder for KVM and mshv; #17296 (orelmisan) break converter<->pkg/hypervisor cycle
- #16256 closed [PoC] Extensible Defaults for multi-hypervisor; #17670 closed Capability Discovery for FG validation; #12827 closed (2024) mshv refactor
- Issues: #17815, #17796, #17855 (mshv), all closed.

### VEP 190 structured plugins (iholder101, merged)
- #17790 merged ~2026-06-07 Plugin CRD API types + Plugins FG (Alpha)
- #17897 merged 2026-06-14 Domain CEL-based plugin hooks (sparse CEL value layer + deep merge into domain) +2402
- #18102 merged 2026-06-11 Domain sidecar-based plugin hooks (gRPC over unix socket)
- #18001 merged 2026-06-01 Plugin node hooks (virt-handler executes node hooks)
- #18129 RBAC; #18414/#18457/#18148 fixes; #18892 cleanup
- #19160 merged 2026-09-17 rename domainHooks->launcherHooks, add GuestDefinition hook point
- #19403 merged 2026-10-21 PreBoot + PreMigrationSource launcher hook points (+4099/-928). PreMigrationSource gets libvirt migration flags + DomainMigrateParameters JSON and returns modified ones.
- #19720 (2026-11-02), #19723, #19724 (2026-11-03) bugfixes, backported to release-1.10 (#19771, #19862, #19863) => Plugins shipped Alpha in v1.9/v1.10.
- Open: #19778 flaky test fix; #18733 (vladikr, 2026-08-06) dynamic Linux capability propagation for plugins (+514); #19359 (HarshithaMS005) virtio queue cap plugin sidecar (VEP 422 PoC).

### VEP 359 pkg/render (vladikr / lyarwood)
- #18277 closed 2026-06-29 first attempt
- #19233 merged ~2026-10-08 Decouple defaults/mutators/TemplateService from *ClusterConfig
- #19234 merged 2026-10-21 pkg/render shared VM-to-Pod pipeline used by virt-controller (+1536) — PodFromVM/PodFromVMI/VMIFromVM/PrepareVMI/LaunchManifest; NOT moved to staging.
- #19385 merged 2026-10-22 apply instancetype/preference offline
- #19553 OPEN (vladikr, 2026-10-20) share controller VMI preparation with offline render (+1868)
- #19565 OPEN (lyarwood, 2026-10-21) OnlineRenderer/OfflineRenderer sharing (+1489/-797)
- consumer: github.com/vladikr/kubevirt-vm-to-pod (6★)

### Other hypervisors
- #8056 closed 2022-07-06 (sboeuf) [RFC] Cloud Hypervisor integration POC (+24943, replaced libvirt in virt-launcher with CH; never meant to merge)
- issue #7163 OPEN (2022-02-01) "Please add Cloud-hypervisor" — frozen; xpivarc: "could be easier in the future"
- issue #6577 closed 2022-03 (zhang10609, Arm) "Kubevirt with type-1 hypervisor (Xen)" — Arm PoC via libvirt libxl: start/stop/pause/console worked; no hotplug, no virtio disks; dom0 model concern; kubevirt-dev thread https://groups.google.com/g/kubevirt-dev/c/C6cUgzTOsVg ; auto-closed rotten.
- issue #15280 closed 2026-08-22 "Project scope: QEMU only, or other libvirt-supported hypervisors?" — vladikr pointed at VEP 97.
- "xen"/"libxl" other hits are unrelated (Windows drivers, logs).

## Local code (origin/main 3a1a19f21e)
Absent: VirtualizationStackPlugin, PluggableVirtualizationStack, /var/run/kubevirt/virt-runtime socket dir, GetVmmVersion, migrationEndpoints, LauncherResourceRenderer (renamed), any VEP 82/487/515 reference, any xen/libxl backend.
Present:
- pkg/hypervisor/: virt-runtime.go (in-tree `VirtRuntime` interface {HandleHousekeeping, AdjustResources}, switch on hypervisor name -> kvm|mshv; this is the in-tree thing VEP 515 would make pluggable), launcherhypervisorresources.go (`LauncherHypervisorResources` {GetHypervisorDevice, GetMemoryOverhead}), hypervisornodeinformation.go, kvm/, mshv/ (hypervisorbackend.go, runtime.go, realtime.go), common/
- staging/src/kubevirt.io/api/core/v1/types.go:3355 `Hypervisors []HypervisorConfiguration`; :3423 KvmHypervisorName="kvm", HyperVDirectHypervisorName="hyperv-direct"; enum kvm;hyperv-direct
- pkg/virt-config/featuregate/active.go: ConfigurableHypervisor (Alpha, l.190/383), Plugins (Alpha, l.257/395)
- VEP 190: staging/src/kubevirt.io/api/plugin/v1alpha1/types.go (Plugin CRD: condition, failureStrategy, launcherHooks[cel|sidecar], nodeHooks, admission refs; LauncherHookPoint GuestDefinition/PreBoot/PreMigrationSource; NodeHookPoint PreVMStart/PostVMStart/OnVMStop/PostVMStop/PreMigrationSource/PreMigrationTarget/PostMigrationTarget); pkg/hooks/plugins/v1alpha1/api.proto (NodeHookService.ExecuteNodeHook; LauncherHookService.GuestDefinition/PreBoot/PreMigrationSource); pkg/virt-launcher/virtwrap/plugins/{pre_boot.go,pre_migration_source.go,cel/}; pkg/virt-handler/plugins/manager.go; pkg/plugins/cel/evaluator.go; cmd/plugin-sidecars/test-launcher-hook; cmd/example-node-hook-plugin; tests/plugin_test.go
- VEP 359: pkg/render/{render.go,vmi.go,config.go,instancetype.go} — Options{LauncherImage, FeatureGates, Architecture, NetworkBindings, PVCs, Instancetype, Preference...}; `ManifestRenderer` interface ("a future virt-launcher plugin can implement ManifestRenderer and be passed in instead" — hook point for VEP 487); internal pkg, not staging.

## Alternate-stack repos
- kubeswift-io/kubeswift ★122, pushed 2026-11-16 "Kubernetes-native VM orchestration on Cloud Hypervisor" (+ CAPI provider, UI, spin, gpucellpool) — independent, not a KubeVirt plugin
- smartxworks/virtink ★613, last push 2025-10-09 — Cloud Hypervisor on k8s (mostly dormant)
- Mirantis/virtlet ★764, last push 2020-04 — dead CRI VM runtime
- vladikr/kubevirt-vm-to-pod ★6 (2026-07-08) — VEP 359 consumer
- zyvorai/veyron ★5 (2026-11-15) "Real VMs on Kubernetes, no pods pretending"
- No repo found for "kubevirt xen", "kubevirt cloud-hypervisor", "kubevirt plugin virt-launcher", "kubevirt openvmm", "kubevirt mshv".

## Xen side
- No xen-devel / Xen Project KubeVirt activity found. Only Xen-in-KubeVirt attempt: Arm 2021 (#6577 + kubevirt-dev thread).
- Vates k8s work is "k8s on XCP-ng", not "Xen under KubeVirt": vatesfr/xenorchestra-csi-driver ★19 (active, 2026-11-12), xenorchestra-cloud-controller-manager, vatesfr/vates-kube-os (immutable node OS for Vates CAPI providers), terraform provider, XO k8s recipe (xen-orchestra#6842, #7179).
- kata-containers #11154 open (2025-04) "Kata Containers with a Type-1 Hypervisor" (CoCo isolation motivation); kata has no Xen backend.
