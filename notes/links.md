# Reference links: Xen / XCP-ng / Xen Orchestra under KubeVirt

Every link below was checked on 2026-11-16 with `curl -sL` (HTTP 200 after redirects) or `gh api`. A few sites reject bots; those are marked.
Links that failed were removed. The removed URLs are listed at the end.

## Confirmed facts

- **libvirt: "Hyper-V virttype support for Qemu domains"** first appeared in **libvirt v11.10.0 (2025-12-01)**. The libvirt.org/news.html entry says: "requires Qemu version 10.2.0 or later and is available on Linux hosts where the /dev/mshv is present". libvirt v12.9.0 (2026-11-02) followed with "qemu: Consider vhost net for MSHV accelerator".
- **QEMU MSHV accelerator**: first in **QEMU 10.2**. The ChangeLog/10.2 entry says: "Support for a new accelerator, MSHV, which lets you create VMs from a Hyper-V guest without using nested virtualization". `accel/mshv/` exists at tag v10.2.0 and not at v10.1.0. The QEMU accelerator table lists "MSHV: Linux (as dom0), x86".
- **Linux `mshv_root` (/dev/mshv root-partition driver)**: first in **Linux 6.15**. `drivers/hv/mshv_root_main.c` exists at tag v6.15 and not at v6.14. The driver is enabled with CONFIG_MSHV_ROOT, and its uAPI is in `include/uapi/linux/mshv.h`.
- **QEMU Xen-on-KVM emulation**: first in **QEMU 8.0**. ChangeLog/8.0 says: "Add support for Xen guests under KVM with Linux v5.12+". `hw/i386/kvm/xen_evtchn.c` exists at tag v8.0.0 and not at v7.2.0.
- **KubeVirt MSHV backend**: kubevirt/kubevirt PR #16927 "Implement HyperV-Direct (mshv) backend" merged 2026-03-05. The release-1.8 backport, PR #17050, merged 2026-03-07. The design is VEP 97, "Introduce abstraction to enable alternative hypervisors" (`veps/sig-compute/97-hypervisor-abstraction/vep.md`). The follow-up is VEP 82, "Plugin-based generalization of KubeVirt's virtualization stack" (issue #82 and PR #311, both still open). Related open VEPs: 161 (hypervisor feature discovery) and 190 (structured plugins).
- **Cluster API provider repo**: https://github.com/vatesfr/cluster-api-provider-vates (public, not archived). Its description reads: "Cluster API provider implementation for Vates VMS (XCP-ng and Xen Orchestra)". `vatesfr/cluster-api-provider-xenorchestra` does not exist (404).
- **XO REST API source**: `@xen-orchestra/rest-api` in vatesfr/xen-orchestra. It is TypeScript built with tsoa (`tsoa.json`, `src/`, `docs/guidelines.md`).
- **Xen Go bindings**: package `xenbits.xenproject.org/git-http/xen.git/tools/golang/xenlight`. It wraps libxl through cgo, much of it generated from the libxl IDL by `gengotypes.py`, and its status is still "experimental".

## 1. Xen Project

