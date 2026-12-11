## v11.0.0 — 2026-12-11

## Breaking

- Updates to table functions, webhooks and data products through the API must send the version or allowlist that was read; an update without it is refused with an error naming the field.

## New

- System Administrators can find external vault secrets left behind by earlier versions and delete them; each is re-checked against credentials before deletion, and every deletion is audited. Supported on AWS Secrets Manager, Azure Key Vault and HashiCorp Vault.
- System Administrators can list vault secrets still owed a delete and give one up with a reason, audited.

## Fixed

- Deleting a data store now also removes the grants scoped to its domains.
- Deleting a data domain that data products or registered functions still use now returns a clear 409 naming them, instead of a database error.
- Deleting a clearance tier that people are still cleared to now returns a clear 409 instead of a database error.
- Deleting a credential, or a data store that owns credentials, now guarantees the matching external vault entry is deleted: the delete is recorded in the same transaction and a background worker retries it until the vault confirms. Stuck deletions show in node health as vault-cleanup, and each successful deletion is audited. Before this, deleting a credential never removed its vault entry.
- On SQL Server, a store that goes away or a command that times out pauses a route instead of sending messages to dead letters.
- Deleting a data store now also removes the grants and API client scopes on its domains and entities, and a System Administrator can remove grants that earlier versions left on deleted scopes.
- A multi-source ingest into a table that does not have the observed-version columns yet no longer fails with 'missing an expected column'.
- On the Extensions and drivers page, the Install and other actions are visible again on narrower screens; long descriptions and licences wrap instead of widening the table.
- A failed update of a data product no longer leaves it without its result columns or child result sets.
- An allowlist change and its audit entry are now saved together, so a failed audit write no longer leaves an unaudited change.
- A fresh installation no longer logs "Ingest backlog snapshot refresh failed" every 15 seconds before the first ingest; the backlog reads as empty until then.
- A grant can no longer outlive the data domain, data store, connection, route group or person it names, even when it is created while that is being deleted.

## Security

- Updated .NET components to fix a denial-of-service vulnerability where crafted JSON or CBOR input could consume excessive CPU.
- A delivery already in progress could still send a record's values after the record was erased. Erasing a record now stops every delivery of its key before the data is removed: when an erase completes, no node sends that record's values afterwards. If a delivering node does not confirm in time, the erase returns 202 pending, the key stays blocked and the erase completes in the background; node health shows it as delivery-erasure.
- A stale save can no longer restore someone removed from an allowlist. Table function, webhook and data product saves, model deploys and the allowlist editors now change an allowlist only if it is still what the caller read; otherwise the change is refused and asks you to reload (or to re-plan the deploy). Model exports now record each data product and lookup endpoint allowlist as it was read, and a deploy from an older export (or from a file made before this release) is refused for allowlist changes and asks you to export again; its other changes still deploy.
- Updated .NET libraries (Microsoft.Bcl.Cryptography and System.Formats.Cbor 11.0.1) and the container runtime (aspnet 11.0.101) for CVE-2026-128145, a denial-of-service vulnerability.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v11.0.0) — `primodel-11.0.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:11.0.0
```

## v10.7.1 — 2026-12-09

## Fixed

- An installation without routes no longer logs a route-change subscriber error every few seconds on its worker nodes.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v10.7.1) — `primodel-10.7.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:10.7.1
```

## v10.7.0 — 2026-12-09

## New

- Zstandard and Brotli decompression for ingestion, with automatic detection of compressed files on HTTP and S3 sources.
- Lake Parquet files can be written with Zstandard compression.
- An operator can skip a failed delivery window that a target refuses for good, so later records are delivered again.
- Entity data retention with policies, legal holds and a preview, on PostgreSQL and SQL Server.
- Lineage can be exported as OpenLineage, configured in Settings without a restart.
- S3 connections can use the host's AWS identity or assume a role, behind an opt-in and a permission.
- A JSON source can read each record's version from a path in the record, so write-backs to that system only apply when nothing changed there since the read.

## Improved

- Saving a route warns when a retry edge on a delivery step can never act as a failover.
- Pipelines that run on change start as soon as the change is committed, and get one signal per change rather than one per record.
- Pipeline runs no longer wait between runs, so single-message pushes drain much faster.
- Lower memory use after bursts of pushed messages and while reading large staging files.
- A delivery run that partly fails retries only the records that failed.
- Route steps show their own icons and what they are set up to do, such as the entity a lookup reads.
- Delivery to a throttling target waits for the time the target asks for (Retry-After) instead of failing and retrying blindly.
- An Integrator can now switch change-event delivery on or off for a domain; it no longer needs the Owner role.
- Quarantine shows the rows of one duplicate-key group together and resolves them together.

## Fixed

- A node no longer shuts down when the message transport answers slowly; background work retries and the node reports itself degraded.
- A golden record no longer stays stale when its merge run overlapped a long-running write; the run is retried and says why.
- An incremental SQL read that renames the bookmark column no longer skips a row whose transaction was still open.
- Run now and retry are never dropped as already covered by a later run.
- A failed on-change delivery no longer retries forever: temporary failures back off, and a permanent refusal stops with its reason.
- Two source rows with the same key no longer fail the whole ingest run.
- A pushed run can no longer be superseded and lose its payload.
- Routed ingest keeps the bronze export and quarantines what the data quality rules set aside.
- A change made in a source system right after its own write-back is no longer suppressed as an echo.
- A node waiting for the startup migration or the identity recovery lock now waits instead of failing.
- Effective-dated lookups no longer report the lookup as unavailable under load on SQL Server.
- Removing a data store that something still uses now says what blocks it instead of failing with an internal error.
- The lineage of a route now links to the entities its steps read and write.
- A write-back to a source system no longer overwrites an edit made there since Primodel last read it.
- A source that may have been cut short by its server, such as a FHIR server that ignores paging, now puts a warning on the run and in node health instead of returning part of the data silently.
- A delivery target that cannot be set up is now held and shown in node health with its cause, instead of failing silently on every attempt.
- Two rows with the same key in one load no longer fail the whole run; they go to quarantine as one duplicate-key group.
- A change made in a source system right after Primodel wrote to it is no longer mistaken for Primodel's own echo after a restart or a node handover, and a write that cannot be recorded is shown in node health.
- When a record is delivered to several systems, only the system the record came from counts as its echo, so a real change from another system is no longer skipped or sent twice.
- A record that Primodel read before it began tracking source versions now gets its version on the next read, even if its content is unchanged, so a write-back to the source no longer overwrites an edit made there.
- A history table can be loaded with several versions of a key at once, keeping the source's version numbers; before, intermediate versions could be lost or quarantined.
- A change written back to a system through a route that splits messages is no longer sent back to the system it came from.
- A change written back to a system no longer overwrites an edit made there in the meantime when the change was produced before that edit arrived.
- Primodel's own writes read back from a system no longer trip the per-record circuit breaker.
- A system that returns the same version for a write that changed nothing is no longer reported as not advancing versions.
- A short database outage pauses a route instead of failing its messages, including when the database stops answering and a call hangs until the step's time limit.
- The delivery dead-letter list shows letters waiting for action, newest first, and pages through the rest; resolved letters show when asked for by status.
- A stopped automatic replay stays visible in node health until someone acts on it.
- A large burst of queued runs drains quickly instead of slowing down as the queue grows.
- An S3 connection to AWS no longer needs a service URL, can assume a role, and says why the ambient AWS identity is unavailable when an operator hasn't enabled it.

## Security

- Decompression is capped by output size and expansion ratio, including zip input, so a crafted archive cannot exhaust memory or disk.
- Delivery errors and logs no longer include the text a partner system sends back, which could repeat personal data.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v10.7.0) — `primodel-10.7.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:10.7.0
```

## v10.7.0 — 2026-12-09

## New

- Zstandard and Brotli decompression for ingestion, with automatic detection of compressed files on HTTP and S3 sources.
- Lake Parquet files can be written with Zstandard compression.
- An operator can skip a failed delivery window that a target refuses for good, so later records are delivered again.
- Entity data retention with policies, legal holds and a preview, on PostgreSQL and SQL Server.
- Lineage can be exported as OpenLineage, configured in Settings without a restart.
- S3 connections can use the host's AWS identity or assume a role, behind an opt-in and a permission.
- A JSON source can read each record's version from a path in the record, so write-backs to that system only apply when nothing changed there since the read.

## Improved

- Saving a route warns when a retry edge on a delivery step can never act as a failover.
- Pipelines that run on change start as soon as the change is committed, and get one signal per change rather than one per record.
- Pipeline runs no longer wait between runs, so single-message pushes drain much faster.
- Lower memory use after bursts of pushed messages and while reading large staging files.
- A delivery run that partly fails retries only the records that failed.
- Route steps show their own icons and what they are set up to do, such as the entity a lookup reads.
- Delivery to a throttling target waits for the time the target asks for (Retry-After) instead of failing and retrying blindly.
- An Integrator can now switch change-event delivery on or off for a domain; it no longer needs the Owner role.
- Quarantine shows the rows of one duplicate-key group together and resolves them together.

## Fixed

- A node no longer shuts down when the message transport answers slowly; background work retries and the node reports itself degraded.
- A golden record no longer stays stale when its merge run overlapped a long-running write; the run is retried and says why.
- An incremental SQL read that renames the bookmark column no longer skips a row whose transaction was still open.
- Run now and retry are never dropped as already covered by a later run.
- A failed on-change delivery no longer retries forever: temporary failures back off, and a permanent refusal stops with its reason.
- Two source rows with the same key no longer fail the whole ingest run.
- A pushed run can no longer be superseded and lose its payload.
- Routed ingest keeps the bronze export and quarantines what the data quality rules set aside.
- A change made in a source system right after its own write-back is no longer suppressed as an echo.
- A node waiting for the startup migration or the identity recovery lock now waits instead of failing.
- Effective-dated lookups no longer report the lookup as unavailable under load on SQL Server.
- Removing a data store that something still uses now says what blocks it instead of failing with an internal error.
- The lineage of a route now links to the entities its steps read and write.
- A write-back to a source system no longer overwrites an edit made there since Primodel last read it.
- A source that may have been cut short by its server, such as a FHIR server that ignores paging, now puts a warning on the run and in node health instead of returning part of the data silently.
- A delivery target that cannot be set up is now held and shown in node health with its cause, instead of failing silently on every attempt.
- Two rows with the same key in one load no longer fail the whole run; they go to quarantine as one duplicate-key group.
- A change made in a source system right after Primodel wrote to it is no longer mistaken for Primodel's own echo after a restart or a node handover, and a write that cannot be recorded is shown in node health.
- When a record is delivered to several systems, only the system the record came from counts as its echo, so a real change from another system is no longer skipped or sent twice.
- A record that Primodel read before it began tracking source versions now gets its version on the next read, even if its content is unchanged, so a write-back to the source no longer overwrites an edit made there.
- A history table can be loaded with several versions of a key at once, keeping the source's version numbers; before, intermediate versions could be lost or quarantined.
- A change written back to a system through a route that splits messages is no longer sent back to the system it came from.
- A change written back to a system no longer overwrites an edit made there in the meantime when the change was produced before that edit arrived.
- Primodel's own writes read back from a system no longer trip the per-record circuit breaker.
- A system that returns the same version for a write that changed nothing is no longer reported as not advancing versions.
- A short database outage pauses a route instead of failing its messages, including when the database stops answering and a call hangs until the step's time limit.
- The delivery dead-letter list shows letters waiting for action, newest first, and pages through the rest; resolved letters show when asked for by status.
- A stopped automatic replay stays visible in node health until someone acts on it.
- A large burst of queued runs drains quickly instead of slowing down as the queue grows.
- An S3 connection to AWS no longer needs a service URL, can assume a role, and says why the ambient AWS identity is unavailable when an operator hasn't enabled it.

## Security

- Decompression is capped by output size and expansion ratio, including zip input, so a crafted archive cannot exhaust memory or disk.
- Delivery errors and logs no longer include the text a partner system sends back, which could repeat personal data.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v10.7.0) — `primodel-10.7.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:10.7.0
```

## v10.6.0 — 2026-12-06

## New

- Routing settings that take a message path for EDIFACT or HL7 v2 offer a guided path builder with a preview against a sample message.

## Improved

- Background reconcilers no longer log a line every pass when nothing changed.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v10.6.0) — `primodel-10.6.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:10.6.0
```

## v10.5.0 — 2026-12-06

## New

- Stateful transport sessions keep their state and run on exactly one node, with a view and a reset for operators.
- Lineage export to OpenLineage consumers through an installable plugin.
- S3 connections can authenticate with the AWS identity Primodel runs as, and can assume a role.
- Entity retention policies with relative expiry, history limits, soft-delete purge and an entity-wide hold.

## Improved

- The reference integrity check works across data stores.

## Fixed

- Deleting or erasing a record releases its documents for removal, also when the retention policy counts from a date on the record.
- Documents are served from the storage they were stored in, and a removed document answers that it is gone.
- Document links inside a launched page keep working, including after a login.
- A routed message that has been settled no longer holds back later messages with the same key.
- A mapped text value without a full date is no longer completed with today's date.
- The pipeline canvas no longer jumps when it refits after loading.
- Records removed by retention release their documents for removal.

## Security

- Document storage and the S3 connection test only reach hosts allowed by the egress allowlist.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v10.5.0) — `primodel-10.5.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:10.5.0
```

## v10.4.0 — 2026-12-05

## New

