
# Hostname Requirements


This page documents the hostname constraints that Omnia enforces on all cluster nodes. Hostnames are assigned via the `HOSTNAME` column in the PXE mapping CSV and must comply with the rules below.

## Rules

| Constraint | Details |
| --- | --- |
| **RFC 952 / RFC 1123 compliant** | - Start with a letter (`a`--`z`).<br>- Contain only letters, digits (`0`--`9`), and hyphens (`-`).<br>- Be 1--63 characters long. |
| **Lowercase only** | Uppercase letters are rejected by the Orchestrator PXE mapping validator. |
| **No domain suffix** | Use `slurm-ctrl-01`, not `slurm-ctrl-01.hpc.example.com`. The OIM domain is configured through `SYSTEM_DOMAIN_NAME` in `omnia.env`. |
| **No underscores** | Use hyphens instead: `slurm-node-01`, not `slurm_node_01`. |
| **Unique** | All hostnames must be unique strings, and all NID numbers must be unique integers (for example, `nid001` and `nid0001` are rejected as duplicate NID 1). |
| **Cluster DNS format** | When `dns_enabled: true` (the default), both custom hostnames (such as `gpu-worker-01`, `storage-node-a`, `login-server`, or `slurm-ctrl-01`) and NID hostnames (such as `nid001` or `nid1000`) are fully supported and can be mixed in the same cluster. When `dns_enabled: false`, hostnames resolve through `/etc/hosts`. |
| **Reserved NID format** | A hostname that matches `^nid\d+$` (`nid` followed exclusively by digits) is reserved for NID naming. A custom hostname cannot use this format. |
| **No zero-number NIDs** | When `dns_enabled: true`, `nid0`, `nid00`, `nid000`, and `nid0000` are rejected before provisioning starts, because OpenCHAMI State Management Database (SMD) requires a positive integer NID. |
| **NID-prefixed custom names** | A name that has letters or hyphens after `nid`, such as `nidhogg`, `nidus-compute`, `nid-slurm`, or `nidserver-01`, does not match `^nid\d+$` and is a valid custom hostname. |
| **No reserved names** | Avoid `localhost`, `gateway`, `dns`, or system service names. | 

!!! note "OIM name"

    These rules apply to node hostnames. Omnia validates the OIM name, `<SYSTEM_HOSTNAME>.<SYSTEM_DOMAIN_NAME>`, as a DNS name with RFC 1123 labels and up to 253 characters in total. For more information, see [Dual-stack (IPv6) settings](../Configuration/omnia_env.md#dual-stack-ipv6-settings).

## Examples

The following table lists the hostname formats that the PXE mapping validator accepts and rejects when `dns_enabled: true`.

| Hostname format | Example | Valid? | Reason |
| --- | --- | :---: | --- |
| Standard 3-digit NID | `nid001`, `nid042` | ✓ | Reserved NID format with a positive number. |
| Unpadded NID | `nid1`, `nid10` | ✓ | Reserved NID format with a positive number. |
| 4+ digit NID | `nid1000`, `nid6000` | ✓ | Reserved NID format with a positive number. |
| Zero-number NID | `nid0`, `nid00`, `nid000` | ✗ | SMD requires a positive integer NID. |
| Custom hostname | `gpu-worker-01`, `login-server` | ✓ | Valid RFC 1123 hostname that is not in the NID format. |
| NID-prefixed custom | `nidhogg`, `nidus-compute`, `nid-slurm` | ✓ | Letters or hyphens after `nid`, so the name does not match `^nid\d+$`. |
| Uppercase letters | `GPU-Worker-01`, `NID001` | ✗ | Uppercase letters. |
| Symbols or underscore | `worker_01`, `gpu@node` | ✗ | Only letters, digits, and hyphens are allowed. |
| Leading digit | `01-worker`, `1node` | ✗ | The name must start with a lowercase letter. |
| Leading or trailing hyphen | `-worker-01`, `worker-01-` | ✗ | The name must start with a letter and end with a letter or a digit. |
| Length > 63 characters | 64 or more characters | ✗ | Exceeds 63 characters. |

More examples:

| Hostname | Valid? | Reason |
| --- | --- | --- |
| `slurm-ctrl-01` | ✓ | Custom hostname. |
| `kube-cp-01` | ✓ | Custom hostname. |
| `Slurm-Ctrl-01` | ✗ | Uppercase letters. |
| `slurm_node_01` | ✗ | Underscores not allowed. |
| `slurm-ctrl-01.hpc.example.com` | ✗ | Domain suffix included. |
| `-slurm-01` | ✗ | Starts with hyphen. |
| `01-slurm` | ✗ | Starts with digit. |
| `a-very-long-hostname-that-exceeds-the-sixty-three-character-limit-for-hosts` | ✗ | Exceeds 63 characters. |

## Naming conventions

When you use custom hostnames, use zero-padded numbers (`01`, `02`) to enable
Slurm node ranges (for example, `slurm-gpu-[01-04]`):

| Role | Pattern |
| --- | --- |
| Slurm control | `slurm-ctrl-NN` |
| Slurm compute | `slurm-<type>-NN` |
| Login node | `login-NN` |
| K8s control plane | `kube-cp-NN` |
| K8s worker | `kube-wk-NN` |
| Auth server | `auth-NN` |

Alternatively, use the `nidNNN` convention for every role and maintain the role
assignment in `FUNCTIONAL_GROUP_NAME`. You can mix both conventions in the same
cluster.

!!! info

    - [Configure Custom Hostnames](../../HowTo/orchestrator/configure_custom_hostnames.md) -- Custom hostnames, the reserved NID format, and validation.
    - [Pxe Mapping File](../SampleFiles/pxe_mapping_file.md) -- PXE mapping CSV where hostnames are assigned.
    - [Main Environment](../Configuration/omnia_env.md) -- `SYSTEM_DOMAIN_NAME` provides the OIM domain name.















