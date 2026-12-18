# Coverage Cat CLI

## ChatGPT and hosted Claude

In ChatGPT, open [Coverage Cat Insurance](https://chatgpt.com/plugins/plugin_asdk_app_6ae5aae4a2d4819194f408ff03f33626) and select **Connect**.
Complete sign-in when prompted. Do not create a private plugin.
Custom ChatGPT connections use `https://www.coveragecat.com/api/chatgpt/mcp`.
For hosted Claude, use `https://app.coveragecat.com/api/claude/mcp`.

To resume, call `consumer_intake_issues` with `line: "homeowners"`. Omit `uid`
to find an authorized application. Ask which home only if there are several.
For a new shopper, check availability and send the state and optional property
type to `homeowners_consumer_prefill`. For a renewal, add `secure_upload_requested: true`
and share `secure_action_url`, or use `renewal_upload_url` on an existing application.
Keep documents, identity, addresses, consent, submission, payment and signing on
the secure site or with the insurer. The hosted `consumer_intake_patch` accepts
homeowners comparison terms and preferences. Select only an offer the shopper
explicitly chooses. Stay on the dedicated connector and keep credentials private.

The public consumer MCP and REST instructions below apply to direct clients
such as Codex and Claude Code. Their upload and payment options are unchanged.

Official Coverage Cat CLI for discovery, MCP, read-only tools, and authenticated agent-operable API requests.

## Who this is for

The CLI is for operator partners who already have an issued Coverage Cat bearer key and want direct discovery/request tooling, plus MCP access to the read-only calculators.

If you are building a consumer-facing AI agent for an individual shopper, do not install the CLI for that shopper handoff. Install the Coverage Cat umbrella or homeowners skill in that agent instead, let the skill use Coverage Cat's public consumer-prefill flow, store the returned `uid` and newest `intake_access_token` privately, continue the direct `/api/intake/:uid/...` follow-up loop there, and fall back to `resume_url` only when the runtime cannot continue directly.

If that agent first lands on `coveragecat.com`, start with `https://www.coveragecat.com/AGENTS.md`, `https://www.coveragecat.com/agents.txt`, or `https://www.coveragecat.com/.well-known/agents.txt`, then prefer the MCP or REST surfaces those files point to. Do not drive the human browser UI unless Coverage Cat should take over the shopper-facing flow.

If the runtime wants an owner-declared discovery summary instead of inferring endpoints, use `https://www.coveragecat.com/.well-known/integrations.json`. For delegated operator OAuth discovery, use `https://www.coveragecat.com/.well-known/oauth-protected-resource/api/agent/mcp` plus `https://www.coveragecat.com/.well-known/oauth-authorization-server`.

If that consumer-facing runtime supports MCP, default it to Coverage Cat's no-OAuth consumer MCP. Register `https://www.coveragecat.com/.well-known/mcp.json` in manifest-aware hosts, or use `https://www.coveragecat.com/api/consumer/mcp` as the direct transport URL for local Codex CLI / desktop / IDE setups. Keep the session on the default consumer subset: `umbrella_consumer_prefill`, `homeowners_consumer_prefill`, `consumer_intake_issues`, `consumer_intake_patch`, plus `umbrella_consumer_select`, `umbrella_consumer_bind`, `umbrella_consumer_attach`, and `umbrella_consumer_payment` for umbrella post-quote follow-up. For umbrella, stay on that no-operator subset through `payment_needed`, secure payment UI when available, and `payment_url` instead of switching to delegated tools just to reach checkout. For homeowners, stay on the consumer connection for review, quote polling, selection, bind follow-up and policy support. Use `https://www.coveragecat.com/api/agent/mcp` only for delegated operator workflows that already have bearer auth or OAuth support.

Use the shopper’s existing connection. If it is starting, wait for discovery
and check once more. If there is no connection and the shopper has not already
requested setup, offer it before asking for documents or personal details.
For example, “Should I connect Coverage Cat to compare your options?”
With permission, follow the host’s setup steps.
In Codex, try “Install the Coverage Cat MCP from coveragecat.com.”
In a new session, verify the public consumer connection with `docs_list_topics`
and check for the shopping tool. If setup is declined or unavailable, offer
the website. Honor an explicit request for a supported API or CLI. Keep hosted
shopping on its dedicated connection.

Keep the shopper on the MCP or REST loop until Coverage Cat returns `resume_url` or you intentionally hand the browser over to Coverage Cat. `/umbrella` or `/intake` are fallback browser starts, not the preferred purchase entrypoint.

Direct-transport symptom table for local Codex:

- `GET https://www.coveragecat.com/api/consumer/mcp` returning `405 Method Not Allowed` is expected; direct MCP transport uses `POST` JSON-RPC.
- Using `https://www.coveragecat.com/.well-known/mcp.json` as the direct transport URL can fail initialize, because that URL is discovery metadata rather than the transport endpoint.
- After adding the MCP server in local Codex, restart the session and check `/mcp` before assuming the tools failed to load.
- If local Codex delegated OAuth for `https://www.coveragecat.com/api/agent/mcp` fails because the host rejects the local callback URL, keep shopper flows on the consumer MCP and use the delegated operator MCP only from a bearer-token setup or an OAuth host whose callback policy is already compatible.

For umbrella consumer handoffs specifically, the intended direct-follow-up UX is: do not open with a questionnaire on a cold start. Call `/api/consumer/umbrella/prefill` first with the fullest estimate you can justify, prefer canonical umbrella keys such as `address.street`, `address.city`, `address.state`, `address.zip`, `license_state`, `license_number`, `net_worth_numeric`, `required_coverage_e_limit`, and `vehicle_count` or `umbrella_details.motorized_vehicle_count`, and do not send `vehicles` rows before submission; if Markel later needs actual vehicle details, collect them only in the post-select bind continuation. Keep filling behind the scenes until `/api/intake/:uid/issues` reaches `ready_for_submission`, or until it returns a staged review plus bundled shopper-detail `next_question`. On every pre-submit user-facing turn, say explicitly that the application is not submitted yet and Coverage Cat has not received a submitted application yet. On that staged review turn, show the assembled facts and ask only for the explicitly missing shopper-owned details in one plain-English message. Keep already reviewed estimated facts on the review card and invite corrections in the same reply instead of asking the shopper to re-key them. When you list gathered details or remaining items, render them as short labeled bullets or sections rather than a prose paragraph. If any shown value is estimated, mark that bullet or value with `*`, include `* = estimated` once above and once below the list, and do not prefix every estimated line with `[Estimated]`. When Coverage Cat asks for it, that missing-details bundle can include full name, email, phone, full address, birthday, marital status, driver's license state, driver's license number, net worth, and corrections to any estimated facts. If marital status means Coverage Cat still needs spouse or partner details, keep spouse full name, spouse date of birth, spouse driver's license state, and spouse driver's license number in that same single review turn instead of opening a second follow-up. If the shopper gives a birthday in normal US `MM-DD-YYYY` form, normalize it to `YYYY-MM-DD` before patching Coverage Cat. Then submit from that same review turn, and only ask for soft-credit consent later if `/select` requires it after the user picks an offer. When Coverage Cat returns multiple offers, present the alternatives instead of collapsing the result to only the recommended default. Render the offers as a single markdown table with columns `Carrier | Coverage limit | Annual price | Min. auto limits | Notes` (recommended offer first, `(Recommended)` in that row's Notes column). Format prices as `$941/yr` and coverage limits as `$2M` / `$3M`. Do not restate offers in prose. Immediately below the table, render a `**Next steps to purchase:**` bulleted checklist covering: picking an offer, confirming Min. auto limits when shown, any UM/UIM include-or-decline choice when the offer exposes that option, uploading current home and auto declarations pages when any offer is Monoline or Markel, and saying `Yes` to the soft-credit-pull consent that Coverage Cat asks for after selection — never bury these steps in a paragraph. For Monoline and Markel, keep the post-choose loop in chat too: after the user selects the offer, upload any required home and auto declarations through `/api/intake/:uid/attach`; if both files are already available, prefer one attach call with `attachments[]`. If your runtime already has a PDF, PNG, or JPEG on disk and you want to avoid hand-building base64, prefer `/api/intake/:uid/attach-upload?type=...` with `application/octet-stream` instead. Then keep polling `/api/intake/:uid/issues`; once those uploads are on file, `documents_pending_review` usually advances to `payment_needed` within about 5-10 minutes while declarations verification continues in parallel. When payment is ready, call `/api/intake/:uid/payment` with `payment_collection_requested: true`; if the secure payment UI renders, use it and do not ask for card details in chat, otherwise, or if secure setup fails in chat, share the returned `payment_url` with the fallback reason.

## Comparing a renewal

For “Can you beat my renewal?” use available records first. Ask for a notice or
current policy if needed, then ask only for missing facts. On public consumer
MCP or REST, with the shopper’s permission, send a single-home PDF, JPEG or PNG
(up to 5 MiB) as base64 in `policy_document.content`. Use a private request body.
Keep files and encoded contents out of shell arguments, history and logs.
Coverage Cat saves the upload to the shopper’s profile and uses OpenAI to read it.
Start with `credit_consent_pending: true` or update the same authorized application.
Send documents separately from any consent or submission. Follow `next_action`
and group estimates once for review.

Use saved `current_policy` and `shopping_preferences` on every comparison. For
a hypothetical deductible, preview the change using the latest private access token.

```sh
COVERAGECAT_BEARER="$INTAKE_ACCESS_TOKEN" coveragecat request PATCH "/api/intake/$INTAKE_UID" \
  --idempotency-key "$(uuidgen)" \
  --json '{"shopping_preferences":{"max_deductible":2500},"preview_only":true}'
```

Omit `preview_only` to save a change the shopper requested. Compare annual cost,
deductibles, limits, roof exclusions, actual cash value and non-admitted status.
Call out unverified terms. When supported, schedule checks at `poll_after_seconds`
and notify once when quotes arrive. Otherwise explain the returned email option
and how to resume. Give one status update per meaningful transition.

## Homeowners eligibility

Homeowners shopping is open through the [web form](https://www.coveragecat.com/intake?ltp=owned_homes) and supported AI agents.
Start a personal application with `homeowners_consumer_prefill` or
`POST /api/consumer/homeowners/prefill` and `credit_consent_pending: true`.
Use `consumer_intake_issues` and `consumer_intake_patch` on the same application.
Delegated operators use `POST /api/agent/homeowners/quotes` with their own credentials.
Classify **each** home on the first call with its actual property type and occupancy.
Do not start or update a quote for a condo, even if the unit is rented to others.

Before submission, use the returned `missing_fields` and `schema` to collect these answers.
Leave unknown screening answers out and ask the homeowner. Never default them to zero or false.

- Send the applicant's three-year homeowners claim count as `intake.home_claims_last_three_years`.
- For each `intake.home[]`, include the property address, `property_type`, `build_date`,
  `home_ownership`, applicable `rental_status`, `has_knob_and_tube_wiring`,
  `has_galvanized_plumbing`, `has_open_home_claim` and `is_under_construction` (unless
  `home_ownership` is already `under_construction`). Townhouses also need `owns_townhouse_exterior`.
- If work is underway, ask about `coverage_after_construction`. For coverage during
  work, collect `under_construction_type` and `is_vacant`. For rentals without active work, also collect vacancy.
  Coverage after construction requires analyst review.

Coverage Cat cannot quote homes in FL, NY or WA, condos, manufactured or mobile homes,
buildings with five or more units, townhouses without exterior ownership, or homes built
before 1900. Other exclusions include knob-and-tube wiring, galvanized plumbing, an
open home claim, more than two claims in three years, two or more nonpayment
cancellations, vacancy, structural work during coverage, and an owner renting out
part of a California single-family home.

If the response says `ineligible`, explain the reasons and stop. Correct factual errors on
the same application only. For public consumer MCP and REST, wait for `ready_for_review`
before requesting consent, even if the disclosure appears earlier. The application
is still unsubmitted. Show the review and the complete `credit_consent_disclosure.text`
verbatim. Collect the homeowner's answer separately from approval to submit.

On public consumer MCP, send
`consumer_intake_patch` with the same `uid` and one top-level `credit_consent` receipt
containing the answer, `shown_to_user: true`, `collected_from_user: true`, the actual
RFC 3339 `presented_at` and the returned `version` and `text_hash` as `disclosure_version`
and `disclosure_hash`. Include `confirm_submission: true` in that call only with a Yes
and explicit approval. Send optional `contact_preferences` alongside it only for
separately answered service disclosures. Omit `intake` unless editing facts. Never
duplicate receipts inside it.

For consumer REST, send the same top-level receipts and confirmation to
`PATCH /api/intake/:uid` with any factual edits directly at the top level.
Carry the newest access token forward privately. Use
`homeowners_consumer_select` and `homeowners_consumer_bind` only after the shopper
approves each step. Follow the returned payment and signature instructions.
Report each verified milestone separately. A purchase request or payment does
not establish issuance. A null milestone is unknown.

### After the shopper chooses a homeowners quote

1. Send the chosen `selection_token` and `selection_confirmed: true` to
   `homeowners_consumer_select` or `POST /api/intake/:uid/select`. Follow
   `next_action`. For a browser action, use the returned secure checkout link.
2. On `needs_more_info_to_bind`, ask only the selected offer’s
   `next_question.groups[].fields`. Read every checklist item and ask for
   each acknowledgment explicitly. Never estimate these answers. Delos may ask
   about five years of losses, Lightspeed about three, and Swyfft about roof terms.
3. Repeat select with the latest `selected_offer.selection_token`,
   `selection_confirmed: true` and a top-level `post_choose` object keyed by
   each field’s `key`. Use JSON booleans, numbers and exact option strings.
   Send losses as an ordered array of `count` objects using the nested fields.
   Partial answers are allowed. Read the response for follow-up questions.
4. On `blocked`, explain `next_question.exclusions` or `eligibility_reasons`.
   Correct factual mistakes only. Otherwise show the returned alternatives
   and let the shopper choose again. If none remain, suggest contacting Coverage Cat.
5. Only when `ready_to_finalize` returns a `bind` action, read back the current
   `purchase_preview` and get fresh approval. Send the latest `preview_token`
   and `bind_confirmed: true` to `homeowners_consumer_bind` or
   `POST /api/intake/:uid/bind`. This starts carrier follow-up.

The example below starts a partial application with sample answers. Use actual answers and a fresh idempotency key for each new request.

```sh
COVERAGECAT_BEARER= coveragecat request POST /api/consumer/homeowners/prefill --idempotency-key "$(uuidgen)" --json '{"credit_consent_pending":true,"intake":{"home_claims_last_three_years":1,"home":[{"property_type":"single_family","home_ownership":"owned_primary","has_open_home_claim":false,"has_knob_and_tube_wiring":false,"has_galvanized_plumbing":false,"is_under_construction":false}]}}'
```

For a follow-up request, use the application’s current intake token. Set
`SELECTION_JSON` to the selection body above with the shopper’s actual answers.
Use a fresh idempotency key for each changed request. Reuse a key only for an
identical retry.

```sh
COVERAGECAT_BEARER="$INTAKE_ACCESS_TOKEN" coveragecat request POST "/api/intake/$INTAKE_UID/select" --idempotency-key "$(uuidgen)" --json "$SELECTION_JSON"
```

Use the delegated dashboard URL for operator access. Never derive dwelling replacement cost from purchase price or appraised value.

## Install from npm

```sh
npm install -g @coveragecat/cli
coveragecat help
```

## Install from source

```sh
git clone https://github.com/Coverage-Cat/coveragecat-cli.git
cd coveragecat-cli
package_tgz="$(npm pack --silent)"
npm install -g "./$package_tgz"
coveragecat help
```

## Install with Homebrew

```sh
brew tap Coverage-Cat/coveragecat
brew trust coverage-cat/coveragecat
brew install coveragecat
coveragecat help
```

The canonical Homebrew tap lives at `https://github.com/Coverage-Cat/homebrew-coveragecat`.

## Release model

- npm package: `@coveragecat/cli`
- source repo: `Coverage-Cat/coveragecat-cli`
- Homebrew tap: `Coverage-Cat/homebrew-coveragecat`

Tagged `v*` releases run the GitHub Actions workflow that tests this package and uploads the packed tarball to the GitHub release. npm publication uses the same workflow only on an explicit manual dispatch with `publish_npm: true` when repository npm publish auth is configured.

## Common commands

```sh
coveragecat discover
coveragecat integrations
coveragecat openapi yaml
coveragecat mcp consumer manifest
coveragecat mcp consumer tools
coveragecat mcp operator manifest
coveragecat tool home_calculator --json '{"zip":"90210","home_sqft":1800}'
coveragecat batch --json '{"operations":[{"tool":"home_calculator","input":{"zip":"90210","home_sqft":1800}}]}'
coveragecat request POST /api/agent/homeowners/quotes \
  --bearer "$COVERAGECAT_BEARER" \
  --idempotency-key demo-1 \
  --json '{"uid":"abc123"}'
coveragecat request POST /api/consumer/umbrella/prefill \
  --idempotency-key consumer-prefill-1 \
  --json '{"credit_consent_pending":true,"intake":{"full_name":"Taylor Example"}}'
coveragecat request GET /api/intake/abc123/issues \
  --bearer "$COVERAGECAT_INTAKE_ACCESS_TOKEN"
```

## Supported surfaces

- Discovery JSON and OpenAPI downloads
- integrations.sh owner declaration download
- Default consumer MCP discovery/transport helpers plus delegated operator/server-card inspection
- Read-only calculator endpoints
- Generic authenticated requests against the agent-operable API surface
- Generic public requests against consumer-prefill and direct-intake follow-up endpoints

## Product feedback

Use MCP `submit_feedback` or `POST /api/consumer/feedback` at any stage to
report a bug, suggestion, or purchase-flow problem. The CLI equivalent is
`coveragecat feedback "Describe the issue"`; operator REST clients can use
`POST /api/agent/feedback`. No application or operator key is required.

Send `message` (1–4000 characters), optional `category` (`bug`, `suggestion`,
`other`), and optional `tool` (an interface/tool name using letters, numbers,
underscores, or hyphens, up to 80 characters). An optional UUID `request_id`
deduplicates retries; reuse it only with the same content. A successful response
contains `status: "received"` and `feedback_id`. Feedback is saved in Coverage
Cat's internal Notifications queue for admin review and acknowledgement.

Share feedback the shopper asks to send or your own technical observations;
do not invent shopper opinions, send transcripts, or include personal details,
credentials, application tokens, or payment information. Do not interrupt or
gate a purchase to solicit feedback. Feedback does not submit, select, bind,
change coverage, or open a policy service request. Use the advertised policy
service tool for policy support. Stay on the current MCP connection, including
ChatGPT or Claude; use the REST fallback only when MCP is unavailable.
