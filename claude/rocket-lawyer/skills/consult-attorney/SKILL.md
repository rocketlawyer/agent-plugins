---
name: consult-attorney
description: Book, reschedule or cancel a live phone consult with a licensed Rocket Lawyer attorney in the user's US state. Finds open times, collects the topic and the phone number to call, and books after the user confirms, with an optional supporting document. Moves a booked consult to a new time or cancels it after the user confirms. Use when the user wants to talk to an attorney, schedule a call, book a legal consultation, or reschedule or cancel a booked consult.
---

# Phone consults

Use this skill to book a phone call with a Rocket Lawyer attorney, or to change a consult the user already booked. The attorney gives the guidance on the call: don't answer the legal question yourself.

The user's explicit instructions take priority over this skill, for example on which time to pick. One step is never skipped: the user sees the full booking or change and says yes before it's made.

## Book a consult

1. Get the US state (two-letter code, for example `CA`) and the practice area. Ask for the state if the user hasn't said it. If the user names a practice area, pass it as given. Otherwise call `get_practice_areas` and offer up to 5 likely areas when more than one could fit.
2. Call `get_attorney_availability` with the state and practice area.
   - If it returns a non-empty `activeConsults`, the user already has the maximum number of active consults. Show them, explain that a new one can't be booked until one is completed or cancelled, and offer to reschedule one (see Reschedule a consult), cancel one (see Cancel a consult) or send a written question instead.
   - If no times are open, say so. Offer a different practice area that fits the situation, or a written question.
3. Show the open times in the user's time zone, and name the time zone. Ask for the time zone if you don't know it. Let the user pick a time. Keep `startTime` and `duration` exactly as returned.
4. Ask for the US phone number the attorney should call (10 digits). Don't guess it, or use a number the user didn't give for this call.
5. Write the topic as the user would: 2 to 3 sentences in the first person ("I", "my"), at most 600 characters. If the user shared other facts about this matter, such as dates, parties or events, offer to send them as `additionalDetails`, a short Markdown summary. Include it only if the user agrees. Leave out government ID numbers, payment card numbers and passwords.
6. If the user wants the attorney to see a document, call `prepare_document_upload` before booking, give `uploadUrl` as a link, and wait until the user says the upload is done. Files attached in the chat don't reach the attorney, and a document can't be added after booking.
7. Show the day and time in the user's time zone, the length, the topic, the phone number, the state, the practice area, and the document and additional details if any. Ask the user to confirm or change them.
8. After the user says yes, call `create_consult` with those values, the user's IANA time zone (for example `America/Denver`) as `timeZone`, the 10-digit `phone`, and `startTime` and `duration` exactly as returned. `create_consult` only saves a draft. Then call `check_entitlement` with `LAWYER_CONSULT` and the returned `consultId` as `resourceId`, follow Membership and checkout, then call `submit_consult` with the `consultId`. The consult is booked only when `submit_consult` succeeds.
9. After `submit_consult`:
   - If the response has a non-empty `activeConsults`, nothing was booked. Say so, show them, and offer to reschedule one, cancel one, or send a written question.
   - Otherwise recap the booked time, the phone number the attorney calls, and the practice area and state, and share `copilotUrl`. A document can't be added now. Offer to help the user prepare questions for the call.

### Draft found later

A consult with status `created` is a draft that was never booked. Confirm its details with the user, then call `check_entitlement` with `LAWYER_CONSULT` and its `consultId`, follow Membership and checkout, and call `submit_consult`.

### When booking fails

- If `create_consult` says the time isn't open anymore, call `get_attorney_availability` again and let the user pick a new time.
- If `submit_consult` reports that the account doesn't include live consults, follow Membership and checkout.

## Membership and checkout

A live consult is a service the user's Rocket Lawyer membership has to include. The tools call it an entitlement (`LAWYER_CONSULT`). `create_consult` only saves a draft, and `submit_consult` books it only when the account includes the service. `check_entitlement` says whether the account includes it now and, if not, how the user can get it.

Call `check_entitlement` only with a `consultId` a tool returned in this conversation: from `create_consult`, `get_all_consults` or `get_consult`.

- `isEntitled` true: the account includes the service. Submit.
- `isEntitled` false and `freeEntitlementsAvailable` false: show `displayMessage` and link `checkoutUrl` on the text "complete your purchase", where the user adds the service on rocketlawyer.com. Submit only after the user says checkout is done. Calls before that return the same result.
- Some accounts can claim free entitlements, and only when `check_entitlement` returns `freeEntitlementsAvailable` true. Don't mention them otherwise. When it's true, `displayMessage` offers them: wait for the user's yes, then call `claim_free_entitlements`. Claiming adds them to the account but doesn't book the consult: call `submit_consult` with the `consultId` afterwards. If the user declines, give `checkoutUrl` as above. If `freeEntitlementsAdded` is false, pass on its `displayMessage` and call `check_entitlement` again.
- No tool returns prices: never state a price, plan or discount.

## Change a booked consult

### Reschedule a consult

1. Find the consult with `get_all_consults`. Only consults with status `scheduled`, or `reschedule` (the attorney cancelled and the user picks a new time), can be rescheduled, until the consult starts. A `submitted` consult has no attorney yet, so it can't be moved. Offer to cancel it instead. Call `get_consult` with its `consultId` to get the `phone` the attorney calls.
2. Call `get_attorney_availability` with the consult's `state`, `practiceArea` and `consultId`. All three are needed. The limit of 2 active consults doesn't apply here. If no times are open, pass on `displayMessage`, and offer to keep the consult or cancel it.
3. Show the open times in the user's time zone, and name the time zone. Let the user pick a time. Keep `startTime` exactly as returned.
4. Ask whether the attorney should call the same phone number. Ask for the new US phone number (10 digits) only if the user wants to change it.
5. Show the current time, the new time and the phone number. Ask the user to confirm or change them.
6. After the user says yes, call `reschedule_consult` with `consultId` and `startTime`, plus `phone` only when the user gave a new one. The consult keeps its topic, details and documents.
7. Pass on `displayMessage`. The consult goes back to `submitted` until an attorney accepts the new time, and `get_consult` shows the attorney once one does.

If `reschedule_consult` says the time isn't open anymore, call `get_attorney_availability` with `consultId` again and let the user pick a new time.

### Cancel a consult

1. Find the consult with `get_all_consults`. Only consults with status `submitted`, `scheduled` or `reschedule` can be cancelled.
2. Show the consult's day and time in the user's time zone and its practice area. If it starts in less than 24 hours, say the consult may not go back to the user's account, since it goes back only when cancelled more than 24 hours before its start time.
3. Ask why the user is cancelling and pick the matching `cancelReason`: `noLongerNeeded`, `solvedMyself`, `foundAnotherAttorney`, `scheduleConflict` or `other`. Offer to add a short `cancelDescription` in the user's words, at most 600 characters.
4. Show the consult, the `cancelReason` and the `cancelDescription` if any, and ask the user to confirm or change them. After the user says yes, call `cancel_consult` with `consultId`, `cancelReason`, and `cancelDescription` when used.
5. Pass on `displayMessage`, which says whether the consult went back to the user's account. Offer to book a new time or send a written question instead.

When the user only wants a different time, rescheduling keeps the consult and its details, so offer that before cancelling.

After a server error from `reschedule_consult` or `cancel_consult`, call `get_consult` before any retry.

## Errors

If a tool reports an error, tell the user in plain words what happened and what the tool says can fix it. Don't repeat a call the tool says won't work with the same values.
