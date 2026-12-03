# Terry Tool Guide

## Read tools

- `terry_portfolio`: discover current intents and formed trips.
- `terry_trip_context`: primary compact packet for trip reasoning. It includes
  truthful total/truncation counts for attention and trip work plus a summary of
  Room composition. Use `terry_trip_app` when the complete typed Room manifest
  is relevant; the compact packet never implies that omitted rows were deleted.
- `terry_private_documents`: owner-bound search over human-accepted private reservation records. Raw source bytes are never returned. Keep `include_sensitive` false unless the owner explicitly asks for an exact confirmation code or provider-specific detail.
- `terry_evidence_search`: bounded search over normalized stored evidence; no live call.
- `terry_map_itinerary`: structured stops, route legs, burden, and route evidence.
- `terry_monitoring`: active monitors, scheduler state, and changes awaiting review; no scheduler run.
- `terry_action_audit`: proposals, approvals, executions, reconciliation, and receipts; no decision or execution.
- `terry_provider_readiness`: local credential/access preflight only; never evidence that a search ran.
- `terry_trip_app`: current shared Trip App manifest and bounded immutable revision history.
- `terry_open_room`: open the UI extension in a supporting host. `{}` opens a
  minimal authorized trip chooser. For a trip, pass `trip_id`, optionally an
  active `page_id` and up to four distinct current stay `option_ids`. It returns
  shared presentation and normalized material only, with no private journal,
  conversation, inbox source bytes, or credential data.

### Attached Room context

The extension can attach `terry_room` references to the host conversation:
`trip_id`, `page_id`, `revision_id`, and `option_ids`. The traveler can remove
this attachment. Re-read canonical context and evidence before using it; ids
can become stale between turns. Checkbox selection and "Compare selected stays"
authorize discussion, not a trip decision or external action. Save sourced
advice with `terry_replace_working_recommendation`; prepare/apply only an
explicitly requested presentation change, then call `terry_open_room` again to
show current state. Human decision review and private material remain on the
authenticated website. Hosts without UI can still use the tool's structured
result and returned `workbench_url`.

## Bounded external read

### `terry_search_flights`

This is the only MCP tool that contacts a travel provider. Use it only after
`terry_trip_context` for a direct flight-search or comparison request, only in a
Codex session bound to the current Terry user, and only after
`terry_provider_readiness` confirms Duffel test access.

Inputs are limited to one or two airport/date slices, allowlisted passenger types
(`adult`, `child`, `infant_without_seat`), cabin class, zero to two connections,
and one to ten returned observations. Passenger ages, names, contact details,
loyalty data, identity documents, private fares, payment data, provider names,
URLs, tokens, and raw payloads are not accepted.

The tool creates exactly one Duffel test-mode Offer Request, persists bounded
normalized evidence, and returns an explicit synthetic/non-bookable label. It
does not hold, reprice, order, pay, ticket, change, cancel, message, or monitor.
Name Duffel, test mode, observation time, expiry, returned-offer coverage, and
limitations when using its result. Use `terry_evidence_search` after restart
instead of repeating the request.

## Write tools

### Private trip cost recap

Read `terry_trip_costs` before cost closeout. `terry_record_trip_cost` captures a
single private cost, correction, recoverable removal, restoration, or explicit
conversion assumption. Reuse the same request key after an uncertain response;
use the current recap revision, and reload on conflict. User memories are
reported, ranges and ballparks are estimates, and missing amounts remain unknown.
Category/whole-trip totals are the full net scope; partial subtotals are items.
Link replacements, included fees and cancellation credits rather than summing
them as new spending. Negative invoice credits are not evidence of cash returned.
Documented amounts require matching human-accepted sources; these tools cannot
accept documents. They never share amounts or perform a payment. Private cost
use taints the session, so do not author shared content from the same turn.

The hosted read → write → reply flow needs a finite model budget of at least
three calls. This does not enable model calls or change an operator's budget.

### Trip App tools

Use `terry_prepare_trip_app_patch` to preview one or more of these exact operations:

