# PXE mapping file

The PXE mapping file is the node-inventory contract consumed by Orchestrator.
It assigns each physical server to a group and functional role and supplies
the hostname and network identities used during provisioning. It is also the
sole ingestion interface for IPoIB address allocations.

The default project-scoped location is:

```text
$OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/pxe_mapping_file.csv
```

The Orchestrator data root is `$OMNIA_DATA_PATH/orchestrator`.

Set `pxe_mapping_file_path` in `orchestrator_config.yml` to select another
absolute path.

## Column reference

Use this canonical header. Orchestrator locates columns by name, not by position, so
the optional `XNAME` column that Discovery can add after `BMC_IPV6` is also accepted:

```text
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IPV4,IB_IPV6
```

| Column | Required | Description |
| --- | --- | --- |
| `FUNCTIONAL_GROUP_NAME` | Yes | Supported role name ending in `_x86_64` or `_aarch64`. Kubernetes roles must use the version-qualified name from the selected catalog. |
| `GROUP_NAME` | Yes | Scalable Unit or logical group identifier. |
| `SERVICE_TAG` | No | Dell server service tag. A nonempty value must be alphanumeric and unique. |
| `PARENT_SERVICE_TAG` | No | Optional parent-node service tag. Orchestrator does not require this value or validate it against `GROUP_NAME`. |
| `HOSTNAME` | Yes | Unique lowercase hostname without a domain suffix. |
| `ADMIN_MAC` | Yes | Unique MAC address of the admin/PXE NIC. |
| `ADMIN_IPV4` | Yes | Unique IPv4 address in a configured admin subnet. Earlier name: `ADMIN_IP`. |
| `BMC_MAC` | No | BMC/iDRAC MAC address. |
| `BMC_IPV4` | No | BMC/iDRAC IPv4 address. Earlier name: `BMC_IP`. |
| `IB_NIC_NAME` | No | InfiniBand NIC FQDD, such as `InfiniBand.Slot.7-1` or `NIC.InfiniBand.1-3`. |
| `IB_IPV4` | No | InfiniBand IPv4 address for this node's IB interface. |
| `IB_IPV6` | No | InfiniBand IPv6 address for this node's IB interface. |
| `ADMIN_IPV6` | No | Admin IPv6 address of the node, for dual-stack. Must be inside the admin IPv6 prefix, unique, and different from the OIM admin IPv6 and from every `IB_IPV6`. Global unicast or unique-local. Empty means the node stays IPv4-only. Rejected when `admin_addr_mode` is `ipv4-only`. |
| `BMC_IPV6` | No | BMC/iDRAC IPv6 address. Recorded for the node's BMC component. BMC, Redfish, and power operations still use `BMC_IPV4`. |
| `XNAME` | No | Optional trailing column. Location-based node identifier. Format: `x<cabinet>c<chassis 0-7>s<slot>b<bmc>n0`. When present, Orchestrator prefers it for node identity resolution. Empty cells are filled sequentially by Orchestrator. |

### Earlier headers