- [Xen Project home](https://xenproject.org/): project portal. (verified 200, 2026-11-16)
- [Xen Project blog](https://xenproject.org/blog/): release announcements and technical posts. (verified 200, 2026-11-16)
- [Wiki: Dom0](https://wiki.xenproject.org/wiki/Dom0): the privileged control domain that runs the toolstack and backend drivers. (verified 200, 2026-11-16)
- [Wiki: Xen Project Software Overview](https://wiki.xenproject.org/wiki/Xen_Project_Software_Overview): architecture overview covering the hypervisor, Dom0, toolstacks, PV/HVM/PVH, QEMU and xenstore. (verified 200, 2026-11-16)
- [Wiki: Choice of Toolstacks](https://wiki.xenproject.org/wiki/Choice_of_Toolstacks): compares xl/libxl, xapi (XCP-ng/XenServer) and libvirt. (verified 200, 2026-11-16)
- [Wiki: Understanding the Virtualization Spectrum](https://wiki.xenproject.org/wiki/Understanding_the_Virtualization_Spectrum): PV vs HVM vs PVH, and which parts are emulated vs paravirtualized. (verified 200, 2026-11-16)
- [Wiki: Linux PVH](https://wiki.xenproject.org/wiki/Linux_PVH): PVH guest mode with no QEMU and HW-assisted paging. (verified 200, 2026-11-16)
- [xenbits: PVH spec (misc/pvh.html)](https://xenbits.xen.org/docs/unstable/misc/pvh.html): the PVH boot ABI. (verified 200, 2026-11-16)
- [Wiki: Device Model Stub Domains](https://wiki.xenproject.org/wiki/Device_Model_Stub_Domains): runs QEMU in a dedicated stubdomain instead of Dom0. (verified 200, 2026-11-16)
- [xenbits: misc/stubdom.txt](https://xenbits.xen.org/docs/unstable/misc/stubdom.txt): reference for building and configuring stubdoms. (verified 200, 2026-11-16)
- [xenbits: QEMU Deprivileging / dm_restrict](https://xenbits.xen.org/docs/unstable/features/qemu-deprivilege.html): `dm_restrict=1` runs QEMU in Dom0 under a per-domain UID with chroot and namespaces. (verified 200, 2026-11-16)
- [Blog: What's new in Xen 4.12](https://xenproject.org/blog/whats-new-in-xen-4-12/): QEMU deprivilege was vastly improved, with migration support and chroot/RLIMIT/namespace hardening. (verified 200, 2026-11-16)
- [Blog: What's new in Xen 4.11](https://xenproject.org/blog/whats-new-in-the-xen-project-hypervisor-4-11/): introduces experimental PVH Dom0 and PV-in-PVH, removing QEMU from the TCB. (verified 200, 2026-11-16)
- [Wiki: XSM-FLASK](https://wiki.xenproject.org/wiki/Xen_Security_Modules_:_XSM-FLASK): mandatory access control and disaggregation policy. (verified 200, 2026-11-16)
- [xenbits: misc/xsm-flask.txt](https://xenbits.xen.org/docs/unstable/misc/xsm-flask.txt): in-tree FLASK documentation. (verified 200, 2026-11-16)
- [Wiki: Xen Project Schedulers](https://wiki.xenproject.org/wiki/Xen_Project_Schedulers): Credit, Credit2, RTDS, ARINC653 and null. (verified 200, 2026-11-16)
- [Wiki: Credit2 Scheduler](https://wiki.xenproject.org/wiki/Credit2_Scheduler_Development): design of the Credit2 scheduler, the current default. (verified 200, 2026-11-16)
- [Wiki: Cpupools Howto](https://wiki.xenproject.org/wiki/Cpupools_Howto): partitions pCPUs into pools, each with its own scheduler. (verified 200, 2026-11-16)
- [Wiki: XenStore](https://wiki.xenproject.org/wiki/XenStore): the shared config/state tree used by toolstacks and split drivers. (verified 200, 2026-11-16)
- [xenbits: misc/xenstore.txt](https://xenbits.xen.org/docs/unstable/misc/xenstore.txt): the xenstore wire protocol. (verified 200, 2026-11-16)
- [Wiki: PV Drivers](https://wiki.xenproject.org/wiki/PV_Drivers): the split frontend/backend driver model (netfront/netback, blkfront/blkback). (verified 200, 2026-11-16)
- [Wiki: Xen Networking](https://wiki.xenproject.org/wiki/Xen_Networking): netback vifs, bridge and OVS setups. (verified 200, 2026-11-16)
- [xenbits: misc/qemu-backends.txt](https://xenbits.xen.org/docs/unstable/misc/qemu-backends.txt): QEMU as a PV backend (qdisk). (verified 200, 2026-11-16)
- [xenbits: misc/block-scripts.txt](https://xenbits.xen.org/docs/unstable/misc/block-scripts.txt): the contract for blkback hotplug scripts. (verified 200, 2026-11-16)
- [Wiki: Driver Domain](https://wiki.xenproject.org/wiki/Driver_Domain): runs backends outside Dom0. (verified 200, 2026-11-16)
- [Wiki: Migration](https://wiki.xenproject.org/wiki/Migration): live migration with xl. (verified 200, 2026-11-16)
- [Wiki: Xen ARM with Virtualization Extensions](https://wiki.xenproject.org/wiki/Xen_ARM_with_Virtualization_Extensions): Xen on Arm, which has no QEMU or PV distinction. (verified 200, 2026-11-16)
- [Wiki: Xen on ARM and Dom0less](https://wiki.xenproject.org/wiki/Xen_on_ARM_and_Dom0less) and [xenbits: dom0less](https://xenbits.xen.org/docs/unstable/features/dom0less.html): boot-time domains without Dom0. (both verified 200, 2026-11-16)
- [Wiki: RunX](https://wiki.xenproject.org/wiki/RunX): an OCI runtime that starts containers as Xen VMs. (verified 200, 2026-11-16)
- [xl.cfg(5)](https://xenbits.xen.org/docs/unstable/man/xl.cfg.5.html): domain config reference (type=pv/pvh/hvm, dm_restrict, device_model_stubdomain_override, disks, vifs). (verified 200, 2026-11-16)
- [xl.conf(5)](https://xenbits.xen.org/docs/unstable/man/xl.conf.5.html): global xl settings. (verified 200, 2026-11-16)
- [xl(1)](https://xenbits.xen.org/docs/unstable/man/xl.1.html): xl CLI reference (create, migrate, cpupool-*, sched-*). (verified 200, 2026-11-16)
- [SUPPORT.md (rendered)](https://xenbits.xen.org/docs/unstable/SUPPORT.html) and [SUPPORT.md in gitweb](https://xenbits.xen.org/gitweb/?p=xen.git;a=blob;f=SUPPORT.md;hb=HEAD): support and security status for each feature. (verified 200, 2026-11-16)
- [Xen command line](https://xenbits.xen.org/docs/unstable/misc/xen-command-line.html): hypervisor boot options (dom0_mem, sched=, ...). (verified 200, 2026-11-16)
- [Go bindings: xenlight on pkg.go.dev](https://pkg.go.dev/xenbits.xenproject.org/git-http/xen.git/tools/golang/xenlight): cgo bindings to libxl, experimental. (verified 200, 2026-11-16)
- [Go bindings source tree](https://xenbits.xen.org/gitweb/?p=xen.git;a=tree;f=tools/golang/xenlight;hb=HEAD): `tools/golang/xenlight`, including the gengotypes.py generator. (verified 200, 2026-11-16)
- [xen-devel archives](https://lists.xenproject.org/archives/html/xen-devel/): the development mailing list. I found no Kubernetes-specific design thread on it. (verified 200, 2026-11-16)

## 2. libvirt (Xen/libxl, Hyper-V/MSHV)

- [libvirt: Xen (libxl) driver](https://libvirt.org/drvxen.html): libvirt's libxl-based Xen driver, with URIs, config and capabilities. (verified 200, 2026-11-16)
- [virtxend(8)](https://libvirt.org/manpages/virtxend.html): the modular libvirt daemon for the Xen driver. (verified 200, 2026-11-16)
- [libvirt daemons](https://libvirt.org/daemons.html): monolithic libvirtd vs modular virt*d daemons. (verified 200, 2026-11-16)
- [libvirt drivers list](https://libvirt.org/drivers.html): all hypervisor drivers (QEMU/KVM, Xen, CH, Hyper-V, ...). (verified 200, 2026-11-16)
- [libvirt news](https://libvirt.org/news.html): v11.10.0 adds the Hyper-V virttype for QEMU domains (QEMU ≥ 10.2, /dev/mshv), and v12.9.0 adds vhost-net for MSHV. (verified 200, 2026-11-16)
- [libvirt: Cloud Hypervisor driver](https://libvirt.org/drvch.html): the CH driver, which can also run on MSHV. (verified 200, 2026-11-16)
- [libvirt: Hyper-V driver](https://libvirt.org/drvhyperv.html): the legacy WMI-based driver for Windows Hyper-V hosts. It is not the same thing as the QEMU mshv virttype. (verified 200, 2026-11-16)
- [libvirt domain XML format](https://libvirt.org/formatdomain.html): the `<domain type=...>` schema shared by all drivers. (verified 200, 2026-11-16)

## 3. XCP-ng

- [XCP-ng docs](https://docs.xcp-ng.org/): official documentation. (verified 200, 2026-11-16)
- [Architecture](https://docs.xcp-ng.org/project/architecture/): Xen, Dom0, xapi, xenopsd, SMAPI, OVS and how they fit together. (verified 200, 2026-11-16)
- [Storage](https://docs.xcp-ng.org/storage/): SR types, SMAPIv1 vs v3, QCOW2 on SMAPIv1. (verified 200, 2026-11-16)
- [Networking](https://docs.xcp-ng.org/networking/): Open vSwitch-based networking, VLANs, bonds and SDN. (verified 200, 2026-11-16)
- [Management](https://docs.xcp-ng.org/management/): xe CLI and XO management. (verified 200, 2026-11-16)
- [XO API section in the XCP-ng docs](https://docs.xcp-ng.org/management/manage-at-scale/xo-api/): automation through XO's APIs. (verified 200, 2026-11-16)
- [Releases](https://docs.xcp-ng.org/releases/): release notes, including 8.3 LTS on Xen 4.17. (verified 200, 2026-11-16)
- [XCP-ng blog](https://xcp-ng.org/blog/): project blog. (verified 200, 2026-11-16)
- [Blog: Understanding the storage stack in XCP-ng](https://xcp-ng.org/blog/2022/06/02/understanding-the-storage-stack-in-xcp-ng/): SMAPIv1 vs v3, and volume vs datapath plugins. (verified 200, 2026-11-16)
- [Blog: DevBlog SMAPIv3](https://xcp-ng.org/blog/2019/09/19/xcp-ng-devblog-smapiv3/): the SMAPIv3 plugin model and xapi-storage-script. (verified 200, 2026-11-16)
- [Blog: ZFS-ng, an intro on SMAPIv3](https://xcp-ng.org/blog/2022/09/23/zfs-ng-an-intro-on-smapiv3/): a ZFS volume plugin with a raw tapdisk datapath. (verified 200, 2026-11-16)
- [Blog: First SMAPIv3 driver in preview](https://xcp-ng.org/blog/2024/04/19/first-smapiv3-driver-is-available-in-preview/): the ZFS SMAPIv3 driver in 8.3. (verified 200, 2026-11-16)
- [Blog: storage tag](https://xcp-ng.org/blog/tag/storage/): index that includes the QCOW2 posts. (verified 200, 2026-11-16)
- [Blog: RunX, next generation secured containers](https://xcp-ng.org/blog/2021/09/14/runx-next-generation-secured-containers/): runs containers as Xen VMs. (verified 200, 2026-11-16)
- [Blog: Making Rust a first-class citizen for Xen](https://xcp-ng.org/blog/2024/11/26/making-rust-a-first-class-citizen-for-xen/): xenstore-rs, xcp-metrics, and plans for a new low-level toolstack to replace libxl. (verified 200, 2026-11-16)
- [Blog: Updates on the Rust guest tools](https://xcp-ng.org/blog/2023/10/12/updates-on-the-rust-guest-tools/): the Rust xen-guest-agent. (verified 200, 2026-11-16)
- [xen-guest-agent (GitLab)](https://gitlab.com/xen-project/xen-guest-agent): Rust guest agent repository. (verified 200, 2026-11-16)
- [github.com/xcp-ng](https://github.com/xcp-ng): XCP-ng GitHub organisation. (verified 200, 2026-11-16)
- [xcp-ng/sm](https://github.com/xcp-ng/sm): XCP-ng fork of the SMAPIv1 storage manager. (verified 200, 2026-11-16)
- [xcp-ng/xcp-ng-xapi-storage](https://github.com/xcp-ng/xcp-ng-xapi-storage): SMAPIv3 plugins. (verified 200, 2026-11-16)

## 4. Xen Orchestra and Vates Kubernetes

- [XO docs](https://docs.xen-orchestra.com/): official documentation. (verified 200, 2026-11-16)
- [XO architecture](https://docs.xen-orchestra.com/architecture): xo-server, xo-web and how XO talks to xapi. (verified 200, 2026-11-16)
- [XO REST API docs](https://docs.xen-orchestra.com/restapi): REST API (`/rest/v0`) usage, auth tokens and collections. (verified 200, 2026-11-16)
- [REST API source: @xen-orchestra/rest-api](https://github.com/vatesfr/xen-orchestra/tree/master/@xen-orchestra/rest-api): TypeScript/tsoa implementation. (verified 200, 2026-11-16)
- [XO Lite source: @xen-orchestra/lite](https://github.com/vatesfr/xen-orchestra/tree/master/@xen-orchestra/lite): the host-embedded UI. I found no dedicated docs page (`/xo-lite` returns 404). (verified 200, 2026-11-16)
- [vatesfr/xen-orchestra](https://github.com/vatesfr/xen-orchestra): XO monorepo. (verified 200, 2026-11-16)
- [Deploy Kubernetes with recipes](https://docs.xen-orchestra.com/automation/kubernetes): XO Hub recipe for a MicroK8s cluster that auto-deploys the XO CCM. (verified 200, 2026-11-16)
- [Same recipe on docs.vates.tech](https://docs.vates.tech/devops-tools/kubernetes/): Vates docs mirror, including how to refresh the CCM token. (verified 200, 2026-11-16)
- [XO advanced features / recipes](https://docs.xen-orchestra.com/manage-your-infrastructure/advanced): overview of the available recipes. (verified 200, 2026-11-16)
- [vatesfr/xenorchestra-csi-driver](https://github.com/vatesfr/xenorchestra-csi-driver): CSI driver that provisions VDIs through XO. It depends on CCM topology labels. (verified 200, 2026-11-16)
- [vatesfr/xenorchestra-cloud-controller-manager](https://github.com/vatesfr/xenorchestra-cloud-controller-manager): Kubernetes CCM for XO. (verified 200, 2026-11-16)
- [vatesfr/cluster-api-provider-vates](https://github.com/vatesfr/cluster-api-provider-vates): Cluster API infrastructure provider for XCP-ng/XO. (verified 200, 2026-11-16)
- [vatesfr/vates-kube-os](https://github.com/vatesfr/vates-kube-os): experimental immutable Kubernetes node OS used by the Vates CAPI providers. (verified 200, 2026-11-16)
- [vatesfr/terraform-provider-xenorchestra](https://github.com/vatesfr/terraform-provider-xenorchestra): Terraform provider. (verified 200, 2026-11-16)
- [Blog: XO 6.5](https://xen-orchestra.com/blog/xen-orchestra-6-5/): new CSI release and the first Cluster API provider demonstrator. (verified 200, 2026-11-16)
- [Blog: VirtOps#6, create a Kubernetes cluster in minutes](https://xen-orchestra.com/blog/virtops-6-create-a-kubernetes-cluster-in-minutes/): walkthrough of the Kubernetes recipe. (verified 200, 2026-11-16)
- [Blog: DevBlog #5, Kubernetes cluster on XO](https://xen-orchestra.com/blog/devblog-5-kubernetes-clutser-on-xo/): how the recipe works internally. (verified 200, 2026-11-16)
- [Forum: XO CSI for Kubernetes](https://xcp-ng.org/forum/topic/11526/xen-orchestra-container-storage-interface-csi-for-kubernetes): CSI/CCM release thread (v1.0.0-rc.1, image names). (verified 200, 2026-11-16)

## 5. xapi, xenopsd, squeezed and SMAPI

- [xapi-project docs (new-docs)](https://xapi-project.github.io/new-docs/): toolstack documentation hub. (verified 200, 2026-11-16)
- [Toolstack overview](https://xapi-project.github.io/new-docs/toolstack/) and [features](https://xapi-project.github.io/new-docs/toolstack/features/): the daemons and how they interact. (both verified 200, 2026-11-16)
- [xapi](https://xapi-project.github.io/new-docs/xapi/): the xapi daemon, its database and the XenAPI. (verified 200, 2026-11-16)
- [xapi storage](https://xapi-project.github.io/new-docs/xapi/storage/): the storage layer in xapi (SMAPI). (verified 200, 2026-11-16)
- [XenAPI reference](https://xapi-project.github.io/new-docs/xen-api/): classes, fields and messages. (verified 200, 2026-11-16)
- [xenopsd](https://xapi-project.github.io/new-docs/xenopsd/) and [xenopsd architecture](https://xapi-project.github.io/new-docs/xenopsd/architecture/): the domain manager with pluggable backends (xc/libxl). (both verified 200, 2026-11-16)
- [squeezed](https://xapi-project.github.io/new-docs/squeezed/) and [squeezed architecture](https://xapi-project.github.io/new-docs/squeezed/architecture/): the memory ballooning daemon. (both verified 200, 2026-11-16)
- [Design docs](https://xapi-project.github.io/new-docs/design/): xapi design proposals. (verified 200, 2026-11-16)
- [xapi-storage (SMAPIv3 API docs)](https://xapi-project.github.io/xapi-storage/): volume and datapath plugin interfaces. (verified 200, 2026-11-16)
- [xapi-project.github.io](https://xapi-project.github.io/): legacy docs root. (verified 200, 2026-11-16)
- [xapi-project/xen-api](https://github.com/xapi-project/xen-api): xapi and xenopsd source (OCaml). (verified 200, 2026-11-16)
- [xapi-project/sm](https://github.com/xapi-project/sm): upstream SMAPIv1 storage manager. (verified 200, 2026-11-16)

## 6. KubeVirt

- [User guide](https://kubevirt.io/user-guide/): official docs. (verified 200, 2026-11-16)
- [Architecture](https://kubevirt.io/user-guide/architecture/): virt-api, virt-controller, virt-handler, virt-launcher and libvirt/QEMU. (verified 200, 2026-11-16)
- [Hook sidecar](https://kubevirt.io/user-guide/user_workloads/hook-sidecar/): sidecars that mutate the libvirt domain XML or cloud-init before launch. (verified 200, 2026-11-16)
- [Release notes](https://kubevirt.io/user-guide/release_notes/): includes v1.8 "Add MSHV backend for multi-hypervisor support interfaces". (verified 200, 2026-11-16)
- [docs/components.md](https://github.com/kubevirt/kubevirt/blob/main/docs/components.md): in-repo component breakdown. (verified 200, 2026-11-16)
- [docs/architecture.md](https://github.com/kubevirt/kubevirt/blob/main/docs/architecture.md): in-repo architecture and design rationale. (verified 200, 2026-11-16)
- [kubevirt/enhancements](https://github.com/kubevirt/enhancements) and [README (VEP process)](https://github.com/kubevirt/enhancements/blob/main/README.md): how VEPs are proposed, tracked and graduated. (both verified 200, 2026-11-16)
- [VEP 97 issue: abstraction for alternative hypervisors](https://github.com/kubevirt/enhancements/issues/97) and [VEP 97 doc](https://github.com/kubevirt/enhancements/blob/main/veps/sig-compute/97-hypervisor-abstraction/vep.md): the Hypervisor Abstraction Layer. (both verified 200, 2026-11-16)
- [VEP 82 issue: plugin-based virt stack](https://github.com/kubevirt/enhancements/issues/82) and [PR #311 Pluggable Virt-Stack Components](https://github.com/kubevirt/enhancements/pull/311): out-of-tree VMM/hypervisor backends. (both verified 200, 2026-11-16)
- [VEP 190: Structured KubeVirt Plugins](https://github.com/kubevirt/enhancements/issues/190): plugin framework. (verified 200, 2026-11-16)
- [kubevirt PR #16927: HyperV-Direct (mshv) backend](https://github.com/kubevirt/kubevirt/pull/16927) and [PR #17050 (release-1.8 backport)](https://github.com/kubevirt/kubevirt/pull/17050): the first non-KVM backend. (both verified 200, 2026-11-16)
- [Blog: Announcing KubeVirt v1.8](https://kubevirt.io/2026/KubeVirt-v1-8-release.html): the Hypervisor Abstraction Layer ships, with KVM still the default. (verified 200, 2026-11-16)
- [CNCF: KubeVirt v1.8 release](https://www.cncf.io/blog/2026/03/25/announcing-the-release-of-kubevirt-v1-8/): CNCF announcement. (verified 200, 2026-11-16)
- [KubeVirt blogs](https://kubevirt.io/blogs/): blog index. (verified 200, 2026-11-16)
- [SIG Compute charter](https://github.com/kubevirt/community/blob/main/sig-compute/charter.md): scope of SIG Compute (virt-launcher, hypervisor integration). (verified 200, 2026-11-16)
- [SIG list](https://github.com/kubevirt/community/blob/main/sig-list.md): SIGs with their meeting times and notes links. (verified 200, 2026-11-16)
- [kubevirt/community](https://github.com/kubevirt/community): governance, design proposals and meetings. (verified 200, 2026-11-16)
- [kubevirt-dev mailing list](https://groups.google.com/g/kubevirt-dev): developer list. (verified 200, 2026-11-16)

## 7. MSHV / Hyper-V root partition / L1VH

- [Hyper-V architecture](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/architecture): root/parent partition vs child partitions, VMBus and VSP/VSC. (verified 200, 2026-11-16)
- [Hypervisor TLFS](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/tlfs/tlfs): the Hyper-V Top Level Functional Specification. (verified 200, 2026-11-16)
- [TLFS: partition properties](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/tlfs/partition-properties): partition privilege and property model. (verified 200, 2026-11-16)
- [Linux kernel: Hyper-V docs](https://docs.kernel.org/virt/hyperv/index.html) and [overview](https://docs.kernel.org/virt/hyperv/overview.html): Linux as a Hyper-V guest (VMBus, enlightenments). There is no dedicated mshv_root page. (both verified 200, 2026-11-16)
- [Kernel ioctl-number registry](https://www.kernel.org/doc/html/latest/userspace-api/ioctl/ioctl-number.html): lists the `mshv.h` / mshv driver ioctl range. (verified 200, 2026-11-16)
- [drivers/hv/mshv_root_main.c](https://github.com/torvalds/linux/blob/master/drivers/hv/mshv_root_main.c) and [include/uapi/linux/mshv.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/mshv.h): /dev/mshv driver and uAPI, upstream since Linux 6.15. (both verified 200, 2026-11-16)
- [LKML: v6 "Introduce /dev/mshv root partition driver"](https://lkml.iu.edu/hypermail/linux/kernel/2503.1/09685.html): the merged series (March 2025). (verified 200, 2026-11-16)
- [linux-hyperv: "mshv: Add support for integrated scheduler" v5](http://www.mail-archive.com/linux-hyperv@vger.kernel.org/msg06808.html): defines L1VH, a privileged guest partition that creates sibling child partitions. (verified 200, 2026-11-16)
- [Tech Community: ACI Sandboxes](https://techcommunity.microsoft.com/blog/azurecompute/aci-sandboxes-a-glimpse-into-the-future-of-agentic-compute/4526576): "The next evolution is taking place through Direct Virtualization (L1VH)" (June 2026). (verified 200, 2026-11-16)
- [Tech Community: Azure Compute at Ignite 2025](https://techcommunity.microsoft.com/blog/azurecompute/your-guide-to-azure-compute-at-microsoft-ignite-2025/4468633): session guide. (verified 200, 2026-11-16)
- [Tech Community: Azure Boost (Ignite 2025)](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/powering-modern-cloud-workloads-with-azure-boost-ignite-2025/4470793): Azure host offload context. (verified 200, 2026-11-16)
- [Inside Azure Innovations with Mark Russinovich (Ignite 2025, BRK430)](https://www.microsoft.com/en-us/research/video/inside-azure-innovations-with-mark-russinovich-microsoft-ignite-2025/): session video (2025-11-19) where Direct Virtualization was presented. The page text itself does not name L1VH. (curl got 403, a bot block; WebFetch loaded it, 2026-11-16)
- [FOSDEM 2026: Introducing --accel mshv in QEMU](https://fosdem.org/2026/schedule/event/BFQ8XA-introducing-mshv-accelerator-in-qemu/) and [slides (PDF)](https://fosdem.org/2026/events/attachments/BFQ8XA-introducing-mshv-accelerator-in-qemu/slides/266752/mshv_qemu_2gzauv1.pdf): QEMU mshv accel deployment modes (bare metal, nested, Direct Virtualization/L1VH). (both verified 200, 2026-11-16)
- [QEMU ChangeLog 10.2](https://wiki.qemu.org/ChangeLog/10.2): adds the MSHV accelerator. (verified 200, 2026-11-16)
- [QEMU system introduction (accelerators table)](https://www.qemu.org/docs/master/system/introduction.html): lists MSHV, Linux (as dom0), x86. (verified 200, 2026-11-16)
- [QEMU Hyper-V enlightenments](https://www.qemu.org/docs/master/system/i386/hyperv.html): hv-* flags for guests. These are guest enlightenments, not the mshv accel. (verified 200, 2026-11-16)
- [Cloud Hypervisor: docs/mshv.md](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/mshv.md): building and running CH on an MSHV root partition, with IGVM. (verified 200, 2026-11-16)
- [cloud-hypervisor](https://github.com/cloud-hypervisor/cloud-hypervisor): Rust VMM for KVM and MSHV. (verified 200, 2026-11-16)
- [rust-vmm/mshv](https://github.com/rust-vmm/mshv): the mshv-ioctls and mshv-bindings crates. (verified 200, 2026-11-16)

## 8. Xen-on-KVM (QEMU Xen emulation)

- [QEMU docs: Xen HVM guest support](https://www.qemu.org/docs/master/system/i386/xen.html): KVM intercepts Xen hypercalls and event channels, and QEMU emulates xenstore and PV backends. (verified 200, 2026-11-16)
- [Same page on qemu-project.gitlab.io](https://qemu-project.gitlab.io/qemu/system/i386/xen.html): mirror. (verified 200, 2026-11-16)
- [QEMU ChangeLog 8.0](https://wiki.qemu.org/ChangeLog/8.0): "Add support for Xen guests under KVM with Linux v5.12+". (verified 200, 2026-11-16)
- [Kernel Recipes 2025: Virtual Xen (David Woodhouse)](https://kernel-recipes.org/en/2025/schedule/virtual-xen-using-linux-kvm-to-host-xen-guests-without-them-noticing/): talk on hosting Xen guests on KVM/QEMU (CPUID, event channels, xenstore, PV disk/net). (200 with `curl -k`: the server's TLS chain is incomplete, 2026-11-16)

## Removed (failed verification)

- wiki.xenproject.org/wiki/QEMU_Depriviledging (404). Use the xenbits qemu-deprivilege page instead.
- docs.xen-orchestra.com/xo-lite (404)
- docs.xen-orchestra.com/kubernetes (404). Use /automation/kubernetes instead.
- github.com/vatesfr/cluster-api-provider-xenorchestra (404)
- kubevirt.io/user-guide/cluster_admin/feature_gates/ (404)
- xapi-project.github.io/new-docs/xapi-storage/ (503)
- docs.xcp-ng.org/project/development-process/ (403)
- thenewstack.io/next-ten-years-kubevirt/ (403 bot block). It is cited elsewhere for "HAL + MSHV Alpha in v1.8"; check it in a browser if you need it.
- github.com/torvalds/linux/.../Documentation/virt/kvm/x86/xen.rst (404)
