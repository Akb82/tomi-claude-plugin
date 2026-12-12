# Tomi — phone calls from Claude

Tomi gives Claude access to an AI phone agent for errands such as checking
opening hours, confirming a hotel arrival, or arranging a reservation in the
recipient's language. The plugin combines Tomi's existing remote connector
with one skill, `make-call`, covering preparation, confirmation, progress,
and the final report. Calls are real and can cost credits.

## Connect and use

Upload the plugin zip through **Customize → Plugins → Add → Upload plugin**
in Claude. Open its **Connectors** tab, connect Tomi, and complete the server's
OAuth sign-in. No API key or local server is required. On Team/Enterprise,
an Owner may need to add the connector before members connect their accounts.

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
configuration checked on 2026-12-12; https://tomi.tel/privacy is authoritative.

- **AI disclosure — every call.** In its first sentence the agent says it is
  an AI assistant (in English: "Hi, I'm Tomi, an AI assistant."), in the call
  language. This cannot be turned off by the user or by the task text.
- **Recording notice — only some destinations.** On calls to the United
  States, Germany, France, Turkey and the United Arab Emirates the agent also
  says "This call is recorded." at the start, in the call language.
- **Other destinations: no spoken recording notice.** Calls to every other
  destination are still recorded and transcribed, but the agent does not say
  so; there the person hears only the AI disclosure. Before approving a call
  you are asked to confirm that recording it is lawful where the person is;
  that responsibility is yours. If you are unsure, do not place the call.
- **Who can hear and read the call.** The Tomi account that placed the call
  gets the transcript, a link to the audio recording and, while the call is in
  progress, a link to listen live; anyone given those links can open them.
  The person called is not told separately about live listening. Tomi staff
  may review recordings and transcripts for quality, failed calls, support
  requests and abuse. The calling platform (Vapi, on Twilio) and Tomi's
  storage providers process them. Call data is not sold or used for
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

## Local review in Claude Code

From this repository root:

```sh
claude plugin validate .
claude --plugin-dir .
```

In the session, inspect `/mcp`, authenticate Tomi, and invoke
`/tomi:make-call`. Do not approve a real call during a preparation-only test.
This package has no agents, hooks, executables, or bundled backend. Its
remote MCP URL is the same one used by the existing connector.

## Status and support

Version 0.1.1 states in the listing what the person being called is told
(AI disclosure on every call; spoken recording notice only for the listed
destinations) and who can access the recording. Version 0.1.0 was the initial
package. The manifest has passed local Claude Code validation. Upload, OAuth compatibility, and call behavior on
each Claude surface still need end-to-end verification; manifest validation
does not establish them. Calls require approval even during testing.

- Documentation: https://tomi.tel
- Support: https://tomi.tel/support — support@tomi.tel
- Privacy and data handling: https://tomi.tel/privacy

## License

MIT applies only to the plugin files in this repository. The remote Tomi
service, backend software, user data, and service terms are not licensed
under MIT by this package. Using the connector requires a Tomi account and
is governed by the service terms at https://tomi.tel/terms.
