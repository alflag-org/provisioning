# Private infrastructure monitoring

Provisioning configures a dedicated `monitor01` VM running Zabbix, PostgreSQL,
PHP and nginx. Monitoring is independent of the shared MySQL ReplicaSet.
Inventory selects monitored hosts; removing an assignment retains its Zabbix
definitions and history. Retire resources explicitly after reviewing retention.

## Prepare the VM and access

Create the guest separately in Proxmox. This repository configures existing
guests and does not create the monitoring VM. Use Ubuntu 24.04 or 26.04 amd64, initially
2 vCPU, 4 GiB memory and 40 GiB SSD. Verify the template, MGMT VLAN, guest address,
SSH access and available storage before adding `monitor01` to inventory under
`mgmt`, `provider_proxmox`, `platform_vm` and `svc_zabbix_server`.
The agent group includes the server group automatically.
Select the supported PostgreSQL/PHP combination in server inventory; convergence
rejects a runtime selection that disagrees with the guest's Ubuntu release.

The UI and API use HTTP on the inventory IPv4 address, restricted to the
allowed private source networks. Local access does not require a frontend
certificate or private key. External access goes through the operator-managed
Cloudflare Access path; this role does not create or modify that path. HTTP is
unencrypted between the client or connector and the monitoring VM. Verify the
existing access path and upstream network ACL before deployment; leave
StatusFrame unchanged. Agent traffic remains encrypted with per-host TLS PSKs.

## Apply in stages

Use the repository's normal setup and targeted foundation workflow first.
Review the [secret declarations](../inventories/default/secret-requirements/)
and create their logical names in the existing Atlas secret provider. The agent
PSK secret is a JSON object mapping inventory host names to distinct random
hexadecimal PSKs of at least 256 bits. Do not place values in inventory or
command arguments.

Monitoring deployment is separate from `site.yml`. For the prepared VM:

```bash
atlas run provision playbooks/components/services/zabbix-server.yml \
  --limit monitor01 \
  --required-secrets inventories/default/secret-requirements/zabbix-server.yml --check
atlas run provision playbooks/components/services/zabbix-server.yml \
  --limit monitor01 \
  --required-secrets inventories/default/secret-requirements/zabbix-server.yml
atlas run provision playbooks/components/services/zabbix-agent.yml \
  --limit monitor01 \
  --required-secrets inventories/default/secret-requirements/zabbix-agent.yml --check
atlas run provision playbooks/components/services/zabbix-agent.yml \
  --limit monitor01 \
  --required-secrets inventories/default/secret-requirements/zabbix-agent.yml
atlas run provision playbooks/operations/zabbix-configure.yml \
  --limit monitor01 \
  --required-secrets inventories/default/secret-requirements/zabbix-api.yml
```

A fresh check defers work that needs installed packages. API checks require a
running frontend and existing template/group prerequisites; they are not an
installation simulation. After initial configuration, repeat all three checks
with the same targets. Identity bootstrap skips the permissions module and its
dependent user/token setup in check mode because the permissions module does not
support it. Atlas suppresses
Ansible output, so verify actual target state separately from exit status.
The collection's item and trigger modules report planned changes during check
mode even for unchanged objects. Use an unchanged real API reapply to establish
convergence; those preview change flags are not a reliable drift count.

The initial schema is imported into an empty database only. Partial unrelated
schemas and release/schema mismatches stop deployment. The initial administrator
password is replaced through a loopback-only API before publishing the private
HTTP frontend.
If initial import succeeds but administrator setup is interrupted, keep the
frontend private and inspect the database; do not recreate it or leave the default
password active to bypass a failed run.

Add Linux hosts to `svc_zabbix_agent` in small batches. Apply the server playbook
to refresh its enrolled-source ingress, synchronize the API host definitions,
then apply agents with an explicit limit. Agents use encrypted active checks
and expose no passive listener. Normal foundation cleanup preserves resources
on explicitly enrolled monitoring hosts. Removing group membership alone is not
a retirement workflow: review both monitoring history and cleanup declarations.

The default Linux template supplies resource, disk and network checks. The
supplement adds Linux pressure metrics. Service selection follows existing
inventory service assignments and can be overridden per host. Only explicitly
enabled services belong in that selection; do not add a Minecraft unit or an
unregistered Runner based on an assumed service name.

