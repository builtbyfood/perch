# Installing Perch

## Requirements

| | |
|---|---|
| Morpheus / HPE VM Essentials | **9.0.1 or later** |
| Browser | anything current; the graph is canvas-based |
| Permissions to view the report | `Operations: Reports` |
| Permissions to view the tabs | `Provisioning: Instances`, `Infrastructure: Hosts` |
| Permission to load the **server** tab's graph | the role permission with code `admin-cm`, at `Full` — see below |
| Host telemetry *(optional)* | Morpheus agent on each KVM hypervisor, plus libvirt; Open vSwitch for the two flow layers |

Perch declares a minimum appliance version of 9.0.1 and Morpheus enforces it at upload. Earlier versions are not supported — not as a policy, but because the plugin has never been run on one.

**The server tab needs Morpheus 9.1 (from Perch 0.3.103).** Its graph is fetched from a plugin route, `/plugin/perch/tab`, after the page loads. Plugin routes have been seen answering on Morpheus 9.1.0 and were never seen answering on 9.0. On 9.0.x the server tab is expected to show its placeholder and then fail to load; the report and the instance, network and cluster tabs do not use a route and are unaffected. If the server tab matters to you on 9.0.x, stay on 0.3.102. The minimum stays at 9.0.1 because raising it would refuse the upload outright and take away the parts that do work there.

**The server tab's graph is admin-only in this release.** The route requires `admin-cm` / `Full`, which is stricter than the permission that opens a server's detail page. A user without it sees the tab's placeholder and then an error instead of the graph. Why, and what else gates the route, is in [SECURITY.md](../SECURITY.md#http-routes--two-and-one-returns-topology).

Perch is **read-only**. Installing it cannot change your estate.

---

## 1. Download

Get `perch-morpheus-plugin-<version>.jar` from the [Releases page](../../../releases).

Each release also publishes a `.sha256`. Verify before uploading:

```bash
sha256sum -c perch-morpheus-plugin-<version>.jar.sha256
```

The jar carries its own licence and third-party attribution at `META-INF/LICENSE` and `META-INF/NOTICE`, so it remains compliant if it travels away from this repository.

## 2. Upload

**Administration → Integrations → Plugins → Upload**, then select the jar.

Morpheus loads the plugin immediately. There is no appliance restart and no service to bounce.

## 3. Confirm it loaded

Three checks, cheapest first.

**The plugin list.** Administration → Integrations → Plugins should show **Perch**, enabled, with the version you just uploaded. If the version shown is older than the file you uploaded, the browser is serving a cached page — hard-refresh before believing it.

**The surfaces appear.**

- **Operations → Reports** offers *Perch — Your Morpheus Topology*.
- A **Topology** tab appears on instance, server, cluster and network detail pages.

**The assets actually loaded.** Open any surface, then the browser console (F12). Each Perch asset announces itself with the build it came from:

```
[perch-asset] perch.js build 0.3.105 loaded and executed to completion
[perch-asset] perch-layers.js build 0.3.105 loaded and executed to completion
[perch-asset] perch-resize.js build 0.3.105 loaded and executed to completion
[perch-asset] perch-search.js build 0.3.105 loaded and executed to completion
[perch-asset] perch-edge-labels.js build 0.3.105 loaded and executed to completion
```

**The version in those lines is the one actually running in the browser.** Morpheus caches plugin assets and browsers cache them again, so this is the only reliable way to tell a stale asset from a fix that did not work. From 0.3.105 every asset URL carries the release (`?v=0.3.105`), so a new version is fetched without a hard refresh. If the build number is still older than the jar you uploaded, hard-refresh; if it persists, the appliance is still serving the previous asset.

An absent line means that file never finished executing — see [Troubleshooting](TROUBLESHOOTING.md).

## 4. Run the report

**Operations → Reports → Perch — Your Morpheus Topology → Run Now.**

The options dialog lets you pick a cloud and choose which layers to collect for this run. Defaults are safe: everything that stays inside the Morpheus database is on, everything that leaves it is off.

---

## Host telemetry (optional)

Six layers read from the hypervisors themselves rather than the database:

| Layer | Command run on the host |
|---|---|
| Host Traffic Volume | `virsh domstats --interface` |
| Active Host Flows | `ovs-appctl dpctl/dump-flows` |
| Tracked Connections | `ovs-appctl dpctl/dump-conntrack` |
| Storage Paths | `multipath -ll`, `iscsiadm -m session` |
| LLDP Neighbours | `lldpctl -f keyvalue`, `ip -br link` |
| Observed passthrough *(devices extension)* | `virsh nodedev-dumpxml`, `virsh dumpxml` |

