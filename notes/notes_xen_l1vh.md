# Xen vs Microsoft L1VH ("direct virtualization"): can a domU create sibling domains?
Research date 2026-11-18. All URLs below checked: HTTP 200 (curl), unless noted.

## 0. Reference: Microsoft L1VH
- Linux commit f26c9306dff8 "mshv: Add support for a new parent partition configuration" (Nuno Das Neves, merged for 6.18, ~2025-09/12):
  "Detect booting as an "L1VH" partition. This is a new scenario very similar to root partition where the mshv_root driver can be used to create and manage guest partitions."
- Follow-ups: L1VH stats/VP state page (Nov 2025), integrated scheduler 4bef6b28bab8 (Feb 2026, Linux 7.0), kexec SynIC cleanup for L1VH (Apr 2026).
- FOSDEM 2026 slides "--accel mshv in QEMU": "L2: sibling with shared or assigned resources from L1VH", "Avoid: CPU and I/O perf hit of nested virtualization", "Hierarchical Virt".
  https://fosdem.org/2026/events/attachments/BFQ8XA-introducing-mshv-accelerator-in-qemu/slides/266752/mshv_qemu_2gzauv1.pdf
- Key design: hypervisor knows parent->child relation; child resources are carved from parent's.

## 1. Disaggregation / control-domain split in Xen
### Privilege model in code today (xen.git master, Nov 2026)
- `is_control_domain(d)` == `d->is_privileged` (global boolean). `is_hardware_domain(d)` == singleton `hardware_domain`. `is_xenstore_domain(d)` == XEN_DOMCTL_CDF_xs_domain.
- Internal flags xen/include/xen/domain.h: CDF_privileged (1<<0), CDF_directmap, CDF_staticmem, CDF_hardware (1<<3).
- dummy XSM (xen/include/xsm/dummy.h xsm_default_action): XSM_TARGET (self), XSM_XS_PRIV (xenstore dom), XSM_DM_PRIV (`src->target == target`), XSM_PRIV (`is_control_domain`). => without FLASK, only a fully privileged control domain can createdomain/manage others; the only scoped relation is `d->target` (one target, for device-model stubdoms).
### Merged commits
- b959f3b820 "xen: introduce hardware domain create flag" (Daniel P. Smith + Jason Andryuk), committed 2025-04-18 -> Xen 4.21. "This removes the hardcoding of domid 0 as the hardware domain."
  Review thread: https://www.mail-archive.com/xen-devel@lists.xenproject.org/msg186072.html (Andrew Cooper: CDF_privileged should probably be renamed CDF_control).
- df68a4cb7e "xen/arm: Add capabilities to dom0less" (Jason Andryuk/AMD), committed 2025-04-18 -> Xen 4.21 (released 2025-11-19). "Only a single hardware domain and single xenstore domain can be specified. Multiple control domains are possible."
  DT property `capabilities`: 0x1 DOMAIN_CAPS_CONTROL, 0x2 DOMAIN_CAPS_HARDWARE, 0x4 DOMAIN_CAPS_XENSTORE (docs/misc/arm/device-tree/booting.txt).
- Related: 52cb53f181 dom0less hwdom construction; 93a3cc7bb9 capabilities in get_domain_state (2025-07); xenstored "Auto-introduce domains", "store_domid", "priv_domid defaults to store_domid" (2025-08/11, Andryuk) -> xenstored no longer assumes dom0.
- 80f0d304a5 "arinc653: don't assume Dom0 is the control domain" (Jan Beulich, 2026-04-21).
### Not merged (as far as found)
- "[PATCH 0/4] XSM changes for split hardware / control domain" (Andryuk, June 2025): XSM_HW_PRIV, xsm/silo for hwdom/control, DOMAIN_CAPS_DEVICE_MODEL / XEN_DOMCTL_CDF_device_model. Not in master (no XSM_HW_PRIV in dummy.h, no CDF_device_model in public domctl.h).
  https://www.mail-archive.com/xen-devel@lists.xenproject.org/msg193255.html , https://www.mail-archive.com/xen-devel@lists.xenproject.org/msg193256.html
  Stabellini (13 Jun 2025): "If a user wants to have Dom0 "super powers", they can create an optional Control Domain." "The Control Domain is expected to be tiny, such as XTF or Zephyr."
