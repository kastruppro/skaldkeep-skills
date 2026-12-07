# Skaldkeep built-in MCP tools

The Skaldkeep skills drive these tools - they never re-implement them. They are served by
Skaldkeep's built-in MCP, mounted at `<SKALDKEEP_BASE_URL>/mcp` and authenticated with a
bearer personal access token (`Authorization: Bearer skp_...`). Every tool goes through the
same service layer as the REST API, so writes get identical link-graph maintenance,
revision history, and visibility enforcement.

A token acts **as its user**: own-scope rules (personal documents, own-PC editing) apply
exactly as they do in the web app. Denied calls name the missing capability. A token can be
scoped to one campaign or left unscoped (all campaigns); an out-of-scope `campaign_slug`
resolves as not-found.

> The tool names were checked on 2026-12-01 against Skaldkeep's `feature/mcp-reschedule-polls`
> branch (53 tools). Use the connected server's instructions and tool descriptions as authoritative.
> Discover the available tools on that server first, especially on older instances.

## Start here

| Tool | Kind | Purpose |
|------|------|---------|
| `get_my_access(campaign_slug)` | read | Role, capability flags, whether DM content is in scope (`sees_dm_content`), and the campaign `ruleset` (`dnd5e-2014`/`dnd5e-2024`/null). **Call first.** |
| `get_type_schema(type)` | read | Frontmatter facet keys and value conventions for a document type. Call before the first write of a type. |
| `list_campaigns()` | read | Campaigns this token can access, with role, capabilities and `ruleset`. The `ref` field is the `owner/slug` to pass as `campaign_slug`. |

## Reading