- `{"op":"reorder_section","page_id":"...","section_id":"...","position":0}`
- `{"op":"set_section_visibility","page_id":"...","section_id":"...","visible":false}`
- `{"op":"set_section_placement","page_id":"...","section_id":"...","placement":{"region":"support","size":"wide","priority":50,"collapsible":true}}`
- `{"op":"move_section","from_page_id":"...","to_page_id":"...","section_id":"...","position":0,"placement":{"region":"support","size":"wide","priority":50,"collapsible":true}}`
- `{"op":"add_section","page_id":"...","section":{...registered section...},"position":0}`
- `{"op":"remove_section","page_id":"...","section_id":"..."}`
- `{"op":"update_section_props","page_id":"...","section_id":"...","props":{...complete replacement props...}}`
- `{"op":"rename_page","page_id":"...","title":"..."}`
- `{"op":"add_page","page":{...schema-v3 bookmark view...},"position":0}`
- `{"op":"set_page_parent","page_id":"...","parent_page_id":"..."}`
- `{"op":"set_page_layout","page_id":"...","layout":"linear"}`
- `{"op":"set_bookmark_state","page_id":"...","state":"pinned"}`
- `{"op":"archive_page","page_id":"..."}`
- `{"op":"restore_page","page_id":"...","position":0,"state":"living"}`
- `{"op":"set_home_page","page_id":"..."}`
- `{"op":"set_density","density":"compact"}`
- `{"op":"add_shared_note","text":"..."}`
- `{"op":"remove_shared_note","note_id":"..."}`

Authored shared page blocks (plain content, no trip data refs):

- `PageText` props: `{"text":"...","style":"heading"|"paragraph"}` (text 1–2000 chars)
- `PageList` props: `{"items":["..."],"ordered":false}` (1–20 items, each 1–200 chars)
- `PageCallout` props: `{"text":"...","tone":"note"|"important"}` (text 1–1000 chars)
- `PageDivider` props: `{}`

Shared place canvas (sourced presentation, no trip data refs):

- `PlaceCollection` props may include `title`, `source_label`, `source_url`,
  `source_checked_at` (`YYYY-MM-DD`), and `terry_summary`; `places` is required.
- `places` contains 0–40 complete place snapshots. Each snapshot must contain
  exactly `id`, `name`, `category`, `status`, `cluster`, `lat`, `lon`,
  `google_maps_url`, `why_it_may_fit`, `family_fit`, and `visit_length`.
- `id` is a stable lowercase slug. Coordinates must be finite and in range.
  `google_maps_url` must be an HTTPS Google Maps URL.
- `category` is one of `region`, `town`, `lake`, `viewpoint`, `attraction`,
  `theme_park`, `wildlife_park`, `alpine_coaster`, `palace`, `hotel`, or
  `other`.
- `status` is one of `idea`, `shortlisted`, `in_plan`, `visited`, or `passed`.
  Imported places begin as `idea`; a presentation status never creates a trip
  decision, itinerary stop, commitment, booking, or external action.

Use one complete `add_page` or `add_section` value when creating a canvas. Use
`update_section_props` with the entire replacement props object when refreshing
it; never send a partial place or a partial props merge.

Prefer one atomic `add_page` that already contains the initial authored sections.
`update_section_props` replaces the complete props object for one existing section;
it does not merge, change the component kind, or accept unknown properties.

Example — create a shared hotel questions page in one prepare:

```json
{
  "op": "add_page",
  "position": 0,
  "page": {
    "id": "questions-for-the-hotel",
    "title": "Questions for the Hotel",
    "icon": "users",
    "role": "bookmark",
    "parent_id": null,
    "layout": "linear",
    "bookmark": {
      "state": "living",
      "origin": "user_created",
      "reason": "Shared hotel questions the traveler asked Terry to draft.",
      "created_revision_id": null
    },
    "sections": [
      {
        "id": "hotel-note",
        "component_kind": "PageCallout",
        "data_refs": [],
        "props": {"text": "Ask before we confirm the stay.", "tone": "note"},
        "visible": true,
        "placement": {"region": "support", "size": "wide", "priority": 10, "collapsible": false}
      },
      {
        "id": "hotel-questions",
        "component_kind": "PageList",
        "data_refs": [],
        "props": {
          "ordered": true,
          "items": [
            "Are adjacent rooms available for our family?",
            "What is the latest check-in time?",
            "Is parking included?",
            "Is breakfast included for children?"
          ]
        },
        "visible": true,
        "placement": {"region": "support", "size": "wide", "priority": 20, "collapsible": false}
      }
    ]
  }
}
```

Authored blocks are shared with the whole trip. On Codex-hosted Terry, only put
text the traveler explicitly supplied for sharing in the current request, or
shared/public material, into `Page*` props. Do not copy private inbox values,
confirmation codes, or owner-only notes into a shared block. Authored prose is
presentation, not a confirmed hotel fact.

Use the current revision id as `base_revision_id` when one exists. `terry_apply_trip_app_patch` atomically applies a prepared patch only while that base remains current. `terry_undo_trip_app` restores the previous manifest as another immutable revision.

