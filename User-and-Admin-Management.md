# User and Admin Management

Authentication and user administration are part of the Server/Self-Hosted architecture.

## Roles

The current foundation supports **Admin** and **User** roles. Authorization for Admin actions is enforced by the backend, not only by hidden interface controls.

## First-run server setup

When the user database is empty, first-run setup creates the first development/server Administrator. There are no default credentials. Once a user exists, first-run setup is disabled.

## Passwords and sessions

- Passwords are hashed with Argon2id.
- Session cookies are HTTP-only and SameSite=Lax.
- Secure cookies can be enabled for HTTPS deployment.
- Authenticated write APIs use CSRF protection.
- Login attempts are rate limited.
- Sessions expire after approximately 65 continuous minutes of inactivity in the current foundation.

## Admin capabilities

The current server/development Admin interface can:

- list users;
- create users;
- enable/disable users;
- generate single-use expiring invite links;
- access Prediction Evaluation;
- manage predictive-model update/rollback controls.

## Desktop profile

The planned Desktop/Single-User profile will not expose server user management, invites, model administration, or system-administration controls.
