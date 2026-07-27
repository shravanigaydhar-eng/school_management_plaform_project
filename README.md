# School Management Platform

DevOps engineering record for the School Management Platform: a Django-based
backend deployed on AWS, with Jenkins-driven CI/CD, an Apache2 reverse proxy
with SSL, and CloudWatch-based monitoring.

This repo documents the infrastructure, deployment pipeline, and operational
process that was built and run for this project.

## Architecture

```mermaid
flowchart TB
    subgraph GitHub
        Repo[GitHub Repository]
    end

    subgraph Jenkins["Jenkins CI/CD"]
        Build[Build & Test]
        Deploy[Deploy Stage]
    end

    subgraph AWS["AWS Cloud"]
        subgraph EC2["EC2 Linux Server"]
            Apache["Apache2\n(reverse proxy, SSL, :80/:443)"]
            Gunicorn["Gunicorn\n(nohup, Django WSGI)"]
            Apache --> Gunicorn
        end
        S3[(S3 Buckets)]
        IAM[IAM Roles & Policies]
        Cognito[Cognito\nAuthentication]
        CW[CloudWatch\nLogs & Metrics]
    end

    Repo -->|webhook on push| Build --> Deploy
    Deploy --> EC2
    Gunicorn --> S3
    Gunicorn --> Cognito
    IAM -.grants access.-> EC2
    IAM -.grants access.-> S3
    EC2 --> CW
```

## Tech stack

| Layer | Tooling |
|---|---|
| Application | Django, Gunicorn |
| Web server | Apache2 (reverse proxy, SSL termination) |
| Compute | AWS EC2 (Linux) |
| Storage | AWS S3 |
| Access control | AWS IAM |
| Authentication | AWS Cognito |
| CI/CD | Jenkins, GitHub webhooks |
| Monitoring | AWS CloudWatch, server/application logs |

## Docs

- [AWS Infrastructure](docs/01-aws-infrastructure.md) — EC2, S3, IAM, CloudWatch
- [Authentication](docs/02-authentication.md) — AWS Cognito integration
- [Deployment](docs/03-deployment.md) — Django, Gunicorn, and nohup on EC2
- [CI/CD with Jenkins](docs/04-cicd-jenkins.md) — GitHub-triggered Jenkins pipeline
- [Apache2 & SSL](docs/05-apache-ssl.md) — reverse proxy and SSL setup
- [Monitoring & Server Ops](docs/06-monitoring-server-ops.md) — CloudWatch, log monitoring, server optimization
- [Team Collaboration](docs/07-team-collaboration.md) — environment setup, release cycles, troubleshooting process
