# Team Collaboration

Operational process for working with the development team around
infrastructure and deployments.

## Environment setup

- New developers/environments set up with the same configuration used in
  production (Django settings, dependencies, database connection details),
  so local/staging behavior matches what runs on EC2.

## Release cycles

- Releases go out through the Jenkins pipeline (see
  [CI/CD with Jenkins](04-cicd-jenkins.md)) on merges to the deploy branch,
  coordinated with the development team on timing so releases don't land
  mid-testing or during active development work.

## Server troubleshooting

- First point of contact for server-side issues (deployment failures,
  Gunicorn crashes, Apache errors, elevated CPU/memory) reported by the
  development team.
- Investigated using CloudWatch metrics and logs (Gunicorn/Apache) as
  described in [Monitoring & Server Ops](06-monitoring-server-ops.md), and
  looped in developers when an issue traced back to application code rather
  than infrastructure.
