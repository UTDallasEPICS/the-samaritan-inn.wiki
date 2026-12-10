[← Back to Home](Home)

# Admin Workflow
An Admin manages the app for Samaritan Inn: user accounts, roles, coaches and shared content.

## Getting access
1. The first Admin account is created by a developer with the `pnpm create-admin` script (see `samaritan_inn/DEVELOPMENT.md`).
2. The Admin logs in at `/auth/login`. Their profile menu has **Manage Users** and **Manage Coaches** links.

## Workflows

### Add a resident
1. The Admin opens **Manage Users** (`/admin-users`) and goes to `/admin-users/create`.
2. They enter the resident's details. The app creates a resident account with a temporary password.
3. They give the resident the temporary password and/or send a setup email so the resident can log in.

### Manage users and roles
1. On `/admin-users`, the Admin sees every user, their role, whether they've confirmed their email, and their linked Salesforce Contact.
2. They change a user's role (Resident, Empowerment Coach, Lead Lifecoach or Admin). They can't change their own role.
3. They link a resident to their Salesforce Contact, so the resident's records line up with Salesforce.

### Manage Empowerment Coaches
1. The Admin opens **Manage Coaches** (`/admin-empowerment-coaches`).
2. They add or edit coaches and their booking links. These changes are only used when the app runs in local mode (`CASEWORKER_SOURCE="local"`); in Salesforce mode the coach list comes from Salesforce.

### Manage announcements and classes
1. On `/announcements`, the Admin creates, edits or deletes announcements.
2. On `/classes`, the Admin changes the Calendly link residents use to sign up for classes.

### Review residents' requests
1. Like a coach, the Admin reviews and approves or denies requests from `/admin-forms`. See [Empowerment Coach Workflow](Empowerment-Coach-Workflow) for the steps.

## TODO
- Not built yet: managing the inFlow page link from the app, a staff view of all residents' appointments, and resident profile pages.
