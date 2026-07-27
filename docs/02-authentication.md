# Authentication — AWS Cognito

Secure authentication for the School Management Platform, handled by AWS
Cognito instead of custom auth/session logic in Django.

## Setup

- A Cognito user pool created to manage user sign-up, sign-in, and password
  policies for the platform's users.
- App client configured within the user pool for the Django application to
  authenticate against.

## Integration with the platform

- Django app integrated with Cognito so that:
  - User registration/login is handled through Cognito rather than a custom
    user model's password storage.
  - Cognito issues tokens (JWTs) on successful login, which the Django
    backend validates on incoming requests to identify the user.
- IAM permissions scoped so only the application's role can interact with
  the relevant Cognito user pool (see [AWS Infrastructure](01-aws-infrastructure.md)).