These tools change shared presentation and notes only. New sections must use the
registered component contract and allowlisted data references; they can never
add scripts, arbitrary component code, trip facts, commitments, approvals,
provider calls, or external actions. A direct user command to change
presentation can be prepared and applied in one turn; a hypothetical
exploration remains preview-only. Room changes happen inside Terry's ordinary
conversation rather than a separate reshape mode.

### Trip framework and stay campaigns

- `terry_research`: list campaigns or inspect one current revision, scope, exact
  coverage and comparison; page queries with `offset`/`limit`, alternatives with
  `candidate_offset`. Use `include_comparison=false` for large receipt pages. Optional
  `host_tools` is a truthful subset of `public_search`, `browser`, `connectors`.
- `terry_plan_research`: `action=preview` is read-only. Start takes `scope`, a
  stable `request_key`, and a finite `task_budget` (research attempts, not money).
  Revise/cancel take `campaign_id` and `expected_revision`. Revision reuses only
  exact compatible fresh quotes and retains the lifetime spent budget.
- Scope: origin/currency, candidate gateways with drive estimate and basis,
  outbound/return dates, offset-aware anchor start/end, party, connection policy,
  cabin, seats/luggage/border needs and public `source_scope`. Optional night and
  gateway-drive maxima are unbounded when omitted, within the supplied finite
  dates and gateways. Use `assumptions` for defaults, never fabricate drive times.
- `terry_collect_research action=claim`: current revision, up to six tasks,
  actual `host_tools`. Use the returned exact query in every captured source
  observation. Complete each `query_id`/`claim_id` with outcome, observation IDs
  and limitations. `no_result` needs an actually consulted public URL; absence
  from a source is not market-wide unavailability. Use `blocked` if access fails.
  Explicit `retry_query_ids` may reopen blocked/no-result tasks from a stronger
  host, consuming the same budget. Exact receipt replay is safe after interruption.
- Flight normalized fields: origin, destination, offset-aware depart_at/arrive_at,
  cabin, adults, children, stops. Price basis is `party_one_way`.
- Vehicle: pickup_airport, return_airport, exact pickup_at/return_at, seats,
  luggage_pieces, pickup_available, one_way_allowed, cross_border_allowed.
  Unknown terms are null; price basis `rental_total`, same currency as scope.
- `terry_reconcile_research`: validate current evidence and expose useful next
  vehicle queries, excluded combinations, a small frontier and provisional
  alternatives. After collecting those vehicles, reconcile again. Incomplete
  money never counts as zero. One-way fare sums are not a ticketed return quote.
- Persist advice with `terry_replace_working_recommendation`, using the returned
  decision_key, option_ids, support_refs and validity. Give a switch condition;
  do not record a traveler decision. Changed evidence needs reconciliation;
  scope corrections retire affected advice, preserving decisions and commitments.
- Shared UI component `TripResearch`, data ref `trip.research_campaigns`, props
  `{}`. It shows bounded research estimates and gaps; retrieve detailed evidence
  through the research tool. Presentation changes use normal prepare/apply.

For stays, `scope.kind=stay` selects the second domain:

- `currency`, `adults`, `children_ages` valid at every check-in (use separate
  scopes when birthdays change ages); up to six `{id,label}` areas.
- Up to six patterns `{id,label,segments,travel_minutes,travel_basis}`. Each has
  one to three contiguous `{area_id,check_in,check_out}` segments. Null travel
  minutes remains unknown; its basis explains any estimate.
- Up to three allocations `{id,label,rooms:[{adults,children_ages}]}`. Each must
  account for the complete party; use the canonical room order returned by plan.
- `no_sofa_beds`, `connecting_rooms_required`, offset-aware
  `free_cancellation_until`, `required_features` (pool, kitchen, parking,
  step_free_access, air_conditioning), assumptions and experience_priorities.
- Reconciliation prepares at most twelve further exact-offer tasks per batch.
  Follow the claim's `observation_contract`; discovery cannot carry a price.
  An offer's `price.basis=party_stay_quoted` covers all people/rooms/nights of
  that segment. Excluded mandatory charges are added once, deposits separate.
- Preserve per-room product_id/room_label/rate_label, quoted legal occupancy,
  regular beds, confirmed non-sofa extra beds and age-eligible cots. Child-rate
  limits and existing-bed capacity are not full legal capacity with extras.
  Unknown product identity, sleeping fit, availability or charges remain gaps.
- Use candidate `booking_brief` for handoff. It retains observation IDs and
  source links; recheck dated offers before booking elsewhere. No booking tool
  or hosted hotel collector is added by this campaign.

### `terry_record_research_observation`

Use only after accessing the cited public source in the current task. Require:

