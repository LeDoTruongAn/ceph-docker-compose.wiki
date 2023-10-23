# Ceph Cluster Setup Guide

This guide provides step-by-step instructions for setting up a Ceph storage cluster using Cephadm. It automates the process of configuring and deploying various Ceph services, including Object Storage (RGW), File System (MDS), RBD Mirroring, and more.

## Prerequisites

Before proceeding, ensure that you have the following prerequisites in place:

- **`load-env.sh`**: This script is sourced to load environment variables.
- **`initial-ceph.conf`**: Configuration file for Ceph.
- **`/etc/ceph/ceph_password.txt`**: Password file for Ceph administrator.
- Ceph daemon keyring files.
- Devices for OSD setup (e.g., `/dev/sdb`, `/dev/sdc`, `/dev/sdd`).

## Configuration

### Ceph Configuration File (`initial-ceph.conf`)

If the `initial-ceph.conf` file does not exist, create it with the following contents:

```ini
[global]
max open files = 655350
cephx cluster require signatures = false
cephx service require signatures = false
mon_osd_allow_reclaim = false
mon_max_pg_per_osd = 800

osd journal size = 5120
osd_memory_target = 512MB
osd_pool_default_size = 3
osd_pool_default_min_size = 2
osd_pool_default_pg_num = 333
osd_crush_chooseleaf_type = 0
osd objectstore = bluestore

rgw enable usage log = true
rgw usage log tick interval = 1
rgw usage log flush threshold = 1
rgw usage max shards = 32
rgw usage max user shards = 1
```

### Password File (`/etc/ceph/ceph_password.txt`)

If the password file does not exist, create it with the following content:

```
administrator_password
```

## Ceph Cluster Setup

1. Run the following commands in your terminal:

   ```bash
   source load-env.sh
   ./setup-ceph-cluster.sh
   ```

    - The script will configure and deploy the Ceph cluster with the specified settings.

2. Before running this script, ensure you have the necessary files in the current directory.

### Set up OSDs for Ceph Storage Cluster

For each OSD device (e.g., `/dev/sdb`, `/dev/sdc`, `/dev/sdd`), run the following commands:

```bash
ceph orch device zap ceph-storage-cluster /dev/sdb --force
#ceph orch daemon add osd ceph-storage-cluster:/dev/sdb
```

Repeat the above commands for each OSD device.

### Set up Ceph Dashboard User

To create a Ceph Dashboard user for `cephadm`, execute the following command:

```bash
ceph dashboard ac-user-create cephadm -i /etc/ceph/ceph_password.txt administrator
```

### Create an S3 User and Bucket

Create an S3 user and grant it specific capabilities. Replace `${CEPH_DASH_UID}`, `${CEPH_DASH_ACCESS_KEY}`, and `${CEPH_DASH_SECRET_KEY}` with the desired values.

```bash
radosgw-admin user create --uid="${CEPH_DASH_UID}" --display-name="DashBoard User" --access-key="${CEPH_DASH_ACCESS_KEY}" --secret-key="${CEPH_DASH_SECRET_KEY}" --system
radosgw-admin caps add --caps="buckets=*;users=*;usage=*;metadata=*" --uid="${CEPH_DASH_UID}"
```

### Create an S3 Bucket and Sync Data

Create an S3 bucket named `resources` and sync data from the local directory (assuming `/etc/resources` exists). Ensure you have the `s3cmd` package installed and the `.s3cfg` file configured.

```bash
s3cmd mb s3://resources
s3cmd sync ./resources/ s3://resources/
```

### Cleanup

To delete the entire Ceph cluster and associated data, use the following command:

```bash
cephadm rm-cluster --fsid ${FSID} --force
```