All are read-only and need a KVM host with **libvirt**. Active Host Flows and Tracked Connections also need **Open vSwitch**: on a host that bridges with Linux bridges (HVM 2.0, for one) they report `unsupported` and name the host. On VMware, Nutanix or Hyper-V none of them can work. Either way Perch says so rather than rendering empty.

**LLDP needs one thing more: the `lldpd` package.** See [LLDP prerequisite](#lldp-prerequisite) below.

> **All six share ONE budget.** The per-host timeout and the total wall-clock budget are totals across every telemetry phase in a run, not an allowance each — see [Timeouts](#timeouts).

### Enabling

**Administration → Integrations → Plugins → Perch → Edit.**

1. Turn on **Enable host telemetry**. This is the master gate, off by default, because these are the only collectors that leave the appliance and they add network latency to every run.
2. Select the individual layers you want.
3. Optionally turn on **Also run host telemetry on the Instance/Server/Cluster tabs** — see the warning below.

### Privileges

Perch reaches hosts through the Morpheus agent and executes as the agent's user, not as root. On a default agent install that account already holds an unrestricted `NOPASSWD` sudo grant, and nothing further is needed.

**Where that grant has been narrowed**, add a scoped entry per hypervisor. Confirm the binary paths first:

```bash
command -v virsh ovs-appctl multipath iscsiadm lldpctl
```

Then install with `visudo -f /etc/sudoers.d/perch-readonly`, substituting the paths you just confirmed and the agent's username:

```
Cmnd_Alias PERCH_READ = /usr/bin/virsh domstats --interface, \
                        /usr/bin/ovs-appctl dpctl/dump-flows, \
                        /usr/bin/ovs-appctl dpctl/dump-conntrack, \
                        /usr/sbin/multipath -ll, \
                        /usr/sbin/iscsiadm -m session, \
                        /usr/sbin/lldpctl -f keyvalue
morpheus-node ALL=(root) NOPASSWD: PERCH_READ
```

**Do not wildcard the `virsh` arguments.** Unrestricted `virsh` grants destroy, edit and detach on every domain on that host. Pinning to `domstats --interface` grants exactly one read-only call. The same reasoning applies to each of the others.

Verify, as the agent user:

```bash
sudo -u morpheus-node sudo -n virsh domstats --interface 2>&1 | head -5
sudo -u morpheus-node sudo -n ovs-appctl dpctl/dump-flows 2>&1 | head -3
```

A host that cannot escalate **degrades with a named reason** rather than failing the run — the layer reports which host refused and why, so a permissions gap never looks like an empty result.

<a name="lldp-prerequisite"></a>
### LLDP prerequisite — a package, not a setting

**The LLDP layer needs the `lldpd` package on every hypervisor.** Morpheus does not install it and HPE does not support Perch; installing it is your decision.

`tools/perch-lldp-setup.sh` does the whole job — installs the package, configures it receive-only, starts it, and captures what Perch needs to see. Run it on each hypervisor:

```bash
chmod +x perch-lldp-setup.sh
sudo ./perch-lldp-setup.sh
```

On the reference environment the package came from HPE's own mirror, so no third-party repository was needed — **and the script refuses to install from anywhere else.** That will not be true on every estate; where it is not, adding a repository is a decision to make deliberately rather than a step to work around.

**Receive-only, and how to confirm it.** The script sets `DAEMON_ARGS="-c -r"` in `/etc/default/lldpd`: `-r` makes the host listen without advertising itself, and `-c` also receives CDP, which matters because Cisco access ports frequently run CDP with LLDP switched off.

Do not trust the runtime directive — `configure lldp status rx-only` reports success and silently does nothing. The only confirmation is the counters:

```bash
lldpcli show statistics     # transmitted must stay 0 across a 60-second window
```

**A configuration field reports what it was asked. A counter reports what happened.**

**Sudo is mandatory and there is no alternative.** lldpd's control socket is `/run/lldpd.socket` and is root-only; no group membership substitutes for it. If a host with lldpd installed returns nothing, that is the first thing to check — the hypervisor diagnostic's §7b captures the privileged and unprivileged reads separately for exactly this reason.

### A caution about tabs

The tab telemetry switch is deliberately separate from the master switch, because a report is run on purpose and a tab renders on every page view.

With telemetry on, a four-host cluster tab makes a round trip per host per enabled layer. With three layers on, that is twelve round trips and three independent time budgets, and the page can take a couple of minutes to render.

Leave it off unless you want live host data on tab pages and can accept the wait. When it is off, the tab **states plainly** that telemetry is disabled, so an absent flow layer is never mistaken for an empty one.

<a name="timeouts"></a>
### Timeouts

Two settings bound the cost:

- **Per-host command timeout** (default 10s) — how long to wait for one host to answer one command.
- **Total wall-clock budget** (default 45s) — across all hosts **and all six telemetry phases in the run**, not per phase. On exhaustion the collector stops dispatching and degrades, naming the hosts it never reached. With everything enabled on a multi-host estate, the later phases can be starved by the earlier ones; raise the budget or enable fewer layers per run.

A report that hangs is worse than a report missing a layer, which is why both default to finishing.

---

## Plugin settings that affect cost

Administration → Integrations → Plugins → Perch → Edit.

| Setting | Default | What it does |
|---|---|---|
| **Topology tab on detail pages** | `on` | Three states — see below. |
| **When the Server topology tab loads** | `onOpen` | `onOpen` fetches the server tab's graph the first time the tab is opened; `manual` waits for its *Load* button. Server tab only, from 0.3.103 — see below. |
| **Settings cache lifetime (seconds)** | 30 | How long Perch reuses one read of its settings before checking again. |
| **Schema cache lifetime (minutes)** | 10 | How long one `information_schema` read is reused across renders. 0 disables caching. |
| **Enable host telemetry** | off | Master gate for the SSH layers. |
| **Enable LLDP neighbour discovery** | off | Second, separate gate — LLDP needs a package installed. |
| **Also run host telemetry on tabs** | off | A report is run deliberately; a tab renders on every page view. |
| **Per-host command timeout (seconds)** | 10 | One host, one command. |
| **Total wall-clock budget (seconds)** | 45 | Across all hosts **and all telemetry phases in the run**. |

### Topology tab on detail pages

**This is the first setting to reach for if detail pages feel slow.**

| Mode | Tab appears? | What Perch does on a detail page |
|---|---|---|
| `on` *(default)* | yes | Collects and draws the topology. |
| `off` | **yes** | **Nothing.** No database connection, no collectors, no graph. The tab renders one sentence saying it is switched off and where to change it. |
| `hidden` | no | Nothing, and no tab either. |

**Why `off` still shows the tab.** A missing tab is indistinguishable from an
uninstalled plugin, so if you turn Perch off to test whether it is what is
slowing your pages, `hidden` leaves you with no confirmation that you did.
`off` leaves a tab that states its own condition.

To confirm it actually stopped collecting, check the appliance log:

```
[perch] render surface=server-tab id=14 mode=off ms.total=3 ... collectors=0 nodes=0 edges=0
```

`mode=off collectors=0` is the proof. A page that merely looks quicker is not.

**The report is unaffected in every mode.** This setting covers detail-page tabs
only, because a report is run deliberately and a tab renders on every page view.

### When the Server topology tab loads

**From 0.3.103 the server tab no longer collects while the detail page loads.**
The page carries a small placeholder, and the graph is fetched when the tab is
first visible. An unopened tab costs the page nothing. The instance, network and
cluster tabs still collect during page load in this release.

| Mode | What happens |
|---|---|
| `onOpen` *(default)* | The graph is fetched the first time the tab is opened, with a running timer, then "Loaded in N.N s". |
| `manual` | Nothing is fetched until *Load* is pressed. |

Each user can also tick **Don't auto-load this tab** on the tab itself. That
forces `manual` for them, in that browser only.

*Refresh* fetches a freshly collected graph instead of the cached one. On
failure the tab says why and offers *Retry*.

The first server detail page after a plugin restart may auto-load even in
`manual`, because the placeholder never reads settings itself and the settings
cache starts empty. Every page after the first request follows the setting.

Neither setting affects the report.

### A change is not instant

**Morpheus gives plugins no notification when settings are saved.** There is no
callback in the plugin API to hook, so Perch re-reads its settings on a timer
instead — the *Settings cache lifetime* above, 30 seconds by default.

So after changing the tab mode, **allow up to 30 seconds and reload the page.**
Lower the cache lifetime for a faster response at the cost of more reads; 0
re-reads on every page view and is not recommended.

---

## Upgrading

Upload the new jar the same way. Morpheus replaces the running plugin.

After upgrading, **check the console build lines from step 3.** Asset caching is the most common reason a new version appears to change nothing.

**Upgrading to 0.3.105 or later needs no hard refresh.** From 0.3.105 every asset URL carries the release, so a browser that has loaded Perch before fetches the new files on its own. Earlier releases requested assets at fixed URLs that Morpheus lets browsers cache for a year, so a returning browser could run the previous release's scripts.

## Uninstalling

Administration → Integrations → Plugins → Perch → Delete.

Perch stores no data of its own — no tables, no files on the appliance, no state on any host. Removing the plugin removes everything it was.
