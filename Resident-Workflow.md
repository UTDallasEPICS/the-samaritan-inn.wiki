[← Back to Home](Home)

# Resident Workflow
A resident is someone staying at Samaritan Inn. This is the default role for every account.

## Getting access
1. Residents cannot sign up themselves. An Admin creates the account (see [Admin Workflow](Admin-Workflow)) and gives the resident a temporary password and/or sends a setup email.
2. The resident logs in at `/auth/login`.
3. If they forget their password, they use `/auth/forgot-password`, which emails a reset link that opens `/auth/reset-password`.

## Workflows

### See what's going on
1. After logging in, the resident lands on the Home page (`/`), which has a link out to inFlow.
2. They read announcements posted by staff on `/announcements`.
3. They look up shelter resources on `/resources`.
4. They sign up for life skills classes on `/classes`, which embeds a Calendly scheduler.

### Book an appointment with an Empowerment Coach
1. The resident opens **Appointments** (`/empowerment-coaches`) and finds their coach. Residents aren't assigned a coach in the app; they choose one.
2. They book a time:
   - **Salesforce mode:** they pick an open time slot in the app (`/appointments/my-events`). The booking is created as a Salesforce Event on the coach's calendar.
   - **Local mode:** they book through the coach's Outlook / Microsoft Bookings link.
3. They see their upcoming appointments on `/appointments`, and can cancel them.

### Submit a request and check its status
1. The resident opens **Pass** (`/user-pass-form`).
2. They fill out one of three forms and choose the Empowerment Coach it goes to:
   - **Pass request:** time away from the shelter.
   - **Extended curfew request:** coming back after curfew.
   - **Work schedule:** their upcoming work shifts.
3. The request shows as **Pending** in their submission history on the same page.
4. Once staff decide, it changes to **Approved** or **Denied**.

### Manage their profile
1. The resident views their account details on `/profile`.

## TODO
- Confirm with the client which booking mode (Salesforce or Bookings links) they will use going forward.
