# Phoenix Mission Control

A space-themed disaster recovery demo application designed for ROSA (Red Hat OpenShift Service on AWS) with OADP (OpenShift API for Data Protection). The PHOENIX-7 mission simulation generates continuous telemetry and flight recorder data across S3 and EFS storage backends, providing a visually compelling way to demonstrate cross-region DR failover and failback.

## Architecture

The application consists of three components:

- **Telemetry Transmitter** (Deployment) -- Writes JSON telemetry payloads to S3 every 15 seconds, simulating spacecraft subsystem readings (COMMS, POWER, THERMAL, ADCS, etc.)
- **Flight Recorder** (StatefulSet, 2 replicas) -- Appends JSONL flight log entries to an EFS-backed shared timeline every 15 seconds, capturing crew activities, EVA operations, and systems checks
- **Mission Control Dashboard** (Deployment) -- Flask web application providing a real-time dark-themed dashboard with telemetry feeds, flight recorder logs, system metrics, and DR status monitoring

## Prerequisites

- A ROSA HCP cluster (primary site)
- A second ROSA HCP cluster (DR site, in a different region)
- An S3 bucket with cross-region replication (CRR) enabled to the DR region
- An EFS filesystem with cross-region replication to the DR region
- IAM roles for IRSA (IAM Roles for Service Accounts) with S3 read/write permissions
- The EFS CSI driver installed on both clusters

## Quick Start

### Install on Primary Cluster

```bash
helm install phoenix chart/ \
  --namespace phoenix-mission-control \
  --create-namespace \
  --set clusterName=primary-cluster \
  --set region=us-east-1 \
  --set s3.bucket=my-telemetry-bucket \
  --set s3.roleArn=arn:aws:iam::123456789012:role/phoenix-s3-role \
  --set efs.fileSystemId=fs-0123456789abcdef0 \
  --set primaryRegion=us-east-1 \
  --set primaryCluster=primary-cluster
```

### Install on DR Cluster

```bash
helm install phoenix chart/ \
  --namespace phoenix-mission-control \
  --create-namespace \
  --set clusterName=dr-cluster \
  --set region=us-west-2 \
  --set s3.bucket=my-telemetry-bucket-replica \
  --set s3.roleArn=arn:aws:iam::123456789012:role/phoenix-s3-role-dr \
  --set efs.fileSystemId=fs-abcdef0123456789a \
  --set primaryRegion=us-east-1 \
  --set primaryCluster=primary-cluster \
  --set primaryHealthUrl=https://mission-control-phoenix-mission-control.apps.primary-cluster.example.com/healthz
```

## Example Values File

### Primary Site (us-east-1)

```yaml
region: us-east-1
clusterName: rosa-primary

s3:
  bucket: phoenix-telemetry-primary
  roleArn: arn:aws:iam::123456789012:role/phoenix-s3-role

efs:
  fileSystemId: fs-0123456789abcdef0
  storageClassName: efs-sc

primaryRegion: us-east-1
primaryCluster: rosa-primary
primaryHealthUrl: ""

route:
  enabled: true
  customDomain: ""
  tls:
    certificate: ""
    key: ""
```

### DR Site (us-west-2)

```yaml
region: us-west-2
clusterName: rosa-dr

s3:
  bucket: phoenix-telemetry-dr
  roleArn: arn:aws:iam::123456789012:role/phoenix-s3-role-dr

efs:
  fileSystemId: fs-abcdef0123456789a
  storageClassName: efs-sc

primaryRegion: us-east-1
primaryCluster: rosa-primary
primaryHealthUrl: https://mission-control-phoenix-mission-control.apps.rosa-primary.example.com/healthz

route:
  enabled: true
  customDomain: phoenix.example.com
  tls:
    certificate: ""
    key: ""
```

## Dashboard Features

The Mission Control dashboard provides:

- **Telemetry Feed** -- Real-time S3 telemetry with subsystem status (NOMINAL/ADVISORY/CAUTION), readings, and mission events
- **Flight Recorder** -- EFS-backed crew activity logs with environmental data
- **System Metrics** -- Latest spacecraft readings (CPU temp, solar voltage, battery, altitude, etc.)
- **DR Status** -- Visual indicator of primary and DR site health, replication status, and failover state

### Status States

| Status | Badge | Meaning |
|--------|-------|---------|
| NOMINAL | Green "SYSTEMS ONLINE" | Primary site operating normally |
| DR ACTIVE | Red pulsing "DR FAILOVER ACTIVE" | Running on DR site, primary is down |
| DR ACTIVE -- PRIMARY RECOVERED | Yellow pulsing "PRIMARY RECOVERED" | DR site active, primary is back online and ready for failback |
| DEGRADED | -- | Partial data availability |
| OFFLINE | -- | No data sources available |

## Custom Domain with TLS

To use a custom domain with your own TLS certificate:

```bash
helm install phoenix chart/ \
  --namespace phoenix-mission-control \
  --create-namespace \
  --set route.customDomain=phoenix.example.com \
  --set-file route.tls.certificate=cert.pem \
  --set-file route.tls.key=key.pem \
  # ... other values
```
