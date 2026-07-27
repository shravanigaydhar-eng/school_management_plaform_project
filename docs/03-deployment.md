# Deployment — Django, Gunicorn, nohup

How the production server runs on EC2.

## Application server

- Django serves the application logic.
- Gunicorn runs as the WSGI server in front of Django, handling multiple
  worker processes to serve concurrent requests.
- Apache2 sits in front of Gunicorn as a reverse proxy — see
  [Apache2 & SSL](05-apache-ssl.md).

## Keeping the server running

- The Gunicorn process is started with `nohup` so it keeps running after the
  SSH session that launched it ends, with output redirected to a log file:

  ```bash
  nohup gunicorn myproject.wsgi:application \
    --bind 127.0.0.1:8000 \
    --workers 3 \
    > /var/log/school_platform/gunicorn.log 2>&1 &
  ```

- These logs, along with Apache's logs, feed into CloudWatch and the
  monitoring process described in [Monitoring & Server Ops](06-monitoring-server-ops.md).

## Deployment flow

1. Jenkins pipeline (see [CI/CD with Jenkins](04-cicd-jenkins.md)) pulls the
   latest code on push to GitHub.
2. Dependencies installed and migrations run as part of the deploy step.
3. Existing Gunicorn process stopped, new one started via `nohup` as above.
4. Server performance (worker count, restarts, resource usage) monitored
   through CloudWatch.
