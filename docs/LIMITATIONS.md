# Limitations

Read this before deploying Perch. Most of what follows is a property of what Morpheus stores, or of how Perch reads it — not something a future release quietly fixes.

Perch reports these in the interface as well as here.

---

## 0. Perch has been developed and verified against exactly ONE environment

One Morpheus appliance, one private cloud, four KVM hypervisors, a dozen or so servers and a handful of networks. On Morpheus 9.0 those hosts bridged guests with Open vSwitch. Since November 2026 the appliance runs 9.1.0 and the hosts run HVM 2.0, which bridges guests with Linux bridges, so **Active Host Flows and Tracked Connections were last verified on 9.0**. The estate now also has a vCenter cloud with one ESXi host. **Everything Perch "knows" was learned there.**

**Every number in this documentation is a fact about that one estate, not a universal.** The thresholds, the default layer selections, the type-code mappings that pick icons, the fanout guards, the timeout budgets — each was chosen against one topology and each may be wrong for yours.

That is not modesty for its own sake. It is the single most useful thing to know when a layer renders empty or a glyph looks wrong, because it tells you which question to ask first: *is this a fault, or is my estate simply not the one this was tuned against?* Usually it is the second, and [Diagnostics](DIAGNOSTICS.md) exists to tell the two apart.

Where a limitation below cites a number, read it as an observation rather than a specification.

---

## 1. No tenant filtering

**This is the important one.**

Perch reads the Morpheus database directly, through a connection that performs **no tenant evaluation**. It does not go through the Morpheus API, so it does not inherit Morpheus RBAC.

The consequence: **any user who can open a Perch surface sees the whole estate that surface returns**, regardless of which tenant they belong to or what they can see elsewhere in Morpheus.

The only control is `getMasterOnly()` — restricting the plugin to the master tenant.

**If you run sub-tenants, decide this deliberately before exposing Perch to them.** Role permissions on Reports and Infrastructure limit *who can open a surface*; they do not limit *what the surface contains*.

## 2. What that means concretely

Following from §0, three consequences worth expecting:

- **Type codes may differ.** Cloud, server, network and router types drive icons and host-versus-VM classification. A type Perch has not seen falls back to a generic glyph and a plain label rather than failing — but the glyph may not be the one you would have picked, and the classification may not be the one you expect.
- **Scale is untested.** Layout defaults and fanout guards were tuned for tens of nodes, not hundreds. A large estate may need different thresholds, and not all of them are adjustable.
- **Non-KVM stacks are unverified.** The database-derived layers should work anywhere Morpheus does; host telemetry cannot (see §3). VMware specifically is now *handled* but still unobserved — see §14, which is the most important thing on this page if you run ESXi.

## 3. Host telemetry requires libvirt, and two layers require Open vSwitch

The host-telemetry layers run `virsh`, `ovs-appctl`, `multipath`, `iscsiadm`, `lldpctl` and `ip` on the hypervisor.

On **VMware, Nutanix or Hyper-V**, these layers cannot work as built. Perch detects this and says so; it does not render an empty graph and leave you guessing.

On **KVM with Linux bridges instead of OVS** (HVM 2.0 is one), Active Host Flows and Tracked Connections have no datapath to read. From 0.3.107 they report `unsupported`, name each such host and its Linux bridge count, and do not suggest installing anything or checking sudo. Up to 0.3.105 they reported `degraded` and blamed a missing command or a narrowed sudo grant, which was not the cause. The other host layers work on these hosts. Reading flows from Linux bridges would need a different source and is not built.

**LLDP needs more than that.** It requires the `lldpd` package, which Morpheus does not install on any stack — see the README's LLDP section and `tools/perch-lldp-setup.sh`. A host without it reports the package as missing rather than reporting no neighbours, because those are opposite instructions.

That is a limitation to be aware of, not a bug to report — though if you would find those layers valuable on another stack, that is worth an issue.

## 4. Read-only, always

Perch never writes to Morpheus, never provisions, and never changes a host. Host telemetry runs read-only commands.

Stated here as a limitation because it genuinely is one: **Perch will show you a problem and cannot fix it.** There are no remediation actions, and none are planned.

## 5. One address per server

Morpheus stores a single IP address per server. A host's secondary interfaces — storage NICs especially — are not in the database at all.

Perch infers them from the host's own connection tables where host telemetry is enabled, and **marks them as inferred**. Without host telemetry, a host with four NICs is a host with one address.

## 6. Router interfaces carry no address

So a gateway resolves as an external endpoint, named by its address where one can be learned and drawn as an address otherwise.

An address Perch cannot name is drawn as an address rather than dropped — an unnamed node is information; a missing node is not.

