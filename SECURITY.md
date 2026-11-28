# Security

## Reporting a vulnerability

**Report it privately, here:**

→ **https://github.com/builtbyfood/perch/security/advisories/new**

**Do not open a public issue for a security problem.** A normal issue is visible
to everyone the moment you file it, including to anyone who would use it — and it
cannot be made private afterwards. The advisory form above is private between you
and the maintainer until a fix exists.

If that link does not work, private reporting has not been enabled on the
repository yet. In that case say only *"I have a security report"* in a public
issue, with no detail, and wait to be contacted.

Perch is a community plugin maintained by one person. There is no SLA. You will
get an acknowledgement, and a fix or an explanation of why there will not be one.

Please include the plugin version, your Morpheus version, and what an attacker
would gain. If a proof of concept requires details about your estate, say so and
we will find another route rather than putting it in an advisory that may later
be published.

---

## The thing you need to know before deploying

**Perch does not filter by tenant.**

Perch reads the Morpheus database directly, through a connection that performs
**no tenant evaluation**. It does not go through the Morpheus API, so it does not
inherit Morpheus RBAC.

The consequence: **any user who can open a Perch surface sees the whole estate
that surface returns**, regardless of which tenant they belong to or what they
can see elsewhere in Morpheus.

This is a property of how Perch reads, not a bug with a patch pending. The only
control is `getMasterOnly()` — restricting the plugin to the master tenant.

**If you run sub-tenants, decide this deliberately before exposing Perch to
them.** Role permissions on Reports and Infrastructure limit *who can open a
surface*; they do not limit *what the surface contains*.

### HTTP routes — two, and one returns topology

Perch declares two HTTP routes. **On Morpheus 9.1.0 both answer:**

| Route | First seen answering | Returns |
|---|---|---|
| `/plugin/perch/ping` | 2026-11-18 | The plugin version, a routing flag and the route list. It reads no database, contacts no host and reads no settings. |
| `/plugin/perch/tab?surface=server&id=<n>` | 2026-11-24 | **Topology.** JSON holding the rendered graph the server tab draws for one server, whether it came from cache, the time taken, and node and edge counts. |

From 0.3.103 on, the server tab fetches its graph from `/plugin/perch/tab` when the
tab is opened, instead of building it while the detail page loads.

**`/plugin/perch/tab` reads the Morpheus database the same way every Perch
surface does: directly, with no tenant evaluation.** The only tenant check is the
one in the route's own handler, described below. As with the tab itself, the
graph around a server you may see can contain the hosts, networks and neighbours
it is connected to, whichever tenant they belong to.

**What gates it:**

1. **The route permission `admin-cm / full`.** Morpheus checks this before
   Perch's code runs. A request without a session is redirected to the login page
   before route lookup (observed). A signed-in user without the permission is
   expected to be refused; **that case has not yet been observed**, and the
   verified sessions were all admin. The permission is stricter than the one that
   opens a server's detail page, so a non-admin who can see the Topology tab will
   see its placeholder and then an error, not the graph.
2. **A per-user lookup of the requested server.** The handler loads the server
   by id *as the calling user*. A user in the master tenant may see any server;
   anyone else only servers belonging to their own tenant. Any other id is
   refused with the same message as an id that does not exist. An id in a query
   string is not, by itself, authorisation.

When the Topology tab setting is `off` or `hidden`, the handler refuses and
collects nothing. That is covered by the test suite and not yet observed live.

**Neither route changes anything.** `refresh=1` discards Perch's own cached copy
of that one graph and nothing else. There is no mutating endpoint and there should
never be one.

**On Morpheus 9.0 the same build answered on no route.** Requests to every
declared path produced no log line and no response from the plugin, and the
callback Morpheus uses to ask a plugin for its routes was never invoked. Nothing
in Perch changed between the 9.0 observation and the 9.1 one. **Why 9.0 did not
route is not known**, and this document does not guess. So on 9.0.x the server
tab is expected to show its placeholder and then fail to load. 0.3.103 and later
have not been run on 9.0. The report and the other three tabs do not use a
route.

> If you see a Perch route behave differently from this on your Morpheus, that is
> worth an issue.

---

## What Perch never reads

Perch's queries **never select a credential-bearing column**. Specifically
excluded, everywhere, including in the diagnostic scripts:

| Column | Why |
|---|---|
| `config` | holds encrypted secrets on several tables |
| `ssh_password`, `service_password` | credentials |
| `raw_data` | vendor payloads, unbounded and unaudited |
| `last_stats` | cached blobs that have carried credentials |

If you find a query that reads one of these, that is a security bug and the
advisory form above is the right route for it.

---

## What Perch writes

Nothing.

Perch never writes to the Morpheus database, never provisions, and never changes
a host. The host-telemetry layers run read-only commands over the Morpheus agent
and are off by default. Perch stores no data of its own — no tables, no files on
the appliance, no state on any host.

Removing the plugin removes everything it was.

---

## Host telemetry and privilege

The optional host-telemetry layers execute commands on your hypervisors through
the Morpheus agent. Read [the install guide's privileges
section](docs/INSTALL.md#privileges) before enabling them.

The short version: **do not wildcard the `virsh` arguments.** An unrestricted
`virsh` grant allows destroy, edit and detach on every domain on that host.
Pinning to `domstats --interface` grants exactly one read-only call.

---

## Diagnostic output is your infrastructure

The scripts in `tools/` capture hostnames, IP addresses, MAC addresses, and the
names of your clouds, servers and networks. They deliberately exclude every
credential-bearing column listed above.

**A public issue tracker is public.** Review the file and redact anything you
would not post, and see [FEEDBACK.md](FEEDBACK.md) for what is actually needed —
which is usually much less than the whole capture.
