# Lab: One Ticket, Two JSON Designs
Melvin Maya
## Referenced Design
```json
{
  "users": [
    {"user_id": 103, "display_name": "Requester 103"},
    {"user_id": 201, "display_name": "Agent 201"}
  ],
  "tickets": [
    {
      "ticket_id": 1003,
      "subject": "Low water pressure",
      "status": "resolved",
      "requester_id": 103,
      "assignee_id": 201
    }
  ],
  "events": [
    {"event_id": 5005, "ticket_id": 1003, "event_type": "created", "event_at": "2026-02-03T12:05:00Z"},
    {"event_id": 5006, "ticket_id": 1003, "event_type": "status_changed", "event_at": "2026-02-03T14:25:00Z"},
    {"event_id": 5007, "ticket_id": 1003, "event_type": "status_changed", "event_at": "2026-02-03T19:40:00Z"}
  ]
}
```
## Embedded or Hybrid Design

```json
{
  "ticket_id": 1003,
  "subject": "Low water pressure",
  "status": "resolved",
  "requester": {"user_id": 103, "display_name": "Requester 103"},
  "assignee": {"user_id": 201, "display_name": "Agent 201"},
  "events": [
    {"event_id": 5005, "event_type": "created", "event_at": "2026-02-03T12:05:00Z"},
    {"event_id": 5006, "event_type": "status_changed", "event_at": "2026-02-03T14:25:00Z"},
    {"event_id": 5007, "event_type": "status_changed", "event_at": "2026-02-03T19:40:00Z"}
  ]
}
```

# Explain One Tradeoff
In the referenced design, opening ticket 1003 requires finding the ticket in the `tickets` array, matching `requester_id 103` to the users display name in `users`, and finding its three records in `events` using `ticket_id 1003`. The embedded design makes the ticket page easier to read because the requester name, assignee name, and all three events are already inside the ticket document. If the requester changes their display name, the referenced design needs an update only to their record in `users`, while the embedded design needs the copied name updated inside the ticket and potentially in other tickets. Over years, the embedded `events` array could also become very large, while the referenced design keeps events separate from the ticket record.
