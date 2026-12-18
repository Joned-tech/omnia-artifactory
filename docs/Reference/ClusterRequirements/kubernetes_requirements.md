# Kubernetes Requirements

This section outlines the key requirements for the Service Kubernetes Cluster used by Omnia to deploy HPC clusters.

## Minimum Requirements

- A minimum of **three Kubernetes controller nodes** and **one kube node** must be available.
- Ensure that each Service Kubernetes Cluster node has at least 64 GB RAM.

## ETCD Storage Configuration

ETCD storage is on NFS unless you declare a local disk for it. To store ETCD on a local disk, add a `local_storage` entry with `purpose: etcd` to `storage_config.yml`. For the entry fields, see [storage_config.yml](../Configuration/storage_config.md#local-storage). For the deployment procedure, see [Set up Service Kubernetes](../../HowTo/orchestrator/deploy_kubernetes.md).

**When a `purpose: etcd` entry is declared:**

- ETCD is deployed on the declared local disk of each Kubernetes control plane node that belongs to the entry's functional groups.
- Orchestrator creates the filesystem named in `fs_type` on the disk and mounts it at `/var/lib/etcd`.
- **Disk selection:** The entry names the disk type (`boss`, `hdd`, `ssd`, or `nvme`). Use `node_overrides` with a disk serial number or WWN to select a specific disk on a node.
- **RAID configuration:** Omnia does not configure RAID. Configure RAID on the disk, such as a BOSS card, before deployment.
- Minimum disk size of 20 GB is recommended for ETCD data partition.

!!! warning

    Migration from NFS to local disk is not supported during upgrades. Declare the ETCD local disk only for fresh installations.

**When no `purpose: etcd` entry is declared:**

- ETCD storage is provisioned using NFS.
- No local disk configuration is performed for ETCD.
- Ensure the NFS server is reachable and has sufficient storage for ETCD data.

!!! note

    The `etcd_on_local_disk` parameter in `omnia_config.yml` has been removed. If it is present in `omnia_config.yml`, input validation fails with the message `'etcd_on_local_disk' was removed. Declare the etcd disk with a local_storage entry with purpose 'etcd' in storage_config.yml.` Delete the parameter. To keep ETCD on a local disk, declare a `purpose: etcd` entry in `storage_config.yml`. To keep ETCD on NFS, declare no such entry.

!!! important

    Before you deploy Omnia through BuildStreaM, make sure that `storage_config.yml` has no `purpose: etcd` entry, unless every Kubernetes control plane node has the declared ETCD disk. The supplied sample ships the `local_storage` section commented out, so ETCD uses NFS by default. For the procedure, see [Path D: BuildStreaM Automated Deployment](../../GetStarted/buildstream_deployment.md).

**Hardware Prerequisites for Local Disk Deployment:**

- A dedicated, unused local disk on every control plane node in the entry's functional groups, of the declared `disk_type`. The disk must not be a system disk, and it must not already be mounted or carry a filesystem signature.
- Pre-configured RAID on the disk, such as RAID 1 or RAID 10 on a Dell BOSS card, if you require it. Omnia does not configure RAID automatically.
- Minimum disk size of 20 GB for ETCD data partition
- The ETCD disk and the Kafka disk must be separate disks. See [Configure Kafka on Local Storage](../../HowTo/orchestrator/configure_kafka_local_storage.md).

### Control plane disk alignment

When `local_storage` declares an `etcd` entry, every node in the
`service_kube_control_plane` group needs the dedicated local disk.

Every IP address in the `node_overrides` of an `etcd` entry must be mapped to a
control plane group in `pxe_mapping_file.csv`. If an address is mapped to
`service_kube_node`, input validation stops with the message
`storage_config.yml: node_overrides '<IP>' in 'etcd_disk' is not in group 'service_kube_control_plane'`.

To move a role between physical nodes, for example to use a server with a BOSS
card as a control plane node instead of a worker:

1. In `pxe_mapping_file.csv`, assign the node to `service_kube_control_plane`.
2. In `storage_config.yml`, update the `node_overrides` of the `etcd` entry to
   the admin IP address of the new control plane node.
3. Validate the inputs before you provision:

    ```bash title="Run on: OIM"
    ./omnia.sh --run orchestrator --tags validate
    ```

### ETCD disk layout

Orchestrator places the local ETCD disk in the LVM volume group
`omnia-etcd-vg`:

- Without `extra_mounts`, the logical volume `etcd_lv0` uses 100% of the volume
  group and is mounted at `/var/lib/etcd`.
- With `extra_mounts`, `etcd_lv0` uses the remaining percentage. The additional
  logical volumes are mounted with `nofail` unless you set other mount options.
  See [Extra mounts on the ETCD disk](../Configuration/storage_config.md#extra-mounts-on-the-etcd-disk).
- When a node restarts, it activates the volume group and mounts the existing
  volumes. It does not format the disk again or remove data.

## Shared Storage Requirements

Service Kubernetes requires shared storage mounts for persistent storage, Helm chart distribution, and shared application data. Omnia uses NFS mounts for the service K8s cluster.

### Primary NFS mount

- An NFS server with at least **200 GB** of available storage is required for
  the supported small-cluster baseline. Increase it based on cluster size,
  application data, and telemetry retention.
- The NFS share must be accessible from the OIM, all K8s control-plane nodes, and all K8s worker nodes.
- The NFS share must be exported with `no_root_squash` and **755 permissions**.
- Omnia uses this mount to store and distribute:
    - Kubernetes persistent volumes (backed by NFS subdir provisioner)
    - Helm charts and their values files
    - Shared application data and configuration
- Set `mount_on_oim: true` in `storage_config.yml` so the OIM can write initial configuration and Helm charts during provisioning.
- The `name` field in `storage_config.yml` must match the `nfs_storage_name` value in `omnia_config.yml`.

For details on what data lives on this mount, see [K8s Storage Architecture](../../HowTo/orchestrator/deploy_kubernetes.md#k8s-storage-architecture).

!!! info

    - [Set Up Service Kubernetes](../../HowTo/orchestrator/deploy_kubernetes.md) -- For detailed information on setting up the Service Kubernetes cluster with ETCD storage configuration.
    - [Kubernetes Configuration](../Configuration/omnia_config.md#kubernetes-configuration-parameters) -- For detailed information on Kubernetes configuration parameters.

