- the receivers list shows what each receiver's senders connect to (address and port, path or topic), and saving a receiver that would clash with another one's endpoint is refused.
- message journeys show where each message arrived from: the sender's address, the identity it authenticated as, and whether it came over TLS. Journeys can be searched by address and identity.
- every delivery binding setting can be edited on the entity's Change Events tab, including replay position, owned-field omission, loop breakers, labels and View bindings with their key mapping.
- egress pipelines can present a client certificate (mutual TLS) from a stored certificate credential.
- the pipeline description for agents lists each SQL step's input tables, join and filter keys, and where every output column comes from.
- Entities can hold documents in Document and Document-list fields, stored encrypted per document in S3-compatible storage or on the filesystem.
- Documents can be uploaded through a resumable upload API or a one-shot multipart request, and attached in the same write as the record.
- Data products can return links to documents; each download checks the caller's access, is audited, and streams the decrypted file.
- Retention policies per entity or domain reap or queue documents for review, counted from ingest or from a date field on the record.
- Legal hold on a record protects its documents, and optionally those of referenced records, from reaping.
- Model-as-code supports document fields and retention policies.
- Pipelines can store files carried inside messages, such as attachments in FHIR resources, and files dropped together with a JSON metadata file, as documents on the record.
- Plugin steps can convert or scan incoming files; a file flagged by a scanner is kept in quarantine and raises a data-quality warning on its record.
- Plugins can store files as documents through the SDK, with the authority the pipeline was saved with.
- Message targets can authenticate with OAuth2 client credentials.
- AI agents can upload documents, attach them to existing records and read them through short-lived links, over MCP.
- Documents in the web app: document fields in the designer, upload and replace on a record, an in-browser viewer, version history, retention policies, the review queue and legal holds.
- AI agents can upload documents, attach them to existing records and read them through short-lived links, over MCP.
- Documents in the web app: document fields in the designer, upload and replace on a record, an in-browser viewer, version history, retention policies, the review queue and legal holds.
- An optional list of trusted proxies restricts which peers may set forwarded headers when TLS is offloaded.
- Pipeline runs execute in parallel per target entity (ingest and survivorship) and per pipeline (egress), so a long export no longer delays ingestion; optional per-node and per-connection concurrency limits are available and unlimited by default.
- Documents can be converted to PDF/A and validated, and per-field document transforms run on every upload path, with Ready, Quarantined and Failed outcomes that are never left processing.
- Row import lets you map file columns to fields or ignore them, and save mappings per entity.
- AI agents can create and update records through MCP, governed like any other write.
- Auditors can check whether a given record key was erased.
- Field mappings can be written as expressions, with functions, CASE, typed arithmetic and dates, checked as you type and compiled for speed; switch between chips and expressions with the Advanced toggle. Expressions work in pipelines, routes and pipeline-as-code.
- Node health shows each Kafka connection as its own function, without ever withholding traffic.

## Improved

- forms stay a readable width on wide screens, with aligned mapping rows and controls sized to their content.
- on phones, entity page actions and the change-event test panel lay out without overlapping.
- a listening receiver is shown as running only once it is actually listening, and a port that's already in use is reported as a failure with the reason.
- wide tables show a fade at the edge where more columns can be scrolled into view.
- saving a pipeline checks it against the same rules as flow validation, and refuses an invalid flow with the rule's message. Pipelines already stored keep running; re-saving one that breaks a rule asks you to fix it first.
- a credential on a delivery target or routing recipient that wouldn't use it is refused when you save. A routing recipient on plain HTTP never used its credential; saving one now says so.
- when a routing partition moves to another node, its messages continue within milliseconds instead of after the acknowledgement timeout.
- the pipeline, diagram and route editors, the routing topology and settings work at phone width.
- Streaming pipelines show Active instead of Running, and their real state in the pipeline list.
- Tables stay readable on phone-sized screens.
- Loading effective-dated records into SQL Server is up to three times faster.
- Message routing over Kafka handles more than twice the throughput, while keeping messages of one key in order.
- Existing chip mappings run on the expression engine and are faster, with unchanged results.
- The web app offers only the actions your permissions allow, shows the reason when an action is read-only, and explains a refused action.
- Egress runs that move no records are listed, can be filtered out, and are skipped when nothing changed since the last export.
- Egress log events carry the pipeline name and id.
- A warning appears when a scheduled or on-change egress has no bookmark and would resend its whole selection.
- Data-plane record paging returns a bounded page with a ceiling to carry back instead of failing while a write is in progress.

## Fixed

- the event scope chosen for an effective-dated entity's delivery binding is now saved, instead of always staying at both.
- a domain Owner now sees the delivery targets they can use when adding a delivery binding.
- a delivery binding's breaker for a record whose field keeps flipping between sources now trips even when other fields of the golden record have no recorded source.
- A rotated or revoked credential on a message target takes effect within seconds, without a restart; a target that rejects stale credentials gets one retry with fresh ones.
- Updating a record of an effective-dated entity through the REST API works again.
- Updating a record of an effective-dated entity through the REST API works again.
- Incremental egress, record cursors and survivorship no longer skip a row whose transaction was still open when a newer one committed.
- A snapshot run no longer reads only the changes since the last run, which could remove records the source still had.
- Reading a single record of an effective-dated entity returns the period in force.
- Record writes reject unknown, key and mastered fields and wrongly typed values with a clear error instead of ignoring them.
- The record form can edit records of effective-dated entities.
- Malformed Json, Jsonb and Xml values are refused on ingest and on record writes.
- A legal hold blocks deleting, erasing and bulk removal of held records, and an ingest run never removes a held record; the run reports how many it withheld.
- Exported pipeline files use the same line endings on every server.
- A golden change whose only difference is a lineage winner is no longer delivered as a change.
- Time values in text output keep their seconds and no longer depend on the server's regional settings, so time-of-day fields can be written as expressions too.
- Turning launch links off by removing the setting takes effect on every node within seconds.
- After an upgrade or restart, routing health no longer shows routes as unknown because of the node that stopped; a node that stops cleanly removes its health record.

## Security

- plugin packages must declare the processor architectures they support, and a package that doesn't is refused before any of its code runs. Install plugins built with SDK 6.6 or later.
- A document a scanner quarantined is never downloadable.
- A document a scanner quarantined is never downloadable.
- XML input from untrusted sources is bounded in size and depth, and DTDs are always refused.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v10.4.0) — `primodel-10.4.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:10.4.0
```

## v10.3.0 — 2026-12-03

## Breaking

- `GET /api/data-products/{slug}/xml` and `GET /api/data-products/{slug}/html` are removed (they put parameters such as a patient id in the URL). Call `POST` on the same paths with the parameters in the body, or, for a browser or iframe, ask for a launch link with `POST /api/data-products/{slug}/launches` (launches stay off by default; turn them on with `Launch:Enabled`). A GET on the old paths now answers 404.
- Rendered data product documents always wrap rows in a resultSet element, and a rendered data product without sort keys is refused on save and on render.
- `POST /api/admin/audit/{id}/values` and `POST /api/admin/audit/value-search` require a `reason`.
- Business keys are trimmed of leading as well as trailing whitespace, and an empty or whitespace-only key is rejected (a row error on ingest, 400 on manual create, an invalid key in record links).
- Incremental SQL egress, including its preview, no longer delivers the bookmark column as a record field; flows that relied on it without a field-mapping step can select the column under another name or map it.
- Webhook and SCIM delivery targets whose address is private, loopback, link-local or a cloud metadata address are refused when saved unless the host is allowlisted; metadata addresses can never be allowlisted. Existing targets are refused on their next edit.

## New

- Lookup endpoints set to the Replica cache mode keep their rows in memory on each node and answer key lookups without a database read.
- Lookup endpoints can declare search fields and be searched by name, case- and accent-insensitively, for reference data that may be cached.
- Entity-change receivers can omit fields owned by the source system they represent.
- Delivery bindings and entity-change receivers can stop a record that keeps changing back and forth between source systems: its changes are parked, an alert is raised, and an Owner can release it.
- Rendered data products (output format, stylesheet, frame ancestors) are part of model as code and can be authored through MCP.
- Data products declare sort keys and can return several named result sets; rendered XML and HTML documents list each set in a declared order.
- A Launch links settings page switches signed launch links on or off for the whole platform, for holders of launch administration.
- Data product authors manage launchers in the editor and see each launcher's recent opens.
- The audit log can show sealed values and search by value, each with a required reason recorded in the audit.
- The data product editor has a Result sets tab for sort keys and child result sets, and the page preview shows every set in its declared order with the clearance the document needs.
- Data product result sets can nest under a parent set, so a rendered document holds a master record with its child records inside it.
- Model as code carries data product result sets, including nested sets, through export, import and diff.
- Lookup endpoints have list and editor pages, with the reasons a call is served or refused and the faults nodes report.
- Lookup endpoint pages show, per node, whether the endpoint's replica is serving, with its rows, size and last refresh.
- HL7 v2 messages can be received and delivered over MLLP, acknowledged only once stored or delivered.
- Rendered data products can be opened from another system through a launch scheme provided by a plugin, such as SMART App Launch: the user signs in with their identity provider and the patient is resolved through a governed lookup.
- Plugins can provide launch schemes; plugins built for a newer SDK than the host are refused at install and at load.
- Pipelines can derive a keyed hash from one or more fields, for example to key records on a surrogate instead of a sensitive identifier.
- SMART App Launch is available as a launch scheme for rendered data products, through the SMART plugin.
- A running pipeline can be cancelled while it fetches or delivers.
- Record sources such as FHIR can keep the exact pages they received as lake evidence, when the entity keeps source bytes.
- Owners can seal an entity as a read-only archive: writes are refused until it is unsealed, while reads, data products, exports and erasure remain possible.
- OAuth2 client-credentials can authenticate with a signed client assertion (SMART Backend Services, private_key_jwt), and the credential view shows the public key to register.
- Lake evidence carries a manifest with each part's SHA-256, size, media type, request URL (credentials removed), status and receive time, written once every part is present.
- Data product launchers can let listed web origins run the launch with fetch() and insert the rendered page into their own page; the returned markup is sanitised and styled by the host app.
- A data product launcher can turn a patient's national identifier into the record key the same way your pipelines do, so archives keyed on a protected surrogate open directly from a SMART launch.
- Delivery bindings can send golden record changes into a message route, so any route recipient protocol can deliver them.
- Plugins can keep a server's original bytes as evidence while ingesting records they derive from them.
- An egress pipeline can deliver one message per record, so message targets such as HL7 over MLLP receive each record as its own acknowledged message.
- A running pipeline can be cancelled while it fetches or delivers.
- Pipeline health warns when a pipeline reads lookup data that changed after its last run and is not rerun on change; operators can acknowledge the warning with a reason.
- Agents can check reference integrity per source: how many references resolve, are empty, are broken or point at deleted records, with the most common broken keys where your clearance allows.
- get_lineage can trace a single field hop by hop, upstream or downstream, with step types and key columns, and it never names entities you can't read.
- delivery bindings have a dead-letters view where you can retry or skip entries, and paused bindings are shown as paused.
- sealing an entity as an archive is a header action, and sealed entities show a lock on the modelling canvas.
- each pipeline run shows lookup match statistics per lookup step: matched and unmatched counts, what happened to unmatched rows, the most common unmatched values at your clearance, and lookup rows that were never used. They're also available through the API and the run_lookup_stats tool.

## Improved

- Lookup endpoints in the default Auto cache mode keep an in-memory replica when they fit the configured size, and node health reports a replica that cannot be kept.
- Database schema upgrades of canonical stores run from one versioned set of migrations recorded in each store, instead of self-repairs on every start; a store that cannot be upgraded is reported unavailable and retried, and an administrator can verify and heal a store on demand.
- Delivered change events of effective-dated records say why the record changed (moved-end, terminated or removed).
- Node health warns when a long-open database transaction holds back change delivery and lookup freshness, and blocking diagnostics show which session holds it.
- Each data product render records its outcome, output format, classification tier and stylesheet hash; a render that fails after its query is no longer recorded as a success.
- Rendering limits for data products are configurable.
- The data product preview renders every result set in its declared order and shows the clearance the whole document needs.
- Saving a data product keeps unchanged result sets as they are and audits only what changed.
- Listening receivers show their status per node, including a node that could not bind its port.
- Node health lists every lookup replica a node holds, and a node that stops reporting keeps its last figures, marked stale.
- Releasing a routing lane hands undelivered messages back promptly, also on a slow message server.
- Data quality summaries, alerts and metrics include rows set aside before the merge, so quarantine and pass rates reflect them; existing rate alerts may fire on runs with such rows.
- A launcher whose scheme settings are invalid is refused when it is saved, with the setting named, instead of failing at its first launch.
- Per-signal OTLP endpoint, protocol, headers and timeout settings are honoured, and the HTTP default port is 4318.
- The JSON-path format can treat a missing records array as an empty result.
- Refused and cancelled data product and table-function calls are audited, and successful calls record their row count.
- The delivery circuit breaker also stops a record that is delivered too often, reports it in node health, and on release delivers every held change in order.
- A credential's usage now lists the data product launchers that use it, so revoking or rotating it shows every affected launcher.
- Load results now count records that a later change to the same record replaced.
- The delete directive of an incoming record no longer needs its own field-mapping entry.
- An incremental SQL source without an initial bookmark now starts its first run from the beginning automatically.
- Query results classify columns from subqueries, common table expressions and unions by the fields behind them, so fewer columns are withheld without reason, and every withheld column says why.
- Agents can ask for a pipeline at summary, steps or full detail, so answers are smaller.
- Entity dependencies show how each pipeline uses an entity (lookup, source, target or watch, with key columns) and whether a change reruns it.
- Agents can filter aggregates with typed conditions, compare columns and count distinct values, within your clearance.
- Entity dependencies list the columns a SQL source joins and filters on.
- on phones, the navigation folds into a menu, so pages use the full screen width.

## Fixed

