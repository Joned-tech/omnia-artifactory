# Dual-Stack Admin-Network Issues

Issues with the admin-network IPv6 inputs, the mapping file, the root file system
endpoint, node IPv6 assignment, OIM name resolution, and OIM services in dual-stack.

Validation runs before any change. Every validation message names the field, the
node, and the value, and the run stops without changing the cluster. Fix every
reported error and rerun.

For the procedure, see [Configure Admin-Network Dual-Stack](../../HowTo/orchestrator/configure_admin_network_dual_stack.md).

| If you see | Go to |
|---|---|
| Validation names a missing IPv6 prefix, prefix length, or OIM IPv6 | [Required dual-stack fields are missing](#required-dual-stack-fields-are-missing) |
| Validation says the OIM IPv6 must equal the OIM identity | [The OIM IPv6 differs from the OIM identity](#the-oim-ipv6-differs-from-the-oim-identity) |
| Validation rejects `ipv6-only` or IPv6 fields in `ipv4-only` | [The address-family mode is rejected](#the-address-family-mode-is-rejected) |
| Validation names `ipv6_router` | [The IPv6 router is rejected](#the-ipv6-router-is-rejected) |
| Validation names a node and `ADMIN_IPV6` | [A node `ADMIN_IPV6` value is rejected](#a-node-admin_ipv6-value-is-rejected) |
| Validation says `require-all` blocks a node | [The strict node policy blocks provisioning](#the-strict-node-policy-blocks-provisioning) |
| Validation names two columns of the header | [The mapping header mixes old and new names](#the-mapping-header-mixes-old-and-new-names) |
| Validation names `BMC_IPV6` | [A `BMC_IPV6` value is rejected](#a-bmc_ipv6-value-is-rejected) |
| Validation names `dns`, `ntp_servers`, or `mounts[].source` | [A service address input is rejected](#a-service-address-input-is-rejected) |
| A warning says an input name is deprecated | [A deprecated input name is reported](#a-deprecated-input-name-is-reported) |
| Provisioning stops before any node boots, naming `build_status.yml` or a host name | [The root file system endpoint check fails](#the-root-file-system-endpoint-check-fails) |
| A node is IPv4-only, or the report marks IPv6 as failed | [A node does not hold its IPv6 address](#a-node-does-not-hold-its-ipv6-address) |
| A node cannot reach an IPv6 destination off the admin segment | [A node cannot reach off-link IPv6 destinations](#a-node-cannot-reach-off-link-ipv6-destinations) |
| A node is unreachable over IPv6 although it holds its address | [A node holds its address but is unreachable over IPv6](#a-node-holds-its-address-but-is-unreachable-over-ipv6) |
| A node has an unexpected global IPv6 address or route | [A node has an unexpected IPv6 address or route](#a-node-has-an-unexpected-ipv6-address-or-route) |
| No AAAA record for a node | [DNS has no AAAA record for a node](#dns-has-no-aaaa-record-for-a-node) |
| The run fails naming an address and port 53, or a service and address | [An OIM service cannot bind IPv6](#an-oim-service-cannot-bind-ipv6) |
| The run states that setup must be rerun | [The Main-managed OIM entry is missing](#the-main-managed-oim-entry-is-missing) |
| Validation says in-place conversion is not supported | [Returning to IPv4-only is rejected](#returning-to-ipv4-only-is-rejected) |
| Intermittent unreachability at large node counts | [The neighbor table overflows](#the-neighbor-table-overflows) |

## Required Dual-Stack Fields Are Missing

???+ note "Symptom"

    Validation fails and names the missing field, for example the IPv6 prefix, the
    prefix length, or `primary_oim_admin_ipv6`.

??? note "Cause"

    With `admin_addr_mode: "dual-stack"`, `ipv6_subnet`, `ipv6_netmask_bits`, and
    `primary_oim_admin_ipv6` are required. `ipv6_netmask_bits` must be 64 through
    120.

??? note "Resolution"

    Add the named field to the `admin_network` entry of `network_spec.yml`, and
    rerun. See [network_spec.yml](../../Reference/Configuration/network_spec.md).

## The OIM IPv6 Differs From the OIM Identity

???+ note "Symptom"

    Validation fails and states that `primary_oim_admin_ipv6` must equal the OIM
    identity IPv6, and it shows both values.

??? note "Cause"

    `primary_oim_admin_ipv6` is not equal to `SYSTEM_ADMIN_NIC_IPV6` in
    `/etc/omnia/omnia.env`, or it is outside `ipv6_subnet`/`ipv6_netmask_bits`.

??? note "Resolution"

    Set both values to the same address (compared in canonical form), and make sure
    the address is inside the admin prefix. Rerun.

## The Address-Family Mode Is Rejected

???+ note "Symptom"

    - Validation states that `ipv6-only` is not supported for the admin network in
      this release.
    - Validation states that an IPv6 attribute (`ipv6_subnet`, `ipv6_router`,
      `ipv6_node_policy`, and others) requires `dual-stack`.

??? note "Cause"

    The admin network supports `ipv4-only` (default) and `dual-stack`. IPv6
    attributes are accepted only in `dual-stack`.

??? note "Resolution"

    Set `admin_addr_mode` to `dual-stack`, or remove the IPv6 attributes to stay
    IPv4-only.

## The IPv6 Router Is Rejected

???+ note "Symptom"

    Validation names `ipv6_router` and the rule: the prefix that it must be in, the
    address that it duplicates, or the accepted classes.

??? note "Cause"

    `ipv6_router` must be global unicast, unique-local, or link-local. It must not
    equal any node, OIM, or InfiniBand address. A global unicast or unique-local
    value must be inside the admin prefix. It requires `dual-stack`.

??? note "Resolution"

    Use the address of your first-hop router, for example its link-local address
    (`fe80::1`) or an address inside the admin prefix. To run without an IPv6
    default route, remove `ipv6_router` and accept an on-link-only admin network.

## A Node `ADMIN_IPV6` Value Is Rejected

???+ note "Symptom"

    Validation names the node, the address, and the rule: outside the prefix, a
    duplicate in canonical form (naming both nodes), equal to the OIM admin IPv6 or
    to an `IB_IPV6` value, a rejected address class, or a value present in
    `ipv4-only` mode.

??? note "Cause"

    `ADMIN_IPV6` must be inside the admin IPv6 prefix, unique across nodes,
    different from the OIM admin IPv6 and every `IB_IPV6`, and global unicast or
    unique-local. It is rejected when `admin_addr_mode` is `ipv4-only`.

??? note "Resolution"

    Correct the value in `pxe_mapping_file.csv`, or clear it for a node that stays
    IPv4-only, and rerun. Compare addresses in canonical form: `fd00::43` and
    `fd00:0:0:0:0:0:0:43` are the same address.

## The Strict Node Policy Blocks Provisioning

???+ note "Symptom"

    Validation fails before any change and names every node whose `ADMIN_IPV6` is
    empty.

??? note "Cause"

    `ipv6_node_policy` is `require-all`.

??? note "Resolution"

    Enter an address for each named node, or set `ipv6_node_policy` to
    `allow-partial` so that those nodes stay IPv4-only. With `allow-partial`,
    validation passes and reports a notice for each such node.

## The Mapping Header Mixes Old and New Names

???+ note "Symptom"

    Validation fails and names both columns, for example `ADMIN_IP` and
    `ADMIN_IPV4`.

??? note "Cause"

    The header contains an earlier name and its canonical replacement for the same
    column. `ADMIN_IP`, `BMC_IP`, and the 11-column `IB_IP` form are accepted for
    one release, but not together with the canonical name.

??? note "Resolution"

    Keep one name per column. Prefer the canonical header:
    `FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IPV4,BMC_MAC,BMC_IPV4,IB_NIC_NAME,IB_IPV4,IB_IPV6,ADMIN_IPV6,BMC_IPV6`.

## A `BMC_IPV6` Value Is Rejected

???+ note "Symptom"

    Validation names the row and the rule. A notice says that no BMC operation
    targets a node whose `BMC_IPV4` is empty.

??? note "Cause"

    `BMC_IPV6` must be global unicast or unique-local, unique across the file, and
    different from every node admin address. Orchestrator records it, but every BMC
    operation uses `BMC_IPV4` in this release.

??? note "Resolution"

    Correct or clear the value. Enter `BMC_IPV4` for every node that needs power or
    boot control.

## A Service Address Input Is Rejected

???+ note "Symptom"

    Validation names the field and the accepted forms, for example for
    `ntp_servers[0].address` set to `fe80::1`, or for `mounts[0].source` set to
    `fd00::121:/mnt/share`.

??? note "Cause"

    These fields accept a hostname, an IPv4 address, or a global unicast or
    unique-local IPv6 address. In a URL or a `host:path` form, an IPv6 address must be
    in brackets. Validation also checks that the endpoint is reachable.

??? note "Resolution"

    Use one of these forms: `ntp.site.example`, `fd00::200`,
    `nfs01.site.example:/share`, or `[fd00::121]:/mnt/share/omnia`. Make sure the OIM
    can reach the endpoint.

## A Deprecated Input Name Is Reported

???+ note "Symptom"

    A warning states that a field is deprecated and names its replacement, for
    example `primary_oim_admin_ip` and `primary_oim_admin_ipv4`. Or validation fails
    and names both fields.

??? note "Cause"

    The earlier names `subnet`, `netmask_bits`, `router`, `dynamic_range` (in
    `admin_network` and in each `additional_subnets` entry), `primary_oim_admin_ip`,
    and `primary_oim_bmc_ip`, and the mapping columns `ADMIN_IP` and `BMC_IP`, are
    accepted for one release. Setting an earlier and a new name to different values
    fails validation.

??? note "Resolution"

    Rename the field to the new name and remove the old one. For the full list, see
    [Migrate existing input files](../../HowTo/orchestrator/configure_admin_network_dual_stack.md#migrate-existing-input-files).

## The Root File System Endpoint Check Fails

???+ note "Symptom"

    Provisioning stops before any node is set to PXE boot. The message names one of
    these:

    - The S3 host name, and states that CoreDNS has no record or no A record for it.
    - `build_status.yml` and the missing boot endpoint.
    - The root file system endpoint, and states that it must be reachable over IPv4.

??? note "Cause"

    The initial RAM disk boots over IPv4 only, so the root file system endpoint must
    be an IPv4 address, or a name with an A record when cluster DNS is enabled. The
    check fails when:

    - Cluster DNS is enabled and the name has no A record in the OIM CoreDNS (a name
      with only an AAAA record fails).
    - Cluster DNS is disabled and `boot_endpoint_url` is missing, a hostname, or an
      IPv6 address.
    - An external S3 `endpoint_url` is an IPv6 address and no IPv4
      `boot_endpoint_url` is configured.
    - `build_status.yml` comes from an earlier release and has no `boot_endpoint_url`.

??? note "Resolution"

    1. Check the A record through the OIM CoreDNS:

        ```bash title="Run on: OIM host"
        dig +short A <S3-host-name> @<OIM-IPv4>
        ```

    2. For an external S3 endpoint, set `s3_configurations.boot_endpoint_url` in
       `image_build_config.yml` to an IPv4 address (or a hostname with an A record
       when cluster DNS is on) and rerun the build. See
       the Image Build Manager dual-stack procedure.
    3. For an old `build_status.yml`, rebuild so that the file carries
       `boot_endpoint_url`.
    4. Rerun provisioning.

## A Node Does Not Hold Its IPv6 Address

???+ note "Symptom"

    - A dual-stack node has only an IPv4 address after provisioning.
    - The report marks the node as failed, with a reason.
    - The report shows the node as "IPv4-only (not converted)" after you enabled
      dual-stack on an installed cluster.

??? note "Cause"

    - The node row has no `ADMIN_IPV6`, so the node stays IPv4-only by design.
    - The node was provisioned before dual-stack was enabled. An OIM-only rerun does
      not change provisioned nodes.
    - The address is already in use on the segment, or the image lacks NetworkManager
      or the cloud-init NetworkManager integration.

??? note "Resolution"

    1. Read the reason in the report.
    2. Check the node:

        ```bash title="Run on: dual-stack node"
        nmcli -f ipv6.method,ipv6.addresses connection show <connection>
        journalctl -u cloud-init --no-pager | grep -i ipv6
        ```

    3. Fix the cause: enter an address in the mapping file, resolve the address
       conflict, or rebuild the image with the IPv6 components.
    4. [Reprovision](../../Operations/reprovision_cluster.md) the node. Node IPv4
       connectivity is not affected by an IPv6 failure.

## A Node Cannot Reach Off-Link IPv6 Destinations

???+ note "Symptom"

    A dual-stack node reaches the OIM and the other nodes over IPv6, but not an
    external NTP server, site LDAP server, or registry that you gave by an IPv6
    address. `ip -6 route show default` prints nothing. The report states that the
    admin network is on-link only.

??? note "Cause"

    `ipv6_router` is not set, so nodes have no IPv6 default route. Nodes do not learn
    a route from Router Advertisements.

??? note "Resolution"

    Set `ipv6_router` to your first-hop router in `network_spec.yml`, and reprovision
    the nodes. The route is applied at provisioning. Or use IPv4 for those
    destinations.

## A Node Holds Its Address but Is Unreachable Over IPv6

???+ note "Symptom"

    A node holds its declared IPv6 address, but a client forced to IPv6 cannot reach
    it or the OIM on the admin segment. The report flags the node as IPv6 declared but
    OIM service access over IPv6 failed.

??? note "Cause"

    - The switch snoops MLD on the admin VLAN but does not deliver solicited-node
      multicast to the node, so neighbor discovery fails.
    - RA guard, DHCPv6 snooping, or a port filter blocks the traffic.
    - The OIM firewall does not allow the service port over IPv6.

??? note "Resolution"

    1. From the OIM, test neighbor discovery:

        ```bash title="Run on: OIM host"
        ping -6 -c 3 <node-IPv6>
        ip -6 neigh show | grep <node-IPv6>
        ```

    2. Review the MLD snooping settings of the admin VLAN so that solicited-node
       multicast reaches the nodes.
    3. Confirm that the service port is allowed over IPv6 in `firewalld`.

## A Node Has an Unexpected IPv6 Address or Route

???+ note "Symptom"

    A node has a global IPv6 address or a route that you did not declare.

??? note "Cause"

    Nodes with `ADMIN_IPV6` use a static method and ignore Router Advertisements, and
    nodes without it keep only a link-local address. An unexpected address means the
    node was not provisioned by this release, or a different component configured the
    interface.

??? note "Resolution"

    1. Check the method:

        ```bash title="Run on: dual-stack node"
        nmcli -f ipv6.method connection show <connection>
        ```

    2. Expected values are `manual` (with `ADMIN_IPV6`) and `link-local` (without).
    3. Reprovision the node, and enable RA guard on node-facing switch ports.

## DNS Has No AAAA Record for a Node

???+ note "Symptom"

    `dig AAAA <node>` returns no answer although the mapping row has `ADMIN_IPV6`.

??? note "Cause"

    Orchestrator publishes AAAA and PTR records and the SMD `admin_ipv6` entry only for
    nodes whose IPv6 the report shows as applied. A mapping value alone does not
    publish a record, so that no client is handed an address that the node does not
    hold. A failed assignment withdraws the record.

??? note "Resolution"

    Reprovision the node and check that the report shows its IPv6 as applied. See
    [A node does not hold its IPv6 address](#a-node-does-not-hold-its-ipv6-address).

## An OIM Service Cannot Bind IPv6

???+ note "Symptom"

    The run fails. The message names an address and port 53 (CoreDNS), or a service and
    an address (HAProxy front end). The run never reports success with an IPv4-only
    service.

??? note "Cause"

    The OIM IPv6 address is not assigned or not yet usable, or the container network
    has no IPv6 subnet.

??? note "Resolution"

    1. Check that the address is on the admin interface and that the default Podman
       network has IPv6 enabled. See
       the OIM dual-stack troubleshooting.
    2. Redeploy the OIM services by rerunning Orchestrator.

## The Main-Managed OIM Entry Is Missing

???+ note "Symptom"

    OpenCHAMI deployment fails and states that setup must be rerun.

??? note "Cause"

    The Omnia-managed OIM name entry in `/etc/hosts` does not exist. Main writes it
    during setup, and Orchestrator does not write its own entry.

??? note "Resolution"

    Rerun Main setup. See
    the OIM dual-stack setup procedure.

## Returning to IPv4-Only Is Rejected

???+ note "Symptom"

    Validation fails, names the nodes, and states that in-place conversion is not
    supported in this release.

??? note "Cause"

    You set `admin_addr_mode: "ipv4-only"` on a cluster whose nodes were provisioned
    dual-stack.

??? note "Resolution"

    Keep `dual-stack`, or reprovision the affected nodes without `ADMIN_IPV6`
    values. Rollback of converted nodes in place is not part of this release.

## The Neighbor Table Overflows

???+ note "Symptom"

    Intermittent unreachability of nodes at large node counts. The kernel log on the OIM
    reports `neighbour table overflow`.

??? note "Cause"

    The number of IPv4 ARP and IPv6 neighbor entries on the admin segment exceeds the
    kernel limits `gc_thresh1`, `gc_thresh2`, and `gc_thresh3`.

??? note "Resolution"

    Raise the limits for each family, or split the cluster across several admin
    subnets. See [Neighbor-table sizing](../../HowTo/orchestrator/configure_admin_network_dual_stack.md#neighbor-table-sizing).

## Chrony, OpenLDAP, and Certificate Notices

???+ note "Symptom"

    - The run reports that an IPv6 NTP server in `ntp_servers` is unreachable and was
      skipped.
    - The run reports that the OpenLDAP certificate lacks the OIM name or IPv6 identity
      and that the certificate was kept.

??? note "Cause"

    - An upstream NTP server that is unreachable over its address family is skipped, as
      for an unreachable IPv4 server.
    - An existing self-signed certificate is not replaced automatically, because clients
      that trust only the old certificate reject a replacement.

??? note "Resolution"

    - Correct the NTP server address or the route to it.
    - To get a certificate with the missing identities, plan its replacement and
      reprovision or refresh the nodes that hold the old one.
