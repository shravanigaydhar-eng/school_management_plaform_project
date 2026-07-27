# AWS Infrastructure

Cloud setup for the School Management Platform, covering compute, storage,
access control, and monitoring.

## EC2 (Linux servers)

- Linux EC2 instance(s) provisioned to host the Django application, running
  Gunicorn as described in [Deployment](03-deployment.md), fronted by
  Apache2 (see [Apache2 & SSL](05-apache-ssl.md)).
- Security groups restrict inbound traffic to required ports only: SSH for
  admin access, and HTTP/HTTPS (80/443) for the application via Apache2.
- SSH key pairs used for admin access to the instance(s).

## S3 buckets

- S3 used for storage that shouldn't live on the EC2 instance directly —
  static/media files and application file uploads.
- Bucket access scoped through IAM policies rather than public bucket
  policies, so only the application's IAM role can read/write.

## IAM roles & policies

- A dedicated IAM role attached to the EC2 instance, scoped to only the
  permissions the application needs (S3 access, CloudWatch logging), rather
  than a broad "Full Access" policy.
- Least-privilege policies used throughout instead of AWS-managed
  full-access policies where avoidable.

## CloudWatch monitoring

- CloudWatch used to collect logs and metrics from the EC2 instance (CPU,
  memory, disk, application/Apache logs).
- Forms the base observability layer described further in
  [Monitoring & Server Ops](06-monitoring-server-ops.md).

## Server optimization

- Server sized and tuned (Gunicorn worker count, Apache worker/MPM
  settings) based on observed load from CloudWatch metrics, rather than
  left at default configuration.

## Summary of resources

| Resource | Purpose |
|---|---|
| EC2 instance(s) | Host Django + Gunicorn + Apache2 |
| S3 bucket(s) | Static/media files, uploads |
| IAM role | Scoped, least-privilege access for the EC2 instance |
| CloudWatch | Logs and metrics collection |
