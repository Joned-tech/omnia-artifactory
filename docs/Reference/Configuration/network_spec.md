
# network_spec.yml

This file defines the admin network, the optional InfiniBand network, and any
additional DHCP subnets. Orchestrator and Discovery stage independent copies
of this file in their respective project input directories.

## Location

```text
$OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/network_spec.yml
$OMNIA_DATA_PATH/discovery/input/$OMNIA_PROJECT_NAME/network_spec.yml
```

The Orchestrator data root is `$OMNIA_DATA_PATH/orchestrator`. Discovery
derives its input directory from
`$OMNIA_DATA_PATH/discovery`. Configure the Discovery copy for node discovery
and the Orchestrator copy for provisioning.

Discovery validates `network_spec.yml` against the same JSON schema used by
Orchestrator. While Discovery uses only `admin_network.subnet` and
`ib_network.subnet` for IP derivation (combining their first two octets with
the last two octets of each server's BMC address), all required fields must be
present to pass schema validation. Orchestrator consumes and validates the
remaining network fields from its own copy.

## Top-level structure

`network_spec.yml` contains a single top-level key, `Networks`, which is a
YAML list of network definitions.

Define exactly one `admin_network` entry and no more than one `ib_network`
entry. Although the schema represents these definitions as list items, the
runtime combines them into one network mapping; a later duplicate network type
would replace the earlier definition.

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
      dns: []
      ntp_servers: []
      additional_subnets: []
```

Omit the `ib_network` list item when InfiniBand is not used. When it is present,
both `subnet` (or `ipv4_subnet`) and `netmask_bits` (or `ipv4_netmask_bits`)
must contain valid values for IPv4-only mode; an empty `ib_network` object
does not satisfy the schema.

Every subnet, including `ib_network.ipv4_subnet`, must be its canonical IPv4 network
address. Each router and DHCP
range must belong to its declared admin subnet, and ranges must be ordered.
Primary and additional admin subnets must be pairwise non-overlapping and must
not overlap the optional InfiniBand subnet. Configured DHCP ranges must also be
pairwise non-overlapping. The OIM admin address must be inside its primary
admin subnet and outside its DHCP range. A non-empty OIM BMC address must
differ from every OIM admin address and remain outside every configured DHCP
range.

## Admin Network Configuration Parameters
--8<-- "html/network_spec-admin_network.html"

## InfiniBand Network Configuration Parameters (optional)

The `ib_network` object defines subnet-level IB network parameters. All three
IPoIB addressing modes are supported: `dual-stack` (default), `ipv4-only`,
and `ipv6-only`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `ipv4_subnet` | string | Yes, for IPv4-only or dual-stack | InfiniBand IPv4 network address (e.g., `192.168.0.0`). |
| `ipv4_netmask_bits` | string | Yes, when `ipv4_subnet` is set | IPv4 CIDR prefix length 1-32 (e.g., `"24"`). |
| `ipv6_subnet` | string | Required for dual-stack or ipv6-only | InfiniBand IPv6 network address (e.g., `fd00:1b::`). |
| `ipv6_netmask_bits` | string | Required when `ipv6_subnet` is set | IPv6 CIDR prefix length 1-128 (e.g., `"64"`). |
| `ib_addr_mode` | string | No | IPoIB addressing mode: `dual-stack`, `ipv6-only`, or `ipv4-only`. Default: `dual-stack`. When absent, dual-stack behavior applies if `ipv6_subnet` is set; set explicitly to `ipv4-only` to skip the IPv6 pipeline. In dual-stack mode, Slurm automatically uses the IPv6 address for NodeAddr when both IB_IPV4 and IB_IPV6 are present. |
| `dns` | list | No | DNS server addresses for the IB interface. |
| `subnet` | string | Legacy | Accepted as alias for `ipv4_subnet`. No migration required. |
| `netmask_bits` | string | Legacy | Accepted as alias for `ipv4_netmask_bits`. No migration required. |

See [Configure InfiniBand](../../HowTo/orchestrator/configure_infiniband.md)
for the full procedure including per-node address assignment in
`pxe_mapping_file.csv`.

## Additional Subnets Configuration Parameters (optional)
--8<-- "html/network_spec-additional_subnets.html"

## Admin-network address family

The `admin_network` entry accepts an optional `admin_addr_mode`:

| Value | Meaning |
|---|---|
| `ipv4-only` | Default when the field is absent. Behavior is the same as in earlier releases. |
| `dual-stack` | Nodes hold a declared IPv6 address on the admin interface after boot, in addition to IPv4. |

`ipv6-only` is rejected for the admin network. PXE boot stays on IPv4 in every mode.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `ipv6_subnet` | string | Yes, in `dual-stack` | Admin IPv6 prefix, for example `fd00::`. Rejected in `ipv4-only`. |
| `ipv6_netmask_bits` | string | Yes, in `dual-stack` | Prefix length, 64 through 120. |
| `primary_oim_admin_ipv6` | string | Yes, in `dual-stack` | OIM admin IPv6 address. It must be inside the prefix and must equal `SYSTEM_ADMIN_NIC_IPV6` from `omnia.env`. |
| `ipv6_router` | string | No, `dual-stack` only | Next hop that nodes use as their IPv6 default route. Global unicast, unique-local, or link-local. It must not equal any node, OIM, or InfiniBand address. A global unicast or unique-local value must be inside the prefix. When absent, the admin network is on-link only and nodes get no IPv6 default route. |
| `ipv6_node_policy` | string | No, `dual-stack` only | `allow-partial` (default) or `require-all`. With `require-all`, validation fails when any node row has an empty `ADMIN_IPV6` and names every such node. |

Accepted IPv6 address classes are global unicast and unique-local. The Discovery
copy of this file accepts the same fields. IPv6 DNS servers are given in the
existing `dns` list. For the procedure, see
[Configure Admin-Network Dual-Stack](../../HowTo/orchestrator/configure_admin_network_dual_stack.md).

### Renamed fields

The admin-network IPv4 fields carry an `ipv4_` prefix. The earlier names are accepted
for one release with a warning that names the new field. Setting an earlier and a new
name to different values fails validation and names both fields.

| Earlier name | Name | Notes |
|---|---|---|
| `subnet` | `ipv4_subnet` | Also applies to each `additional_subnets` entry. |
| `netmask_bits` | `ipv4_netmask_bits` | Also applies to each `additional_subnets` entry. |
| `router` | `ipv4_router` | Also applies to each `additional_subnets` entry. |
| `dynamic_range` | `ipv4_dynamic_range` | Also applies to each `additional_subnets` entry. |
| `primary_oim_admin_ip` | `primary_oim_admin_ipv4` | |
| `primary_oim_bmc_ip` | `primary_oim_bmc_ipv4` | |

The `additional_subnets` list keeps its name. The parameter tables above are generated
from the schema and list the field names accepted by the installed release. For the
migration steps, see
[Migrate existing input files](../../HowTo/orchestrator/configure_admin_network_dual_stack.md#migrate-existing-input-files).

### Service address fields

`dns` and `ntp_servers[].address` accept a hostname, an IPv4 address, or an
IPv6 address (global unicast or unique-local). A link-local address is rejected.
`admin_network.dns` accepts addresses only.


## Usage examples

### Dual-stack admin network

```yaml title="File: $OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/network_spec.yml"
---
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
      dns: []
      ntp_servers: []
      additional_subnets: []
```

### Dual-stack InfiniBand (IPv4 + IPv6)

```yaml title="File: $OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/network_spec.yml"
---
Networks:
  - admin_network:
      oim_nic_name: "eno1"
      ipv4_subnet: "172.16.107.0"
      ipv4_netmask_bits: "24"
      primary_oim_admin_ipv4: "172.16.107.254"
      primary_oim_bmc_ipv4: ""
      ipv4_router: "172.16.107.254"
      ipv4_dynamic_range: "172.16.107.201-172.16.107.250"
      dns: []
      ntp_servers: []
      additional_subnets:
        - ipv4_subnet: "10.40.1.0"
          ipv4_netmask_bits: "24"
          ipv4_router: "10.40.1.1"
          ipv4_dynamic_range: "10.40.1.100-10.40.1.200"

  - ib_network:
      ipv4_subnet: "192.168.0.0"
      ipv4_netmask_bits: "24"
      ipv6_subnet: "fd00:1b::"
      ipv6_netmask_bits: "64"
      ib_addr_mode: "dual-stack"
      dns: []
```

### IPv6-only

```yaml title="File: $OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/network_spec.yml"
---
Networks:
  - admin_network:
      oim_nic_name: "eno1"
      ipv4_subnet: "172.16.107.0"
      ipv4_netmask_bits: "24"
      primary_oim_admin_ipv4: "172.16.107.254"
      primary_oim_bmc_ipv4: ""
      ipv4_router: "172.16.107.254"
      ipv4_dynamic_range: "172.16.107.201-172.16.107.250"
      dns: []
      ntp_servers: []
      additional_subnets: []

  - ib_network:
      ipv6_subnet: "fd00:1b::"
      ipv6_netmask_bits: "64"
      ib_addr_mode: "ipv6-only"
      dns: []
```

!!! note

    - The `ipv4_router` field (earlier name: `router`) is required and specifies the gateway IP address advertised to nodes through DHCP option 3 as their default gateway.
    - In connected deployments, set `ipv4_router` to the external rack gateway (such as a SONiC switch) which provides connectivity beyond the rack network.
    - In air-gapped deployments, set `ipv4_router` to the OIM's IP address if the OIM is acting as the rack gateway. If a dedicated router or gateway is available, specify its IP address instead.
    - Sample value: `172.16.107.254`. The schema requires `ipv4_router`; the runtime
      does not supply this value when it is omitted.
    - In `dual-stack`, the admin IPv6 prefix must not overlap the InfiniBand IPv6 prefix, and each node `ADMIN_IPV6` value must be inside it and different from the OIM address.
    - Every primary and additional `ipv4_dynamic_range` must be contained within its
      subnet, must not overlap another configured DHCP range, and must not
      contain the OIM admin or BMC address. Orchestrator does not currently
      cross-check these DHCP pools against static `ADMIN_IPV4` values in the PXE
      mapping file, so reserve those addresses outside the pools.
    - When `ib_network` is configured, its `ipv4_subnet` (or legacy `subnet`)
      must not overlap an admin subnet. Its `ipv4_netmask_bits` value is applied
      independently to node InfiniBand interfaces and may differ from the
      admin-network prefix.

!!! info

    - [Network Topologies](../SupportMatrix/network_topologies.md) -- How topologies
      affect NIC and VLAN assignments.
    - [Nics](../SupportMatrix/nics.md) -- Supported NIC models.