| Tool | Kind | Purpose |
|------|------|---------|
| `list_documents(campaign_slug, type=None)` | read | Document summaries, optionally filtered by type. Includes schema-driven `facets` and rich-card `card_fields` without sending complete frontmatter. Locations, NPCs, quests, loot and factions carry `location_path` (root first; for a location its ancestors, otherwise the path down to its `location`); hidden levels are left out for tokens that cannot see them. |
| `get_npc_overview(campaign_slug)` | read | Visibility-safe NPC activity: appearance and incoming-link counts, whether each NPC appeared in the five latest visible sessions, last visible session (`last_session_slug`/`last_session_title`, plus `last_session_order` = its position among the visible sessions, for sorting), and a conservative `suggested_one_off` signal. |
| `get_document(campaign_slug, slug, draft=False)` | read | Full document: frontmatter, body, `current_revision_id` (needed for updates), and `dm_notes` only when the token holds `access_dm_notes` (the DM's alone; a co-DM scribe reads hidden documents but never the `dm_notes` field). `draft=True` reads the pending staged content (needs `write_player_content`) and adds `has_pending_draft`, `draft_revision_id` (null when there is no draft), `base_revision_id` and `stale` (the live page moved on since the draft was made); on a published page without a draft it errors with "document has no pending draft". |
| `get_loot_history(campaign_slug, slug)` | read | Revision-derived public inventory changes for one loot document, newest first. Covers custody, ownership, storage, container, attunement, quantity/charges, related quest and status; never returns bodies, `dm_notes`, arbitrary frontmatter or authors. Pending drafts are visible only with `write_dm_content`. |
| `search_documents(campaign_slug, query, type=None, visibility=None, facets=None, limit=10)` | read | Hybrid **semantic + keyword** match when the instance has an embedding provider; keyword-only otherwise. `visibility` only ever narrows what the token may already see; `facets` are exact-match frontmatter key/value pairs and **require `type`**. Each hit carries a `match` kind (`semantic`/`keyword`). Limit capped at 50. |
| `list_recaps(campaign_slug, session_slug=None)` | read | Session recaps (song lyrics / narration scripts), each with its `audio_media_id` and own `cover` filename (null = the session page's picture is used). |
| `get_play_schedule(campaign_slug, until_weeks=8)` | read | Upcoming play days and attendance for 1-26 weeks from today, plus summaries of all open reschedule polls. See [Play schedule and reschedule polls](#play-schedule-and-reschedule-polls). |
| `get_reschedule_poll(campaign_slug, poll_id)` | read | One reschedule poll by UUID, with candidate dates, answers and the best full-session time for each candidate. Same access rules as the play schedule. |
| `list_companion_templates(campaign_slug, ruleset=None)` | read | Standard SRD 5.1 / 5.2.1 companion templates (CC-BY-4.0) that `add_companion` can copy. `ruleset` (`dnd5e-2014`/`dnd5e-2024`) defaults to the campaign's; with neither set both editions come back, each marked. Returns `{ruleset, attribution, templates}`; each template has `key`, `ruleset`, `name`, `kind`, `source`, `summary`, `statblock`, `body`. |
| `list_media(campaign_slug, kind=None, q=None, limit=50, offset=0)` | read | Media the token may see (`kind` = `image`/`audio`/`video`/`pdf`, `q` = filename substring; limit max 200). Needs upload permission. Returns `items` (id, filename, mime, size, created_at, `download_url`), `total`, `next_offset`. |
| `get_media(campaign_slug, media_id=None, filename=None)` | read | One file's metadata plus a signed `download_url` valid 10 minutes - fetch it with plain `curl -o`, no token needed. A `filename` resolves exactly like a `![[name]]` embed. Images up to 1 MB also come back inline so you can look at them. |
| `get_link_graph(campaign_slug, slug)` | read | Outgoing + incoming `[[wiki-links]]`; unresolved outgoing targets are "wanted pages". |
| `get_timeline(campaign_slug)` | read | Sessions in chronological order (by frontmatter `session` number, then date). Each event carries `slug`/`title`/`session_number`/`date`/`status` and `entity_counts` - how many resolved, visible entities it introduced, per document type. |
| `diff_since(campaign_slug, snapshot_name)` | read | Documents added/changed/removed since a named snapshot. |
| `list_staging(campaign_slug)` | read | Documents staged for review (not yet published), grouped by batch (commit). Requires `write_player_content` (the DM or a scribe); without `read_dm_content` hidden (`dm_only`) staged documents are omitted. Use it to report what is waiting for a human to publish, or to confirm a batch label before `publish_staging_batch`. |
| `list_snapshots(campaign_slug)` | read | Campaign snapshots (`name`, `created_at`), newest first. Use before creating a baseline and as the source for `diff_since`. |

## Play schedule and reschedule polls

Both reads require an attending campaign member (`dm`, `scribe` or `player`) and a PAT that
covers the campaign. Viewers, non-members and out-of-scope campaigns get not found.

### Schedule

`get_play_schedule(campaign_slug, until_weeks=8)` reads 1-26 weeks from today. The rhythm is
in `schedule` (null if unset). In `days`, `date` is the original rhythm date. A day is
`planned`, `cancelled` or `moved` (`moved_from` is the original date). The day's `starts_at`,
`ends_at` and `duration_minutes` give its effective session window and length. A moved day uses
its custom length when set. In a REST override, `duration_minutes: null` inherits the rhythm
length. Use the returned timestamps for summaries, including the end date when the session
ends after midnight. Moves and RSVPs are handled on the web app's **Play schedule**
(**Spilleplan**) page.

Member statuses are `table`, `online` or `away`, sourced from `default`, `absence` or
`response`. The `at_risk` flag is visible to all attending members. `risk_reason` (`dm_away`
or `too_few`) and `able_players` require `manage_settings`. Schedule absence notes are visible
only to DM-content readers and the absent member.

- `days[].poll_id` is the UUID of an open poll keyed by `days[].date`, or null.
- `days[].statuses[].derived_from_poll_id` is the UUID of the confirmed poll that produced
  that attendance status, or null.
- `open_polls` includes open polls outside the requested window. Each entry has `id`,
  `original_date`, `effective_date`, `source_status` (the day's status), and `candidates`
  with `id` and `local_date`. `answered` counts required members who answered every active
  candidate, `required` counts all required members, and `my_missing` counts active
  candidates the token's user has yet to answer.

### Poll detail

Pass the poll UUID from `days[].poll_id` or `open_polls[].id` to
`get_reschedule_poll(campaign_slug, poll_id)`. Retained closed and confirmed polls are
also readable by ID. An expired open poll reads as `status: closed` with `close_reason: expired`.

- The poll returns `id`, `original_date`, `effective_date`, `effective_start`, `status`
  (`open`, `closed` or `confirmed`), `close_reason`, `created_by`, `optional_user_ids`,
  `required_user_ids`, `duration_minutes` and `timezone`.
- `members` gives `user_id`, `display_name` and `role`. `absences` gives `user_id`,
  `start_date`, `end_date` and `online_ok` for absences covering candidate dates. Poll
  detail omits absence notes.
- Each candidate has `id`, `local_date`, `window_start_min`, `window_end_min`, `proposed_by`,
  `expired`, `valid_starts`, `answers`, `slot_counts`, `common_window` and `best_session`.
  Minute values are relative to local midnight in the poll's timezone.
- Each answer has `user_id`, `kind` (`full` for the whole candidate window, `window` for
  part of it, or `no` for unavailable), and nullable `window_start_min` and `window_end_min`.
  A missing answer means availability is unknown.
- `valid_starts` lists the starts that can still fit a full session. `slot_counts` counts
  available required members for each 30-minute slot from `window_start_min`. A
  `common_window` of `{start_min, end_min}` means everyone required can fit a full session
  in that shared window. It is null if there is no such window.
- `best_session` is null when there is no valid start. Otherwise it gives `start_min`,
  `starts_at`, `ends_at`, and `can`, `cannot` and `missing`, each with `required` and
  `optional` lists of user IDs. The server picks the start with the most required members
  available for the full session, then the fewest required members unable to attend, then
  the earliest start.

Summarize live candidates by local date and time, resolving user IDs to names. Show any common
window and the best full-session options, calling out required and optional attendees who can
attend, cannot attend or still need to answer. Use the best time as a proposal while the poll
is open. In the web app, use **Play schedule > Find a new date** (**Spilleplan > Find en ny dato**)
to create a poll, answer, propose a date or confirm a move. Poll actions are available in the
web app according to the member's permissions. If the connected server lacks poll reads,
send the user to the same web page for the current results.

## Writing

| Tool | Kind | Capability required | Notes |
|------|------|---------------------|-------|
| `upsert_document(campaign_slug, slug, type, title, body="", frontmatter=None, dm_notes=None, visibility="player", base_revision_id=None, expected_draft_revision_id=None, publish=False, batch_label=None)` | write | `write_player_content`; `visibility="dm_only"` also needs `write_dm_content`; writing `dm_notes` needs `access_dm_notes` (without it existing notes are preserved); `visibility="personal"` needs `write_own_notes` | Creates a revision and syncs the wiki-link graph. Omitted `dm_notes=None` preserves existing private notes; an explicit empty string clears them when authorized. **STAGING is the default** (`publish=False`): a new doc stays hidden from players and an edit to a published doc is parked as a draft (players keep seeing the live version), grouped into a batch named by `batch_label` - pass a stable label for a whole run (e.g. the session title). Pass `publish=True` to go live immediately. On updates pass `base_revision_id` (from `get_document`); a conflict error means it changed since you read it. Not required when staging, but a staged write that passes a base still conflicts if the live revision moved on, and an existing never-published page always requires it. Replacing a pending draft requires `expected_draft_revision_id` (the `draft_revision_id` from `get_document(draft=True)`); a draft in another batch is refused until it is reviewed. `publish=True` on a published page with a pending draft this token cannot review (e.g. a player editing their own PC while the DM has staged changes) writes the live page and keeps the draft; the result then reports `draft_revision_id` null and `staged` false. Returns `slug`, `current_revision_id`, `draft_revision_id`, `incoming_links_resolved`, `staged`, `published`. |
| `append_to_document(campaign_slug, slug, body_append=None, frontmatter_set=None, publish=False, batch_label=None)` | write | Existing document write authority | Server-side read-modify-write: append markdown and/or shallow-merge frontmatter without resending the full document. Preserves type, title, visibility, and `dm_notes`; stages by default. When a draft is pending it appends to the draft; a stale draft (the live page moved on) is refused until it is reviewed. |
| `upsert_documents(campaign_slug, documents, publish=False, batch_label=None)` | write | Per-item document write authority | Atomic bulk twin of `upsert_document`, up to 50 documents in one staging batch. Items take the same fields, including `base_revision_id` and `expected_draft_revision_id`. Any invalid or unauthorized item, or one with a stale `base_revision_id`, rolls back the entire call. |
| `update_npcs(campaign_slug, slugs, prominence=None, location=None, faction=None, status=None, publish=False, batch_label=None)` | write | `write_player_content`; hidden NPCs additionally require their normal document authority | Atomically patches only the four safe NPC-directory fields on up to 50 existing campaign NPCs. Stages by default and refuses to cross an existing review-batch boundary. |
| `update_quests(campaign_slug, updates, publish=False, batch_label=None)` | write | `write_player_content`; hidden quests additionally require their normal document authority | Atomically patches up to 50 existing campaign quests. Each update needs `slug` plus one or more of `quest_type`, `status`, `priority`, `character`, `parent_quest`, `quest_giver`, `location`, `next_step`, `deadline`, `progress_current`, `progress_total`, `started`, `completed`; `null` removes an optional field. A resulting `quest_type: personal` requires a non-empty `character`; `parent_quest` must name an existing top-level quest (one level deep). Different quests may receive different changes. Bodies, visibility, and `dm_notes` are preserved; staging is the default and any invalid item rolls back the whole call. A live update refuses unpublished quests and pending drafts, which must be handled in the review queue first. |
| `upsert_recap(campaign_slug, session_slug, kind, title, text="", visible_to_players=None, sort_order=None, recap_id=None, audio_media_id=None, cover=None)` | write | `manage_recaps`; hiding a recap needs `read_dm_content` | `kind="song"` holds lyrics, `kind="narration"` the "Previously On" script - both in `text`. Pass `recap_id` to update. `audio_media_id` attaches an uploaded audio file (omitted keeps the current one, `""` detaches). `cover` is the recap's own cover image by **filename** (png/jpeg/webp/gif, uploaded via `upload_media` or already shown on a page you can see); without one the recap shows its session page's `portrait` (`set_document_image` on the session). Omitted keeps the current cover, `""` clears it back to the session picture. |
| `add_companion(campaign_slug, pc_slug, name, template_key=None, kind=None, publish=False, batch_label=None)` | write | `write_player_content` (a hidden PC also `write_dm_content`); a player only for his own assigned PC when the DM has enabled player PC editing | Creates a `companion` document (familiar, beast companion, steed, mount, pet) owned by the PC: `owner` = the PC slug, visibility = the PC's. With `template_key` (from `list_companion_templates`) the SRD statblock and body are copied (an independent copy); without it a blank companion. `kind` defaults to the template's, else `familiar`. Stages by default (joins the PC's open batch without a `batch_label`, else "Ledsagere"). Edit it afterwards with `upsert_document` / `append_to_document`. Returns `slug`, `title`, `owner`, `staged`, `published`, `current_revision_id`, `draft_revision_id`. |
| `rename_document(campaign_slug, slug, new_slug)` | write | `write_player_content` | Rename a document's slug and rewrite every `[[wiki-link]]` pointing at it across other bodies/`dm_notes` and recap texts in one call. The OLD slug is kept as a redirect alias so existing links and exports still resolve. Campaign documents only (not personal); `new_slug` is slugified server-side (a title or a slug both work). Returns counts: `documents_rewritten`, `links_rewritten`, `recaps_rewritten`. A non-DM caller cannot rewrite hidden/personal docs' links (they are skipped). |
| `delete_document(campaign_slug, slug)` | write | player-visible docs: `write_player_content`; hidden: `write_dm_content`; personal: the author only | Moves a document to the trash (restorable in the web app for 30 days). `slug` must be the document's own slug, not an alias. For duplicates use `merge_documents` instead. |
| `merge_documents(campaign_slug, from_slug, into_slug)` | write | write access to `into_slug` + delete rights on `from_slug` | Folds a duplicate into the surviving page in one atomic step: `from_slug`, its title and aliases become aliases of `into_slug` (old `[[links]]`, also ones written later, resolve to it), every `[[from_slug]]` link and slug reference is rewritten, a session's recaps and a PC's player assignment move over, and `from_slug` goes to the trash. Content is **not** merged: first copy unique facts into `into_slug` (`append_to_document` / `upsert_document`), then merge. Both must be campaign documents of the same type and visibility, and both published or both staged. Writes in place like `rename_document`. |
| `set_document_image(campaign_slug, slug, filename=None, content_base64=None, mime=None, upload_filename=None, publish=False, batch_label=None)` | write | normal document write authority | Sets the picture (`frontmatter.portrait`) of a page of **any type**. Pass either `filename` (an image uploaded earlier, e.g. via `create_media_upload` or `import_media_from_url`) or `content_base64` + `mime` (png/jpeg/webp/gif). Stages by default (joins the page's open batch, else "Billeder"). Use the returned `portrait` filename. |
| `set_campaign_cover(campaign_slug, content_base64=None, mime=None, clear=False)` | write | `manage_settings` | Sets (png/jpeg/webp) or removes (`clear=true`) the campaign cover - separate from the page backdrop. |
| `archive_pc(campaign_slug, slug, status, quest_slugs=None, publish=False, batch_label=None)` | write | `write_player_content` to stage; `write_dm_content` to `publish=True` | Archive a player character (`status` = `paused`/`retired`/`dead`) and move its **open** personal quests (active/available) to `paused`; terminal quests (completed/failed/abandoned, on the live page or in a pending draft) are never touched. `quest_slugs` picks which open quests to cascade - omit for all, `[]` to archive the PC alone. **STAGES by default** for the DM to approve in the Review tab. **Never archive autonomously while processing a session** - stage a proposal and let the human confirm. |
| `revive_pc(campaign_slug, slug, quest_slugs=None, publish=False, batch_label=None)` | write | `write_player_content` to stage; `write_dm_content` to `publish=True` | Revive an archived PC (status `active`) and resume its `paused` personal quests (`paused` -> `active`). `quest_slugs` picks which to resume - omit for all, `[]` to revive the PC alone. Same staging rules as `archive_pc`. |
| `publish_staging_batch(campaign_slug, batch_label)` | write | `write_player_content`; a batch containing hidden (`dm_only`) documents needs `write_dm_content` | Publish every staged change in a batch (commit), making it live for players. Normally a human reviews and publishes in the web app - use this only when explicitly asked to publish. |
| `create_campaign_snapshot(campaign_slug, name)` | write | `manage_snapshots` | Tags the current state of every document (e.g. "After Session 24"); powers the what-changed diff. |
| `delete_snapshot(campaign_slug, name)` | write | `manage_snapshots` | Permanently deletes a named snapshot and its pinned revision rows. |
| `rebaseline_snapshot(campaign_slug, name)` | write | `manage_snapshots` | Re-pins an existing snapshot to the campaign's current revisions while preserving its original creation time. |
| `reindex_embeddings(campaign_slug)` | write | `write_player_content` | (Re)build semantic-search embeddings so search reflects the current content. No-op (`enabled=false`) when the instance has no embedding provider configured. |
| `upload_media(campaign_slug, filename, content_base64, mime)` | write | `upload_media`, or `write_own_notes` for images on the member's own notes/PC page | **Small files only** (base64 goes through your context - a few hundred KB at most). Document media (embedded with `![[filename]]`) or recap audio. Always embed the returned filename: collisions allocate a new name. Identical content+MIME deduplicates only the same uploader's uploads, including names allocated after a collision. Allowed: `image/png`, `image/jpeg`, `image/webp`, `image/gif`, `audio/mpeg` (mp3), `audio/mp4`/`m4a`, `audio/wav`, `audio/ogg`, `application/pdf`, `video/mp4`, `video/webm` (bytes must match the type). Size is capped by the instance (50 MB by default). |
| `create_media_upload(campaign_slug, filename, mime)` | write | same as `upload_media` | For larger files when you can run a shell command: returns a single-use `upload_url` valid 10 minutes plus a ready `curl` command (`curl -sS --fail-with-body -T <file> '<url>'`). The PUT response is the same JSON as `upload_media` - embed its `filename`. A failed upload does not use up the URL. |
| `import_media_from_url(campaign_slug, url, filename=None, mime=None)` | write | same as `upload_media` | For larger files when you have no shell: the server downloads a public `https` URL (port 443, public addresses only, max 3 redirects, 50 MB, 60 s). `mime` defaults to the response Content-Type, `filename` to the last URL path segment. Returns the same JSON as `upload_media`. |
| `list_session_desks(campaign_slug)` | read | `read_dm_content` | Saved desks, states and revision IDs; includes finished sessions. |
| `get_session_desk(campaign_slug, document_id)` | read | `read_dm_content` | Markdown notes, scene checklist and currently visible referenced documents. |
| `save_session_desk(campaign_slug, desk, document_id?)` | write | `read_dm_content` + `write_dm_content` + `write_player_content` | Create/update a hidden desk. `desk`: title, body, scenes (id/title/done), reference_ids, state planned/live, base_revision_id on updates. Lists replace. |
| `finish_session_desk(campaign_slug, document_id, base_revision_id)` | write | same as save | Atomically finish and create one hidden session draft in a review batch. Idempotent retry; never publishes. |
| `list_session_wishes(campaign_slug)` | read | campaign membership + personal visibility | Own/group-shared wishes; DM-only wishes are visible to the true DM role, never automatically to a co-DM scribe. |
| `save_session_wish(campaign_slug, wish, document_id?)` | write | `write_own_notes` + author ownership | Markdown body, title, optional quest_id, audience dm/group, state open/addressed, base_revision_id on update. Only acts as the token user. |
| `list_facet_values(campaign_slug, type, fields=None)` | read | `read_player_content` | Every value a filterable frontmatter field holds for one type, with counts, the documents holding each value, `allowed_values`, a `suggested_mapping` (case/spacing variants folded; slug-reference fields resolved to existing slugs) and `unresolved_slug_values`. `fields` defaults to the type's facet/badge fields. Pending-draft values are included (`in_pending_draft`). |
| `normalize_facet_values(campaign_slug, type, field, mapping, dry_run=False, publish=False, batch_label=None)` | write | `write_player_content` | Atomically rewrite one field across every visible document of a type: `mapping` is `{current: new}`, exact match after trimming, `null` removes the value; list fields are rewritten per element and de-duplicated. Bodies, titles, visibility and `dm_notes` untouched. `dry_run=true` returns `{slug, before, after}` changes without writing. Stages by default; max 200 documents per call; any error rolls back. |
| `list_transcripts(campaign_slug, unprocessed_only=False)` | read | `read_dm_content` | Session transcripts, newest play date first: `id`, `title`, `status`, `source` (`assemblyai` = transcribed by the server, `live` = from a Live session's recordings, `upload` = made elsewhere), `played_on`, `participants` (`name`, `character_slug?`), `session_slug`, `speaker_map`, `processed_at`. `unprocessed_only=true` returns completed transcripts nobody has written up yet. |
| `get_transcript(campaign_slug, transcript_id, offset=0, max_chars=60000)` | read | `read_dm_content` | One completed transcript's text, paged (max 200,000 characters per call); call again with `next_offset` until it is null. Server jobs render as `[HH:MM:SS] Speaker: text` with the DM's speaker names applied; `speaker_labels` lists the raw diarization labels. |
| `upload_transcript(campaign_slug, title, text, session_slug=None, played_on=None, participants=None, language=None)` | write | `read_dm_content` + `write_dm_content` | Store a transcript made outside Skaldkeep (max 4,000,000 characters). `played_on` is `YYYY-MM-DD`; when `session_slug` names an existing session page its `date` is set too (staged with that page's pending draft, if any). |
| `mark_transcript_processed(campaign_slug, transcript_id, processed=True, session_slug=None)` | write | `read_dm_content` + `write_dm_content` | Record that the session documentation was written from the transcript (or undo with `processed=false`). `session_slug` links the page and copies `played_on` into its `date`. |

`update_quests` requires unique 1-200 character slugs and at least one changed field per item.
Progress values are non-negative integers and `progress_current` cannot exceed
`progress_total`; `started`/`completed` are non-negative session numbers or canonical
`YYYY-MM-DD` dates. Reuse the pending draft's `batch_label`, or resolve that draft before
staging the quest under another batch.

## Staging model (important for AI session processing)

Writes that come from AI session processing should **stage, not publish**. `upsert_document`,
`append_to_document`, `upsert_documents`, `update_npcs`, `update_quests`, `add_companion`,
`archive_pc` and `revive_pc` all default to `publish=False`:
each change lands in an open
**batch** (a reviewable "commit") that the DM approves in the web app's Review tab. Players
keep seeing the last published version until then - security by construction, and the human
stays in control of what becomes canon. Pass a stable `batch_label` across a whole run so all
of a session's edits group into one batch. Only publish (`publish=True` or
`publish_staging_batch`) when a human explicitly asks.

## Enums

- `DocumentType`: `session`, `npc`, `location`, `quest`, `loot`, `faction`, `pc`, `companion`, `note`.
- `DocumentVisibility`: `player` (default), `dm_only`, `personal`.
- `RecapKind`: `song`, `narration`.
- Quest `quest_type`: `main`, `side`, `personal`; `status`: `available`, `active`, `paused`, `completed`, `failed`, `abandoned`; `priority`: `critical`, `high`, `medium`, `low`.
- Companion `kind`: `familiar`, `beast_companion`, `steed`, `mount`, `pet`, `other`. Campaign/companion `ruleset`: `dnd5e-2014`, `dnd5e-2024` (unset = both).
- PC archive `status`: `paused`, `retired`, `dead`. Quest cascade statuses: open = `active`/`available` -> `paused`.

See `type-schemas.md` for the per-type frontmatter facets.

## Session desks and player wishes

See [session-desks.md](session-desks.md) for examples and privacy rules.
Discover tools on the connected instance first: these additions are not deployed by
installing these skills. Do not fall back to publishing ordinary documents if a tool is missing.

Both features use revisioned markdown documents. Desk rows are `note`/`dm_only`;
wishes are `note`/`personal`. Typed writes reject stale or absent base_revision_id
on updates; resolve conflicts by reading and merging, never by blindly retrying.
`finish_session_desk` stages notes as a new **dm_only session**. The reviewer explicitly
chooses player visibility if appropriate. Scene preparation, reference lists, wishes and
private dm_notes are not copied. The desk becomes read-only in this workflow.

Wishes honor player_notes_enabled on creation and player_audience_sharing for group
sharing. The group is the current membership snapshot at save time, not anonymous
viewers or future members. `shared_with_dm` and audience describe the actual personal
sharing state; generic document audience edits may make a wish fully private.

## Session transcripts

Recordings uploaded in the web app (Transcripts page) are transcribed server-side when the
instance has an AssemblyAI key configured; the audio is deleted locally and at the provider
once the transcript is stored. Transcripts are DM/co-DM only. Typical AI flow:
`list_transcripts(unprocessed_only=true)` -> `get_transcript` (follow `next_offset`) -> write
the session documents with `played_on` as the session `date` -> `mark_transcript_processed`.
A transcript made elsewhere enters the same flow through `upload_transcript`.

## Facet cleanup

`list_facet_values` -> agree the mapping with the user -> `normalize_facet_values(dry_run=true)`
-> `normalize_facet_values`. One field per call; reuse one `batch_label` for a multi-field
cleanup. The **skaldkeep-facet-cleanup** skill walks through it.

## Player notifications (Skaldkeep 0.5.0)

Draft writes never notify. Publishing newly visible pages, revealing a published `dm_only`
page as `player`, making a recap player-visible (including via its session page), and adding
personal-note audience members trigger notifications for newly eligible readers, except the
actor. Editing already-visible documents does not notify. These service hooks apply equally
to MCP and the web app; there is no notification tool to call.

Use one `batch_label` per session and, only when explicitly authorized, call
`publish_staging_batch` once for that batch. Its newly visible subjects are grouped into one
inbox entry per recipient, with optional email according to preferences. Publishing page by
page can produce separate notifications. Recaps are direct writes: changing
`visible_to_players` from false to true can notify immediately if the session is already
player-visible. Do not toggle visibility just to refresh content.

Live starts and play-schedule reminders/changes also notify through the app. The account-wide
calendar feed is configured in the web app. For attendance and poll reads, see
[Play schedule and reschedule polls](#play-schedule-and-reschedule-polls).
