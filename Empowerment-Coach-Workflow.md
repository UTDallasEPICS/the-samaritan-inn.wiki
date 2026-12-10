[← Back to Home](Home)

# Empowerment Coach Workflow
An Empowerment Coach is a Samaritan Inn staff member who meets with residents and reviews their requests. In the code and database this role is called `caseworker`.

## Getting access
1. An Admin gives the person the Empowerment Coach role on `/admin-users` (see [Admin Workflow](Admin-Workflow)).
2. The coach logs in at `/auth/login`.

## Workflows

### Set up their coach profile
1. The coach opens `/profile` (or `/appointments`, which they see as "My Information").
2. They enter or update their Microsoft Bookings link, availability and phone number. Residents see this on the coach directory (`/empowerment-coaches`).
3. They enter their Salesforce username, so work schedules they approve show up in Salesforce under their name.

### Review residents' requests
1. The coach opens the review queue at `/admin-forms`. (If they open **Pass**, they are sent here automatically.)
2. They see pass, extended-curfew and work-schedule requests, including which coach each one is assigned to.
3. They open a pending request (`/admin-forms/sorted-forms/pending-forms`) and choose **Approved** or **Denied**.
4. When a work schedule is approved, it is sent to Salesforce. If that fails, the coach can retry the sync from the same request.
5. Decided requests can be looked up later on `/admin-forms/sorted-forms/past-forms`.

### Post announcements
1. The coach opens `/announcements`.
2. They create, edit or delete announcements for residents.

### Everything a resident can do
Coaches can also use the resident features: classes, resources and their own appointments (see [Resident Workflow](Resident-Workflow)).

## TODO
- Coaches currently see **every** resident's requests, not only the ones assigned to them. Decide with the client whether that should change.
- Not built yet: a staff view of all residents' appointments, resident profile pages, and editing a request after it has been submitted.
