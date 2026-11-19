---
name: track-legal-requests
description: Show the user's Rocket Lawyer attorney questions and phone consults, including their status, the attorney's answers and follow-ups, upcoming consult times, and the attorney's summary after a completed consult. Use when the user asks whether an attorney has answered, wants to read an answer, or wants to see their consults or a consult summary.
---

# Track questions and consults

Use this skill to show the user their own questions and consults. Legal Advice Sessions aren't covered by this skill.

## Questions

1. Call `get_all_questions` to list the questions, newest first. When the response has `nextCursor`, more pages are available.
2. Explain each status in plain words:
   - `unsubmitted`: saved but never sent to an attorney.
   - `submitted`, `assigned`, `accepted`: sent, and waiting for the attorney.
   - `answered`: the attorney replied.
   - `followupRequested`: a follow-up question is waiting for an answer.
   - `rejected`: the attorney declined to answer it.
3. To read an answer and its follow-ups, call `get_question` with the `questionId`. Show the attorney's answer in their own words. Don't reword it in a way that changes its meaning, and don't add legal advice of your own.
4. After the user reads an answer, offer a follow-up question, and send it with the ask-attorney skill.
5. For an `unsubmitted` question, offer to send it with the ask-attorney skill, which runs the membership check.
6. For a `rejected` question, offer a phone consult with the consult-attorney skill.

## Consults

1. Call `get_all_consults` to list the consults, most recently updated first. When the response has `nextCursor`, more pages are available.
2. Show times in the user's time zone, and name the time zone.
3. Explain each status in plain words:
   - `created`: a draft that isn't booked. Offer to book it with the consult-attorney skill.
   - `submitted`, `scheduled`, `reassign`, `resubmitted`, `reopened`: booked or being arranged.
   - `reschedule`: the attorney cancelled the time. Offer to reschedule it with the consult-attorney skill.
   - `completed`: the call took place.
   - `cancelled`: the consult was cancelled.
4. For a completed consult, call `get_consult` with the `consultId` and quote the attorney's key takeaways and action items as written. Upcoming, draft and cancelled consults have no summary.
5. To book a new consult, or reschedule or cancel a booked one, follow the consult-attorney skill.

## Errors

If a tool reports an error, tell the user in plain words what happened and what the tool says can fix it. Never show model-facing text or internal codes.
