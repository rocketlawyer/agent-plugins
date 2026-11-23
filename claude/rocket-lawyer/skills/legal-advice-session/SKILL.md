---
name: legal-advice-session
description: Request a 30- or 60-minute Legal Advice Session with a licensed Rocket Lawyer attorney, a paid call followed by a written summary, and check the status of a request. Use when the user wants legal advice from an attorney on a paid call, picks the Legal Advice Session option, or asks about a Legal Advice Session they requested.
---

# Legal Advice Session

A Legal Advice Session is a paid 30- or 60-minute call with a Rocket Lawyer attorney, followed by a written summary. It is paid per session at checkout on rocketlawyer.com and isn't part of a membership, so `check_entitlement` doesn't apply. The attorney gives the advice: don't answer the legal question yourself.

Sessions exist only for some states and practice areas. Offer one only after `get_legal_advice_session_availability` returns options for the user's state and practice area.

The user's explicit instructions take priority over this skill. One step is never skipped: the user sees every detail of the request and says yes before it's created.

## Check availability

1. Get the US state the legal matter is in (two-letter code, for example `CA`). Ask if the user hasn't said it. Don't guess it.
2. Get the practice area. If the user names one, pass it as given. Otherwise call `get_practice_areas` and offer up to 5 likely ones.
3. Call `get_legal_advice_session_availability` with `state` and `practiceArea`.
   - If `options` is empty, no session is available for that matter. Pass on `displayMessage` and offer a phone consult (consult-attorney skill) or a written question (ask-attorney skill).
   - Otherwise show the session lengths in `options` and let the user pick one. Keep its `kind` exactly as returned, and keep the same `state` and `practiceArea` for the request.

## Collect the details

1. Write the legal matter as the user would: 2 to 3 sentences in the first person ("I", "my"), at most 600 characters, as `context`.
2. Get the user's full name and mailing address: `street`, `city` and `addressState`. `addressState` is the state of the mailing address, which can differ from the state of the legal matter. Ask for each one the user hasn't given.
3. Ask for the US phone number for the call (10 digits). Don't guess it.
4. Ask whether other people or organizations are involved. Add one to `otherParties` only when the user gives it: `name`, `type` (`person` or `organization`), `relationship` (`party` for someone on the user's side, `adverse` for someone on the other side) and `addressState`, plus `street`, `city`, `phone` and `email` only when the user gives them. Ask for an `addressState` the user hasn't given; don't guess it. At most 9. Their details are shared with the attorney.
5. Ask whether the user wants the attorney to see a document. If so, call `prepare_document_upload`, give `uploadUrl` as a link, and wait until the user says the upload is done. Pass its `uploadId` when creating the request. Files attached in the chat don't reach the attorney.
6. Leave out government ID numbers, payment card numbers and passwords.

## Create the request

1. Show the session length, the state and practice area, the matter, the user's name, address and phone, each other party, and the document if any. Ask the user to confirm or change them.
2. After the user says yes, call `create_legal_advice_session` once with those values. Each call creates a separate request.
3. The request is saved but not sent to an attorney yet, and nothing is charged. Pass on `displayMessage` and give `checkoutUrl` as a link. The price is shown at checkout: never state a price. At checkout the card is authorized, and it's charged only when an attorney accepts the request.
4. Tell the user the request ID (`legalServiceId`). It's the only way to look the request up later, so keep it in the conversation.

If the user needs the checkout link again, call `get_legal_advice_session` with the `legalServiceId`. Don't create another request.

## Status

1. Call `get_legal_advice_session` with the `legalServiceId` from `create_legal_advice_session`. Other IDs, such as a `consultId`, don't work here.
2. Pass on `displayMessage`. Explain the status with `statusLabel` and `statusDetail` in plain words, not the raw `status` value.
   - `created`: checkout isn't done yet. Give `checkoutUrl` again.
   - After checkout, `orderId` is the confirmation number. The user picks the call time on the page at `copilotUrl` once an attorney accepts, so the call isn't scheduled before that.
   - `cancelled` with no `orderId`: the request was cancelled before checkout and can't be paid or reopened.

## Errors

If a tool reports an error, tell the user in plain words what happened and what the tool says can fix it. Don't repeat a call the tool says won't work with the same values.

If `create_legal_advice_session` reports that no attorney is available, nothing was created. Call `get_legal_advice_session_availability` again and offer the lengths still in `options`. If `options` is empty, offer a phone consult or a written question instead.

After a server error from `create_legal_advice_session`, the request may have been saved anyway, and no tool can find it without its `legalServiceId`. Retry at most once, and tell the user an earlier request may exist.