- The data lake's S3 connection no longer leaks connections on every call.
- The data lake's streaming writer drains a backlog in full batches instead of one message per request.
- A lake table whose commit failed after its metadata was written no longer stays blocked, and the same batch is no longer committed twice.
- A node shuts down within two seconds of telemetry flushing even when its OpenTelemetry collector is unreachable; the flush timeout is now one deadline for all signals together (default 2000 ms).
- The PRIMODEL_SHUTDOWN_* environment variables now take effect.
- Worker and API nodes publish into message routes through NATS when it is configured, so entity changes, trigger files and SFTP files routed from a worker node are no longer lost, and dead-letter replay, channel purge and route-change broadcasts work from any node.
- Recipient changes reach every routing node immediately.
- A change stuck behind a failing row is no longer delivered several times to a route's recipients.
- Rewinding a delivery binding replays its changes even within two minutes of their first delivery.
- A data product parameter's AsOf source is no longer cleared when the product is deployed from model as code or saved in the editor.
- Rendered data product requests refuse unknown parameters on every path, including launch links.
- The audit log filter bar keeps a tidy layout at laptop widths.
- Links between pages inside Primodel no longer reload the whole app.
- On SQL Server, data product previews and renders treat literal-only columns as public instead of withholding them.
- On a node without NATS, a route now reads messages handed to it by a listening receiver.
- A message route restarted or resumed on the same node no longer holds up its waiting messages for up to 30 seconds.
- Workers no longer stop when JetStream does not answer while setting up their streams, for example during a rolling update; the setup is retried and shown in node health until it succeeds.
- A routing node that did not declare a channel no longer resets that channel's stream (partitions, retention, deduplication) to the defaults when it subscribes or publishes; it uses the stream as declared.
- Node health no longer warns about low temp disk space for a brief dip at startup; it warns when free space stays low for a minute (configurable), and a full disk is still reported at once.
- Plugins whose libraries load their own dependencies by name, such as the FHIR source, now run.
- Paging over a JSON API stops at an empty last page instead of failing.
- Rows set aside by a pipeline's validate or mapping step are counted on the run and listed in the entity's quarantine, instead of only in the dead-letter file.
- A row set aside by a lenient data quality rule is counted once, as quarantined, instead of also as skipped.
- Deploying a pipeline as code with a source adapter in the wrong slot is refused at deploy instead of failing at run time.
- Deploying a pipeline as code with a source adapter in the wrong slot is refused at deploy instead of failing at run time.
- Paging over an API that repeats its last page with changing metadata now stops at the repeat limit instead of looping.
- On PostgreSQL, creating survivorship configs, applying schema changes or row policies no longer fails intermittently with "tuple concurrently updated".
- With OTLP over HTTP (http/protobuf), traces, metrics and logs are sent to the standard /v1/traces, /v1/metrics and /v1/logs paths, so standard collectors receive them.
- Rows that break only a warning or informational data quality rule are counted as flagged (they are applied), no longer as quarantined, so quarantined counts and rates count each row once; routed messages whose rows only carry warnings are no longer rejected.
- A temporal-mode change that fails part-way no longer leaves or duplicates change events.
- A failed delivery run shows why it failed, naming the host that could not be reached.
- Changes to golden records from survivorship trigger pipelines that deliver on change.
- Pipelines deployed as code with an interval schedule run on schedule.
- The run list can be filtered by pipeline.
- An enrich step set to clear unmatched values also clears the match field when it is the output.
- Survivorship runs count golden rows that only carry warnings as flagged, not quarantined.
- A Primodel process no longer freezes at start in a rare deadlock between telemetry diagnostics and metric setup.
- Joining tables no longer raises a data product's required clearance because of columns it does not read.
- A webhook receiver whose host name does not resolve is retried instead of dead-lettered after one attempt.
- When one incremental load carries several changes to the same record, the last one now wins (including a delete after an update), instead of the delete being lost or the load failing.
- An incremental SQL source whose query does not return its bookmark column now fails with a clear message instead of resending the same records on every run.
- The first run of an incremental SQL source now records where it got to, so later runs read only newer rows.
- Paging over an API that repeats its last page with changing metadata now stops at the repeat limit instead of looping.
- A pipeline run interrupted by a database restart is retried instead of failing, so messages already acknowledged to the sender are no longer lost.
- A pipeline whose receiver permanently refuses a message is no longer retried every two minutes; it waits for its data to change or for an operator, and the failure shows the receiver's reason.
- A pipeline with a paused schedule no longer runs on data changes; resuming it runs it once if its data changed while paused.
- Text searches on SQL Server treat a "[" as a literal character.
- ingestion stays at the same speed as the history of ingestion jobs grows, instead of slowing down round after round.
- diagrams no longer reset their pan and zoom whenever their data refreshes.
- delivery dead letters are now cleaned up by retention instead of growing without limit.
- nodes that start at the same time no longer risk waiting on each other during database migrations.
- rows whose key is empty are no longer merged together during last-wins processing.

## Security

- A lookup endpoint whose data becomes classified or row-policy protected is dropped from every node's cache within seconds.
- Erasing a record also stops any not-yet-published change events, bulk changesets and ingest changes from publishing it.
- An OAuth2 access token cached for one credential is no longer served to another credential that shares its public settings.
- Data product classification counts the filter columns of partial and filtered indexes, so such an index cannot lower a product's required clearance.
- Aggregates over restricted fields or with restricted filters are now withheld for callers without clearance.
- a plugin package that declares a different processor architecture is refused before any of its code runs.
- get_lineage no longer shows query strings or credentials in endpoint addresses.
- get_run and diagnose_run no longer reveal whether a run you may not read exists.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v10.3.0) — `primodel-10.3.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:10.3.0
```

## v10.2.0 — 2026-12-01

## New

- Parameter values of governed queries are kept encrypted in the audit log, can be searched, and become unreadable when their key ages out (36 months by default).
- Lookup endpoints let an API client look up records by key, with their own allowlist, clearance and limits.
- A lake table can be rebuilt from the API or MCP without turning its export off.
- Platform operators can list and discard delivery dead letters whose trigger entity was deleted.
- API clients with a launcher can request a short-lived signed link that opens a data product's rendered page for a viewer, with a live switch to turn launches off.
- Lookup endpoints answer reference data from a per-node cache kept current from the store's change stream; personal and other classified data is always read live.
- Lookup endpoints are part of model as code: export, diff and deploy them with the rest of the model.

## Improved

- Rendered data products refuse unknown, missing or malformed parameters on POST and send stricter page headers.
- A request that is too large or cut off is answered with the right status instead of an internal error.
- JSON sources can read records inside arrays.
- Deliveries and pipelines that read canonical data are not limited by row policies; only their clearance, filters and audiences limit them, and previews say so.
- On a clustered NATS, every bucket and stream Primodel uses keeps the configured number of replicas, so losing one server no longer loses leases or checkpoints. With Routing:Nats:StreamReplicas above 1, upgrade every node before restarting one still on the old version.
- Erasing a record answers 200 with a note instead of 204.
- The change stream keeps messages for 7 days by default (Nats:ChangesMaxAge), and a retention set by hand on the NATS server is kept.
- The query workbench shows SQL Server's own query plan.
- A routing node that crashes or disappears is now logged, counted and shown in node health when its lanes are taken over.
- Lookup endpoints authenticate API keys from a short-lived per-node cache; a revoked, disabled, expired or rotated key is refused within 5 seconds.
- Change events of effective-dated records carry the reason for the change (moved-end, terminated, removed).

## Fixed

- A lake with nothing to do for hours no longer logs a warning every 15 seconds.
- The OpenAPI document is available again.
- On SQL Server, a record changed by hand while an ingest waits for it keeps the newest version's position in the change order.
- An entity that data products, pipelines or lookups read can no longer be deleted, also not from the modelling canvas.
- Saving a row policy on a store that lacks its helpers says what to do instead of failing.
- A key made of several columns is no longer reported as a case collision when only one of its columns repeats.
- Asking for quarantined records of one source returns only that source; filters that cannot apply are refused with a message.
- Dates and instants in the lake's silver tables are typed, so ClickHouse and DuckDB read them. Existing tables need to be dropped and exported again.
- Golden records appear once in the lake, and a late delete after a history collapse no longer removes the row that was kept.
- Golden records with validity periods are no longer skipped for good when all their periods move, and the records they hold back for review are kept.
- A golden record changed by hand while survivorship waits for it keeps the newest version's position in the change order, on both databases.
- A row policy set that the data store refused is no longer recorded as applied, and concurrent saves leave the store with the recorded set.
- On SQL Server, golden-record keys of decimals, floats, money and dates are written the same way on every server, so distinct keys no longer merge.
- On a Postgres store reached as a superuser, survivorship pins can be read after a domain migration, and the restricted reader role keeps no wider access to the mdm schema than it needs.
- Moving a domain to another data store keeps its survivorship pins.
- Saving or approving row policies at the same time can no longer leave the data store with a different policy than the one recorded.
- Migrating UTC date-and-time columns from SQL Server works on a server whose time zone is not UTC, and such defaults are no longer shifted by the server's zone.
- A NATS routing message that cannot be decrypted is kept as a dead letter instead of being dropped, and a briefly unreachable key store no longer uses up a message's delivery attempts.
- A message that fails in two routes keeps a dead letter for each route.
- A message group that times out continues along its route, or along a timeout path the route author draws, instead of a shared channel.
- A dead letter whose message was lost is marked as lost and cannot be replayed as an empty message.
- A stylesheet that runs past its time limit is always reported as stopped, never as an unexpected timeout.
- Late deletes in the lake's silver tables remove only their own copy of a row.
- A failed or abandoned write to the file object store no longer crashes the server or replaces a good file with a truncated one.
- A routing worker that lost its lane to another node no longer publishes its output, so a message is not delivered twice.
- A routing worker that does not stop no longer holds up the other lanes of its route; it is reported in node health.
- A message parked in a recipient's retry queue keeps its classification.
- Replaying the dead letters of one message in two routes delivers both; one could be dropped as a duplicate.
- Without NATS, routing and trigger deduplication no longer slow down as message volume grows.
- A route dry run with a splitter feeding an aggregator completes every group.
- A write to an object store that fails halfway no longer leaves a partial object behind.
- A routing message that crashes its worker is dead-lettered after the channel's maximum attempts instead of being redelivered forever, on Kafka and NATS.
- Messages that fail outside a step, or cannot be decrypted, are retried in order, so a newer message of the same key no longer passes them.
- Every write, manual or bulk, announces its change durably, and the lake and subscribers end on the record's current state even when change events arrive late or out of order.
- A broker that refuses part of a bulk change no longer causes other messages to be stored with the wrong content.
- A lake node that lost its lease while paused can no longer overwrite the newer holder's commits.
- An API key can be sent as a bearer token.
- Data products and governed functions that use substring, left, right or overlay show those columns again to callers cleared for them.
- Moved period ends, terminations, removed periods and superseded versions of effective-dated and History records now reach the lake and subscribers as change events, in order.
- A hard delete of a History record removes all its versions from the lake.

## Security

- A caller who is refused a data product no longer causes any work on the data store.
- A plugin built for another processor is refused before any of its code runs, and the data product OpenAPI document no longer plans on the store's privileged connection.
- Refused unique and primary keys, and table-mode previews, no longer show values or keys the caller may not see.
- Requests from API clients have a size limit that applies before authentication, and a client disabled while sending a request is refused.
- A signed API request can be used once only, across all nodes, and repeated failed sign-ins from one address are limited.
- A merged field is judged by the most sensitive source it can come from everywhere data leaves Primodel, not only by its own classification.
- Data product calls from API clients are rate limited per client, and skipping a delivery dead letter needs authority over every domain it holds.
- An erased record's classified key is kept in the audit log only as a keyed reference that ages out, never in a form that can be guessed.
- Data store error messages that can quote a parameter's value are no longer written to logs or traces.
- Record keys in URL paths no longer appear in traces or logs, and erasing a record leaves only its key in change events.
- Erasing a record removes every version and every source of it from the lake.
- An erasure is audited before anything is removed; if the audit cannot be written, nothing is erased.
- Data classification of query results is derived from a typed query plan on both PostgreSQL and SQL Server, closing several cases where a sensitive column could be classified too low, and the SQL sandboxes refuse a query plan they cannot read.
- Wrong API keys sent in a header or as a bearer token now count toward the authentication failure limit.
- An allowlist API client name that matches more than one client is refused on import, for lookup endpoints and data products.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v10.2.0) — `primodel-10.2.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:10.2.0
```

## v10.1.0 — 2026-11-30

## New

- Administrators can read the health of each node's functions across the cluster through a new platform API.
- Nodes now report the health of their disks, connections, route queues and stalled dependencies.
- Node health now appears in a Nodes view and as badges on the routing screens, and notification targets can opt in to node-health alerts such as a full temp disk or a route queue that is not draining.
- Agents and MCP clients can now read which routes and nodes are unhealthy, and why, for the routes they are allowed to see.
- Credentials can be found, created and updated through MCP.

## Improved

- A node whose temp disk is full now hands its message-routing partitions to the other nodes and takes them back once the space is free.
- Stylesheets in message routes now have limits on size, time and concurrency, which an administrator can change.
- A stylesheet that is larger than 1 MB, or far more complex than usual, is refused with a message that says why.
- A dead-lettered delivery is retried only while its binding still delivers what it was built from, and a bulk retry says which entries it refused and why.
- All trigger entities of a view delivery binding must be in one data store.
- A registered delivery schema marks a merged field as optional when it may be left out, so raising the classification of a source, or turning merging on, can pause a binding whose schema registry does not accept the change until you resume it.
- A delivery whose metadata cannot be read for a moment waits and is sent later instead of being dead-lettered.
- With validity periods, SQL Server now matches dates with sub-second precision in merged records.
- When a server refuses a request, the error says which kind of authentication was sent and where.
- Where an API key is sent is chosen from a list in HTTP steps.
- Domain Owners and Integrators, Data Store Integrators and Routing Operators create and update the credentials they own; a system administrator is no longer needed.
- Work is spread evenly over nodes whose names differ in one character, such as Kubernetes pods.

## Fixed

- on a three-replica NATS cluster, routing no longer loses, duplicates or reorders messages when a server is lost or cut off from the network. Crash safety requires `Routing:Nats:StreamReplicas` of 3 or 5; a single-replica stream may redeliver recently acknowledged messages after a server crash.
- a routing partition hand-off no longer redelivers messages the previous owner had already acknowledged.
- A node draining a recipient retry queue now picks up another queue whose owner died as soon as its lease lapses, instead of after finishing its current pass.
- switching off trace-context propagation for a delivery protocol now also stops the trace header being sent on outgoing HTTP requests while telemetry is enabled.
- A rendered data product that returns more rows than the row limit is now refused with a clear error instead of being served as a complete document, and JSON data product responses say when rows were left out.
- A delivery binding receives only the changes of its own entity; it could also receive the changes of other entities in the same data store.
- A delivery binding that starts from now, or is rewound to a point in time, no longer delivers older changes.
- Reading the change log no longer skips rows in rare cases on PostgreSQL, or when more than 500 entities are bound on SQL Server.
- Row policies that use a caller's attributes now apply to data products, table-valued functions and the query workbench, as they already did for records.
- Leaving out the fields a receiver itself supplied also works for merged records on SQL Server.
- Merging with validity periods works for entities with several key columns on PostgreSQL.
- With validity periods, a merged (golden) record could be written with empty values when the end of another record's period was handled in the same batch. Recomputing the record, or a full rebuild, restores the values.
- With validity periods, recomputing a merged record no longer adds a version and a delete event for a gap that has not changed.
- When a period of a merged record is removed, the removal is now in the change log.
- With validity periods, a merged record could keep a gap that ended too early after a neighbouring period was removed. It is corrected at the next recompute or a full run.
- Recomputing a merged record whose period was removed could fail on PostgreSQL stores without the btree_gist extension.
- Merged records with validity periods now accept numeric, date, time, money and flag keys on both databases, whatever the host's regional settings.
- In the lake's silver tables, writing one period of an effective-dated record could remove another period of it. Existing tables of effective-dated or multi-source entities need to be dropped and exported again.
- Lake deletes match keys of every common type, including decimals, dates and instants.
- On PostgreSQL, removing rows by changing a table's mode is now in the change log.
- Merged records kept with history now produce change events, so deliveries and other receivers hear of them.
- On SQL Server, records with validity periods that start on microseconds, or before the year 1753, are now stored and closed correctly.
- When a routing dependency is unavailable, messages with the same key keep their order once it is back.
- A message that cannot be published to the next routing channel right away is held and published in order instead of being overtaken by newer messages.
- A route whose aggregation limit is full no longer stops processing; messages that find no room within 30 seconds are moved to the dead letters.
- A message that reaches a routing channel's maximum delivery attempts on NATS is always moved to the dead letters, also when the node handling it stops.
- A stored API key is sent when an unsaved HTTP or SOAP step is tested or dry run; it was sent empty.
- Client certificates forwarded by a trusted proxy work together with TLS offload.
- A dead letter replayed soon after the message was first sent is delivered, and one that fails again keeps its new dead letter.
- A message whose write takes longer than the redelivery timeout is no longer processed again while the write runs.
- Messages made by a split keep their identity when the original is redelivered, so they are not delivered twice within the deduplication window.
- Dates written to SQL Server targets keep their precision and may be earlier than 1753, and a date key finds its existing row.
- An aggregated group is no longer lost when its publish fails, its node stops or its lane moves, and a redelivered message is counted once.