## 7. Guest traffic is not connection-tracked

**Tracked Connections** shows host and infrastructure traffic — the cluster control plane, storage paths, management access. Guest traffic appears in **Active Host Flows** instead.

If you are looking for VM-to-VM conversations, that is the layer to enable.

## 8. An empty flow layer is usually correct

The commonest question about **Active Host Flows** is why it is empty. Usually because no VM on that host talks directly to another VM on the same host — which is a fact about your traffic, not a fault.

Enable the external-flow option to see guest-to-gateway traffic instead.

## 9. External systems need credentials

Contrail, Apstra and historical flow feeds are configurable but unauthenticated until credentials are supplied from **Administration → Trust**. Blank is a valid state: the layer reports as not configured rather than broken.

## 10. Settings are global and need a reload

Plugin settings apply to every user and every surface. Changing one requires a page reload before it takes effect.

The tab layer toggles in particular are global — there is no per-user or per-page override.

---

## 11. Host telemetry cannot reach hosts from a Network tab

Not a bug, and not something to retry: it is a consequence of what Morpheus records.

A Network tab is scoped by asking which servers have an interface **attached to that network**. Morpheus records a network attachment for VM interfaces; **hypervisor interfaces generally carry none**. So a network-scoped surface resolves to a set of guests, no hypervisor is ever in scope, and every host-telemetry layer has nowhere to dispatch to.

All six telemetry phases are therefore **structurally empty on every Network tab**, permanently. Perch says so explicitly rather than rendering an empty layer — the banner names the cause and points you at the report or a Cluster/Server tab, which reach hosts normally.

**One caveat, and it is itself unverified.** The mechanism above is a fact about KVM, where no hypervisor carries a `network_id`. On VMware, `esxiUnmanaged` VMs *do* carry one — so this section's reasoning is **not** what empties a VMware Network tab. From 0.3.87 the platform verdict in §14 is evaluated first and answers instead. That ordering is deliberate: the platform fact is true on *every* surface including the report, while the scope fact is true only on this one, so pointing a VMware reviewer at "the report or a Cluster/Server tab" would send them somewhere that also cannot work. Like everything in §14, this has not been observed against a live estate.

## 12. Six telemetry phases share ONE budget

The per-host timeout (10s) and the total wall-clock budget (45s) are **totals across every telemetry phase in a run**, not an allowance each.

With all six enabled on a multi-host estate the later phases can be starved by the earlier ones. When that happens Perch degrades and **names the hosts it never reached**, so a short layer is distinguishable from an empty one — but the arithmetic is worth knowing before enabling everything at once. Raise the budget, or enable fewer layers per run.

From 0.3.107, a host that fails to answer is not contacted again in the same run. Later phases name it, with its first failure, instead of each spending another full timeout on it. So one unreachable host costs one timeout per run, not one per phase.

## 13. Morpheus does not record all passthrough

Morpheus tracks PCI passthrough well. **USB passthrough it may not record at all** — a device can be genuinely passed through to a guest by the hypervisor while the database still shows it attached to the host with no assignment.

Perch reads the database, so by default it shows what the database says. The optional passthrough extension reads the hypervisor directly and draws the difference as a **finding**, in its own edge style, never merged with the database-derived assignments.

The extension is off by default and gated twice, so the devices layer remains entirely database-derived unless you ask for otherwise.

## 14. VMware / ESXi is handled as designed, and only partly verified

*Which versions this applies to:*

- ***0.3.86 and earlier:*** *none of the behaviour below exists. Every ESXi host is dispatched to: each one burns the host-telemetry budget on SSH that cannot be answered, and the report then advises you to raise that budget. That advice is wrong in the harmful direction; following it makes the report slower and changes nothing.*
- ***0.3.87 to 0.3.105:*** *standalone ESXi clouds (zone type `esxi`) are skipped as described below. **Hosts in a vCenter cloud (zone type `vmware`) are not**: they are dispatched to in every phase, each costs a full per-host timeout per phase, and in a report they can use up the budget before the KVM hosts are reached. Earlier versions of this page said an ESXi cloud is skipped with no budget spent; for vCenter-managed hosts that was false.*
- ***0.3.107 and later:*** *vCenter clouds are skipped too, and so is any host whose own platform is `esxi` or whose server type is `vmwareHypervisor`, whatever its cloud's type.*

**The status, plainly: handled as designed, and only partly verified.** On the one estate in §0, running 0.3.107 on Morpheus 9.1.0, a report has been seen to skip the vCenter cloud's ESXi host and report the four KVM hosts normally. Nothing else in this section has been observed on a live VMware estate.

