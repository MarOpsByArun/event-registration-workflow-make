# Event Registration sync: AI workflow for synching lead registrants to Scanning app

This repository contains the Make.com automation blueprint that syncs event registrations from **Pretix** into the **Let's Get Digital** event platform in real time.

## Tools Used

* **[Make.com](https://make.com)** — Visual automation platform orchestrating the webhook trigger, data mapping, and API requests.
* **[Pretix](https://pretix.eu)** — Ticketing and registration platform acting as the data source for orders and attendee responses.
* **[Luma](https://luma.com)** — Event platform and calendar management tool.

## Business Process Flow

```mermaid
graph TD
    A[1. New Registration Event: Pretix Webhook Triggered] --> B[2. Retrieve Full Order Details via Pretix API]
    B --> C{3. Split Order into Individual Attendees}
    C -->|For each attendee| D[4. Format Profile and Sync User to Event App]
    D -.->|If API sync fails| E[Error Handling: Ignore Failed Record and Continue]
```

## How It Works

1. **Webhook Trigger (`gateway:CustomWebHook`)**: Listens for new order notifications from Pretix (`2026-event-name`).
2. **Fetch Order Data (`http:MakeRequest`)**: Calls the Pretix API using the incoming `organizer`, `event`, and `code` parameters to retrieve the full order payload and survey responses.
3. **Iterate Attendees (`builtin:BasicFeeder`)**: Splits the `positions` array so multi-ticket orders are processed one attendee at a time.
4. **Create User Profile (`http:MakeRequest`)**: Transforms survey answers into standardized Let's Get Digital fields (company size brackets, industry categories, and ticket-based user tags) and sends a `POST` request to create the attendee profile.
5. **Resilient Error Handling (`builtin:Ignore`)**: Catches errors on individual attendee requests so one failed record does not stop the remaining attendees in the order from syncing.

## Ticket Role Mapping

| Pretix Item ID | Let's Get Digital User Tag |
| :--- | :--- |
| `860906` | Press |
| `860907` | Speaker |
| `860908` | Sponsor |
| `860909` | Organiser |
| *All other IDs* | Attendee |