- XSM labels for dom0less ("seclabel" property), Sergiy Kibrik, Aug 2026: https://ratatoskr.run/xen-devel/2026/08/17468814/t
### Hyperlaunch
- Design doc docs/designs/launch/hyperlaunch.rst (+ hyperlaunch-devicetree.rst), added 2021-07-09; rendered: https://xenbits.xenproject.org/docs/sphinx-unstable/designs/launch/hyperlaunch.html
  "Existing in Xen today are two primary permissions, *control domain* and *hardware domain*, and two functions, *console domain* and *xenstore domain*..." ; "The concept of the Control Domain already exists within Xen as a boolean, `is_privileged`".
  Configs: Static (no control domain -> no further domains can be created), Dynamic: Hardware Domain, Flexible / Full Disaggregation via a Boot Domain.
- x86 status: groundwork merged 2024-11..2025-07 (boot modules, struct boot_domain, common boot_domain/kernel_info refactor by Alejandro Vallejo). "Hyperlaunch device tree for dom0" v2-v4 (Dec 2024-Apr 2025) and "[RFC 00/38] Hyperlaunch domain builder" (Apr 2025, multidomain) — no evidence of x86 multidomain hyperlaunch in master; not in CHANGELOG 4.19-4.22. On Arm, dom0less + capabilities = de-facto hyperlaunch.
  https://www.mail-archive.com/xen-devel@lists.xenproject.org/msg182626.html , https://www.mail-archive.com/xen-devel@lists.xenproject.org/msg189568.html , https://wiki.xenproject.org/wiki/Hyperlaunch
  Talk: Jason Andryuk, "Increasing Parallelism with Hyperlaunch", Xen Summit 2025: https://www.youtube.com/watch?v=rjfdFdUmsQQ
- SUPPORT.md: Dom0less "Status, ARM: Supported". https://github.com/xen-project/xen/blob/master/SUPPORT.md
- Versions: 4.19 2024-07-29, 4.20 2025-03-05, 4.21 2025-11-19, 4.22 2026-07-30, 4.23 unreleased.
### History
- Murray/Milos/Hand, "Improving Xen Security through Disaggregation", VEE 2008 (DomB domain builder): https://www.cl.cam.ac.uk/research/srg/netos/papers/2008-murray2008improving.pdf
- Xoar, Colp et al., SOSP 2011: https://dl.acm.org/doi/10.1145/2043556.2043575 (pdf https://www.cs.ubc.ca/~andy/papers/xoar-sosp-final.pdf). June 2024 xen-devel thread on reviving Xoar dom0 building: https://www.mail-archive.com/xen-devel@lists.xenproject.org/msg172587.html
- Daniel De Graaf, Mar 2014: hardware domain != dom0 + domain builder domain + xenstored --master-domid: https://lists.xenproject.org/archives/html/xen-devel/2014-03/msg00314.html
- Tim Deegan, Jan 2012: only domain builder and pciback need privilege: https://lists.xenproject.org/archives/html/xen-devel/2012-01/msg00816.html
### Qubes OS
- Admin API (2017): https://www.qubes-os.org/news/2017/06/27/qubes-admin-api/ ; reference https://doc.qubes-os.org/en/latest/developer/services/admin-api.html
  `admin.vm.Create.<class>` callable from a non-dom0 qube if qrexec policy allows; created VMs get tag `created-by-<caller>`, usable in policy -> ownership-scoped delegation, but enforced by qubesd in dom0, not by Xen.
- GUI domain (2020, shipped 4.1): https://www.qubes-os.org/news/2020/03/18/gui-domain/