The active Linux template's disk utilization and completed-operation rates use
the same kernel-stat sample as the read/write time rates. The
[disk correction operation](../playbooks/operations/zabbix-linux-disks.yml), with
its matching administrator secret declaration and the `monitor01` limit, updates
only the three existing prototypes. It preserves item identities and history.
Earlier utilization values used weighted I/O time, and earlier await values mixed
collection windows; the correction does not rewrite those historical values.

For existing Cloudflare connectors, the
[monitoring-only component](../playbooks/components/services/cloudflared-monitoring.yml)
selects an explicit loopback metrics listener while preserving the installed
binary and credential file. Use its empty secret declaration and an explicit
connector limit. It activates peers one at a time and requires a connected
ready response before continuing. The
[Cloudflare API operation](../playbooks/operations/zabbix-cloudflare.yml) uses its
matching administrator secret declaration with the `monitor01` limit to collect
readiness and edge connection counts through existing active agents.
[Cloudflare readiness](https://github.com/cloudflare/cloudflared/blob/master/metrics/readiness.go)
measures connectivity to the edge. StatusFrame continues to cover independent
external availability.

## Synchronize with a restricted token

Initial API configuration uses the administrator because retention, users,
actions and templates require administrative access. It also prepares the
`api-host-sync` identity and an ungenerated token. Generate that token once
in the private UI and store its value under the declared Atlas provider name.
The identity has access only to the managed host group, selected template groups
and explicitly allowed synchronization methods. It cannot delete hosts or
change users, actions or global settings.

Use the restricted credential for subsequent inventory enrollment:

```bash
atlas run provision playbooks/operations/zabbix-sync-hosts.yml \
  --limit monitor01 \
  --required-secrets inventories/default/secret-requirements/zabbix-sync-hosts.yml --check
atlas run provision playbooks/operations/zabbix-sync-hosts.yml \
  --limit monitor01 \
  --required-secrets inventories/default/secret-requirements/zabbix-sync-hosts.yml
```

PSKs are write-only in the API. A SHA-256 tag of each high-entropy key records
which key was applied, allowing unchanged runs to avoid rewriting it. Rotating a
PSK requires synchronizing both the API host and the corresponding agent.
Secret macros must use `type: secret` and resolve values through additional
Atlas secret declarations. Change their non-secret description when rotating
the value: the collection cannot compare masked API values. Never copy a raw
SNMP passphrase into an interface field; reference a secret macro there.

## Add service and device measurements

DNS success, timing and record checks run from `monitor01`, independently of
the DNS hosts' agents. Separate triggers distinguish one failed peer from a
complete recursive or authoritative service failure. Complete failure suppresses
the corresponding individual notifications. Recursive peers additionally resolve
an inventory-declared external name, separately from internal record checks.
Cached answers count as successful resolution. Response time can include an
error reply; use the independent success value when evaluating availability.

For DNS counters on already enrolled agents, use the dedicated
[DNS monitoring component](../playbooks/components/services/zabbix-dns.yml) with
an empty `required_secrets` mapping and an explicit DNS host limit. It configures
local control and the existing agent's collector one peer at a time. The
[DNS API operation](../playbooks/operations/zabbix-dns.yml) uses its matching
administrator secret declaration with the `monitor01` limit. No agent reinstall
or PSK transfer is needed. Recursive DNS additionally enables extended cumulative
statistics. The agent gets permission only for `stats_noreset`, not other DNS
administration commands.
Unbound counters cover queries, cache hits/misses, SERVFAIL and NXDOMAIN; NSD
counters cover queries and response codes. NSD has no recursive cache metrics.
The implementation follows the [Unbound counters](https://unbound.docs.nlnetlabs.nl/en/latest/manpages/unbound-control.html)
and [NSD counters](https://nsd.docs.nlnetlabs.nl/en/latest/manpages/nsd-control.html).

Observe existing MySQL Router clients with the
[Router API operation](../playbooks/operations/zabbix-mysql-router.yml), its
administrator secret declaration and the `monitor01` limit. It uses the existing
agents to read service and kernel listening-socket state from inventory-selected
clients. These observations preserve Router processes and configuration;
authenticated routing requires separate SQL credential acceptance.

For MySQL, enroll both ReplicaSet members as agents, then assign both to
`svc_zabbix_mysql`. Run the dedicated `zabbix-mysql.yml` playbook with that group
as the limit and its secret declaration. It reads live writability and replication
thread states before creating a local monitoring account through the single
writable member. It never promotes a member. The account can inspect global
status and performance schema, but cannot read application table data. The
official active MySQL template uses a local Unix-socket session; the supplemental
query reports runtime read-only flags without treating inventory names as roles.
After both local sessions work, use the [MySQL API operation](../playbooks/operations/zabbix-mysql.yml)
with its matching administrator secret declaration and the `monitor01` limit.
It updates only the two declared members and requires both existing hosts to
match their provider-managed agent PSK tags before any changes. It does not
bootstrap agents or rotate their keys.

Backup status collection is independent of that SQL account. Use the
[backup monitoring component](../playbooks/components/services/zabbix-mysql-backup.yml)
with its empty secret declaration and a selected MySQL member, followed by the
[backup API operation](../playbooks/operations/zabbix-mysql-backup.yml) with its
administrator declaration and the `monitor01` limit. These operations read
existing records and timer state; they do not run or schedule backups.
Completion and failure timestamps are evaluated across both members because a
normal Primary skip preserves an earlier completion while clearing current
attempt flags. Missing metadata remains an explicit collection failure. A
completion record establishes that the backup program completed its storage and
validation steps; restoration and off-site recovery require separate evidence.

Declare Proxmox and verified network devices under `zabbix_remote_targets`.
The [network playbook](../playbooks/operations/zabbix-network.yml) synchronizes
only the declared network devices using its matching secret declaration and
`monitor01` limit. Device accounts and source restrictions require separate
approval and setup; this operation changes Zabbix only. Before initial Zabbix SNMP
enrollment, verify authenticated high-capacity interface-counter GETs from
`monitor01` for every interface selected by discovery on each SNMP target, then supply
`ZABBIX_NETWORK_HC_VERIFIED=true` in that operation invocation's environment.
This acknowledgement requires separate actual GET evidence; the API operation
does not test SNMP connectivity. It changes only the standard
Generic template's two traffic OIDs to Counter64, retaining its keys for graph
and trigger compatibility, and refuses unrelated template consumers.

The first network operation adopts existing ICMP items and triggers without
clearing their history. It checks alert behavior before unlinking the ICMP
template, aligns trigger names and lets the standard template inherit the same
entities. Interrupted transitions can be resumed; ambiguous or modified alerts
require inspection. Record existing host ICMP threshold overrides in inventory
before adoption; preparation refuses to discard them or alter packaged alert
behavior. Check mode reports this transition and defers enrollment
that depends on its mutation. Full configuration and restricted synchronization
require this preparation before initial SNMP enrollment.
Each target supplies its actual template selection, interfaces, role tag and
macros through inventory. Use the packaged
[Proxmox VE by HTTP template](https://www.zabbix.com/integrations/proxmox)
with a separately verified read-only API token. Before enrolling the token, use
the [Proxmox template operation](../playbooks/operations/zabbix-proxmox.yml) with
its administrator secret declaration and the `monitor01` limit. It prepares
cluster/node, VM/LXC resource and storage measurements in the packaged template
without registering a Proxmox host. Users, hardware, SMART, certificates, updates
and guest-agent queries are excluded at their collectors or discovery rules;
filtering returned objects alone would still perform those API requests.
The template adds items under a Proxmox monitoring host rather than creating
duplicate guest Agent hosts. Backup/task failures and node I/O latency require
separate collection and acceptance.
Bootstrap requires TLS peer and hostname verification on its HTTP items and
nested prototypes. Trust the node's
CA on the monitoring server and use a private endpoint matching its certificate
before transmitting the token. Obtain device identity,
SNMPv3 algorithms, interface data and supported MIBs from each IX2215, AT-x510
and UPS before registering it. The role requires encrypted SNMPv3 and secret
macro references. VRRP, vendor CPU/memory, UPS runtime and Proxmox backup results
must be checked against actual supported items; this repository assigns no
unverified OIDs or device addresses. Declare private application HTTP responses and TCP endpoints in inventory and apply
[zabbix-service-checks.yml](../playbooks/operations/zabbix-service-checks.yml) with
its matching secret declaration and `monitor01` limit. These checks verify the
expected HTTP status and response body, or TCP connection availability, from the
monitoring server. TCP unavailability notifications follow the declared uptime
policy; collection continues for services whose stop notifications are disabled. They complement
StatusFrame's independent external availability checks.

## Alerts and capacity

Monitoring API configuration creates measurements and triggers without requiring
a notification destination. Configure Discord delivery separately with the
[notification playbook](../playbooks/operations/zabbix-notifications.yml) and its
[secret declaration](../inventories/default/secret-requirements/zabbix-notifications.yml)
using the same explicit server target. That operation uses the packaged Discord
media type and a recipient with read-only host access and no frontend access.
The action sends one problem message and one recovery message and pauses during
maintenance. Review the standard templates' initial thresholds against collected
baselines.

Apply the [dashboard playbook](../playbooks/operations/zabbix-dashboard.yml) with
its matching administrator secret declaration and the `monitor01` limit to create
the inventory-managed infrastructure dashboard. Inventory owns its pages and
widgets; applying again replaces manual changes to that dashboard. The host
navigator opens packaged dashboards for individual hosts. Additional service
panels require verified enrollment and measurements first.

Use the packaged Linux and Zabbix health dashboards to examine usage, saturation,
NVPS, item/host counts, queue, cache and poller utilization, and unsupported items.
Unused VMware, IPMI, Java, trap, connector and report metrics and triggers are
disabled in the health template to match the server's disabled features. Database
size and change per collection interval are measured separately. Investigate
enabled unsupported items rather than increasing resources without measurements.

For independent failure detection, select an off-site heartbeat service and
configure it to alert when three consecutive one-minute heartbeats are missing.
Supply its HTTPS POST endpoint through the separate deadman secret declaration,
then apply `zabbix-deadman.yml` explicitly. A heartbeat is sent only while the
local server and PostgreSQL are ready. The external service must deliver alerts
without relying on the monitored site or Zabbix. No provider is selected
implicitly, and existing StatusFrame configuration is untouched.

## Rebuild after data loss

Monitoring history and UI/API changes outside inventory are disposable. This
service does not take backups or require external backup storage. After loss,
create a fresh monitoring VM and reapply the server, agent and API configuration
from inventory using the existing Atlas secrets. History starts again from the
new deployment. Inventory-managed definitions are recreated; manual changes are
not restored. MySQL backup monitoring remains independent of this policy.

## Update a release explicitly

Keep the existing monitoring VM for an in-place upgrade. Before the maintenance
window, restore a consistent PostgreSQL backup into an isolated instance and run
the selected server against that copy. Isolate it from agents, notification
destinations and the production database. Verify both `dbversion` fields against
the [pinned schema](../roles/components/zabbix_repository/defaults/main.yml) and
check that host definitions, manual settings and historical samples survived.

For cutover, stop the Zabbix server and quiesce frontend/API writes. Take a final
backup and retain the matching packages and configuration for rollback. Change
the APT source and pin to the reviewed release, then upgrade the server, frontend,
SQL scripts and local agent with package auto-start suppressed. Start the new
server and allow its database patches to finish. Verify the schema, API, retained
data and arrival of new samples before reopening the frontend and updating the
remaining agents. Restore the matching database, configuration and packages
together if rollback is required. Normal server convergence checks the release
and schema before managing the installation.

See the [Zabbix package upgrade procedure](https://www.zabbix.com/documentation/8.0/en/manual/installation/upgrade/packages/debian_ubuntu)
for the upstream maintenance steps.

## Accept the deployment

Local checks and an API response do not establish host acceptance. Verify the
selected hosts, services, listeners and exact binary/schema versions after apply,
then repeat the same checks. Confirm enabled items collect real values, discovery
has completed and no unsupported enabled item remains. In a maintenance window,
stop and restore an enrolled agent, then one DNS peer, checking problem and recovery
events. Once notifications are configured, verify actual Discord deliveries.
Validate the independent heartbeat's missing-heartbeat alert. Device collection,
notification delivery and failure injection require the real VM, credentials and
network paths; do not infer them from CI or a test fixture.
