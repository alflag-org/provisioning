# Provisioning

Ansible desired state for managed hosts. Host configuration lives in
[inventory](inventories/); reusable behavior lives in [roles](roles/).

## Set up

```bash
mise install
mise run setup
mise run check
```

CI uses the same setup and validation tasks. Unit tests cover custom program logic
with synthetic data; verify Ansible changes and deployed behavior separately.

## New guests

Use [Fedora host recipes](docs/fedora.md) for new VMs and explicitly allocated preinstalled machines. Existing Ubuntu VMs
and containers retain their inventory assignments. Only explicit allocations
can be created by Talos.

## Run

Configure SSH and privilege escalation for the selected inventory. Register
this repository as an Atlas Python program using [requirements.txt](requirements.txt)
and runtime fields `type`, `version`, and `environment`. Create its dependency environment
with `atlas env create`, install its requirements there, and generate command shims.
Put the Atlas shim directory on the operator's `PATH` and configure secret
providers on the control host.

Select a [playbook](playbooks/) and an explicit target. Declare the secrets
required by its roles as variable-to-provider-name mappings, without values:

```yaml
required_secrets:
  service_password: service.password
```

Use [none.yml](inventories/default/secret-requirements/none.yml) for operations
that need no secrets. Replace the placeholders and inspect check-mode results before applying:

```bash
provision '<playbook>' --limit '<target>' --required-secrets required-secrets.yml --check
provision '<playbook>' --limit '<target>' --required-secrets required-secrets.yml
```

Missing secrets stop execution. Ansible stdout and stderr remain suppressed.
Provision reports only Ansible's exit status. It does not collect execution
counts or task details.

Review the selected inventory and roles before applying. After applying, repeat
the same check and verify the target's configuration and service behavior directly.
An exit status of zero does not establish that no changes were needed. Check mode
may skip operations whose prerequisites are absent. Use local validation without
secret injection for syntax diagnostics.

The [GameAP guide](docs/gameap.md) explains enrollment and recovery decisions.

The [GitHub Actions Runner guide](docs/github-runner.md) covers isolated CI VMs,
explicit registration and removal, and operational verification.

Simple foreground applications can use the shared
[application service component](roles/components/application_service/). Services
prepare their executable and configuration before that component enables their
systemd instances. Processes requiring special systemd behavior use dedicated units.
Removing an assignment retains deployed resources; retire them explicitly through
resource cleanup. The [yomiage guide](docs/yomiage.md) covers its configuration
and operational prerequisites.

The [database guide](docs/mysql-platform.md) explains topology and recovery
considerations. The [cleanup playbook](playbooks/operations/resource-cleanup.yml)
applies declared retired-resource removals; inspect the inventory declarations
before running it. Removing a host from inventory does not destroy the machine.

Atlas and Talos deployments resolve each repository's `master` on the controller
at the start of the run. All batches use the same commit. A separate check or
apply resolves the branch again, so it can select a newer commit. The controller
needs Git and read access to the selected repositories.

The [Talos deployment playbook](playbooks/components/talos.yml) prepares the control
host's Talos checkout, configuration, dedicated Atlas venv, and command shims.
Foundation convergence prepares its sources before Atlas discovers commands.
Use `host-ctl ACTION HOST` for a declared [Fedora host](docs/fedora.md).
The recipe supplies the provider, services and initial membership.
Use `image-ctl status` to inspect image placements and consumers. Mutating
commands take effect immediately. Controller deployment tests startup with
`--help` and leaves hosts and images unchanged.

The [DNS guide](docs/dns.md) covers inventory-generated records, static records
for unmanaged devices and services, optional reverse records, and DNS convergence.

The [monitoring guide](docs/zabbix.md) covers the dedicated private Zabbix VM,
explicit agent enrollment, API configuration, and rebuilding after data loss.

For a new controller release, select an unused `/opt/provisioning-<release>` root
in controller inventory. Run [controller deployment](playbooks/operations/deploy-controller.yml)
from that reviewed checkout with the source archive and SHA-256. It installs
the matching dependencies and verifies command startup before activating the
new registration. An existing release with a different digest is rejected.

The [Atlas Cluster playbook](playbooks/components/atlas-cluster.yml) prepares the
inventory-managed Linux peers without enrolling them. The separate
[enrollment playbook](playbooks/operations/atlas-cluster-enroll.yml) initializes
the selected Cluster and joins prepared peers. Include the configured bootstrap
host in the operation's explicit target limit. That host supplies the initial shared
credential; peers have equal roles. The
[verification playbook](playbooks/operations/atlas-cluster-verify.yml) checks each
selected peer's observations against current inventory membership. Existing credentials and membership
in another Cluster are never replaced automatically. See the
[Atlas operator reference](https://github.com/alflag-org/atlas/blob/master/docs/reference.rst#cluster-membership)
for membership semantics and network requirements.
