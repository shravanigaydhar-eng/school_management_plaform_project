# CI/CD with Jenkins

Automation pipeline connecting GitHub to Jenkins for build, test, and deploy
to EC2.

## GitHub → Jenkins trigger

- A GitHub webhook notifies Jenkins on push to the repository, triggering
  the pipeline automatically instead of a manual build.

## Pipeline stages

1. **Checkout** — pull the latest commit from GitHub.
2. **Build** — install dependencies, run Django checks.
3. **Test** — run the test suite; pipeline stops here if tests fail.
4. **Deploy** — push changes to the EC2 server, run migrations, and restart
   the Gunicorn process behind Apache2 (see [Deployment](03-deployment.md)).

## Example Jenkinsfile shape

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build & Test') {
            steps {
                sh 'pip install -r requirements.txt'
                sh 'python manage.py test'
            }
        }
        stage('Deploy') {
            steps {
                sh './deploy.sh'
            }
        }
    }
}
```

## What this automation covers

- Manual SSH-and-pull deployments replaced by a single triggered pipeline.
- Build/test gate before anything reaches production — failed tests block
  deployment.
- Deployment step also covers the Linux server management tasks: pulling
  code, running migrations, restarting Gunicorn, and reloading Apache2 if
  configuration changed.