For one release, Orchestrator accepts the earlier headers: `ADMIN_IP` and `BMC_IP`
in place of `ADMIN_IPV4` and `BMC_IPV4`, with or without the InfiniBand and IPv6
columns, including the 11-column form with `IB_IP`. A warning states that the old
names are deprecated. A file that mixes an old and a new name for the same column
fails validation and names both columns. Files without `ADMIN_IPV6` and `BMC_IPV6`
stay valid. For the migration steps, see
[Migrate existing input files](../../HowTo/orchestrator/configure_admin_network_dual_stack.md#migrate-existing-input-files).

Kubernetes entries must include the RHEL minor version selected by the
catalog. For example, use
`service_kube_control_plane_rhel_10_0_x86_64` and
`service_kube_node_rhel_10_0_x86_64` for RHEL 10.0, or replace `_10_0_` with
`_10_2_` for RHEL 10.2. Use one minor version across all Kubernetes rows.
The default catalog installed by Main is a hybrid catalog that uses RHEL 10.2
for x86_64 roles and RHEL 10.0 for aarch64 roles. The default hybrid catalog
case-sensitive names are:

- `os_rhel_10_2_x86_64`
- `slurm_control_node_rhel_10_2_x86_64`
- `login_node_rhel_10_2_x86_64`
- `service_kube_control_plane_rhel_10_2_x86_64`
- `service_kube_node_rhel_10_2_x86_64`
- `os_rhel_10_0_x86_64`
- `os_rhel_10_0_aarch64`
- `slurm_node_rhel_10_0_aarch64`
- `login_compiler_node_rhel_10_0_aarch64`

Other catalog variants can define different functional layers. Orchestrator
matches catalog-managed names by role and architecture; an explicit OS/version
segment must match the selected catalog. During validation and provisioning,
Orchestrator promotes the first name beginning with
`service_kube_control_plane_` to an internal
`service_kube_control_plane_first_...` group. Do not put that internal name in
the source mapping. When using a Discovery-generated mapping, review each role
and ensure that the selected catalog supplies its architecture.

## Sample file

The sample below uses the functional layers in the default hybrid catalog
(RHEL 10.2 x86_64 and RHEL 10.0 aarch64). If a different catalog is
selected, update the functional-group names in the PXE mapping to match the
selected catalog. Nodes without InfiniBand leave the three IB columns empty.
Leave `ADMIN_IPV6` and `BMC_IPV6` empty in `ipv4-only` mode.

```csv title="pxe_mapping_file.csv"
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IPV4,BMC_MAC,BMC_IPV4,IB_NIC_NAME,IB_IPV4,IB_IPV6,ADMIN_IPV6,BMC_IPV6
slurm_control_node_rhel_10_2_x86_64,grp0,ABCD12,,nid001,02:00:00:00:01:01,172.16.107.52,02:00:00:00:02:01,172.17.107.52,InfiniBand.Slot.7-1,192.168.0.100,fd00:1b::100,,
service_kube_node_rhel_10_2_x86_64,grp2,ABFL82,,nid002,02:00:00:00:01:02,172.16.107.56,02:00:00:00:02:02,172.17.107.56,,,,,
slurm_node_rhel_10_0_aarch64,grp1,ABCD34,,nid003,02:00:00:00:01:03,172.16.107.43,02:00:00:00:02:03,172.17.107.43,InfiniBand.Slot.7-2,192.168.0.101,fd00:1b::101,,
login_compiler_node_rhel_10_0_aarch64,grp8,ABCD78,,nid004,02:00:00:00:01:04,172.16.107.41,02:00:00:00:02:04,172.17.107.41,NIC.InfiniBand.1-1,192.168.0.103,fd00:1b::103,,
service_kube_control_plane_rhel_10_2_x86_64,grp3,ABFG79,,nid005,02:00:00:00:01:05,172.16.107.53,02:00:00:00:02:05,172.17.107.53,,,,,
os_rhel_10_0_aarch64,grp7,ABEF78,,nid006,02:00:00:00:01:06,172.16.107.61,02:00:00:00:02:06,172.17.107.61,,,,,
```

The following sample is for a dual-stack admin network. `nid003` has no
`ADMIN_IPV6` and stays IPv4-only:

```csv title="pxe_mapping_file.csv (dual-stack)"
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IPV4,BMC_MAC,BMC_IPV4,IB_NIC_NAME,IB_IPV4,IB_IPV6,ADMIN_IPV6,BMC_IPV6
slurm_control_node_rhel_10_2_x86_64,grp0,ABCD12,,nid001,02:00:00:00:01:01,172.16.107.52,02:00:00:00:02:01,172.17.107.52,InfiniBand.Slot.7-1,192.168.0.100,fd00:1b::100,fd00::52,
slurm_node_rhel_10_0_aarch64,grp1,ABCD34,,nid002,02:00:00:00:01:03,172.16.107.43,02:00:00:00:02:03,172.17.107.43,,,,fd00::43,
login_compiler_node_rhel_10_0_aarch64,grp8,ABCD78,,nid003,02:00:00:00:01:04,172.16.107.41,02:00:00:00:02:04,172.17.107.41,,,,,
```

The following sample includes the optional `XNAME` column, as written by
Magellan discovery:

```csv title="pxe_mapping_file.csv (with XNAME from Magellan)"
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IPV4,BMC_MAC,BMC_IPV4,IB_NIC_NAME,IB_IPV4,IB_IPV6,ADMIN_IPV6,BMC_IPV6,XNAME
slurm_node_rhel_10_0_x86_64,SU1,ABC1234,,nid001,02:00:00:00:01:01,172.16.107.52,02:00:00:00:02:01,172.17.107.52,InfiniBand.Slot.7-1,192.168.0.100,fd00:1b::100,,,x1000c0s0b1n0
slurm_node_rhel_10_0_x86_64,SU1,DEF5678,,nid002,02:00:00:00:01:02,172.16.107.53,02:00:00:00:02:02,172.17.107.53,InfiniBand.Slot.7-1,192.168.0.101,fd00:1b::101,,,x1000c0s0b2n0
slurm_control_node_rhel_10_0_x86_64,SU2,JKL3456,,nid003,02:00:00:00:01:03,172.16.107.80,02:00:00:00:02:03,172.17.107.80,,,,,,x1001c0s0b1n0
```

## Validation rules

The current Orchestrator input validator checks:

- Presence and spelling of the required header names. Columns are located by
  name, and the earlier names listed above are accepted. The optional `XNAME`
  header is also accepted.
- Required values for `FUNCTIONAL_GROUP_NAME`, `GROUP_NAME`, `HOSTNAME`,
  `ADMIN_MAC`, and `ADMIN_IPV4`; `SERVICE_TAG` may be empty.
- Uniqueness of nonempty `SERVICE_TAG`, `HOSTNAME`, normalized `ADMIN_MAC`,
  `ADMIN_IPV4`, nonempty `IB_IPV4`, and nonempty `IB_IPV6` values.
- MAC and IPv4 syntax for the applicable required and optional fields.
- Valid IPv4 format for `IB_IPV4` when present; valid IPv6 format for
  `IB_IPV6` when present.
- `IB_NIC_NAME` requires at least one IB address (`IB_IPV4` or `IB_IPV6`).
- `IB_IPV6` requires `IB_NIC_NAME` to be present.
- IPv6 addresses must belong to the approved prefix configured in
  `network_spec.yml` when `ipv6_subnet` is set.
- Functional-group syntax, supported logical-group combinations,
  Slurm/compiler architecture compatibility, and catalog-managed role
  compatibility when the catalog is available.
- Valid IPv6 syntax and class (global unicast or unique-local) for `ADMIN_IPV6` and `BMC_IPV6` when present.
- In `dual-stack`, `ADMIN_IPV6` inside the admin IPv6 prefix, unique in canonical form, and different from the OIM admin IPv6 and every `IB_IPV6`. A node with an empty `ADMIN_IPV6` is reported and, with `ipv6_node_policy: require-all`, blocks the run.
- `ADMIN_IPV6` is rejected in `ipv4-only` mode.
- Uniqueness of `BMC_IPV6`, and that it differs from every node admin address.
- A header that mixes an earlier and a new name for the same column.
- Membership of `ADMIN_IPV4` values in the primary or additional admin subnets
  from the Orchestrator `network_spec.yml`.
- When the mapping includes an `XNAME` column, each non-empty value must match
  the format `x<cabinet 1-4 digits>c<chassis 0-7>s<slot digits>b<BMC digits>n0`.
- Non-empty `XNAME` values must be unique within the mapping.
- Orchestrator accepts the mapping with or without the `XNAME` column. When
  the column is absent, Orchestrator adds it and fills it sequentially.

Provisioning also consumes the remaining values. Verify service tags, MAC
addresses, BMC addresses, functional groups, optional parent metadata, and
InfiniBand information against the physical inventory even when initial
validation passes.

By default, use the `nidxxx` hostname format, such as `nid001`. Custom
lowercase hostnames are supported only when `dns_enabled` is set to `false`.
In both cases, do not include a domain suffix.

Omnia does not derive IPv6 addresses from the MAC address. The values in this file are the only source of node admin IPv6 addresses.

## Related documentation

- [Configure InfiniBand](../../HowTo/orchestrator/configure_infiniband.md)
- [Create a mapping file](../../HowTo/discovery/create_mapping_file.md)
- [Discover nodes using OME](../../HowTo/discovery/discover_nodes.md)
- [Discover nodes using Magellan](../../HowTo/discovery/discover_nodes_magellan.md)
- [Orchestrator contract](../domain_contracts/orchestrator_contract.md)
- [Hostname requirements](../Appendices/hostname_requirements.md)
- [Configure Admin-Network Dual-Stack](../../HowTo/orchestrator/configure_admin_network_dual_stack.md)
