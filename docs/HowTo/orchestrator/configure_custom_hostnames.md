# Configure Custom Hostnames

Use human-readable hostnames, such as `gpu-worker-01` or `login-server`, together with the standard NID hostnames, such as `nid001` or `nid1000`, while Cluster DNS is enabled.

## Overview

When `dns_enabled: true` (the default) in `orchestrator_config.yml`, the `HOSTNAME` column of `pxe_mapping_file.csv` accepts two kinds of hostnames. You can use either kind, or mix both in the same cluster:

- **NID hostnames**: `nid` followed only by digits, such as `nid1`, `nid001`, or `nid1000`. The OpenCHAMI State Management Database (SMD) assigns the node a positive integer NID, and CoreSMD resolves the hostname dynamically.
- **Custom hostnames**: any valid RFC 1123 hostname that is not in the NID format (`^nid\d+$`), such as `gpu-worker-01`, `storage-node-a`, `login-server`, `slurm-ctrl-01`, or NID-prefixed names like `nid-slurm` or `nidhogg`.

No additional configuration flag is needed. Omnia detects the format of each hostname and configures DHCP, DNS, and cloud-init so that they agree on the name of every node.

## How Omnia handles each hostname type

| Hostname type | DHCP | DNS | Cloud-init |
| --- | --- | --- | --- |
| NID hostname | The general NID pattern offers the name. | CoreSMD resolves the name dynamically from the SMD inventory. | The `HOSTNAME` value is applied to the node. |
| Custom hostname | A static CoreDHCP lease, matched by the node's MAC address, offers the name. | A dedicated CoreDNS server block resolves the name to the node's admin IP address. | The `HOSTNAME` value is applied to the node. |

The `HOSTNAME` column of the PXE mapping file is the single source of truth for all three services.

!!! note

    Reverse DNS lookups continue to return inventory-based names (xnames or NIDs), even for nodes that have a custom forward hostname.

## Prerequisites

- Orchestrator is configured with `dns_enabled: true`, which is the default. See [Configure Cluster DNS](configure_cluster_dns.md).
- You have a PXE mapping file with a unique `HOSTNAME` for every node. See [PXE mapping file](../../Reference/SampleFiles/pxe_mapping_file.md).

## Procedure

1. Edit the `HOSTNAME` column of `pxe_mapping_file.csv`. The following example mixes custom hostnames and NID hostnames:

    ```csv title="Example: custom and NID hostnames in the same cluster"
    FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IPV4,IB_IPV6
    slurm_node_rhel_10_2_x86_64,grp1,ABCD12,,gpu-worker-01,02:00:00:00:01:01,172.16.107.43,02:00:00:00:02:01,172.17.107.43,,,
    slurm_node_rhel_10_2_x86_64,grp2,ABCD34,,nid1000,02:00:00:00:01:02,172.16.107.44,02:00:00:00:02:02,172.17.107.44,,,
    login_node_rhel_10_2_x86_64,grp3,ABCD56,,login-server,02:00:00:00:01:03,172.16.107.45,02:00:00:00:02:03,172.17.107.45,,,
    ```

2. Run Orchestrator validation and provisioning as described in [Provision Nodes](provision_nodes.md).

3. After the nodes boot, verify the configuration:

    ```bash title="Run on: OIM"
    dig @<SYSTEM_ADMIN_NIC_IPV4> gpu-worker-01.<SYSTEM_DOMAIN_NAME> A +short
    dig @<SYSTEM_ADMIN_NIC_IPV4> nid1000.<SYSTEM_DOMAIN_NAME> A +short
    ```

    ```bash title="Run on: the provisioned node"
    hostname
    hostname -f
    ```

## Validation

The PXE mapping validator checks every `HOSTNAME` value before provisioning starts. Every `HOSTNAME` must be a lowercase hostname of 1 to 63 characters that contains only letters, digits, and hyphens, starts with a letter, and ends with a letter or a digit. This general check applies whether `dns_enabled` is `true` or `false`.

When `dns_enabled: true`, the validator also enforces the reserved NID format, as described in the following sections.

### Reserved NID format

A hostname that matches the pattern `^nid\d+$` (`nid` followed exclusively by digits) is reserved for NID naming. Consider the following rules:

- A custom hostname cannot use the reserved NID format.
- The number in a NID hostname must be positive. Zero-number NIDs (`nid0`, `nid00`, `nid000`, `nid0000`) are rejected before provisioning starts (fail-closed).
- A hostname that has letters or hyphens after `nid`, such as `nidhogg`, `nidus-compute`, or `nidserver-01`, does not match `^nid\d+$`. Such a name is a valid custom hostname.

### Why zero-number NIDs are rejected

OpenCHAMI SMD requires a positive integer NID. Omnia derives the NID from the hostname by removing the `nid` prefix and any leading zeros, as in the following node registration template:

```text
nid: {{ node['HOSTNAME'] | regex_replace('^nid0*', '') | int }}
```

For `nid000`, this expression evaluates to `0`. A NID of `0` is not valid in SMD and corrupts the node inventory. Omnia therefore rejects zero-number NIDs before it registers any node.

