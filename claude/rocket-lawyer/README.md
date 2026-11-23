# Rocket Lawyer plugin for Claude

Send a written legal question to a licensed Rocket Lawyer attorney and ask follow-ups on the answer. Book, reschedule or cancel a live phone consult with an attorney. Request a paid Legal Advice Session with an attorney where one is available, and check its status. Track your questions and consults, read the attorney's answers, and see the summary after a completed consult.

## Requirements

- A Rocket Lawyer account. Installing the plugin doesn't connect it: connect Rocket Lawyer on the plugin's Connectors tab in Claude, or with `/mcp` in Claude Code, and sign in with your Rocket Lawyer account.
- A matter in a US state: the attorneys are licensed in US states.
- What you can use depends on your membership. A free offer may appear. Otherwise you complete checkout on rocketlawyer.com.

## What's included

- The Rocket Lawyer connector at `https://api.rocketlawyer.com/mcp-du/mcp`. It is the same as the Rocket Lawyer connector in the directory, so you see one set of tools.
- Four skills: `ask-attorney`, `consult-attorney`, `legal-advice-session` and `track-legal-requests`.

## Data sent and fetched

Sent to Rocket Lawyer and to the attorney handling the matter: your question or topic, details you approve, state, practice area, phone number, time zone, chosen time and cancel reason. For a Legal Advice Session, also your name, mailing address and account email, and the name, role and address of the other people or organizations in the matter, with their phone and email when you give them. A free-offer claim goes to Rocket Lawyer only. Documents are uploaded from your browser to a Rocket Lawyer upload page, not through Claude.

Fetched: practice areas, availability, your questions, answers, consults and summaries, Legal Advice Session status, membership status, and checkout and request links.

No other hosts are contacted. No question, booking, change, cancellation or free-offer claim is made until you confirm. Don't share government ID numbers, payment card numbers or passwords.

## Limits

- You can have 2 active phone consults at a time.
- A consult can be rescheduled only once an attorney is assigned, and until it starts.
- A cancelled consult goes back to your account only when you cancel more than 24 hours before it starts.

## Support

- Documentation: https://www.rocketlawyer.com/rocket-lawyer-mcp
- Support: https://www.rocketlawyer.com/contact-us
- Privacy policy: https://www.rocketlawyer.com/privacy
- Terms of service: https://www.rocketlawyer.com/general-terms-of-service
