---
name: verify-scheduled-local-time
description: Read back a scheduled action in the user's intended time zone before reporting success. Use for posts, calendar entries, or jobs where the platform zone, date rollover, or daylight-saving changes can shift the intended time.
---

# Verify scheduled local time

1. Record the intended local date, time and named zone, and whether it is one-off or a recurring wall-clock time. An offset identifies an instant for a one-off only when a date is also known; it does not identify a recurring time zone.
2. Inspect the platform's schedule form and displayed zone. Convert once using its time-zone-aware interface or another deterministic converter. When clocks change, notice nonexistent or repeated local times and ask which instant was intended if it materially affects execution. Do not silently normalize a nonexistent time.
3. If editing was authorized and required, save once. Read back the saved schedule, not the editor inputs: verify the item, scheduled state, date, time and zone. Convert the stored time back to the user's zone and check local date rollover. For recurrence, inspect the next two occurrences when available; distinguish fixed UTC from fixed local time.
4. Return scheduled only after confirmed readback. If the platform shows a draft, lacks a zone, disagrees with the intended time or supplies no confirmation, report that state. Do not resubmit if the first save may have succeeded. Check the existing schedule first.

## Validation case

A post is requested for 00:52 on 21 December in UTC+03:00. The platform's confirmed queue shows 21:52 UTC on 20 December for the exact post; the intended time matches. If it shows 21:52 UTC on 21 December, report a one-day mismatch. If it only shows the value typed in the editor, do not claim it was queued.