### NID assignment for custom hostnames

SMD requires every node to have a NID. For a NID hostname, Omnia takes the NID from the hostname. For a custom hostname, Omnia assigns the NID automatically:

- Omnia finds the highest NID among the NID hostnames in the PXE mapping file.
- Custom hostnames receive unique, sequential integer NIDs that start at `max(NID) + 1`, in the order in which the custom hostnames appear in `pxe_mapping_file.csv`. If the file contains only custom hostnames, the assigned NIDs start at `1`.

For example, if the file contains `nid1000`, `gpu-worker-01`, and `login-server` in this order, the nodes receive NIDs `1000`, `1001`, and `1002`.

!!! note

    The NID is used only to register the node in SMD. You do not set it in the PXE mapping file, and the node keeps its custom hostname.

!!! note "Hostname width of NID names"

    CoreSMD formats a NID name with a minimum width, not a maximum width. For example, a NID with more digits than the width, such as `1000`, is not truncated and resolves as `nid1000`.

!!! note "Leading zeros"

    Leading zeros are allowed after `nid` when the number is positive, for example `nid007` or `nid0001`. Omnia removes the leading zeros to derive the NID, so `nid001` and `nid0001` both have NID `1`. Validation rejects mapping files with colliding numeric NIDs. For example, a file that contains both `nid001` and `nid0001` is rejected as duplicate NID `1`.

!!! note "Backward compatibility"

    Existing deployments are not affected. Standard zero-padded NIDs (`nid001`, `nid042`) and multi-digit NIDs (`nid1000`, `nid6000`) remain valid.

### Hostname formats

| Hostname format | Example | Accepted? | Reason |
| --- | --- | :---: | --- |
| Standard 3-digit NID | `nid001`, `nid042` | ✓ | Reserved NID format with a positive number. |
| Unpadded NID | `nid1`, `nid10` | ✓ | Reserved NID format with a positive number. |
| 4+ digit NID | `nid1000`, `nid6000` | ✓ | Reserved NID format with a positive number. |
| Zero-number NID | `nid0`, `nid00`, `nid000` | ✗ | SMD requires a positive integer NID. |
| Custom hostname | `gpu-worker-01`, `login-server` | ✓ | Valid RFC 1123 hostname that is not in the NID format. |
| NID-prefixed custom | `nidhogg`, `nidus-compute`, `nid-slurm` | ✓ | Letters or hyphens after `nid`, so the name does not match `^nid\d+$`. |
| Uppercase letters | `GPU-Worker-01`, `NID001` | ✗ | Only lowercase letters are accepted. |
| Symbols or underscore | `worker_01`, `gpu@node` | ✗ | Only letters, digits, and hyphens are accepted. |
| Leading digit | `01-worker`, `1node` | ✗ | The name must start with a lowercase letter. |
| Leading or trailing hyphen | `-worker-01`, `worker-01-` | ✗ | The name must start with a letter and end with a letter or a digit. |
| Length > 63 characters | 64 or more characters | ✗ | A hostname is limited to 63 characters. |

For the complete list of hostname rules, see [Hostname Requirements](../../Reference/Appendices/hostname_requirements.md).

### Error message

If a hostname is not valid, validation fails and prints the following message:

```text
orchestrator_config: HOSTNAME '<value>' at mapping row <row> must match either nid format (nid followed by digits, e.g., nid1, nid001, nid1000) or be a valid hostname (lowercase letters, numbers, hyphens; must start/end with letter or number) when dns_enabled is true (the default). Set dns_enabled to false in orchestrator_config.yml to use free-form hostnames. See examples/pxe_mapping_file_dns_disabled.csv for the expected format when dns_enabled is false, or docs/custom-hostnames.md for custom hostname support.
```

!!! note

    This message is printed for a zero-number NID such as `nid000`, although such a name has the NID format. A hostname that does not start with a lowercase letter, or that contains uppercase letters, underscores, symbols, a trailing hyphen, or more than 63 characters, is rejected earlier by the general hostname check. That check prints the following message instead:

    ```text
    orchestrator_config: Invalid HOSTNAME '<value>' at mapping row <row>; expected a lowercase hostname label that starts with a letter.
    ```

Correct the `HOSTNAME` value at the mapping row that the message names, and run validation again.

### Validation when Cluster DNS is disabled

When `dns_enabled: false`, hostnames resolve through `/etc/hosts`, and the validator applies only the general hostname check. It does not check the reserved NID format, so it does not reject zero-number NIDs. A zero-number NID still produces a NID of `0` when Omnia registers the node, which SMD does not accept. Do not use `nid0`, `nid000`, or similar names in either mode, and do not set `dns_enabled: false` to bypass the zero-NID check.

## Related documentation

- [Configure Cluster DNS](configure_cluster_dns.md)
- [Cluster DNS](../../Overview/cluster_dns.md)
- [Hostname Requirements](../../Reference/Appendices/hostname_requirements.md)
- [PXE mapping file](../../Reference/SampleFiles/pxe_mapping_file.md)
- [orchestrator_config.yml](../../Reference/Configuration/orchestrator_config.md)