## 2. XSM/FLASK
- flask_domain_create (xen/xsm/flask/hooks.c) checks `domain:create` from the *current* domain to the requested ssidref -> any domain type can be allowed to create domains of given types. Under FLASK `is_privileged` "has no significant meaning".
- tools/flask/policy/modules/xen.if macros: create_domain(priv,target) (create, max_vcpus, setdomainmaxmem, setvcpucontext, setscheduler, setclaim, ...), manage_domain (pause/unpause/destroy/...), migrate_domain_out, domain_comms (evtchn/grant), make_device_model(priv, dm, target) (domain2 make_priv_for/set_as_target), declare_build_label/create_domain_build_label (nomigrate_t), delegate_devices.
- Example types: dom0_t, domU_t, dm_dom_t, nomigrate_t (dom0 cannot read its memory after build), prot_domU_t (bool prot_doms_locked), isolated_domU_t, xenstore_t, nic_dev_t.
- In principle: `create_domain(builder_t, child_t)` + `manage_domain(builder_t, child_t)` lets a domU of type builder_t run a toolstack for child_t domains. But types are not instances: two tenants' "builders" need distinct type pairs; no "only domains I created" rule. Only per-instance relation: XEN_DOMCTL_set_target / d->target (single target, intended for stubdom device models; dynamic `domain_target_type`).
- No hierarchy, no nested resource accounting: child memory comes from global heap (max_pages / claims set by creator); creator does not donate its own pages; cpupools are global sysctls; no "domain groups". Nothing found on xen-devel proposing hierarchical/delegated domain ownership or L1VH-like model.

## 3. Linux privcmd `unrestricted`
- XSA-482 / CVE-2026-31788 "Linux privcmd driver can circumvent kernel lockdown", public 2026-03-24, discovered by Teddy Astie (Vates): https://xenbits.xen.org/xsa/advisory-482.html
- 453b8fb68f36 "xen/privcmd: restrict usage in unprivileged domU" (Juergen Gross): in a domU privcmd is locked to the `target` read from Xenstore. "The only known case where an unprivileged domU is really needing to use the privcmd driver is the case when it is acting as the device model for another guest."
- 1613462be621 "xen/privcmd: add boot control for restricted usage in domU": param `unrestricted` ("Don't restrict hypercalls to target domain if running in a domU"); "the hypervisor will still refuse destructive hypercalls affecting other guests"; ignored under lockdown (secure boot).
- Merged via a0124352d532 on 2026-03-24 (Linux 7.0-rc6). https://github.com/torvalds/linux/commit/1613462be621
- Implication: a domU toolstack (e.g., L1VH-like builder or driver domain doing more than DM) needs `privcmd.unrestricted=1` and no secure boot.

## 4. Products
- Edera Protect (edera.dev): pods in "zones" on Xen-based hypervisor, Rust control plane (krata https://github.com/edera-dev/krata, Xen tree https://github.com/edera-dev/xen). Architecture doc (updated 2026-01-21): "avoids the need for nested virtualization, making Edera compatible with nearly all cloud instance types." https://docs.edera.dev/technical-overview/architecture/overview/
  In a cloud VM Edera boots its own Xen as L1 and runs PV (or PVH if VT-x exposed) zones = Xen "Nested PV" (SUPPORT: Tech Preview), not sibling domains of the cloud's L0. Also KVM backend (not production). Paper: https://arxiv.org/abs/2501.04580 (Jan 2025). Install: https://docs.edera.dev/guides/install/edera-installer/
- AWS Xen-on-Nitro: Nitro (KVM) emulates Xen hypercalls, evtchn, grants, xenstore for legacy instances (re:Invent 2021). https://perspectives.mvdirona.com/2021/11/xen-on-nitro-aws-nitro-for-legacy-instances/ — upstream KVM Xen emulation (David Woodhouse).
- Xen SUPPORT.md: x86/Nested PV "Tech Preview"; x86/Nested HVM "Experimental".
- PV-shim (CONFIG_PV_SHIM_EXCLUSIVE): Xen runs PV guest inside a PVH container; one guest only.

## 5. L1VH-like statements for Xen
- None found on xen-devel, Xen Summit 2023-2026, or blogs.

## Assessment
See report.
