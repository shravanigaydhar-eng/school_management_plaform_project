# Monitoring & Server Ops

Observability and day-to-day server management for the EC2-hosted
application.

## CloudWatch monitoring

- CloudWatch collects EC2 instance metrics: CPU, memory, disk, and network
  usage.
- Alarms configured for conditions such as high CPU/memory or instance
  status check failures.

## Log monitoring

- Gunicorn logs (`nohup` output) and Apache2 access/error logs reviewed for
  application errors, unusual traffic patterns, and failed requests.
- Logs shipped to/collected via CloudWatch Logs so they're queryable
  centrally instead of only living on the instance.

## Deployments

- Deployments performed through the Jenkins pipeline (see
  [CI/CD with Jenkins](04-cicd-jenkins.md)); manual deployment steps
  (pulling code, restarting Gunicorn) used only for troubleshooting outside
  the normal pipeline.

## Server optimization

- Gunicorn worker count and Apache worker/MPM configuration tuned based on
  observed CPU/memory usage from CloudWatch metrics.
- Static files served directly by Apache2 rather than proxied through
  Gunicorn, reducing load on the application server.

## SSL

- SSL/certificate setup and renewal covered in [Apache2 & SSL](05-apache-ssl.md).