`esxiHypervisor` contains the substring `hypervisor`, so Perch's hypervisor resolution matched ESXi hosts and dispatched to them. 0.3.87 changes what happens when host telemetry meets a cloud whose hosts are not SSH-reachable Linux hypervisors:

- **No dispatch is attempted, and no budget is spent.** A denylist of `compute_zone_type.code` marks the cloud non-dispatchable before any host is contacted: `esxi` from 0.3.87, and `vmware` (vCenter) from 0.3.107. From 0.3.107 a host is also skipped when its own platform is `esxi` or its server type is `vmwareHypervisor`. Each entry was added only after it was seen on a real appliance. Unknown cloud types are deliberately *not* vetoed; they fall through to the previous behaviour, because a wrong denylist entry costs timeouts and says so loudly, while a wrong allowlist entry silently vetoes a site that would have worked.
- **Mixed estates partition rather than veto.** Four KVM hosts and one ESXi host in one report: the KVM hosts are contacted and reported exactly as before, and the ESXi host is excluded ahead of dispatch. A non-dispatchable cloud in your estate does not cost you the telemetry from the rest of it.
- **The exclusion is stated once for the run**, not once per phase, and as a neutral note rather than a failure — six phases each announcing the same fact is five redundant lines on screen.
- **The starvation advice no longer misdirects.** Where the budget ran out and *no* host answered at any point in the run, Perch now says raising the budget will not help. The previous text told you to raise a budget that buys nothing but more waiting.

### Why this section exists

**All of that is unit-tested. Only the vCenter exclusion has been run against a live estate.**

A standalone ESXi cloud was stood up for exactly this verification. It hit an unrelated Morpheus permissions problem, and the work was parked before a single Perch run was ever observed against it. The fixtures the behaviour was designed from are real rows, read from that appliance after the cloud synced. The behaviour built on top of them is not.

So the honest claim is the one in the heading — **handled as designed, and only partly verified** — and not that VMware works. The tests establish that the code does what the specification says. They establish nothing about whether the specification was right about your estate, and §0 of this document is the standing reason to doubt that.

**If you are pointing Perch at VMware-managed Morpheus, you are the first to do it.** Whatever you see is the most valuable report this beta can receive — including it simply working. Use [`it-worked.yml`](../../../issues/new?template=it-worked.yml) if it drew something, or [`schema-difference.yml`](../../../issues/new?template=schema-difference.yml) if your VMware cloud's type code is neither `esxi` nor `vmware`, since the denylist above is keyed on exactly those strings. See [Feedback](../FEEDBACK.md).

---

## Morpheus renders plugin tabs on page load, not on click

**This is Morpheus behaviour, not Perch's.** Every plugin tab provider is
rendered when a detail page loads, whether or not anyone clicks that tab — so
without care, opening one server page runs a full topology collection for each
tab nobody looked at.

Perch caches tab graphs for `perchTabCacheSeconds` (default 120) so that **a page
view costs a lookup rather than a collection**. The first view after expiry pays
the full collection.

The tab footer always shows when the data was **collected**, never when the page
was drawn, so a cached graph is never presented as live.

**Host telemetry dispatches to one host at a time, one command at a time.** With
every host layer enabled Perch runs seven commands per hypervisor — `virsh`,
two `ovs-appctl`, `multipath`, `iscsiadm`, `lldpctl` and `ip` — so a cold view of
a scope containing N hypervisors costs roughly **N × 7 × 150 ms** of SSH on the
reference hardware. That is paid once per `perchTabCacheSeconds`, not per page
view, and only for the layers you enabled. Parallel dispatch is queued for after
this release.

**The flow and LLDP layers are live snapshots**, so the same page can show a
different graph once the cache expires — a host's datapath and neighbour tables
are read at that instant and genuinely differ minutes apart. That is the
hypervisor's view changing, not Perch losing nodes. The report is never
cached — it is run deliberately, and answering a Run with a two-minute-old graph
would answer a different question from the one asked.

---

## A layer that cannot run here says so once, quietly

Some layers are inapplicable on some surfaces — host telemetry on a Network tab
is the standing example, and it is permanent rather than transient.

**A layer that cannot run on a given tab says so once, muted; it is not a
failure.** Where several layers are inapplicable for the same reason they share a
single banner line naming all of them, rather than repeating one sentence five
times. Amber is reserved for something being wrong, so that it still means
something on the day it appears.

---

## Reporting something not on this list

Especially valuable: **anything that looked wrong but did not error.** A wrong count, an odd glyph, a node in the wrong inventory table.

Silent wrongness is the hardest class to catch from logs and the most useful to receive. See [Diagnostics](DIAGNOSTICS.md).
