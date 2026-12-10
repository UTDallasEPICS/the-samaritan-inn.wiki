[← Back to Home](Home)

# Lead Lifecoach Workflow
A Lead Lifecoach is a senior Empowerment Coach who oversees the other coaches.

## Getting access
1. An Admin gives the person the Lead Lifecoach role on `/admin-users` (see [Admin Workflow](Admin-Workflow)).
2. They log in at `/auth/login`.

## Workflows

### Everything an Empowerment Coach does
A Lead Lifecoach has every Empowerment Coach permission: setting up their coach profile, reviewing and approving or denying requests, and posting announcements. See [Empowerment Coach Workflow](Empowerment-Coach-Workflow) for the steps.

### Oversee requests assigned to every coach
TODO: The code defines a permission for this (`VIEW_ALL_CASEWORKER_REQUESTS` in `src/lib/permissions.ts`), but no page uses it yet. Right now a Lead Lifecoach sees the same request queue as any coach. Work out with the client what this role should be able to see or do that a regular coach can't, then build it and document the steps here.

## TODO
- Define and build the Lead Lifecoach-only features (see above).
