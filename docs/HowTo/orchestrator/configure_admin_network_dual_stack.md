# Configure Admin-Network Dual-Stack

## Overview

With a dual-stack admin network, each cluster node holds an IPv4 address and a
declared IPv6 address on its admin interface. The Omnia Infrastructure Manager
(OIM) serves its provisioning services, DNS, time, and directory services over
both address families, and nodes reach OIM services by the OIM name.

How Omnia handles the two address families:

- **IPv4 stays the boot and management plane.** Nodes PXE boot over IPv4, fetch
  the root file system over IPv4, and Omnia reaches nodes over IPv4 for
  Ansible and SSH.
- **IPv6 is added after the operating system is up.** Omnia assigns each node the
  IPv6 address that you declare in the mapping file, as a static address, together
  with its IPv4 address. Nodes do not use Router Advertisements or DHCPv6 for
  their admin address or route.
- **The mapping file is the single source of addresses.** Omnia publishes only the
  addresses that you declare and review in `pxe_mapping_file.csv` to SMD, DNS, and
  node configuration.
- **Nodes without an IPv6 address stay IPv4-only.** They are reported, and they get
  no SLAAC address.

Dual-stack is optional. With `admin_addr_mode` unset or `ipv4-only`, behavior is
the same as in an IPv4-only deployment, apart from the additions listed in
[IPv4-only compatibility](#ipv4-only-compatibility).

This release does not support IPv6 network boot, an IPv6-only admin network,
IPv6 for iDRAC operations, Kubernetes, Slurm, or telemetry over IPv6, or
conversion of already provisioned nodes in place.

## How provisioning works in dual-stack

1. Orchestrator validates `network_spec.yml` and the mapping file. Any error stops
   the run before any change, and the message names the field, the node, and the
   value.
2. For each node with `ADMIN_IPV6`, Orchestrator registers the IPv4 address
   (`management`) and the IPv6 address (`admin_ipv6`) on the node's admin interface
   in SMD, publishes AAAA and PTR records, and renders the node's IPv6
   configuration, all from the mapping value.
3. Before any node is set to PXE boot, Orchestrator checks the root file system
   endpoint from `build_status.yml`. See
   [Root file system endpoint](#root-file-system-endpoint).
4. Nodes PXE boot over IPv4. In dual-stack, the `ip6=off` kernel parameter is no
   longer set. The boot parameters keep `ip=dhcp`.
5. After the operating system is up, cloud-init and NetworkManager apply the
   declared IPv6 address with the declared prefix length and keep the IPv4 address
   as primary. The address survives reboot.
6. Orchestrator records the applied state per node and publishes AAAA, PTR, and the
   SMD `admin_ipv6` entry only for nodes whose IPv6 is applied.
7. Orchestrator probes each OIM service once per address family and writes the
   per-node report. See [Verification](#verification).

## Prerequisites

### OIM and sibling services

- Enable dual-stack on the OIM and redeploy the containers that setup lists. See
  the OIM dual-stack setup procedure.
  `primary_oim_admin_ipv6` in `network_spec.yml` must equal
  `SYSTEM_ADMIN_NIC_IPV6`.
- Deploy Pulp and Image Build Manager for dual-stack so that `repo_status.yml` and
  `build_status.yml` carry name-based endpoints. See
  the Repository Manager dual-stack endpoint procedure
  and the Image Build Manager dual-stack procedure.
- Build the images with the IPv6 components. Every image needs NetworkManager, the
  `nmcli` tool, and the cloud-init NetworkManager integration.

### Switches and the admin VLAN

Omnia does not configure or model switches. Configure the admin VLAN before you
provision, using your switch vendor's documentation.

| Requirement | Why |
|---|---|
| **RA guard** on node-facing ports | Nodes do not use Router Advertisements. RA guard protects the segment from rogue advertisements. |
| **DHCPv6 snooping** | Omnia does not use DHCPv6 for the admin address. Snooping blocks rogue DHCPv6 servers. |
| **MLD snooping that delivers solicited-node multicast to nodes** | IPv6 neighbor discovery uses solicited-node multicast. If the switch snoops MLD but does not forward that traffic to nodes, nodes become unreachable over IPv6 although they hold their address. |
| **A first-hop router, if nodes must reach off-link IPv6 destinations** | See [Default route and on-link-only networks](#default-route-and-on-link-only-networks). |

!!! warning "Do not run a Router Advertisement daemon on the OIM"

    Omnia never starts a Router Advertisement service on the OIM and does not
    enable IPv6 forwarding for node traffic. A daemon such as `radvd` on the OIM can
    black-hole IPv6 traffic for every host on a shared admin segment.

### Neighbor-table sizing

Each node adds one IPv4 ARP entry and up to three IPv6 neighbor entries (global,
unique-local, and link-local) on the OIM. On one admin segment with many nodes, the
default Linux limits can be too small, and neighbor-table overflow causes
intermittent unreachability.

1. Estimate the entries: `nodes x (1 + IPv6 addresses per node)`, plus the
   other hosts on the segment.
2. Compare it with the current limits. Linux defaults are `gc_thresh1=128`,
   `gc_thresh2=512`, and `gc_thresh3=1024` for each family.

    ```bash title="Run on: OIM host"
    sysctl net.ipv4.neigh.default.gc_thresh1 net.ipv4.neigh.default.gc_thresh2 net.ipv4.neigh.default.gc_thresh3
    sysctl net.ipv6.neigh.default.gc_thresh1 net.ipv6.neigh.default.gc_thresh2 net.ipv6.neigh.default.gc_thresh3
    ```

3. Raise `gc_thresh3` (and `gc_thresh2`) for each family above the estimate, or split
   the cluster across several admin subnets.

## Configure `network_spec.yml`

In the `admin_network` entry, set `admin_addr_mode` to `dual-stack` and add the
IPv6 fields. For the full reference, see
[network_spec.yml](../../Reference/Configuration/network_spec.md).

```yaml title="File: $OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/network_spec.yml"
Networks:
  - admin_network:
      oim_nic_name: "eno1"
      ipv4_subnet: "172.16.107.0"
      ipv4_netmask_bits: "24"
      primary_oim_admin_ipv4: "172.16.107.254"
      primary_oim_bmc_ipv4: ""
      ipv4_router: "172.16.107.254"
      ipv4_dynamic_range: "172.16.107.201-172.16.107.250"
      admin_addr_mode: "dual-stack"
      ipv6_subnet: "fd00::"
      ipv6_netmask_bits: "64"
      primary_oim_admin_ipv6: "fd00::150"
      ipv6_router: "fe80::1"
      ipv6_node_policy: "allow-partial"
      dns: ["fd00::53"]
      ntp_servers: []
      additional_subnets: []
```

| Field | Rule |
|---|---|
| `admin_addr_mode` | `ipv4-only` (default when absent) or `dual-stack`. `ipv6-only` is rejected for the admin network. |
| `ipv6_subnet`, `ipv6_netmask_bits`, `primary_oim_admin_ipv6` | Required in `dual-stack`. The prefix length is 64 through 120. The OIM address must be inside the prefix and must equal `SYSTEM_ADMIN_NIC_IPV6`. Rejected in `ipv4-only`. |
| `ipv6_router` | Optional, `dual-stack` only. Next hop that nodes use as the IPv6 default route. |
| `ipv6_node_policy` | Optional, `dual-stack` only. `allow-partial` (default) lets nodes without `ADMIN_IPV6` stay IPv4-only. `require-all` fails validation when any node row has an empty `ADMIN_IPV6`, and names every such node. |
| `dns`, `ntp_servers[].address` | Accept a hostname, an IPv4 address, or an IPv6 address. |

All IPv6 addresses must be global unicast or unique-local. `ipv6_router` can also be
link-local, because a first-hop router is commonly addressed by its link-local
address. The Discovery copy of `network_spec.yml` accepts the same fields.

The admin-network IPv4 field names are renamed. The earlier names are accepted for
one release with a deprecation warning. Setting an earlier and a new name to
different values fails validation and names both fields. See
[Migrate existing input files](#migrate-existing-input-files).

### Default route and on-link-only networks

Nodes apply their IPv6 address statically and do not process Router Advertisements,
so a switch advertisement cannot supply the default route. The default route is the
`ipv6_router` input.

| `ipv6_router` | Result on dual-stack nodes |
|---|---|
| Set | The node's IPv6 default route points to `ipv6_router` on the admin interface. |
| Absent | The admin network is **on-link only**. Nodes have no IPv6 default route. |

Choose a first-hop router that is a global unicast, unique-local, or link-local
address. It must not equal any node, OIM, or InfiniBand address. If it is global
unicast or unique-local, it must be inside the admin prefix. The OIM is not an IPv6
router, so do not use the OIM address.

On an on-link-only network, nodes reach only on-link IPv6 destinations: the OIM and
the other nodes on the admin segment. Off-link IPv6 destinations fail, for example
an external NTP server, a site LDAP server, or a registry that you give by an IPv6
address. The report states the on-link-only topology instead of reporting an IPv6
fault.

## Configure the mapping file

The mapping file is the single authority for node IPv6 addresses. Add the optional
`ADMIN_IPV6` and `BMC_IPV6` columns. For the full reference, see
[PXE mapping file](../../Reference/SampleFiles/pxe_mapping_file.md).

```csv title="pxe_mapping_file.csv"
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IPV4,BMC_MAC,BMC_IPV4,IB_NIC_NAME,IB_IPV4,IB_IPV6,ADMIN_IPV6,BMC_IPV6
slurm_control_node_rhel_10_2_x86_64,grp0,ABCD12,,nid001,02:00:00:00:01:01,172.16.107.52,02:00:00:00:02:01,172.17.107.52,InfiniBand.Slot.7-1,192.168.0.100,fd00:1b::100,fd00::52,
slurm_node_rhel_10_0_aarch64,grp1,ABCD34,,nid002,02:00:00:00:01:03,172.16.107.43,02:00:00:00:02:03,172.17.107.43,,,,fd00::43,
login_node_rhel_10_2_x86_64,grp8,ABCD78,,nid003,02:00:00:00:01:04,172.16.107.41,02:00:00:00:02:04,172.17.107.41,,,,,
```

Rules for `ADMIN_IPV6`:

- It is optional. A node without a value stays IPv4-only and is reported. With
  `ipv6_node_policy: require-all`, an empty value fails validation.
- In `dual-stack`, the value must be inside the admin IPv6 prefix, unique across
  nodes, different from the OIM admin IPv6 and from every `IB_IPV6` value, and
  global unicast or unique-local.
- Addresses are compared in canonical compressed form, so `fd00::43` and
  `fd00:0:0:0:0:0:0:43` are duplicates.
- In `ipv4-only`, any non-empty value is rejected.
- Omnia does not derive addresses from the MAC address (no EUI-64 or SLAAC).
- If Discovery left a value empty (for example after an address collision), enter an
  address in the reviewed file. Discovery-generated values are proposals until you
  review them.

Rules for `BMC_IPV6`:

- It is optional, and it must be the last address column. A file without it keeps
  working.
- Orchestrator validates it (global unicast or unique-local, unique across the file,
  not equal to a node admin address) and records it with the node's BMC component.
- In this release, every BMC, Redfish, and power or boot-control call still uses
  `BMC_IPV4`. A node with an empty `BMC_IPV4` has no BMC endpoint, even when
  `BMC_IPV6` is set.

Column names, not positions, locate the data. The canonical header uses `ADMIN_IPV4`
and `BMC_IPV4`. The earlier headers (`ADMIN_IP`, `BMC_IP`, with or without the
InfiniBand and IPv6 columns) are accepted for one release with a deprecation
warning. A file that mixes an old and a new name for the same column fails
validation and names both columns.

## Root file system endpoint

Nodes always fetch the root file system over IPv4. Before any node is set to PXE
boot, Orchestrator checks the endpoint in `build_status.yml` that applies to your
configuration, and it stops the run if the endpoint cannot be used.

| Storage | Cluster DNS (`dns_enabled`) | Root file system URL | Stops before PXE when |
|---|---|---|---|
| Local MinIO | `true` | `endpoint_url` (OIM name) | The name has no A record in the OIM CoreDNS, or the OIM has no IPv4 connection to the endpoint |
| Local MinIO | `false` | `boot_endpoint_url` (IPv4 address) | `boot_endpoint_url` is missing or not an IPv4 address |
| External S3 | any | `boot_endpoint_url` | It is empty or an IPv6 address; with cluster DNS off, also a hostname; with cluster DNS on, a hostname without an A record or without an IPv4 connection |
| Any, with an older `build_status.yml` that has no `boot_endpoint_url` | `false` | `endpoint_url`, if it is an IPv4 address | `endpoint_url` is a hostname or an IPv6 address; rebuild the status file |

In `ipv4-only` mode, the root file system URL is always the IPv4 boot endpoint, so
the kernel command line equals the IPv4-only release.

The hostname check asks the OIM CoreDNS for an A record, not the OIM system
resolver. A name that has only an AAAA record fails. Success of this check from the
OIM does not prove the path from the node, so also fetch the root image from a PXE
booted node when you qualify a new network.

## Node IPv6 configuration

| Node row | NetworkManager configuration | Default route |
|---|---|---|
| `dual-stack`, `ADMIN_IPV6` set | `ipv6.method manual` with the address and prefix. Router Advertisements are not processed. Privacy addresses are off. | `ipv6_router`, if set; none otherwise |
| `dual-stack`, `ADMIN_IPV6` empty | `ipv6.method link-local`. No global or SLAAC address, even when the VLAN sends Router Advertisements. | None |
| `ipv4-only` | Unchanged from earlier releases; `ip6=off` stays on the kernel command line. | None |

The admin interface does not gain SLAAC-derived or privacy addresses. A node that
fails to apply its address (for example, because the address is already in use on
the segment) keeps its IPv4 connectivity, and the report marks the node as failed
with the reason.

When a name resolves to both families, the client's resolver policy decides which
family it tries first. glibc clients (ssh, Slurm, dnf) can try IPv6 first for
unique-local destinations. Omnia does not edit `/etc/gai.conf`, and it publishes a
node's IPv6 record only after the node holds the address.

## OIM services in dual-stack

| Service | Dual-stack behavior |
|---|---|
| **CoreDNS** | Publishes A and AAAA for the OIM name, and A, AAAA, and PTR for nodes, over IPv4 and IPv6 transport. Node AAAA and PTR records exist only for nodes whose IPv6 is applied. Custom hostnames are covered. If CoreDNS cannot bind the IPv6 address, the run fails and names the address and port 53. In `ipv4-only`, no OIM record is added. |
| **HAProxy front end** (SMD, boot-service, metadata-service, tokensmith) | Accepts IPv4 and IPv6 connections on the same ports, with the same certificate. The certificate carries the OIM name and the OIM IPv6 address. The IPv6 scope mirrors the IPv4 scope. If HAProxy cannot bind IPv6, the run fails and names the service and the address. It does not report success with an IPv4-only front end. |
| **Chrony** | The OIM allows NTP clients from the admin IPv4 subnets and the admin IPv6 prefix, and answers over both families. Dual-stack nodes use `server <OIM name> iburst`. An unreachable upstream server is skipped and reported. |
| **OpenLDAP** (optional) | LDAP (389) and LDAPS (636) accept IPv4 and IPv6. The certificate carries the OIM name, the OIM IPv4 address, and the OIM IPv6 address when generated in dual-stack. Nodes use `ldaps://<OIM name>:636`. Dual-stack nodes set the SSSD lookup order to `ipv6_first`. |
| **OIM `/etc/hosts`** | Main owns the OIM name entry. Orchestrator does not write its own line. If the Main-managed entry is missing, the run fails and states that setup must be rerun. |

When cluster DNS is disabled, nodes resolve names from `/etc/hosts`. Orchestrator
writes the OIM name with the OIM IPv4 address and, for dual-stack nodes, the OIM
IPv6 address into each node's `/etc/hosts`. If an explicit Pulp name differs from the
OIM name, the same line lists it. Omnia publishes no other name: a name that nodes
must use, such as a Kubernetes API endpoint, must be an IP address or be added with
[additional cloud-init](configure_additional_cloud_init.md).

## Migrate existing input files

The following renames apply to `network_spec.yml` and `pxe_mapping_file.csv`. Both the
earlier and the new names are accepted for one release; the earlier names produce a
deprecation warning that names the replacement.

| Location | Earlier name | New name |
|---|---|---|
| `admin_network` | `subnet` | `ipv4_subnet` |
| `admin_network` | `netmask_bits` | `ipv4_netmask_bits` |
| `admin_network` | `router` | `ipv4_router` |
| `admin_network` | `dynamic_range` | `ipv4_dynamic_range` |
| `admin_network` | `primary_oim_admin_ip` | `primary_oim_admin_ipv4` |
| `admin_network` | `primary_oim_bmc_ip` | `primary_oim_bmc_ipv4` |
| Each `additional_subnets` entry | `subnet`, `netmask_bits`, `router`, `dynamic_range` | `ipv4_subnet`, `ipv4_netmask_bits`, `ipv4_router`, `ipv4_dynamic_range` |
| Mapping file | `ADMIN_IP` | `ADMIN_IPV4` |
| Mapping file | `BMC_IP` | `BMC_IPV4` |

The `additional_subnets` list keeps its name. To migrate:

1. In `network_spec.yml`, rename each field in the table. Do not leave both an earlier
   and a new name in the same entry with different values.
2. In `pxe_mapping_file.csv`, rename the `ADMIN_IP` and `BMC_IP` header cells. Do not
   mix an earlier and a new name for the same column. Optionally add the `ADMIN_IPV6`
   and `BMC_IPV6` columns after `IB_IPV6`.
3. Rerun Orchestrator. Confirm that no deprecation warning remains.

Migrating the names does not enable dual-stack. Behavior stays IPv4-only until you set
`admin_addr_mode: "dual-stack"`.

## Enable dual-stack on an installed cluster

Setting dual-stack inputs on an installed cluster and rerunning Orchestrator updates
the OIM side only: CoreDNS, HAProxy, chrony, and OpenLDAP.

- **Provisioned nodes are not changed.** The rerun reports them as "IPv4-only (not
  converted)".
- **No IPv6 record for a node that does not hold the address.** DNS and SMD get an
  IPv6 entry for a node only after the node is reprovisioned and the report shows
  its IPv6 as applied.
- **Reprovision one node at a time** to make an installed node dual-stack. See
  [Reprovision a Cluster](../../Operations/reprovision_cluster.md). Bulk conversion
  and in-place rollback of converted nodes are not part of this release.
- **Certificates are not replaced automatically.** The self-signed certificates for
  Pulp, the Build Stream API, and OpenLDAP keep working for the nodes that trust
  them. The run lists the identities that a certificate lacks and the nodes and
  consumers that hold it, and URLs stay IPv4-based until the certificate carries the
  name. Replacing a certificate requires nodes that hold the old one to be
  reprovisioned or refreshed.
- **Returning to `ipv4-only` is not supported** for a cluster whose nodes were
  provisioned dual-stack. Validation fails and names the affected nodes.

To undo dual-stack before any node is provisioned dual-stack, set
`admin_addr_mode: "ipv4-only"`, remove the `ADMIN_IPV6` values and the IPv6 fields,
and rerun. DNS and SMD drop the IPv6 records.

## Verification

1. Check the report that provisioning wrote. It lists, per node, the declared IPv6
   address, the state (applied, not declared, or failed with the reason), and the
   address family used to reach OIM services.

2. On a dual-stack node, check the addresses, the route, and the NetworkManager
   method:

    ```bash title="Run on: dual-stack node"
    ip -6 addr show dev <admin-interface> scope global
    ip -6 route show default
    nmcli -f ipv6.method,ipv6.addresses,ipv6.gateway connection show <connection>
    ```

    The interface holds the IPv4 address and the declared IPv6 address with the
    prefix length, and no other global address from the admin prefix.

3. Probe each OIM service once per address family, with the client forced to that
   family:

    ```bash title="Run on: dual-stack node"
    curl -4 -sk -o /dev/null -w '%{http_code}\n' https://<OIM-name>/
    curl -6 -sk -o /dev/null -w '%{http_code}\n' https://<OIM-name>/
    dnf --setopt=ip_resolve=6 makecache
    chronyc -6 sources
    ```

4. Check DNS from the OIM, for the forward and reverse records:

    ```bash title="Run on: OIM host"
    dig +short AAAA nid002.<SYSTEM_DOMAIN_NAME> @<OIM-IPv6>
    dig +short -x <node-IPv6> @<OIM-IPv6>
    ```

    A node without `ADMIN_IPV6`, or whose IPv6 is not applied, returns no AAAA record.

## IPv4-only compatibility

With `admin_addr_mode` unset or `ipv4-only`, and no explicit service hostname,
Omnia keeps IP-based URLs, adds no certificate identity, regenerates no certificate,
and publishes no OIM name record. The kernel command line (including `ip6=off` and the
IPv4 `root=live:` URL), SMD entries, CoreDNS content, HAProxy bindings, node
`/etc/hosts`, node IPv6 state, firewall rules, and DHCP behavior do not change. The
differences are:

| Item | Difference in IPv4-only |
|---|---|
| `build_status.yml` | New field `s3_configurations.boot_endpoint_url`; all existing fields and values unchanged. |
| `pxe_mapping_file.csv` and `bmc_group_data.csv` | Files that Omnia generates use the canonical header, with empty `ADMIN_IPV6` and `BMC_IPV6` columns, and `bmc_group_data.csv` gains an optional trailing `BMC_IPV6` column. The earlier names are accepted by every reader for one release. |
| OIM `/etc/hosts` | One Omnia-managed entry, owned by Main. Matching lines that you own are kept. |
| Deprecated input names | New names accepted; old names accepted with a warning. |
| Explicit service hostname | If you set a service hostname such as `pulp_server_hostname`, name-based URLs and a certificate with that name apply, and the run reports the trust impact. |

A routine rerun of the new release on an installed IPv4-only cluster changes no
certificate, address, or record that nodes rely on.

## Related documentation

- [Dual-Stack Admin-Network Issues](../../Troubleshooting/orchestrator/admin_network_dual_stack.md)
- [network_spec.yml](../../Reference/Configuration/network_spec.md)
- [PXE mapping file](../../Reference/SampleFiles/pxe_mapping_file.md)
- [Cluster DNS](../../Overview/cluster_dns.md)
- [Provision Nodes](provision_nodes.md)