## Security

- A stylesheet that calls itself without end, or very deeply nested data, can no longer stop a server; the page or message fails instead.
- The audit log is now only for holders of the audit permission. Domain Owners can no longer open it.
- A delivery binding in full mode no longer receives a merged value whose source is classified above the binding's clearance; the field is left out of the message, or null in an Avro message, so receivers must allow for it to be missing.
- A dead-lettered delivery is no longer retried when it holds a value its binding may not receive any more; rewind the binding to build it again.
- Reading a credential's details requires permission on its owner or on a domain that may use it.
- Changing a credential's token URL requires its secret to be entered again.
- Messages waiting in an aggregated group are stored encrypted.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v10.1.0) — `primodel-10.1.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:10.1.0
```

## v10.0.0 — 2026-11-25

## Breaking

- Streaming sources and broker consumers are now message pumps; plugins built for an earlier SDK need the 6.0 release of their package.

## New

- Message routing is generally available and enabled on every installation.
- AI agents connecting over MCP receive a short guide to Primodel's modelling, classification and querying conventions.

## Improved

- Streaming pipelines resume exactly after the last committed message of every lane, including SQL Server, MySQL, MongoDB and Kinesis sources.
- Pipelines on brokers can run several workers at once through Max workers.
- Saving or validating a data product warns when its SQL reads an effective-dated or history entity's raw table, and names the functions to use instead.

## Fixed

- Setting up a SQL Server data store no longer fails when several databases are created at the same moment.
- Iceberg tables written to the lake can be read by DuckDB again after rows were deleted; the delete files now identify the key columns correctly.
- Route validation now checks route-group ownership of channels and recipients in its dry run.
- Payload objects held for claim checks are re-sealed onto the current key version.
- Routing nodes no longer lose partition ownership while taking over many partitions at once, and a slow shutdown can no longer release a partition another node has taken over.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v10.0.0) — `primodel-10.0.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:10.0.0
```

## v9.3.0 — 2026-11-24

## New

- Messages delivered from message routing into an entity are now batched and bulk-loaded, so high message rates no longer cost one database round trip per message.
- Kafka streaming pipelines into append-only entities load directly into the table for much higher throughput.
- Messages a streaming pipeline cannot ingest are set aside with their reason instead of stalling or being dropped, and can be sent to a dead-letter destination and replayed.
- A streaming pipeline pauses itself, with a reason, when too many consecutive messages cannot be ingested.
- Route authors can test-run a route against a sample message and see what each step would do, without delivering anything.
- Kafka and Redpanda sources are streaming-only, and a pipeline can forward its dead letters to a routing channel as well as to a Kafka topic.

## Improved

- Failed Kafka offset commits are now logged and counted instead of being silently ignored.
- Streaming pipelines show a streaming card with readable throughput and lag, and open dead letters use one shared list with the same wording everywhere.
- Errors for a rejected row now name the row number.

## Fixed

- Changes written by message routing now trigger change-driven pipelines and entity-change receivers.
- Kafka streaming pipelines set to append-only now load as append-only.
- A streaming window's position is saved only after its rows are ingested, so a failed ingest no longer skips messages, and a wrong-typed row is set aside on its own.
- The last window of a quiet stream is flushed, resuming a pipeline restarts a faulted stream, and the Kafka connection test uses the configured port.

## Security

- Outbound connections to private hosts now honour the egress allowlist.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v9.3.0) — `primodel-9.3.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:9.3.0
```

## v9.2.0 — 2026-11-24

## New

- Message routing can guarantee delivery per recipient, either at least once or at most once, and deliveries that end in doubt are held as dead letters you resolve with a recorded reason.
- Route groups can retain message payloads for a set number of days, and each message in a journey shows its content with audited view and download.

## Improved

- Encryption keys now upgrade automatically to the strongest available protection, rotate on a schedule, and are retired only when no node or retained message still needs them.
- Message headers and failure reasons are encrypted at rest.

## Fixed

- A failover to another endpoint of the same recipient no longer risks a duplicate delivery under at-most-once.

## Security

- Nodes with stale keys refuse to encrypt, and a locally derived key encryption key is never stored.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v9.2.0) — `primodel-9.2.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:9.2.0
```

## v9.1.0 — 2026-11-24

## New

- Receivers unify HTTP notification, SFTP polling and subscription intake in one place, with a single kind filter and detail page.
- Route groups can share channels so another group can publish into them, without gaining read access.
- Around thirty message-routing operations are available to MCP clients.
- Journey payloads can be viewed formatted, copied in full and downloaded; dead-letter repair supports download, upload and editing.

## Improved

- The routing topology opens at a readable zoom, anchored at the start of the main flow.
- Duration values can be added in routing expressions.

## Fixed

- Concurrent survivorship updates no longer lose a version.
- Raw JSON values are now appended correctly when loading into SQL Server.
- Cross-store migration verification now compares hashes consistently.

## Security

- Route-group boundaries are enforced for recipient resolution and for legacy intake endpoints.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v9.1.0) — `primodel-9.1.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:9.1.0
```

## v9.0.1 — 2026-11-23

## Fixed

- Route changes and recipient updates now reach every running node immediately; previously most were only picked up after a restart.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v9.0.1) — `primodel-9.0.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:9.0.1
```

## v9.0.0 — 2026-11-23

## New

- Credentials can be owned by a data domain, a route group or a data store.

## Improved

- Message routing (beta) journeys are grouped per flow with received and last-activity times; the detail view shows arrival, delivery, content, path and headers, and dead letters use the same view.
- Routing editors use searchable pickers for channels, routes and credentials, with clearer outcome names.

## Fixed

- An unwired "Queued for retry" routing outcome no longer dead-letters a message that is already queued.

## Security

