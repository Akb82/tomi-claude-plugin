# Tomi — phone calls from Claude

Listed on [mcptry](https://mcptry.com/servers/tel.tomi/tomi).

Tomi gives Claude access to an AI phone agent for errands such as checking
opening hours, confirming a hotel arrival, or arranging a reservation in the
recipient's language. The plugin combines Tomi's existing remote connector
with one skill, `make-call`, covering preparation, confirmation, progress,
and the final report. Calls are real and can cost credits.

## Connect and use

After adding the plugin in Claude, open its **Connectors** tab, connect Tomi,
and sign in to your Tomi account. On Team and Enterprise plans, an Owner may
need to add the connector before members connect their accounts.

Ask: “Help me call my hotel to confirm late check-in” or select
`/tomi:make-call` where the slash menu supports it. Give the recipient or
number, the task, and the call language. Claude prepares the call and asks
you to approve the exact number, task, language, time, and budget before
dialing. A new call or retry requires a new approval. Scheduled calls require
approval when they are scheduled. Unattended call campaigns are unsupported.

Availability, language support, free allowance, and pricing depend on the
connected service. The plugin follows its current tool responses rather than
promising worldwide coverage or fixed prices. It returns the outcome,
blockers, and next steps; phone completion alone does not mean the errand
succeeded.

## What the person being called is told

Tomi calls another person and records the conversation, so this is what that
person hears and what happens to the recording. It describes the service
configuration checked on 2026-12-23; the
[privacy policy](https://tomi.tel/privacy) is authoritative.

- **AI disclosure — every call.** At the start of the call, before asking
  anything, the agent says it is an AI assistant, in the call language. It may
  first greet the person and name the reason for the call. This cannot be turned
  off by the user or by the task text.
- **Recording notice — every call.** In the same opening the agent says that the
  call is recorded, in the call language, on calls to every destination.
- **Who can hear and read the call.** The Tomi account that placed the call
  gets the transcript, a link to the audio recording and, while the call is in
  progress, a link to listen live; anyone given those links can open them.
  The person called is not told separately about live listening. Tomi staff
  may review recordings and transcripts for quality, failed calls, support
  requests and abuse. The providers that run the call (Twilio, and either Vapi
  or OpenAI depending on the country) and Tomi's storage providers process
  them. Call data is not sold or used for
  advertising.
- **How long it is kept.** Audio is deleted after about 30 days. Transcripts
  are kept while the account is active.
- **If the person does not want the call.** If they refuse to talk — including
  refusing to talk to an AI — or tell the agent to stop, the agent is
  instructed to end the call promptly, and the report says the call was
  refused. Any further call needs a new approval from you. The agent cannot
  switch recording off during a call, and Tomi keeps no do-not-call list for
  you: do not ask to call that person again.
- **Deletion.** Write to support@tomi.tel to request a copy or deletion of
  call data.

## Status and support

Version 0.1.6 rewrites the skill in plain language, drops the separate tool
reference because the connected server describes its own tools, and says that the
agent may name the reason for the call before the AI disclosure, as the service
does since 2026-12-22. The approval rules are the same. Versions 0.1.3 to 0.1.5 simplify the wording of these files and keep addresses in this
README only; what the plugin does and what the person called is told are unchanged. It also names OpenAI among the
providers that run calls. Version 0.1.2 follows the service change of
2026-12-12: the spoken recording notice is now given on every call, to every
destination. Version 0.1.1 first stated in the listing what the person being
called is told. Version 0.1.0 was the initial package. Calls require approval
even during testing.

- Documentation: [tomi.tel](https://tomi.tel)
- Support: [support page](https://tomi.tel/support) or support@tomi.tel
- Privacy and data handling: [privacy policy](https://tomi.tel/privacy)

## License

MIT applies only to the plugin files in this repository. The remote Tomi
service, backend software, user data, and service terms are not licensed
under MIT by this package. Using the connector requires a Tomi account and
is governed by the [service terms](https://tomi.tel/terms).