- exact public URL and named provider;
- exact query and narrow coverage statement;
- normalized decision-relevant facts;
- limitations and missing terms;
- low or medium confidence;
- freshness appropriate to the fact.

Do not use for unsourced model knowledge, prohibited scraping, private account data, inferred prices, or synthetic no-result claims. It is always stored as `codex_research` and `research_only`.

### `terry_update_trip_planning_context`

Use only for an explicit user correction. Allowed text fields are `focus_narrative`, `why_now`, and `attention_cadence`. Allowed context dimensions are destination certainty, date certainty, option breadth, commitment level, urgency, and disruption pressure, each from 0 to 1.

Do not use merely because Terry's recommendation changed after new evidence; update evidence and let the core reasoning path recompile state.

### `terry_correct_trip_fact`

Use only when the client explicitly replaces one stored trip fact or hard constraint. Pass the exact active `fact_id` from `terry_trip_context`, the complete replacement statement, and the client's reason. Terry atomically supersedes the old assertion, preserves it as history, and creates one active replacement of the same fact kind.

Do not use this tool to turn research into a client-stated fact, to change a preference, or to revise Terry's own recommendation. It does not record a decision, commitment, permission, or external action.

### `terry_prepare_action`

Use for an exact mock-backed `calendar.create_event` or `message.send` proposal. Payloads are validated by Terry's action engine and may not contain secrets. The result must say that no external action occurred and that an identifiable human must review the exact proposal.

### `terry_replace_working_recommendation`

Update Terry's own sourced advice for one declared `decision_key` (a lowercase slug, not a UI page). Requires 1-50 support references that resolve to visible trip evidence; stale time-sensitive support downgrades confidence and adds a caveat rather than being presented as current. This is advice only: it never accepts the advice, makes a decision, or creates a commitment.

### `terry_manage_trip_work_item`

Create, start, resolve, or dismiss a bounded unknown, next move, risk, or waiting item. A work item cannot be resolved without a real observable `resolution_ref` (a fact, observation, preference, decision, source run, action receipt, or explicit user response), and it is never a substitute for a source job or action execution. Use it to track promised work instead of narrating it in prose.

### `terry_start_trip`

Open a trip workspace from a title and summary the traveler just stated. Use this when they describe a new trip and want it saved. It does not book, pay, or create a commitment. A host-turn note is not a substitute.

### `terry_record_host_turn`

Record the traveler's ask from this host thread, plus an optional short reply
summary. Terry labels the channel and trip. The text is a transcript mirror,
not a fact, preference, or lesson.

Optional quality labels are bounded semantic refs, not prose. Use
`question_refs` only for questions explicitly present in the ask,
`answered_question_refs` only when the recorded reply directly answers them,
and `reused_question_refs` only when a later reply carries a previously
answered question forward without asking it again. Use
`unfamiliar_place_refs` only when the traveler explicitly identifies a place
as unfamiliar, and `explained_place_refs` only when the recorded reply actually
explains it. Reuse the same non-secret lowercase slug for the same concept.
Never infer familiarity or put a place name, private value, or traveler profile
claim into a ref. New Trip Room and Telegram hosted turns persist the same
optional refs when the model emits them; older unlabeled turns stay
`not_observable`.

### `terry_review_interactions`

Read labeled host and MCP interactions and return isolated Terry-quality
findings (missed context, repeated questions, host gaps). They cannot become
preferences or change tools, prompts, or policy.

### `terry_refresh_trip_identity`

Replace a provisional or imported (`legacy_working`) trip identity with one derived from the trip's essence and sourced evidence. It cannot overwrite a `user_locked` identity, cannot name a trip after a gateway airport alone, and is reversible. Changing a Trip App page or title is presentation and never calls this tool.

No Terry MCP tool can approve, execute, reconcile, run a scheduler, perform SQL,
or access arbitrary files. The sole provider-call exception is the bounded
`terry_search_flights` Duffel test-mode external read above; it is not available
to the standalone model and is not a live-market or booking path. Do not attempt
to route around these boundaries with another generic tool.

## Error handling

- Unknown trip: call `terry_portfolio` and resolve the intended trip.
- Stale evidence: explain the limitation and refresh through a legitimate source when needed.
- Provider not ready: report the missing access class without asking for secret values in chat.
- Rejected correction: preserve the user's meaning and explain whether the target is a visible Mind field or an active stored trip fact; never silently redirect it into another state type.
- Rejected proposal: show the invalid field or missing trip permission; do not weaken validation.

Very large comparison pages may omit the full scope explicitly. Retrieve it
with include_comparison=false and include_queries=false; this read does not
change the campaign or trigger collection.
