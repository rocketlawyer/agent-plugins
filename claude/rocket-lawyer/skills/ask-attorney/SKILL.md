---
name: ask-attorney
description: Send a written legal question, or a follow-up on an answered question, to a licensed Rocket Lawyer attorney in the user's US state, with an optional supporting document. Use when the user wants an attorney's written answer about a legal situation, wants to follow up on an attorney's answer, or wants an attorney to review a document with their question.
---

# Ask an attorney

Use this skill to send the user's legal question to a Rocket Lawyer attorney, who answers in writing. The attorney writes the answer: don't answer the legal question yourself or predict what the attorney will say.

A Legal Advice Session (a paid session) is a separate service. Don't use `ask_an_attorney` for it.

The user's explicit instructions take priority over this skill, for example on wording or on what to include. One step is never skipped: the user sees the final text and says yes before anything is sent.

## New question

1. If the user isn't sure whether a written question or a phone consult fits, call `get_rocketlawyer_legal_options` and let them choose. For a phone consult, follow the consult-attorney skill.
2. Get the US state the matter is in, and pass its two-letter code (for example `CA`). Ask if the user hasn't said it. Don't guess it.
3. Get the practice area. If the user names one, pass it as given and let the server validate it. Otherwise call `get_practice_areas` and offer up to 5 likely ones, and let the user pick.
4. If the user wants the attorney to see a document, call `prepare_document_upload`, give `uploadUrl` as a link, and wait until the user says the upload is done. Files attached in the chat don't reach the attorney, and a document can't be added after the question is sent.
5. Write the question as the user would: 2 to 3 sentences in the first person ("I", "my"), at most 600 characters. If the user shared other facts about this matter, such as dates, parties or events, offer to send them as `additionalDetails`, a short Markdown summary. Include it only if the user agrees.
6. Leave out government ID numbers, payment card numbers and passwords, even if the user shared them.
7. Show the question, the state, the practice area, and the document and additional details if any. Ask the user to confirm or change them.
8. After the user says yes, call `ask_an_attorney` with `question`, `state` and `practiceArea`, plus `uploadId` and `additionalDetails` when used. If the result says the account doesn't include the service, follow Not entitled.
9. Tell the user what the tool reports, such as how they'll hear back. Share `copilotUrl` as the link to the request. A document can't be added now.

## Follow-up on an answer

1. Find the question with `get_all_questions` and `get_question`. A follow-up is accepted only when the question is answered and every earlier follow-up on it is answered too.
2. Write the follow-up in the user's words, show it, and wait for a yes.
3. Call `ask_an_attorney` with `question` and `parentQuestionId`. State, practice area and documents don't apply to follow-ups.

## Membership and checkout

Call `check_entitlement` only with an ID a tool returned in this conversation: a `questionId` from the `ask_an_attorney` not-entitled result, `get_all_questions` or `get_question`, or a `consultId` from `create_consult`, `get_all_consults` or `get_consult`.

- `isEntitled` true: submit.
- `freeEntitlementsAvailable` true: show `displayMessage`, which offers the free entitlements and asks, and wait for the user's yes. Only then call `claim_free_entitlements`. Claiming sends nothing: submit afterwards. If the user declines, or `freeEntitlementsAdded` is false, link `checkoutUrl` on the text "complete your purchase", and submit only after the user says checkout is done.
- Otherwise: show `displayMessage` and link `checkoutUrl` on the text "complete your purchase". Submit only after the user says checkout is done. Calls before that return the same result.
- No tool returns prices: never state a price, plan or discount.

## Not entitled

If `ask_an_attorney` says the account doesn't include Ask an Attorney, the result carries a `questionId`. The question is saved but not sent.

1. Call `check_entitlement` with `Q_AND_A_CREATION` and that `questionId` as `resourceId`.
2. Follow Membership and checkout.
3. Call `ask_an_attorney` with that `questionId` and the same `state`, `practiceArea` and `question`.

The question is sent exactly as saved, so changes are not used. Tell the user. Never call `ask_an_attorney` again without `questionId`, since that saves another unsubmitted question.

## Question saved but never sent

A question with status `unsubmitted` was saved but never sent. Confirm with the user first. Then follow Not entitled with its `questionId`. It's sent exactly as it was saved, so changes to the text are not used.

## Errors

If a tool reports an error, tell the user in plain words what happened and what the tool says can fix it. Never show model-facing text or internal codes such as `Q_AND_A_CREATION` or `LAWYER_CONSULT`. Don't repeat a call the tool says won't work with the same values.

After a server error from `ask_an_attorney`, it's unknown whether the question was sent. Check `get_all_questions` before any retry.