- Clearance is held per data domain only; a data store administrator's previews show values only for domains where they hold a clearance.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v9.0.0) — `primodel-9.0.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:9.0.0
```

## v8.6.1 — 2026-11-20

Maintenance release.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.6.1) — `primodel-8.6.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.6.1
```

## v8.6.0 — 2026-11-20

## New

- Table functions and data products now derive the classification of their output fields from the source fields they read, with reviewed overrides and a lineage view of where each output field comes from.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.6.0) — `primodel-8.6.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.6.0
```

## v8.5.0 — 2026-11-19

## Improved

- Kafka and Pulsar delivery targets use registered connections, picked like any other connection. Existing targets are converted automatically.
- The new-connection dialog lists providers by name in one list, and shows providers whose plugin isn't installed as unavailable.
- Certificate and private-key fields in connection settings accept paste or upload, show type, fingerprint and expiry, and keep private keys write-only.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.5.0) — `primodel-8.5.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.5.0
```

## v8.4.6 — 2026-11-19

## Improved

- Survivorship pipelines are named after the entities they connect, for example "Survivorship: Worker Source → Worker".

## Fixed

- The data quality Range rule editor loads and saves date bounds, and lays out its Min and Max fields correctly.
- Remediation no longer lists the same record twice, closes items when a later load passes the rule, and honours the column and rule filters.
- Pipeline tests show the output of format, compression and encryption steps, keep running past an invalid delivery target, and explain when output is hidden by clearance.
- Creating or updating a pipeline checks permissions before validating it.

## Security

- Pipeline previews, including through the assistant tools, mask columns by where their data comes from, so renamed or computed columns are masked like their sources.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.4.6) — `primodel-8.4.6-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.4.6
```

## v8.4.5 — 2026-11-19

## Fixed

- The Kafka, MongoDB and Pulsar plugins load again; 8.4.4 skipped them at startup.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.4.5) — `primodel-8.4.5-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.4.5
```

## v8.4.4 — 2026-11-19

## Fixed

- Table function, data product and webhook access policies can be managed by their authors without administrator rights, and pick users and API clients from a minimal directory.
- Access policies show existing grants, and granting or revoking access takes effect immediately without leaving unsaved changes.
- A webhook's adapter connection picker lists only connections of the adapter's provider, and saving a mismatched connection is rejected.

## Security

- Updating a table function or data product is authorised against the store it belongs to.
- Change-log status, preview and trim require dedicated permissions.
- The user directory endpoint requires a directory permission instead of any signed-in user.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.4.4) — `primodel-8.4.4-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.4.4
```

## v8.4.3 — 2026-11-19

## Improved

- Table function Test, Validate and Deploy explain each column's derived classification, and name any unclassified source field that hides it.

## Fixed

- Table function arguments are written as @name; tests ask for argument values and bind them, and arguments such as limit work everywhere.
- GraphQL serves the deployed version of a table function, and the editor shows when it has been edited since the last deploy.
- Deploying a table function uses the text in the editor, and older drafts wrapped in $$ are converted automatically.
- Table functions enforce their minimum clearance when deciding who can see them in GraphQL.
- Table function errors explain syntax, parameter and signature problems instead of a generic message.
- Saving a diagram that shows only some entities no longer fails on relationships to entities that aren't on it, and the canvas shows entity names instead of ids.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.4.3) — `primodel-8.4.3-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.4.3
```

## v8.4.2 — 2026-11-18

## New

- Data products can be listed, created and validated through MCP tools and model YAML, with the same access rules as the UI.

## Improved

- Table functions take just the query; Primodel generates the function definition around it.
- Routine background operations no longer flood the audit log; operations a person triggers are still audited.

## Fixed

- Saving a table function twice updates it instead of failing, and a draft that can't be deployed yet says so.
- The model preview shows a classification raised to match a sensitivity tag before the deploy applies it.
- Current-version and as-of functions on multi-source effective-dated entities return each source's row instead of dropping all but one.
- API client authentication failures return a reason code and a correlation id, and the call example matches the client's authentication type.
- The server no longer fails at startup in development mode, and an effective-dating alert no longer fails when it is sent.

## Security

- Failed API client authentication no longer reveals whether a key exists, through either the response or its timing.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.4.2) — `primodel-8.4.2-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.4.2
```

## v8.4.1 — 2026-11-18

## Improved

- The platform's period status column is labelled "Period status", so it no longer clashes with an entity's own Status field.

## Fixed

- The "duplicate business keys across sources" warning no longer counts a key's own history or effective-dated periods as duplicates; it only flags keys that really hold data from more than one source.
- Effective-dated periods with an open start now sort as the oldest period, and changed fields are marked against the period that actually preceded them.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.4.1) — `primodel-8.4.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.4.1
```

## v8.4.0 — 2026-11-18

## New

- Paste or upload keys and certificates in the format you have (PEM, OpenSSH, JWK, PFX or DER) wherever a setting or credential takes key material; Primodel detects the type and shows its fingerprint and expiry.
- Table mode changes can collapse temporal history and multi-source rows, with a preview of exactly what is lost and typed confirmation for lossy moves.

## Fixed

- Retiring a source tag no longer affects keys whose current version comes from another source.
- Turning soft delete on or off now adds or removes the deleted-flag column, and SQL Server counts soft-deleted rows correctly.
- Plugins can no longer store a JSON object or array as empty when reading it as text.

## Security

- A private key is write-only once entered: only its type, size and fingerprint are shown afterwards, and it never appears in pipeline summaries, YAML or API responses.
- Encryption refuses RSA keys shorter than 2048 bits.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.4.0) — `primodel-8.4.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.4.0
```

## v8.3.1 — 2026-11-18

## New

- Field paths can address keys containing dots or slashes with bracket syntax, e.g. translations["white/blue"].
- An MCP tool lists the registered connections a caller may use, so agents can pick a cluster or database for a pipeline step.
- Unnest splits XML repeated elements and Parquet lists the same way it splits JSON arrays.

## Fixed

- JSON objects and arrays mapped to a text field land as JSON text again, instead of being stored as empty. Re-run affected pipelines to restore the values.
- A value that can't be converted to its target type is quarantined with a reason, never silently stored as empty.
- Change-log pruning on large logs no longer times out, and an index is added in the background without blocking writes.
- The lineage toolbar's pipelines toggle is no longer clipped, and edge tooltips show the pipeline name and its status on separate lines.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.3.1) — `primodel-8.3.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.3.1
```

## v8.3.0 — 2026-11-18

## New

- Retire a source tag from a multi-source entity with a preview first; it refuses while a pipeline or survivorship rule still uses the tag, and every retirement is audited.
- Change an entity's table mode (multi-source, soft delete, retention) from the entity page, with a preview of exactly what each change does before it's confirmed.
- On-change schedules can watch specific entities.
- Query Workbench's Promote to SQL source opens the pipeline editor with the query prefilled.

## Improved

- Secret settings show whether a value is set without ever revealing it, in the UI, REST, MCP and YAML.
- Narrowing a text field's maximum length on an empty table is no longer flagged as destructive.
- Multi-source reference and uniqueness rules are explained in the UI and the docs.
- The change log drains a large backlog within hours instead of weeks.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.3.0) — `primodel-8.3.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.3.0
```

## v8.2.0 — 2026-11-18

## New

- A store's change log is pruned automatically after a retention window (7 days by default) when no delivery binding needs the rows.
- System administrators can preview and trim a store's change log from the data store page or through MCP; every trim is audited.
- A new or re-enabled delivery binding starts from now by default, and shows how far back it can replay.

## Improved

- SFTP and S3 sources delete, move or archive a file only after its rows are committed, so a failed run leaves the file in place.
- Pipeline runs, previews and MCP tools check that the referenced connections are still allowed for the caller.
- Startup fails with a clear message when the object store folder can't be written.

## Fixed

- Effective-from and effective-until dates keep their calendar date regardless of the server's time zone.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.2.0) — `primodel-8.2.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.2.0
```

## v8.1.1 — 2026-11-17

## Fixed

- AI features (Copilot, Fix with AI) work behind gateways and firewalls that reject requests without a User-Agent; every outbound call now identifies itself as Primodel.
- AI errors distinguish a rejected API key from a request refused by a gateway or firewall.
- Changing a runtime setting such as the AI API key takes effect on every node without a restart.
- Two concurrent writes that start the same new effective-dated period no longer conflict or deadlock.
- Large CSV and fixed-width files no longer slow down from excessive memory growth while decoding.
- The ingest diff explainer no longer reports every row of a plain or multi-source entity as having a stale hash.
- Dropdown settings no longer appear to have a value selected when none is stored; unset settings show their default.
- The connection editor is wide enough to show its access list without horizontal scrolling.
- The demo data shipped with the getting-started stack matches the generator again.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.1.1) — `primodel-8.1.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.1.1
```

## v8.1.0 — 2026-11-17

## New

- Query Workbench can reveal the masked values of a single result row; each reveal is audited.
- Pipelines have an Unnest transform that emits one record per array element, carrying the parent's fields.
- SFTP and S3 sources can delete, move or archive a file after it has been ingested.
- Kafka steps can pick which registered Kafka connection to use, and change-data-capture sources (Postgres, SQL Server, MySQL, MongoDB) can read from a registered external connection.

## Improved

- Every step setting is a proper form field; steps without settings say so instead of showing a JSON box, and encodings and compression levels are dropdowns.
- The Versions and Sources dialogs open revealed and can pivot to show only changed fields.
- System columns on the Data tab fit their content and can be resized.
- Aggregates, distinct values and counts accept system columns such as `__source`.
- Pushing records into a plain entity is up to 13 times faster.
- The demo seed only adds what is missing, so it is safe to run on an existing demo install.

## Fixed

- Query Workbench reports a timeout as a timeout, with a suggested rewrite, instead of an opaque error, and Fix with AI says when AI is not configured.
- Equal decimal values with different trailing zeros no longer register as a change.
- Unique fields get their unique index when a table is first created or a field is added.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.1.0) — `primodel-8.1.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.1.0
```

## v8.0.0 — 2026-11-17

## Breaking

- SDK contracts improved and consolidated; plugins must be rebuilt against Primodel SDK 4.

## Fixed

- Data grid column-group headers now line up with their columns.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v8.0.0) — `primodel-8.0.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:8.0.0
```

## v7.14.8 — 2026-11-16

## Fixed

- a golden (survivorship) entity with an effective-dated history now correctly carries its data lineage through every read, instead of occasionally showing every field masked or failing with an error.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.14.8) — `primodel-7.14.8-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.14.8
```

## v7.14.7 — 2026-11-16

## Fixed

- Golden (survivorship) records with a sensitive field show the reveal/unmask control again, across every table shape (plain, effective-dated, multi-source, and version history).
- A data-domain migration's content-verification step no longer reports a false mismatch for a row whose only change was in a JSON-typed field.
- An exported lake/Iceberg snapshot writes the real content of a JSON-typed field instead of placeholder text.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.14.7) — `primodel-7.14.7-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.14.7
```

## v7.14.6 — 2026-11-16

## New

- Snake Case and Kebab Case field-mapping operators are available when authoring pipelines.

## Fixed

- Filtering, grouping, or looking up distinct values by a reference field's physical column name now works, not just its display name.
- An invalid filter field name on a data query now returns a clear error message instead of a generic failure, with a suggestion when a close match exists.
- Diagram edges no longer intermittently fail to render when a canvas first loads.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.14.6) — `primodel-7.14.6-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.14.6
```

## v7.14.5 — 2026-11-16

## New

- Added Snake Case and Kebab Case field-mapping operators for pipeline authoring.

## Improved

- The Source filter on the Data tab is now a multi-select panel, so you can filter by more than one source at once.
- SQL editor autocomplete now also suggests an entity's generated functions, not just its tables and columns, and offers a "did you mean" hint for near-miss names.

## Fixed

- Moving a box in a diagram and saving no longer pops up an unnecessary deploy review, and temporal read functions no longer get incorrectly flagged as out of date right after being recreated.
- A record's related-records tab now shows only that record's own related rows, instead of every row in the related table.
- Creating a new entity with a default value on a required field now applies that default correctly, instead of failing the first import that omits the field.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.14.5) — `primodel-7.14.5-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.14.5
```

## v7.14.4 — 2026-11-16

## Fixed

- A field default value is now validated against its declared type before a model deploy applies it, with a clear error naming the field when it doesn't match, instead of a generic failure.

## Security

- Fixed a field default value containing a quote or semicolon from being interpolated unescaped into the generated database schema change during a model deploy.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.14.4) — `primodel-7.14.4-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.14.4
```

## v7.14.3 — 2026-11-16

## Security

- The bundled FHIR, Google Cloud Storage, Azure Blob Storage, Amazon SQS, Amazon SNS and Amazon Kinesis connectors now re-check the destination address when connecting, closing a DNS-rebinding path to internal addresses.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.14.3) — `primodel-7.14.3-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.14.3
```

## v7.14.2 — 2026-11-16

## Security

- outbound connections from these connectors now re-check the destination address at connect time, closing a DNS-rebinding path to internal addresses.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.14.2) — `primodel-7.14.2-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.14.2
```

## v7.14.1 — 2026-11-15

## Improved

- Change detection during loads is faster and allocation-free, and JSON fields are compared in a canonical form, so reordered keys or whitespace no longer count as a change; the first reload after upgrading quietly refreshes stored fingerprints with no change events.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.14.1) — `primodel-7.14.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.14.1
```

## v7.14.0 — 2026-11-15

## Improved

- REST and MCP now accept a JSON or JSONB field's value as either a nested JSON object/array or JSON text when creating or updating a record.
- Ingestion now honours a per-record source, so each record in a batch can carry its own source instead of the whole batch sharing one.
- A new data snapshot now replaces only the sources actually present in that snapshot, leaving other sources' existing records untouched.

## Fixed

- JSON and JSONB field values now come back as proper nested JSON — not as escaped text — in REST responses, GraphQL, MCP, data products, and delivery.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.14.0) — `primodel-7.14.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.14.0
```

## v7.13.6 — 2026-11-15

## New

- A diagnostic explains why an incoming record was or wasn't treated as changed, column by column, without revealing values above your clearance.

## Fixed

- Reloading unchanged data into a multi-source effective-dated table now skips unchanged rows instead of re-comparing every row, so reloads where most rows are unchanged finish much faster; the first reload after upgrading quietly updates stored fingerprints, with no change events.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.13.6) — `primodel-7.13.6-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.13.6
```

## v7.13.5 — 2026-11-15

## New

- GraphQL now rejects unknown query arguments, filter fields, filter operators and type-mismatched filter values with a clear error instead of silently returning unfiltered rows.
- GraphQL exposes every system column an entity's mode carries (hash, sync cursor, created/updated timestamps, version, source, effective-dated bounds, retention expiry, lineage) as read-only fields.

## Improved

- entity mode indicators (effective-dated, history, multi-source, golden, hierarchical, retention, soft-delete) are now shown consistently, with a short explanation, everywhere an entity appears.

## Fixed

- a GraphQL query that joins into an effective-dated entity no longer fails when the joined column isn't text-typed.
- the change-detection fingerprint now normalises timestamps and decimals by declared column type, so the first reload of each effective-dated table after upgrading reports every row as changed once; later unchanged reloads are true no-ops.
- unmasking, updating, deleting, permanently erasing or viewing the version history of a record no longer fails on a multi-source or effective-dated row.
- the Versions dialog now shows whether each period is in the past, in force now, or upcoming (instead of labelling every period "live"), and formats date-only bounds without a timestamp.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.13.5) — `primodel-7.13.5-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.13.5
```

## v7.13.4 — 2026-11-15

## Improved

- Reloading unchanged effective-dated data no longer reprocesses previously terminated periods, so unchanged reloads finish much faster.

## Fixed

- The data lineage flow no longer flickers when the mouse moves quickly across it, and a selected node keeps its highlight while hovering others.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.13.4) — `primodel-7.13.4-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.13.4
```

## v7.13.3 — 2026-11-15

## New

- The lineage diagram now highlights a node's connected edges on hover or selection, shows distinct shapes per node kind, and can display pipelines as edges instead of boxes.

## Improved

- After upgrading, the first reload of tables with date fields or generated columns may report updates on unchanged rows once, as stored row fingerprints are recomputed.
- Ingestion traces now show a complete root-to-finish timeline, including time spent waiting in queue, for healthy runs as well as failed ones.

## Fixed

- Demo data seeding no longer fails on a fresh install when some rows are diverted to data-quality review.
- Reloading data with no real changes no longer repeatedly re-checks every row; a one-time fingerprint repair now also runs automatically when needed.
- Tables with computed (generated) columns no longer fail to load with a database error.
- Opening a record that belongs to a multi-source table no longer shows a "not found" error; an ambiguous record now shows a clear choice instead of a silent failure.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.13.3) — `primodel-7.13.3-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.13.3
```

## v7.13.2 — 2026-11-15

## Improved

- Database spans during ingestion are named by step and carry the parameterized SQL text, so traces show which statement took the time; a setting turns the SQL text off.
- Startup and idle installations emit far fewer traces: plugin loading is a single trace, and the change-outbox relay only traces when it delivers something.
- Loading effective-dated tables is much faster and its cost now scales with the number of changes instead of the size of the snapshot; reloading unchanged data writes nothing.
- Very large effective-dated loads now apply in bounded batches with steady memory use, and resume cleanly after an interruption.

## Fixed

- Telemetry from workers that shut down (for example when autoscaling scales in) is now flushed before exit instead of being lost.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.13.2) — `primodel-7.13.2-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.13.2
```

## v7.13.1 — 2026-11-14

## Improved

- The standard OTEL_EXPORTER_OTLP_* and OTEL_SERVICE_NAME / OTEL_RESOURCE_ATTRIBUTES variables are now honoured, and telemetry identifies the process role and version.
- Background database polling and health-probe requests no longer flood traces on an idle installation; settings turn each back on.

## Fixed

- Composite primary keys now follow the key's declared column order, and existing keys built in the wrong order are rebuilt online on upgrade without touching data.
- Setting an OTLP endpoint now turns on telemetry export, and startup logs whether traces, metrics and logs are being exported and where.
- Environment variables in the Section__Key form now override settings from configuration files, as documented.
- The cursor no longer jumps while typing in the Query Workbench.
- Query Workbench history and saved queries are left-aligned and show the start of each query.
- SQL and other validation errors now show the actual message instead of "Validation failed."

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.13.1) — `primodel-7.13.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.13.1
```

## v7.13.0 — 2026-11-14

## New

- Pipeline and lineage diagrams can be switched between left-to-right and top-down layout.

## Improved

- Relabelling a data source on a large table now runs in the background and can no longer be interrupted by a client timeout.
- SQL Server ingest for effective-dated tables is significantly faster on long correction chains.

## Fixed

- Golden records now refresh their lineage and provenance after a source relabel.
- Incremental and full golden recompute now converge to the same result for effective-dated tables.
- Plain entities now get a physical primary key on their business key, matching their declared schema.
- Non-temporal tables with survivorship merging no longer fail when they lack a supersede timestamp column.
- The relabel guard that refuses a conflicting pipeline now returns a clear error instead of a generic failure.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.13.0) — `primodel-7.13.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.13.0
```

## v7.12.2 — 2026-11-14

## Fixed

- Filtering records of an effective-dated entity by key returns only that record's periods, and the Versions dialog lists them for multi-source entities too.
- Putting a record source in a pipeline's source slot (or the reverse) explains which slot it belongs in, instead of asking for a format adapter.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.12.2) — `primodel-7.12.2-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.12.2
```

## v7.12.1 — 2026-11-13

## Improved

- Recomputing an effective-dated golden record set is much faster and drains a large backlog in a single run, committing as it goes so an interruption resumes rather than starting over.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.12.1) — `primodel-7.12.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.12.1
```

## v7.12.0 — 2026-11-13

## Improved

- Data Store Integrators can see blocking sessions on their data store, and domain Owners can see them with other domains' table names hidden.

## Fixed

- An incremental golden recompute reaches every key that needs it, including keys missing from the golden after earlier interrupted runs, and its retire step no longer scans the whole source.

## Security

- The runtime base image takes the glibc fix for CVE-2026-84243.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.12.0) — `primodel-7.12.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.12.0
```

## v7.11.0 — 2026-11-13

## New

- System administrators can see blocking sessions and lock waits on a data store.

## Improved

- Running recomputes show their current step and progress, and run diagnostics flag a run that has stopped making progress.
- Entity descriptions over MCP list collection (inverse reference) fields.

## Fixed

- A golden record recompute can no longer hang indefinitely: it fails with a message naming the step it was in, and large recomputes drain to completion across successive runs.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.11.0) — `primodel-7.11.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.11.0
```

## v7.10.1 — 2026-11-13

## Fixed

- A golden record recompute no longer stalls and times out at its start when another session is reading the survivorship override table, and its configured timeout now applies to every step.
- Re-checking a data quality rule no longer marks still-failing rows as corrected on multi-source entities, so violation counts and the quarantine queue match the data.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.10.1) — `primodel-7.10.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.10.1
```

## v7.10.0 — 2026-11-13

## Improved

- Effective-dated loads classify periods in the database, so their cost stays flat as tables grow into the millions of rows.
- Rolling upgrades drain traffic before an instance stops, so in-flight requests complete.
- Change events are no longer duplicated when a publish is retried.

## Fixed

- Golden records whose rules use reference fields recompute correctly.
- Recomputing an effective-dated golden record set of tens of thousands of periods completes in seconds instead of timing out, and overlapping recompute requests coalesce.
- A failed change of temporal mode no longer leaves stray columns or functions behind, and leftovers from earlier versions are cleaned up at startup.
- Emptying an entity or re-running a data quality rule no longer leaves stale quarantine findings, so violation counts match the data.
- Several new periods for one record in a single load all reach the lake, not just the last.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.10.0) — `primodel-7.10.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.10.0
```

## v7.9.0 — 2026-11-13

## New

- A "null if empty" value operator for field mappings.
- Versioned and effective-dated entities show one row per record with a Versions link to every version or period, including audited unmasking.

## Improved

- Runs that quarantine many rows finish much faster, and quarantine shows as its own phase with a live count.
- Entity descriptions over MCP include the physical primary key and unique constraints.

## Fixed

- Converting a golden entity to effective-dated keeps one row per period instead of rejecting a second period, and entities converted on an earlier version are repaired at startup.
- The overlap check when converting to effective-dated names the conflicting keys.
- Golden records built from effective-dated sources support periods with no start date (valid since forever).
- An enrichment that matches a lookup row with an empty value now writes an empty (null) value instead of an empty string.
- Effective-dated loads no longer lose field values on new periods that arrive in the same batch as a termination.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.9.0) — `primodel-7.9.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.9.0
```

## v7.8.1 — 2026-11-12

## Improved

- Ingestion publishes its change events much faster, so large uploads finish noticeably sooner.
- Effective-dated ingestion into tables that already hold history is faster.
- The Query Workbench fills the window; results scroll inside the table with a sticky header.

## Fixed

- The Query Workbench store and domain pickers no longer overlap.
- Viewing source variants for a golden record with a composite key no longer fails.
- A survivorship configuration with an over-long description is rejected with a clear message instead of a server error.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.8.1) — `primodel-7.8.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.8.1
```

## v7.8.0 — 2026-11-12

## New

- A Query Workbench for running governed, read-only SQL against a data store, with saved queries and history, also available to AI agents over MCP.

## Improved

- Survivorship configurations and their recompute pipelines can be read, versioned, provisioned and removed over MCP.
- Field layout (groups and order) can be set over MCP and in model-as-code.
- Model diffs report field-level authority and compliance changes.
- Long ingest runs report their phases and progress.
- SQL Server ingestion is substantially faster for plain, multi-source and history tables.
- Field impact analysis is exact for Data Products, table functions and outgoing pipelines.
- The Entities list shows and filters by temporal mode, and lineage edges highlight on hover.

## Fixed

- Loading effective-dated data with several periods per key is fast again: 30,000 rows take about half a minute instead of over 12, and an unchanged re-run takes seconds.
- Switching an entity, including a golden entity, to effective-dated no longer fails, and no longer asks for an effective-from field.
- Model-as-code applies `temporal: effectiveDated` as effective-dated rather than as history.
- Relationship lines reappear in entity diagrams after a referenced entity's key changed.
- A semicolon inside a string or comment no longer makes a SQL statement count as several.

## Security

- On SQL Server, a Data Product or table function column could carry another column's classification when the SELECT list wasn't in table order, so a sensitive value could be returned unmasked.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.8.0) — `primodel-7.8.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.8.0
```

## v7.7.1 — 2026-11-12

## Improved

- SQL sources and targets pick their data store or connection from a list, and a missing one is reported when you validate or save the pipeline.
- A newly queued run starts promptly on a node that has just taken over its work after a cluster rebalance.

## Fixed

- Run history now shows the time spent fetching from the source separately from the time spent queued, so a slow source no longer looks like a busy platform.
- A date or time without a time zone is read as UTC everywhere, so values no longer shift on servers that don't run in UTC.
- Times with a half- or quarter-hour offset (for example +05:30 or −03:30) keep their exact instant.
- Renaming a pipeline's source tag completes correctly even if the server stops partway through.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.7.1) — `primodel-7.7.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.7.1
```

## v7.7.0 — 2026-11-12

## New

- Pipeline lineage. A Flow view shows which systems and pipelines feed each entity, what each change triggers, and where data leaves, with step-by-step expansion. It is also available to agents through an MCP tool.
- An effective-dated entity's end date can be mapped from the source. A supplied end wins over the derived one, inclusive source dates convert automatically, and an overlapping period is quarantined rather than silently adjusted.
- The MCP record query can read past and future slices of effective-dated and versioned entities, and every row carries its period.
- An MCP tool versions a survivorship configuration.

## Improved

- Ingestion is many times faster in every table mode on both PostgreSQL and SQL Server. A 30,000-row update now takes seconds instead of a minute or more.
- Overlapping periods on effective-dated entities in PostgreSQL are now prevented by an index-backed constraint. Existing tables are migrated automatically.
- Every MCP tool returns a clear error with a correlation ID instead of raw internal detail.
- Relationships can be removed through model-as-code, and deleting an entity can remove its relationships.
- The enrich transform declares its lookup entity, can keep unmatched codes as they are, and reports the lookup as a dependency.
- Record pages show field details in a tooltip instead of under every value.

## Fixed

- Retyping a field no longer silently breaks survivorship. References move to the new field, and a recompute never writes empty columns for a missing field.
- Survivorship writes and displays reference fields correctly.
- Pickers never show a missing field or entity as if it were the first option, and saving is blocked until it is fixed.
- Two entities with the same name in different domains no longer break schema changes for the whole store.
- Deleting an effective-dated or versioned entity, and changing its fields, now succeeds.
- Count and aggregate tools apply the same filters as the record query.
- Findings left by quality rules that were withdrawn before upgrading are released automatically.
- A date without a time zone is no longer shifted by the server's time zone when used as an effective date.

## Security

- Updated a CBOR library for a denial-of-service advisory.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.7.0) — `primodel-7.7.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.7.0
```

## v7.6.0 — 2026-11-11

## Breaking

- Range rules on date fields take ISO dates (for example 1920-01-01). A bare year is rejected.

## New

- Effective-dated and versioned entities get generated query functions in the canonical database (as-of, current, periods or versions, and active-or-latest), usable from SQL sources, data products and table functions.
- References to effective-dated and versioned entities resolve to the version in force now, or else the last one that was in force, never a future one.
- Every data domain has a time zone, editable on the domain page and in model-as-code. It defines "today" for effective-dated data. Existing domains default to UTC.
- Field impact analysis shows which pipelines, data products, webhooks, quality rules and references a field change affects, in the field dialogs, the deploy review and the MCP tools.
- The pipelines list has search, filters, grouping and sorting, with views you can share by URL.
- A field's classification is kept at least as high as its sensitivity tags require. A Classification alignment page lists and fixes any discrepancies.
- A normalize-roman-alphabet pipeline operator and a matching database function fold accented and special Latin letters to plain ASCII, with identical results in both.
- An MCP tool lists the classification levels, sensitivity tags and compliance frameworks that fields accept.
- An MCP tool recomputes a golden entity on demand, and another releases the findings of a withdrawn quality rule.

## Improved

- Creating a survivorship configuration provisions its recompute pipeline and fills the golden entity right away, even when the source is already loaded.
- MCP tools accept a field's name as well as its ID.
- The data quality dashboard shows the current state, with blocked and flagged rows reported separately. Flagged rows are marked in the entity's data view.
- Emptying a large entity is much faster.
- The dark theme's tertiary text is easier to read.

## Fixed

- Records whose key includes a date, number or other non-text column open correctly.
- Opening an entity page no longer records a denied lake configuration request for domain owners.
- Survivorship works when the source and golden entities live in different domains.
- Range and pattern quality rules on date fields evaluate correctly. A rule that can't be evaluated against its field's type is refused instead of silently passing.
- Quality-rule findings are released when the rule is withdrawn or a newer version finds the rows clean.
- Golden-record recomputes no longer leave two current versions of a record.
- Unknown compliance framework names are rejected with the list of valid ones.
- The bronze export warning is shown as a plain notice while bronze export is off.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.6.0) — `primodel-7.6.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.6.0
```

## v7.5.0 — 2026-11-10

## Breaking

- Effective-dated entities created before this release must be converted once (the "converge effective-from" action) before they can ingest again; the conversion also updates the pipelines that feed them.
- A unique constraint is now refused on versioned and effective-dated entities, where every version repeats the value.

## New

- Effective-dated entities keep their period in platform-managed "effective from" and "effective until" columns, and an empty start or end means open-ended.
- Effective-dated settings can be expressed in model-as-code and through the MCP tools.
- Changing a pipeline's source tag offers to relabel the rows it already wrote.
- A value-based Referential data-quality rule checks that a field's value exists in another entity, and re-checks when the other entity changes.
- Cross-field data-quality rules can compare dates and text.
- Data-quality rules are evaluated against existing rows when they are created, activated or changed.
- An MCP tool sets classification and sensitivity on existing entities and fields.
- Owners can empty an entity of all its rows.

## Improved

- The data-quality rule list hides superseded and retired rules by default, with a toggle to show them.
- Model-as-code reports attribute changes it cannot apply to an existing entity instead of ignoring them, and picks up display-name renames.
- Lake tables are now named per domain; run a one-time re-export, after which the old tables can be deleted.

## Fixed

- A stored-credential reference that cannot be resolved now fails the request instead of sending it unauthenticated.
- Stored secrets read back consistently across pipelines.
- The OAuth2 grant type is chosen from a list instead of typed by hand.
- Turning multi-source on or off no longer clears field classification, sensitivity tags or unique flags.
- Profiling works on entities with uuid columns.
- The hierarchy view no longer marks a self-reference as broken when the parent exists.
- A diagram shows a newly added existing entity without a reload.
- Filter bar layout on hierarchical tables, and a double scrollbar.
- SQL sources over the canonical store accept regular expressions.
- An offset timestamp mapped into a date field no longer lands a day early.
- Lake commits that are retried no longer leave orphaned files, and the ClickHouse query-back is reliable.
- Schema changes made on one node are picked up by every node.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.5.0) — `primodel-7.5.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.5.0
```

## v7.4.3 — 2026-11-09

## New

- Field mappings can target date fields as Date, keeping the calendar date exactly as written.

## Improved

- Pipeline settings errors name the setting and list the accepted values, and pipeline validation catches every error that saving would.
- Slow database connections report a timeout instead of suggesting a TLS problem, and Db2 gets more time to start.
- The runs summary counts runs that are stuck without being tracked.
- Empty data views show a placeholder that says whether filters are the reason.

## Fixed

- A value a field mapping cannot convert is now quarantined with a reason instead of disappearing, and a run that loses records fails instead of reporting success.
- A snapshot run that lost records no longer deletes existing rows.
- Text values that look like dates are stored exactly as received.
- SQL sources reading date columns no longer produce an unreadable placeholder value.
- Connections configured to allow unencrypted traffic are now honoured when testing and running pipelines.
- Profiling an entity with yes/no fields works.
- Filtering records on an empty value finds empty values.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.4.3) — `primodel-7.4.3-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.4.3
```

## v7.4.2 — 2026-11-09

## New

- Field mappings can set a target field to a constant value.

## Improved

- The runs summary counts runs that are stuck without a queued message separately.

## Fixed

- An HTTP step that uses a stored credential now authenticates with it when tested, and the form no longer asks for the inline fields alongside it.
- A field-mapping step with a misspelled or missing operator argument is now rejected with a message naming it, instead of silently writing an empty value.
- Agents creating entities can set each field's classification and sensitivity tags, and see them when describing fields.
- Buttons on the emergency access page no longer stretch across the page.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.4.2) — `primodel-7.4.2-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.4.2
```

## v7.4.1 — 2026-11-09

## New

- Model files can name an entity's hierarchy parent field.
- Ingestion runs left without a queued message are marked failed automatically, and a run can be terminated by hand from the run view.

## Improved

- Model files with an unknown key are rejected with the key's location, and model validation errors explain what is wrong.

## Fixed

- Ingestion into deployments that use S3 object storage no longer fails before writing any rows.
- An ingestion error that retrying cannot fix now fails the run immediately instead of being retried.
- Renaming an entity's physical name now renames its table in place, keeping its data.
- The field-mapping step in the pipeline editor shows field names instead of identifiers.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.4.1) — `primodel-7.4.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.4.1
```

## v7.4.0 — 2026-11-09

## New

- HTTP pipelines send a default `User-Agent: Primodel` header, so firewalls that reject requests without one let them through; set the header yourself to override it, or leave it blank to send none.

## Improved

- Credential use grants are chosen by domain name.
- Expired MCP sign-in codes and tokens, and MCP clients unused for 90 days, are cleaned up automatically.

## Fixed

- A credential granted to a domain now appears in the pipeline editor's credential picker for that domain's pipelines.
- JSON Lines files no longer fail to ingest when the storage connection delivers a record in pieces.
- An ingestion run whose data cannot be read now fails with the error instead of appearing stuck; temporary faults are retried a limited number of times (`PRIMODEL_INGEST_MAX_DELIVERY_ATTEMPTS`, default 5).
- Layout of the entity dashboard's field list and of system field names on the model canvas.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.4.0) — `primodel-7.4.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.4.0
```

## v7.3.2 — 2026-11-09

## Improved

- The MCP sign-in consent page shows where access will be sent, so you can tell a local app from a website before you allow it.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.3.2) — `primodel-7.3.2-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.3.2
```

## v7.3.1 — 2026-11-08

Maintenance release.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.3.1) — `primodel-7.3.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.3.1
```

## v7.3.0 — 2026-11-08

## New

- System administrators can monitor the work queue in Primodel (queue depth per shard and worker, backpressure per table), and autoscalers such as KEDA can scale workers on the number of shards under backpressure via `/health/work-queue`, which can be restricted to a separate management port or an address allowlist.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.3.0) — `primodel-7.3.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.3.0
```

## v7.2.1 — 2026-11-08

Maintenance release.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.2.1) — `primodel-7.2.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.2.1
```

## v7.1.4 — 2026-11-07

## Fixed

- Several Primodel instances starting at the same time against a new database no longer crash while preparing the database or race to create the first administrator.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.1.4) — `primodel-7.1.4-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.1.4
```

## v7.1.3 — 2026-11-04

## Fixed

- When MCP client registration is disabled, Primodel no longer advertises it and explains the refusal, and the MCP token endpoint answers malformed requests with 400 instead of 500.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.1.3) — `primodel-7.1.3-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.1.3
```

## v7.1.2 — 2026-11-04

## Fixed

- Every Primodel pod now loads the plugins bundled in its image, including pods started after the plugins were installed, so Kubernetes deployments with per-pod storage no longer come up without drivers.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.1.2) — `primodel-7.1.2-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.1.2
```

## v7.1.1 — 2026-11-04

**Fixed**
- A connection test against a server that never completes a TLS handshake now fails within a bounded, configurable time (15 seconds by default — set `PRIMODEL_CONNECTION_TIMEOUT_SECONDS` to change it) with a clear message, instead of hanging. The same bound applies when a pipeline opens the connection.
- The enterprise demo seed (`PRIMODEL_DEMO_ENTERPRISE=true`) now creates its Db2 and Oracle connections with TLS disabled (the audited plaintext opt-out), matching the demo containers, which listen in plaintext.
- **Existing installs**: if you registered a Db2 or Oracle connection before TLS became the default for these engines and it now fails to connect, either enable TLS on the server, or open the connection's settings and turn on the plaintext opt-out — the same toggle SQL Server's self-signed demo certificate already uses. No migration step is required; this only affects connections that have not been reconfigured since the default changed.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.1.1) — `primodel-7.1.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.1.1
```

## v7.1.0 — 2026-11-03

## New

- Primodel can authenticate to NATS with a username and password, token, creds file or NKey, connect over TLS with your own certificate authority and client certificates, and prefix its NATS streams so several environments can share one broker.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.1.0) — `primodel-7.1.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.1.0
```

## v7.0.1 — 2026-11-03

## Security

- Updated the bundled .NET runtime libraries and database drivers to their latest patch releases.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.0.1) — `primodel-7.0.1-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.0.1
```

## v7.0.0 — 2026-10-31

## Breaking

- Plugins built for SDK 2.x no longer load; install the current plugin releases, which are built for this version.

## Improved

- Extension workers can no longer write records directly; data enters only through governed pipelines.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v7.0.0) — `primodel-7.0.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:7.0.0
```

## v6.4.0 — 2026-10-31

## Breaking

- When a paid licence expires, existing pipelines and data keep running, but creating new pipelines or entities pauses during a twelve-month Transition Period (Enterprise keeps creating within its limits); versions released after that period won't start under the expired licence.

## New

- The free Community edition is limited to ten entities, alongside three pipelines.
- Demo installations show a banner stating they are not for commercial or production use.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v6.4.0) — `primodel-6.4.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:6.4.0
```

## v6.3.0 — 2026-10-30

**New**
- Golden records emit change events like every other entity, so GraphQL subscriptions on a golden entity see merges and removals, labelled by the same change-event rules.
- Change events can carry a business label (for example Joiner, Mover or Leaver) defined by per-entity rules, with a live test that shows the exact event that would be emitted.
- Local accounts carry standard claims and directory attributes (department, cost center, country and more) that row policies can use.

**Security**
- Signing out and in as another user in the same browser tab no longer briefly shows the previous user's data.
- A schema steward can no longer change an entity that belongs to a domain they do not steward.

**Improved**
- Row policies can only use claims that are forwarded to row security, and the allowlist suggests the claims your users actually carry.
- Row-policy history shows what changed in each version and can restore an earlier one, and an approval shows exactly what is being approved.
- System administrators can view every entity's structure, operational status and rule definitions, read-only, without access to its data.
- When single sign-on is configured, the login screen offers it first.
- Errors from authored SQL in table functions and data products show a clear message instead of a generic failure.

**Fixed**
- Saving a diagram that includes entities from several data stores now saves changes on every store, and a relationship between entities on different stores can be created in a single save.
- Saving a schema where a relationship is resent unchanged no longer fails.
- Golden records with more than about 50 fields are now merged by survivorship.
- A golden record is removed once none of its sources has the record any more, and a deleted source record no longer contributes to the golden record.
- After an upgrade, browsers load the new interface instead of a cached old one.
- Removing a relationship between two entities in a single schema save no longer fails.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v6.3.0) — `primodel-6.3.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:6.3.0
```

## v6.2.0 — 2026-10-25

**New**
- Data lake export is now governed: a central clearance level and audience control exactly what leaves to the lake. Fields above the clearance are omitted from the lake schema entirely — never masked, never sent as null.
- Per-entity controls for lake export: a domain Owner can enable "silver" (processed) and "bronze" (raw) export separately. Enabling raw export requires the operator's own clearance to cover the entity's most sensitive field, and shows a warning that raw sensitive data will leave in clear text.
- Row-level security is now applied to lake exports: only rows the lake audience is permitted to see are written, and a row that falls outside the audience is removed from the lake.
- Disabling raw ("bronze") export purges what was already captured. Changing the clearance, audience, or a per-entity toggle automatically evolves the lake schema and data to match.

**Improved**
- The whole interface now uses one consistent design system, with aligned forms, one Save per section and consistent spacing in light and dark mode.
- Controls you are not allowed to use are shown read-only with the reason, instead of being hidden or failing when you save.
- The source variants view handles many sources and fields, with sticky headers, a field filter and a "differences only" toggle; "View sources" on a golden record opens it directly.
- Entities are now addressed in URLs by their stable technical name (for example `/demo/hr/person`), so renaming an entity, domain or data store no longer breaks integrations. Existing display-name URLs keep working but are deprecated.
- Settings are reorganised into sections with one Save per section, and unsaved changes are flagged before you leave a section. Secrets such as API keys and webhooks are handled the same way everywhere, and unset settings show their default value.
- Starting a domain migration first shows the pre-flight result, and the button is disabled while a migration for that domain is running.

**Security**
- The container image's operating-system packages are updated, including the fix for CVE-2026-85091 in zlib.

**Fixed**
- Fixed schema changes being applied as database commands (DDL) against a table that lives on a different data store than the one being changed — this could break schema updates for entities that reference across two canonical stores (e.g., a Postgres store and a SQL Server store).
- A failed domain migration now removes what it copied to the target store and can be retried, and the reason a migration stops before switching is shown.
- Saving notification email recipients no longer removes a stored Slack webhook.
- Resizing a column in a data grid no longer re-sorts it.
- The login screen no longer renders as a narrow column.

**SBOM:** download from the [release page](https://github.com/primodel/releases/releases/tag/v6.2.0) — `primodel-6.2.0-linux-amd64.spdx.json` · `linux-arm64` · combined.

**Signing key:** [`primodel.pub`](./primodel.pub) — verify offline (no Fulcio/Rekor access needed):
```
cosign verify --key primodel.pub ghcr.io/primodel/primodel:6.2.0
```

# Changelog

Customer-facing release notes for the Primodel container image (`ghcr.io/primodel/primodel`). Each version's SBOMs and verification instructions are on its [release](https://github.com/primodel/releases/releases).

## 6.1.0 — 2026-10-16

**New**
- Row-level security is now available for canonical stores on PostgreSQL and SQL Server.

**Fixed**
- Using a regular expression on a case-insensitive text column in your own SQL (table functions, data products, SQL sources) now returns a clear message explaining how to fix it.
- The enterprise demo now grants its personas access to the Customer Relationship domain.

**SBOM and verification:** see the [v6.1.0 release](https://github.com/primodel/releases/releases/tag/v6.1.0).

## 6.0.2 — 2026-10-15

**Security**
- Updated a cryptography library (System.Security.Cryptography.Pkcs) to address CVE-2026-84008 and CVE-2026-70162.

**SBOM and verification:** see the [v6.0.2 release](https://github.com/primodel/releases/releases/tag/v6.0.2).

## 6.0.1 — 2026-10-13

**Fixed**
- Fixed an issue where duplicate copies of a bundled code-editor library could cause the SQL/query editor to behave unpredictably.

**SBOM and verification:** see the [v6.0.1 release](https://github.com/primodel/releases/releases/tag/v6.0.1).

## 6.0.0 — 2026-10-12

**Breaking**
- PostgreSQL 18 is now the minimum supported version for the metadata and canonical databases. Canonical text comparison is now case-insensitive. Existing tables converge automatically on startup; any table whose keys differ only by letter case is reported and left unconverted until the operator resolves the conflict.

**New**
- SQL Server is now supported as a second canonical data store, including migration between providers.

**SBOM and verification:** see the [v6.0.0 release](https://github.com/primodel/releases/releases/tag/v6.0.0).

## 5.2.0 — 2026-10-11

**New**
- Plugin vendor licences (e.g., for certain database driver plugins) can now be accepted directly through configuration, without a separate manual step.

**SBOM and verification:** see the [v5.2.0 release](https://github.com/primodel/releases/releases/tag/v5.2.0).

## 5.1.2 — 2026-10-10

Maintenance release.

**SBOM and verification:** see the [v5.1.2 release](https://github.com/primodel/releases/releases/tag/v5.1.2).

## 5.1.1 — 2026-10-10

**Security**
- Updated base OS packages in the container image and pinned a bundled JavaScript dependency (source-map-js) to close known vulnerabilities.

**SBOM and verification:** see the [v5.1.1 release](https://github.com/primodel/releases/releases/tag/v5.1.1).

## 5.1.0 — 2026-10-07

**Improved**
- AI copilot setting changes now apply immediately, without requiring a restart.
- The AI copilot now separates its explanatory text more clearly from its tool-call output.
- Credential grants are now enforced consistently, and any adapter secret can reference a stored credential rather than only some.
- Reduced memory use when reading and writing Parquet files.

**Fixed**
- Fixed relationship (reference) field values sometimes resolving incorrectly during data ingestion.
- Upsert is now only offered for SQL export targets that actually support it, with case-insensitive column matching applied consistently across every supported database engine.
- A stale governed execution credential is now recovered automatically instead of causing the operation to fail.
- Target column matching for materialized exports is now case-insensitive.

**SBOM and verification:** see the [v5.1.0 release](https://github.com/primodel/releases/releases/tag/v5.1.0).

## 5.0.2 — 2026-10-04

**Fixed**
- Fixed existing data-lake ("silver") tables not evolving correctly against the REST catalog, and ensured they are re-exported automatically after an upgrade.

**SBOM and verification:** see the [v5.0.2 release](https://github.com/primodel/releases/releases/tag/v5.0.2).

## 5.0.1 — 2026-10-04

**Fixed**
- Upgrading no longer strands bundled plugins on an old version — they are now upgraded automatically along with the platform.
- Fixed reference fields not being expanded, and duplicate rows not being removed, in data-lake ("silver") tables.

**Security**
- The outbound-delivery (egress) allowlist is now enforced on every delivery path, and credentials no longer silently continue to be used after their target endpoint changes.

**SBOM and verification:** see the [v5.0.1 release](https://github.com/primodel/releases/releases/tag/v5.0.1).

## 5.0.0 — 2026-10-04

**Breaking**
- Data Product materialization has been removed from the API and UI; its columns are dropped. If you relied on a materialized Data Product, switch to querying it live.
- Egress pipelines using the Govern transform now withhold unclassified fields above the configured ceiling by default, unless explicitly allowed — review any pipeline that relied on unclassified fields passing through.
- Plugins built against a different major version of the Primodel SDK are now refused at load time; upgrade affected plugins to a compatible SDK version.

**SBOM and verification:** see the [v5.0.0 release](https://github.com/primodel/releases/releases/tag/v5.0.0).

## 4.0.3 — 2026-10-02

**Security**
- Updated OpenSSL/libssl3 in the container image to a patched version, closing known vulnerabilities in the shipped OS packages.

**SBOM and verification:** see the [v4.0.3 release](https://github.com/primodel/releases/releases/tag/v4.0.3).

## 4.0.2 — 2026-10-01

**Fixed**
- Fixed an issue with reference-field mappings.
- The web app no longer serves its own shell page in response to requests for API routes that have been removed; such requests now get a proper not-found response.

**SBOM and verification:** see the [v4.0.2 release](https://github.com/primodel/releases/releases/tag/v4.0.2).

## 4.0.1 — 2026-10-01

**Fixed**
- Fixed a migration that could silently drop part of the schema during an upgrade. Affected schema is restored by this release.

**SBOM and verification:** see the [v4.0.1 release](https://github.com/primodel/releases/releases/tag/v4.0.1).

## 4.0.0 — 2026-10-01

**Breaking**
- The "integration" concept has been renamed to "pipeline" throughout the product, including API routes and field names. Update any automation or scripts that call the old `/api/integrations`-style routes or reference "integration" terminology to use the new "pipeline" naming.

**SBOM and verification:** see the [v4.0.0 release](https://github.com/primodel/releases/releases/tag/v4.0.0).

## 3.1.12 — 2026-10-01

**Security**
- Resolved a set of known vulnerabilities in bundled application and web dependencies, including a YAML-parsing library (GHSA-r3ph-w7gj-g6xm).

**SBOM and verification:** see the [v3.1.12 release](https://github.com/primodel/releases/releases/tag/v3.1.12).

## 3.1.11 — 2026-09-28

Maintenance release.

**SBOM and verification:** see the [v3.1.11 release](https://github.com/primodel/releases/releases/tag/v3.1.11).

## 3.1.9 — 2026-09-27

Maintenance release.

**SBOM and verification:** see the [v3.1.9 release](https://github.com/primodel/releases/releases/tag/v3.1.9).

## 3.1.8 — 2026-09-27

Maintenance release.

**SBOM and verification:** see the [v3.1.8 release](https://github.com/primodel/releases/releases/tag/v3.1.8).

## 3.1.7 — 2026-09-26

**Improved**
- Support and sales contact addresses are now support@primodel.io and sales@primodel.io.

**Security**
- The published software bill of materials (SBOM) now lists bundled database driver plugins and their dependencies, improving vulnerability-scan coverage for the shipped image.

**SBOM and verification:** see the [v3.1.7 release](https://github.com/primodel/releases/releases/tag/v3.1.7).

## 3.1.6 — 2026-09-26

Maintenance release.

**SBOM and verification:** see the [v3.1.6 release](https://github.com/primodel/releases/releases/tag/v3.1.6).

## 3.1.5 — 2026-09-26

**Security**
- Hardened log output so untrusted values are always sanitised before they are written.

**SBOM and verification:** see the [v3.1.5 release](https://github.com/primodel/releases/releases/tag/v3.1.5).

## 3.1.4 — 2026-09-26

**Security**
- Vulnerability-scan results for each build stage are now published alongside the final image scan, improving supply-chain transparency.

**SBOM and verification:** see the [v3.1.4 release](https://github.com/primodel/releases/releases/tag/v3.1.4).

## 3.1.3 — 2026-09-25

**Security**
- Resolved eight known vulnerabilities in web application (frontend) dependencies.

**SBOM and verification:** see the [v3.1.3 release](https://github.com/primodel/releases/releases/tag/v3.1.3).

## 3.1.2 — 2026-09-25

**New**
- Signed releases can now be verified with a dedicated signing key, in addition to keyless verification.

**Fixed**
- Corrected a false warning claiming security updates would stop at expiry.
- Fixed data-quality evidence not being purged when an entity is deleted.
- Fixed orphaned retention data and a false-reclaim issue when a pipeline (integration) is deleted.
- Fixed licence/support-period expiry information not being available at runtime due to a missing file in the shipped image.

**SBOM and verification:** see the [v3.1.2 release](https://github.com/primodel/releases/releases/tag/v3.1.2).

## 3.0.0 — 2026-09-22

**Breaking**
- Schema apply/diff requests now carry relationships at the top level (with a separate list of deleted relationship ids), and reject a reference or collection field that has no relationship attached. The older per-field relationship properties are no longer accepted — update any automation that builds these requests directly.
- The Access API now returns capabilities as `{name, description}` objects instead of plain strings.
- Audit log entries now carry a separate target-name field instead of embedding the name inside the target reference — update any code that parses audit entries.
- The table-function and Data Product "execute" actions that were only used by the web app have been removed from the UI; the underlying REST endpoints are unchanged and still work.

**New**
- A single, unified relationship model now covers both entity reference and collection fields.
- Editors can run a governed test of a change before applying it.
- The governed AI assistant (MCP) tool surface now has parity for the Integrator role.

**Fixed**
- Installing a plugin package now clearly shows that it succeeded, instead of appearing to do nothing.
- Fixed several web UI utility classes (including status colors) that were silently dropped from the build.

**SBOM and verification:** see the [v3.0.0 release](https://github.com/primodel/releases/releases/tag/v3.0.0).

## 2.1.0 — 2026-09-08

**New**
- Plugins bundled in the image now install themselves automatically on first startup.

**SBOM and verification:** see the [v2.1.0 release](https://github.com/primodel/releases/releases/tag/v2.1.0).

## 2.0.2 — 2026-09-08

**Fixed**
- Fixed the released image shipping with no plugins installed at all.

**SBOM and verification:** see the [v2.0.2 release](https://github.com/primodel/releases/releases/tag/v2.0.2).

## 2.0.1 — 2026-09-07

**Breaking**
- Plugin packages are now distributed as signed NuGet packages (`.nupkg`) instead of `.zip` archives. A plugin installed before this release will not load after upgrading — reinstall each affected plugin from a 1.1.0 or later package (bundled plugins in the image are already updated).

**New**
- Oracle is now supported as an export target, and Db2 can feed the canonical model as an additional data source.
- Db2 is now a full export target, with schema introspection, scaffolding, and upsert (MERGE) support.
- Connection usage can now be granted to a role without requiring full administrator access.
- SQL connections can specify their own TLS trust settings, with any certificate-validation bypass clearly labeled as such.
- Added visibility and alerting for a growing ingestion backlog, so a slowdown is visible before it becomes an outage.

**Improved**
- The audit log is more readable, and an authorization gate now fails closed instead of open on error.
- The Validate button in the table-function editor now only checks the SQL; it no longer publishes a new version.

**Fixed**
- Fixed bundled database driver plugins that could be installed and marked active but never actually load.
- Several failure conditions that previously gave no information now report a clear, actionable error.
- Fixed a container startup failure caused by incorrect line endings in an internal script.
- Fixed plugin package signature verification referencing the wrong certificate.
- Fixed table functions not appearing under their data domain and not being visible to schema introspection.
- Fixed steward-reviewed/corrected rows not being preserved across snapshots, and reference fields not honoring the target's key type.
- Fixed reference (foreign-key) field values not being included on every read path, only on list views.
- Fixed a bug where saving a connection through the editor could leave it unusable.
- Fixed S3 connections not correctly resolving their endpoint from the configured region.

**SBOM and verification:** see the [v2.0.1 release](https://github.com/primodel/releases/releases/tag/v2.0.1).

## 1.5.0 — 2026-08-30

**Breaking**
- Data stores are now canonical-only; the "external database" data-store type has been removed. Existing external-database connections need to be reconfigured using the newer Connection/export model.
- Webhooks no longer use a separate, webhook-specific authentication layer — senders now authenticate as API clients. Any webhook secret configured the old way needs to be migrated to an API client.

**New**
- A dedicated Connection entity for managing endpoint credentials and settings, with a test/probe button to verify connectivity before saving, and scheduled health checks that alert only when status changes (not on every repeated failure).
- A webhook can now be configured to alert if it goes silent (receives no deliveries) for too long.
- A registered webhook sender's signature convention, header name, and certificate can now be edited after creation.
- A new static API-key authentication type (a token sent in a header).
- Mutual-TLS (mTLS) client authentication, where the client's certificate itself is the identity.
- Common webhook signature-verification conventions used by major vendors are now supported out of the box.
- Connection-scoped permissions, and finer-grained platform capabilities that can be granted independently of full administrator access.

**Improved**
- Literal connection secrets are now encrypted at rest; secret references are stored as pointers rather than copies.
- The API client form now asks only for what each authentication type actually needs, and clarifies exactly what a signature covers.
- The "HMAC" API client authentication type is now called "Signature", and a client can use a preset signature scheme.
- The Data Product editor now opens to the route, test, and activity panels first.
- Input hints now describe the kind of system expected rather than naming a specific vendor.

**Fixed**
- Fixed signature conventions not actually being adjustable, and the "Custom" option not behaving as expected.
- Creating or editing a webhook can now include its sender allowlist.
- Fixed authorization checks that only handled one caller type (user or API client) on endpoints reachable by either.
- The AI copilot now shows a clear "restart needed" message instead of an internal error.
- Fixed opening a saved webhook crashing in some cases.
- The Overview tab is no longer shown before a Data Product has actually been created.

**SBOM and verification:** see the [v1.5.0 release](https://github.com/primodel/releases/releases/tag/v1.5.0).

## 1.4.0 — 2026-08-28

**New**
- Message-based sources (e.g., email, webhooks) can now capture the raw ("bronze") bytes they received, including for batch uploads.
- The data lake's processed ("silver") layer replicates from the change stream per entity, repairs drift on a schedule, and refuses a schema change that would lose data.
- Operators can set a retention horizon for raw ("bronze") lake data; enabling or disabling raw capture is now recorded in the audit log.
- Quarantined records can now show the original source evidence (raw bytes) they came from.

**Improved**
- The data-quality worklist count now appears on its tab even when the current page is empty.
- Raw ("bronze") lake captures now store the exact bytes received, rather than a re-serialized copy.
- Table Functions moved under Data Modelling in navigation; Data Products and Webhooks now have separate pages.

**Fixed**
- Manually deleted records are now tracked durably, so a delete is never lost on replay.
- Fixed a bug that could serve one record's source evidence (raw bytes) as another's.
- Fixed raw source data being reclaimed before the bronze or evidence features finished reading it.
- Table functions are now visible through the governed GraphQL API to every API client (previously invisible to all).
- Entities on external (non-canonical) data stores can no longer be mistakenly included in lake export.
- Webhook delivery to the lake no longer carries its own separate lake credentials.
- Fixed lake replication not resuming correctly after an interruption.
- Fixed lake listings failing on an empty result.
- Table functions now appear in navigation for the role that authors them.
- Fixed a missing-plugin alert that could crash the application at startup; a missing plugin no longer blocks startup.
- Fixed quarantine record updates silently dropping columns.
- Job numbers and version numbers shown in the UI are now accurate.
- Editing a table function's SQL now clears a stale validation error.

**SBOM and verification:** see the [v1.4.0 release](https://github.com/primodel/releases/releases/tag/v1.4.0).

## 1.3.0 — 2026-08-25

Maintenance release.

**SBOM and verification:** see the [v1.3.0 release](https://github.com/primodel/releases/releases/tag/v1.3.0).

## 1.2.1 — 2026-08-24

**Fixed**
- Fixed a uniqueness data-quality rule that incorrectly flagged every row as a duplicate of itself.

**SBOM and verification:** see the [v1.2.1 release](https://github.com/primodel/releases/releases/tag/v1.2.1).

## 1.2.0 — 2026-08-24

**New**
- New data source adapters: FHIR R4, HL7v2, Protobuf, Arrow IPC, OData v4, LDAP/Active Directory, SCIM, MongoDB change streams, DuckDB, and SQLite.
- New change-data-capture (CDC) sources for MySQL (binlog), SQL Server (native change tables), and PostgreSQL (logical replication).
- New export/delivery targets: SQL Server, MySQL, Oracle, ClickHouse, and IBM Db2.
- AS2 transport support for EDI exchanges (S/MIME signing/encryption, MDN receipts), plus X12 and EDIFACT message format support, and a trading-partner management screen.
- Email (IMAP/POP3) as a data source.
- New connectors for Salesforce and Zendesk, both with PII masking applied.
- A new "Data Store Integrator" role that can author governed queries and table functions without needing full administrator rights.
- Author and deploy custom, read-only SQL query functions (table functions), governed and executed with parameter binding, row caps, and timeouts.
- Data Products can run live or be materialized, with automatic sensitivity-classification suggestions for output columns based on data lineage.
- Webhook signature templates for Stripe, GitHub, and Shopify, and a SuccessFactors webhook authentication scheme.
- An activity feed for Data Products and webhooks that never exposes the underlying data values.
- JWT Bearer authentication for HTTP connections.
- A dedicated admin screen for managing credentials, with inline credential creation when configuring a connection, a view of what would be affected before changing or rotating a credential, and zero-downtime credential rotation with an overlapping validity window.
- HashiCorp Vault, AWS Secrets Manager, and Azure Key Vault support for storing secrets externally.
- Alerts when a credential is nearing expiry.
- Self-referencing (hierarchical) entities, for modelling things like org charts or category trees, with keyboard-accessible, virtualized tree views.
- An admin UI for configuring the data lake connection and the outbound-delivery (egress) allowlist, plus Google Cloud Storage and local-filesystem storage options for the data lake.
- Credential pickers now support multi-select instead of free-text entry.

**Improved**
- Endpoint credentials can now be managed by Integrators and Owners, not only administrators.
- Clearer, more specific error messages when an outbound delivery is blocked by the egress allowlist, with guidance on how to fix it.
- SQL query autocomplete and inline validation for canonical data stores, including a dry-run validate option before running a query.
- Credential forms now show the specific fields each connector needs, instead of one generic secret field.
- More reliable data-lake commits on S3 and local filesystem storage.
- Faster loading for large hierarchical entity trees.
- Preview masked output columns before saving a Data Product.
- Pin a survivorship "winner" value directly from its cell; pins apply immediately and can be reviewed and undone later.
- Table function output columns are now detected automatically instead of requiring the author to type them.
- The API client permission editor now scales to many entities instead of showing one giant grid.

**Fixed**
- EDI messages above the configured size limit are now rejected instead of silently truncated, and delimiter characters inside EDI fields are now escaped correctly.
- Fixed AS2 message-integrity checking and MIME parsing issues.
- Domain Owners can now see Configure and field-layout screens that had been incorrectly restricted to them.
- Fixed a startup failure related to the email (IMAP) source.
- SQL validation errors now show the actual database error message instead of a generic "unreachable" message.
- Fixed a gap that let a non-administrator user list credentials without the required role.
- A data-type conversion error during ingestion now quarantines the affected record instead of crashing the whole batch.
- Hierarchy detection now works automatically when an entity has exactly one self-referencing field.
- Fixed a configuration error that could prevent the application from starting.
- Fixed hardware-security-module (HSM) key wrap/unwrap failures, including with certain HSM modules.
- Fixed a key-rotation defect in secret encryption.
- Fixed a crash loop on fresh installs related to secret-encryption key setup.
- Fixed reading/writing relationship-backed reference fields silently doing nothing in some cases.
- Fixed JSONPath record extraction when a secondary field path shares a prefix with the main records path.
- Fixed a disabled placeholder item appearing highlighted as if it were selected.
- Fixed startup failures affecting OData, GraphQL, and webhook endpoints.
- Dangling entity references are now rejected before a schema change is applied, instead of after.
- Dropdown labels now display acronyms correctly instead of a generic name.
- Manual survivorship with no override now correctly leaves the field empty instead of keeping a stale value.
- Extension packages are now verified before being loaded, and a bad extension can no longer stall background processing across the whole cluster.
- Fixed dangling data-lineage provenance badges covering the node above them.
- The data-quality steward view now explains what is conflicting and lets the steward unmask it for review.
- The quarantine dashboard no longer reports an unmeasured signal as a failure.
- Distinguished "no source data available" from an actual data-loss condition.
- Fixed survivorship pins not resolving to the intended field or record in some cases.
- Resolved decisions no longer reappear in the remediation queue; field groups no longer render twice.
- Fixed a valid zero byte-offset being discarded during data-record tracing.
- The conflict queue now refreshes correctly after resolving a pin.
- Browser password managers no longer try to autofill credential or data-store fields.
- Various pipeline-builder, hierarchy-tree, and list-view display fixes (step-card alignment, tree indentation, column resize, no-access vs. empty-list messaging).

**Security**
- Table functions execute as parameter-bound, read-only, row-capped, and timeout-bounded queries.
- Plugin packages are now verified against a trust anchor before loading, and fail closed if verification cannot be completed.
- Data Products now deny access below the caller's clearance instead of masking the result.
- Fixed a race condition that could let a plugin package be activated before its verification had actually completed.
- Discovery tools for OData, GraphQL, and WSDL sources are now enforced as read-only.
- Closed a connection-string injection vulnerability in startup/bootstrap configuration.
- Closed a remote-code-execution vulnerability in the SQL query path available to the Integrator role.

**SBOM and verification:** see the [v1.2.0 release](https://github.com/primodel/releases/releases/tag/v1.2.0).

## 1.1.0 — 2026-08-13

**New**
- Data quality workbench — a triage queue of records needing attention, with in-place remediation (fix & replay, accept, or discard) and history.
- Master data management — multi-source records with survivorship into a golden record, version history, and clear source provenance.
- Governed outbound integrations — an administrator-managed allowlist for where data may be sent.
- Zero-config demo — a one-command sample dataset for evaluating the platform.

**Fixed**
- Numerous data-grid, masking, and workbench usability improvements.

**SBOM and verification:** see the [v1.1.0 release](https://github.com/primodel/releases/releases/tag/v1.1.0).

## 1.0.0 — 2026-08-11

**New**
- Canonical information model — entities, fields, relationships, and data domains, authored visually or as version-controlled YAML.
- Governance — per-domain, cumulative role-based access control; field-level classification and clearance-based masking with audited unmask; an append-only, signature-based audit log.
- Data quality — two-stage validation (per-record and cross-record) with uniqueness, referential, and anomaly rules, batch circuit breakers, versioned rule lifecycle, and a steward workbench (quarantine review, replay, correct, override).
- Master data management — multi-source tables and field-level survivorship (source priority, most-recent, most-complete, manual pins) producing governed golden records with per-field provenance and reconciliation.
- Integrations — scheduled and change-data-capture triggers, source-to-target adapters (SFTP, HTTP, Kafka, database, object storage, email), plus governed push and query APIs.
- Log-based CDC ingestion and governed GraphQL egress.
- Data lineage — trace every value to its source system and ingestion run, and every delivery to its target.
- Governed AI assistant / MCP surface — bound by the same masking, grants, and audit as its user.
- Monitoring and alerting — data-quality thresholds with email and Slack notifications, plus quality trend charts.
- GDPR Article 30 records of processing — annotate fields with purpose, legal basis, and data-subject category; generate a grant-scoped, coverage-aware record and export it.

**SBOM and verification:** see the [v1.0.0 release](https://github.com/primodel/releases/releases/tag/v1.0.0).
