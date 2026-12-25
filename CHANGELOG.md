# Changelog

All notable changes to `@the-cascade-protocol/cli` are documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [0.28.3] - 2026-12-24

No change to any command.

### Changed

- **The README says this CLI runs Cascade Protocol v1,** that v2 support is planned, and where the v2 model is. The npm page shows it from this release.

## [0.28.2] - 2026-11-10

An import now says whether the incoming records name the pod's owner, and a new verb reads whom a record file names before it is imported.

### Added

- **`pod import` reports whether the incoming files name the pod's owner.**
  The import report gains a top-level `patientMatch` object:
  `{ status: 'match' | 'mismatch' | 'unverified', comparedFields, pod: { hasName, hasDob },
  incoming: { hasName, hasDob }, detail? }`. It compares the name and date of
  birth the incoming C-CDA, IHE XDM zip, FHIR or Cascade Turtle files state
  against the owner profile the pod held before the import (normalized name
  comparison, exact date of birth), and is `unverified` when nothing is
  comparable, which includes a first import into a fresh pod. It is computed on
  `--dry-run`, never changes the exit code, never blocks the import, and holds
  booleans, an enum and field names only, never a name or a date. A mismatch
  also prints a warning that names the differing fields.
- **`cascade inspect patient <paths...>`** prints, as JSON on stdout, the
  patient name and birth date each file names:
  `{ files: [{ file, format, incomingPatient: { name?, birthDate? } | null, patientCount }] }`.
  It reads the same inputs `pod import` reads, folders included; a file that
  names no patient (an Apple Health `export.xml`, a lone FHIR resource) reports
  `null`. The output is PHI for an in-process caller: it is written to stdout
  only, has no report option, and must not be logged.

## [0.28.1] - 2026-11-09

The CLI now works fully as a single-file executable: large outputs survive a pipe, and RxNorm ingredient names are bundled with the code.

### Fixed

- **Large outputs are no longer cut off when the CLI runs as a single-file
  executable and its stdout is a pipe.** In a Bun-compiled binary one
  `console.log` call larger than 64 KiB was truncated to 65,536 bytes with exit
  code 0, which broke `--json validate` on directories of roughly 60 or more
  files, `pod conflicts --format json`, `convert` and `reconcile` to stdout, and
  several `advisory` outputs. Every unbounded payload now goes through
  `process.stdout.write`, and `pod conflicts` sets its exit code instead of
  calling `process.exit()` after printing. A test guards the call shapes.
- **RxNorm ingredient names are bundled with the code.** The name table was read
  from disk relative to the module, so a single-file build could not find it,
  silently used an empty table, and gave a medication named only by its RxNorm
  code a different name (and so a different record identifier) than an
  unbundled CLI did. The table is now imported through the module graph, and a
  test bundles the lookup into a directory with no data beside it.

### Removed

- **The Docker image files** (`Dockerfile`, `.dockerignore`, `DOCKER.md`) and
  the README's Docker section. The image was never published to a registry,
  nothing built or tested it, it ran on Node 18 (no longer supported), and its
  documented examples failed for months unnoticed. Use
  `npx @the-cascade-protocol/cli` to run the CLI without a global install.

## [0.28.0] - 2026-10-15

The MCP server's SSE transport now answers only this machine, `pod add-record` writes records that pass `cascade validate` and refuses ones missing a required property, `cascade capabilities` names every command that can reach a network, and the README covers every command.

### Changed

- **README rewritten around what the CLI does today.** The command list now
  covers every registered command, adding `reconcile`, `sources`, `advisory`
  and `agent`, plus a grouped table of all 19 `pod` subcommands. New sections
  on input formats, encryption at rest, the MCP server, advisories and the
  agent, and a link to the generated command reference on cascadeprotocol.org.
  The network statement now names all three commands that can contact a
  network (`agent` was missing).
- **Docker examples fixed.** The image's entrypoint is the CLI, so the
  documented `docker run ... cascade-protocol/tools cascade validate ...` failed
  with `unknown command 'cascade'`. README and `DOCKER.md` now drop the leading
  `cascade`, and `DOCKER.md` no longer claims an image size, platforms, or a
  "no network calls" rule the `agent` command does not follow.
- **The README that `pod init` writes into a new pod** now points to
  `pod import` and `pod profile set-name` instead of telling the owner to edit
  Turtle and the type indexes by hand, fixes the Pod Structure link (it
  returned 404), links the CLI command reference, and drops a link to a
  repository outside the project.
- **`pod import --help`** names every input it accepts (C-CDA and Apple Health
  exports were missing from the one-line description).

### Fixed

- **`pod add-record` refuses a record missing a required property.** It wrote
  a condition with no name, an allergy with no allergen, or a supplement with
  no regulatory status, and `cascade validate` then failed the pod. It now
  reads the required properties for the type from the bundled shapes (the same
  source `validate` uses), names every missing one, exits 1 and writes
  nothing. A blank value counts as missing. Only Violation-level requirements
  are enforced, so a record that `validate` would pass with a warning is still
  accepted.
- **The MCP server reports the package version** in its `initialize`
  handshake and on the SSE `/health` endpoint. Both said `0.2.0`.
- **`pod add-record` writes records that pass `cascade validate`.** Every
  record it added lacked `cascade:schemaVersion`, which the medication,
  condition, allergy and supplement shapes require, so a complete record
  failed validation the moment it was written. It now stamps the same schema
  version the importers do, and the MCP `cascade_write` tool reads that
  version from the same constant instead of its own copy.
- **`cascade capabilities` names `agent` as a command that uses the network.**
  `securityModel.networkCalls` listed only `advisory feed pull` and
  `pod extract`. `agent` sends prompts, and the output of the commands it
  runs, to the AI provider you configure. A test now requires every top-level
  command, including ones registered by another package, to be classified as
  local or network.

### Security

- **`serve --mcp --transport sse` now answers this machine only.** It listened
  on every network interface, and the server has no authentication, so any
  host that could reach the port could call the MCP tools, including
  `cascade_pod_read` and `cascade_write`, against the served pod. It now binds
  `127.0.0.1`, and it refuses (403) any request whose `Host` header is not
  `localhost` or `127.0.0.1`, so a web page cannot reach it by DNS rebinding.
  The existing `Origin` check is unchanged. A port already in use is now
  reported as an error at startup. The stdio transport was never affected.

## [0.27.0] - 2026-09-28

Reading a pod with wellness data cheaply: `pod query --exclude-data-type` (with a `wellness` group that keeps supplements) skips excluded files entirely, `--wellness-series` returns the stored daily series (freshness-checked), and the MCP `cascade_pod_query` tool takes the same options.

### Added

- **`pod query --exclude-data-type <key>`** (repeatable). An excluded data
  type's file is never read, decrypted or parsed, by the `--all` sweep, by
  `--edges` or by `--neighbors`. A key is a data type or `wellness-samples`, the
  retained-sample descriptors; an unknown key is a usage error that lists the
  known ones, and a type both asked for and excluded is named as a
  contradiction. Without the flag, output is unchanged. A key excludes its whole
  file: `heart-rate` also drops the `health:VitalSignReading` records filed
  there by a heart-rate LOINC code (clinical ones included), and
  `body-measurements` the VO2 max readings. On a pod holding a real
  Apple Health import, `--all` excluding the six wellness keys falls from about
  3.2 s and 1.4 to 1.6 GB resident to about 0.5 s and 0.43 GB, and
  `--all --edges` from about 6.7 s and 2.8 to 3.0 GB to about 0.8 s and 0.53 GB.
- **A stored daily wellness series.** For each reading type and statistic, one
  value per local day, chosen by a published rule (watch, then phone, then
  third-party; within one source and device, the most recent import, dated by
  the export's own ExportDate; `src/data/wellness-daily-series-rules.json`, rule
  `wellness-daily-series/2`), each day citing the daily record it was taken
  from, plus a per-source summary (devices, and per reading type the days, first
  and last date). A derived view: a content-addressed JSON attachment described
  by `wellness/series/daily-series.ttl` (provisional location), stamped with its
  rule version, and rebuilt byte for byte from the records. Written at the end
  of `pod import`; `pod import`, `pod reconcile --apply`, `pod add-record` and
  `pod erase` rebuild it when a wellness file it reads changed (compared by
  digest, not parsed), and a pod imported before this release gets one on its
  next `pod reconcile --apply`. The import and reconcile reports carry
  `wellnessDailySeries` when the pod has one. A rebuild streams the input files:
  about 1.2 s and 0.5 GB resident on its own for a real export. Run at the end
  of an import it raises that import's measured peak from about 1.0 to 1.1 GB to
  about 1.4 GB (1.65 GB when re-importing into a pod that already holds it).
- **An Apple Health import records the export it read**: a `prov:Entity` in
  `wellness/samples/samples.ttl`, dated by the export's own `<ExportDate>`,
  listing the sample pack of every closed day it held. Importing the same export
  again adds nothing.
- **`pod erase` takes several `--record`** and rebuilds the daily series once,
  after the last. A single `--record` gives the same output as before.
- **`pod query --wellness-series`** returns that view under
  `wellnessDailySeries`, alone or beside `--all` in the same call, after checking
  its bytes against the digest its descriptor states (exit 2 when they differ;
  `null` when the pod has none), and hashing the files it was built from: a view
  they no longer match (written around by an older release or another tool) is
  returned with `stale: true` and `staleReasons`, never as current. Refused
  with `--neighbors`.
- **`--exclude-data-type wellness`**, a group key: every data type whose file
  lives under `wellness/` (read off the data-type registry, not listed) except
  `supplements`, plus `wellness-samples`. One key for a clinical question
  instead of six. It drops whatever those files hold, including the heart-rate
  `health:VitalSignReading` records in `wellness/heart-rate.ttl` (clinical ones
  included) and the VO2 max readings in `wellness/body-measurements.ttl`. It
  deliberately keeps `supplements`, which are stored under `wellness/` but are
  inputs to drug-interaction checks, so a clinical read never silently loses
  them. A type asked for by name and excluded through the group is named as a
  contradiction.
- **MCP `cascade_pod_query` takes `excludeDataTypes` and `wellnessSeries`**, the
  same options as `--exclude-data-type` and `--wellness-series`, resolved and
  read by the same code: the same keys (`wellness` included), the same files
  left unread, the same errors, and the same `wellnessDailySeries` payload with
  its `stale` flag and `staleReasons`. `dataType` is now optional when
  `wellnessSeries` is true, and the response lists the expanded
  `excludedDataTypes`. The tool description tells an agent when to use each.
  Existing calls are unchanged: `dataType: "all"` still reads only the
  registered data types, so it has never read the retained-sample descriptors.
  Both capabilities documents describe the new parameters.

### Changed

- `pod query --all` and the graph behind `--edges` and `--neighbors` no longer
  read `wellness/series/daily-series.ttl`: it describes a derived view, not
  records. Pods without it are unaffected.

## [0.26.0] - 2026-09-28

Apple Health sleep sessions, blood pressure, VO2 max and basal energy; per-device active energy moves onto the daily activity snapshot, and computed aggregates from an older rule version are replaced in place on the next import. Bundled vocabulary: core 3.12.

### Added

- **Apple sleep sessions.** `pod import` of an Apple Health export now writes
  `health:SleepSession` records to `wellness/sleep.ttl`. Apple records only
  stage segments, so a session is assembled by a published rule: one source's
  segments are one session until a gap of an hour or more, and a run of awake
  segments lasting an hour or more counts as such a gap. Naps are therefore
  separate sessions. A piece with no asleep stage (only in bed, or in bed and
  awake) is not a session; its segments are retained all the same. Stage minutes are summed into the AASM-named totals (Core
  is light, Deep, REM, Awake, Unspecified; in bed is kept apart). A session is
  dated by the day of waking (`cascade:date`), read in the zone the source
  recorded (`HKTimeZone`, then written as `health:timeZone`), else in the
  pod's day zone. Only closed sessions are written: the export must cover at
  least one grouping gap past the session's end. The segments are retained as
  the session's sample group in the day's sample pack, and the session is
  generated by an activity carrying `cascade:version
  "apple-health-sleep-session/1"`. No `health:isMainSleep` is written, since
  Apple supplies none. The rule's parameters live in the wellness rules table.
- **Blood pressure readings.** One `health:BloodPressureReading` per paired
  reading, with flat `health:systolic` and `health:diastolic`, written to
  `wellness/blood-pressure.ttl` and never averaged by day. A reading is built
  from the export's blood pressure `<Correlation>`; the top-level components
  it repeats are counted and skipped (identical copies and repeats at the same
  instant apart). A systolic and a diastolic record from one source with the
  same start and end and no correlation at that instant are paired into one
  reading by a rule of their own, stamped `cascade:version
  "apple-health-bp-pairing/1"` on its generating activity; a lone half is
  counted and not imported. Named by the source's identifier on the
  correlation when it has one, else by a digest of its own fields.
- **VO2 max estimates.** One `health:VitalSignReading` per estimate, never a
  daily series, filed in `wellness/body-measurements.ttl`, with
  `clinical:measurementMethod` mapped from HealthKit's `HKVO2MaxTestType`
  (health v2.12) and no LOINC code. The pod router now files a reading that
  carries no LOINC code by its SNOMED CT `fhir:code`.
- **Basal energy.** A daily sum per device of basal energy burned, as
  `health:basalEnergyKcal` on a per-device `health:DailyActivitySnapshot`.
- The `--report` JSON's `wellness[]` gains `sleep`, `bloodPressure`,
  `readings` and `migratedAggregates` counts, and each file entry
  `recordsMigrated`.
- The pod router files a `health:VitalSignReading` coded with a heart-rate
  LOINC code in `wellness/heart-rate.ttl`, as it already did for HRV and body
  measurement codes.

### Changed

- **Per-device active energy is written as `health:activeEnergyKcal` on a
  per-device `health:DailyActivitySnapshot`,** beside basal energy, instead of
  a `health:DailyVitalReading` coded only LOINC 41981-2, which health v2.12
  says means energy burned of any kind. This changes existing output, so the
  daily aggregation rule goes to version 2 (`apple-health-daily-aggregate/2`).
  The record keeps its name.
- **A computed aggregate from a superseded rule version is replaced in
  place.** Computed aggregates are a rebuildable cache stamped with their rule
  version, so when an import computes an aggregate at a name the pod holds
  from an older version of the same rule, it replaces it and counts it
  (`migratedAggregates` in the report) instead of reporting a collision. A pod
  imported with 0.24 or 0.25 is therefore migrated by importing an export
  again; nothing needs recreating. Records a source supplied (ActivitySummary
  days, workouts, blood pressure readings, anything named by a source
  identifier) are never replaced. A reading written the old way that is not
  re-imported stays filed in `wellness/activity.ttl`.
- Each wellness file's records are released once that file is written, which
  keeps a large export within a 384 MB heap.
- A retained sample pack whose day holds no computed aggregate but does hold a
  closed sleep session is now written, and `wellness/samples/samples.ttl` now
  describes every pack written.

**Bundled vocabulary: core 3.11 to 3.12**, synced from spec. No new term: `cascade:ExportManifest` now carries `dct:identifier`, a random version 4 `urn:uuid` minted for each export, and `cascade:ExportManifestShape` checks it (at most one is a Violation; presence and form are Warnings, since earlier manifests lack it). Additive; no converter change.

## [0.25.0] - 2026-09-27

C-CDA record names stay the same across re-downloads, encryption headers with a repeated member name are refused, and the bundled vocabulary moves to health 2.12 and clinical 1.21.

### Fixed

- **A header with a repeated member name is refused.** A header in which any
  JSON object contains the same member name twice is malformed, and is now
  refused before any key is derived (pod encryption specification 4.1).
  Until now the reader kept the last occurrence, as `JSON.parse` does, while
  another reader may keep the first, so the same header could open differently
  in two tools. The rule holds in every object of the header, and names are
  compared after their escapes are decoded. The check is part of the pass over
  the header text that already checks how numbers are written.
- **`pod import` refuses an input inside the pod that reaches out through a
  link.** An input path that is inside the destination pod as written (before
  any link is resolved) is now read through the pod path chokepoint on any pod,
  encrypted or not. `pod import <pod> <pod>/notes/x.ttl` where `notes` links
  outside the pod used to read the outside file as an external document; it
  is now refused, naming the refusal, and nothing is imported (pod encryption
  specification 8). Inputs outside the pod are unchanged.
- **An identity-collision split keeps the pod's record on the minted IRI.**
  When an arriving record shared its minted IRI with a different record the
  pod already held, the record with the smaller content fingerprint kept the
  IRI, so the pod's own record could be moved to a new subject during an
  import. The pod's record now keeps it and the arrival moves; with no pod copy
  involved the choice is by fingerprint as before, independent of input order.

### Changed

**Bundled vocabulary: health 2.11 to 2.12, clinical 1.20 to 1.21**, synced from spec. health adds `health:isMainSleep` and `health:basalEnergyKcal`, widens `health:sourceIdSpace` to the daily aggregate classes, removes the wrong LOINC annotation from `health:vo2Max`, and checks that a blood pressure record holds one systolic and one diastolic value (warning). clinical drops the `clinical:VitalSign` domain from `clinical:measurementMethod`. Additive: every graph that validated before still does. No converter change.

- **Tests run the shared Pod encryption vectors.** A new suite runs every
  entry of `conformance/pod-encryption/vectors.json` against the code in this
  repository: every positive fixture with every key (and the key that must no
  longer open it), every header vector with its stated outcome, and every file
  system vector. The repository's own copy of the manifest 1.1 Pod fixture
  (`tests/fixtures/pod-encryption-v1.1`) is removed; it was byte-identical to
  the conformance fixture `positive/ts-produced-v1.1/pod`, which the tests now
  read.

**C-CDA section narratives are named from the document set, and a
re-download no longer renames them.** Measured on two downloads of the same
document set from one EHR, seven weeks apart: 0 of 385 section narratives kept
their name, because the name was built from the per-download document id
(`ClinicalDocument/id`, new on every download) and from the import batch label
(by default the downloaded file's name). A narrative is now named from:

- the document set, `ClinicalDocument/setId` (read like any other HL7 id), and
  the document id only when a document states no set. 25 of the 26 documents
  in that measurement kept their `setId` across the two downloads and bumped
  `versionNumber`;
- the section code;
- a digest of the narrative under a canonicalisation that drops the markup an
  EHR regenerates on every download: element `@ID`s (on `table`, `caption`,
  `tr`, `td`, `content`, `paragraph`, `footnote` and the rest), `footnote` and
  `footnoteRef`, and `@styleCode`. A section whose clinical text changed gets a
  new name, where it used to become a second text on its predecessor's
  subject; two sections with one code and different text in one document are
  now two records rather than one subject holding both.

The import batch label (`--source-system`, or the file name) is no longer part
of the name, so one document imported under two labels names its narratives
once. This renames section narratives in FUTURE imports only; nothing already
in a pod is renamed, so the first import after upgrading adds one copy of each
section narrative under its new name.

**The C-CDA id-reuse disambiguator hashes stable clinical fields only.** When
one `<id>` is claimed by statements that disagree clinically, each claimant is
named from the id plus a fingerprint of its content. That fingerprint was of
the whole element, and in the same measurement 22 of the 344 records named
this way were renamed between downloads with their clinical content unchanged
(17 encounters, 3 lab reports, 2 medications), led by narrative reference
pointers (`code/originalText/reference/@value`, `text/reference/@value`),
visit wrappers nested in lab panels (`component/encounter`) and author
organisation addresses. It now hashes the claimant's code, status, effective
time, value, negation, dose, route, product, participants and similar clinical
fields, and those of the statements nested in it (a problem's status
observation included; nested encounters and nested orders and fills excluded),
with narrative pointers, the ids of things a statement names, template versions,
addresses and phone numbers stripped inside them. The statement's own `text`,
its authors and its performers are not read. Claimants that disagree
clinically still split, and so do claimants that differ only in status (a
problem active and resolved, a medication active and completed): folding them
would give one record two status values. A statement that cites a record by id and
states nothing clinical (a medication's bare `<encounter>` link to its visit)
no longer counts as a contradicting claimant, so the cited record keeps its
plain id name. A record whose id is unique in its document is not affected: a
new test pins the name of every such record in every committed C-CDA fixture
(165 records) against the build before this change.

## [0.24.0] - 2026-09-26

The Apple Health wellness import (daily records from `export.xml`, with each day's samples retained) and the pod identifier (`cascade:podIdentifier`, minted once and used to name records). Bundled vocabulary: core 3.11.

### Added

**Apple Health wellness data: `cascade pod import <export folder>` now reads
`export.xml`.** Until now an Apple Health export brought in its clinical
records and none of the watch or phone data, because `export.xml` (4.6 GB in a
real export) was skipped. It is now read by a streaming aggregator in one pass
(a real 4.6 GB export, 5.9 million aggregated samples over 4,378 closed days,
imports in about a minute with a peak RSS under 0.9 GB, and completes with the
heap capped at 384 MB), and written as daily wellness records under health v2.11:

- **Computed daily aggregates**, one record per (source, device, metric,
  statistic, closed day), for steps, heart rate (minimum, average, maximum),
  resting heart rate, walking heart rate average, HRV (SDNN), respiratory rate,
  blood oxygen, body mass and active energy. The metric list, units, codes,
  statistics and target file are data (`src/data/apple-health-wellness-rules.json`),
  read by one function. No winner is picked across sources: the watch and the
  phone counting steps on one day are two records.
- **Only closed days are aggregated**: a day is written once the export's
  coverage (its `<ExportDate>`) ends strictly after the day does, so importing
  the same export twice leaves every file byte-identical.
- **Days are cut in the pod's `cascade:dayZone`**, never in the offset the
  export prints (Apple renders every timestamp in the exporting device's current
  zone). When the pod states no zone, the first import sets it from the majority
  `HKTimeZone` in the export, else the importing machine's zone, and the import
  report says which rule applied.
- **Samples are retained before anything is derived from them.** Each closed
  day's samples are kept as one compact JSON pack (packed columns per series),
  content-addressed under `attachments/sha-256/` and written as soon as the day
  is computed. Inside it, samples are filed by aggregate group (type, source,
  device) under the group's sample digest. `wellness/samples/samples.ttl`
  (provisional location) describes each pack, the groups it holds
  (`dct:hasPart`), and a node per group named from its sample digest. Every
  computed aggregate points at its GROUP with `prov:wasDerivedFrom` (never at
  the day's pack, which changes whenever any series of the day does, so one
  aggregate name always carries the same triples) and at the rule and its
  version with `prov:wasGeneratedBy`.
- **The report counts what it passes over**: records the export lists more than
  once with identical content (`duplicateRecords`, written once), names that
  arrive with different content (`collisions`, never merged), and every
  `<Record>` type this release does not read (`unreadRecordTypes`, per type).
- **Each wellness file is registered in the private type index under every class
  its records carry**, and listed in `index.ttl`.
- **Names follow D-WELLNESS-1**: an aggregate is named by the digest seed over
  the pod subject, id space, device, metric, statistic, UTC interval and a
  digest of its samples; a source record carrying its own id is named from it.
  The pod subject is the pod's own identifier (`cascade:podIdentifier`, below),
  minted and written before the first name is computed, so the same export
  imported into two pods gives two disjoint sets of names.
  Both seeds live in `src/lib/identity.ts`. Samples nested in `<Correlation>`
  are skipped (they also appear at top level), and the per-export memory address
  in Apple's device string is stripped before anything is digested.
- **Source records**: Apple's own `<ActivitySummary>` days (named by date; the
  all-zero pre-1970 sentinel rows are dropped), `<Workout>`s (no routes), and the
  `health:Device`s the records reference.

Records land in `wellness/heart-rate.ttl`, `hrv.ttl`, `body-measurements.ttl`
and `activity.ttl` per the pod structure, and devices in `wellness/devices.ttl`
(provisional). A `health:DailyVitalReading` is filed by its LOINC code, and
`pod import` and `pod reconcile` now share one router, so a later import or
reconcile rewrites each record into the file it was written to.

Not yet built: sleep sessions, blood pressure readings, basal energy, VO2 max.

**Every pod has one identifier, minted once (core v3.11).** `pod init`, plain
and `--encrypt`, now writes `cascade:podIdentifier` on `<#me>` in the
owner-only `profile/extended.ttl`: a random lowercase version 4 UUID in
`urn:uuid:` form, typed `xsd:anyURI`. It is the naming subject for any naming
rule that includes a pod subject, so two pods never mint the same name for the
same thing. A pod created before this release gets one the first time a
command needs it, written before anything is named from it; after that it is
only ever read back, never recomputed. `ensurePodIdentifier` in
`src/lib/pod-identifier.ts` is the only writer: it appends one statement, keeps
every other byte of the profile, replaces the file atomically (owner-only), and
creates `extended.ttl` and the `rdfs:seeAlso` link from `card.ttl` when a pod
lacks them. A profile holding two values, a malformed value, or Turtle that
does not parse is refused with a typed error and nothing is written. It is
never written to `card.ttl` and never appears in a FHIR export; a whole-pod
copy (`pod export`) keeps it in `extended.ttl`, so a restore keeps every name.

**`pod doctor` checks the identifier.** A pod without one is a notice, not
damage (exit code unchanged); `--write` mints it. Two values, a malformed
value, or one stated on the public `card.ttl` are refused (exit 1) for a human
to resolve, since records may already be named from one of them. The JSON
report gains a `notices` count and a `notice` finding status.

### Fixed

- **`pod import` and `pod reconcile` no longer crash on a pod holding a large
  bucket.** Appending with `push(...items)` threw `RangeError: Maximum call
  stack size exceeded` once one file held more than about 200,000 quads (one
  year of daily heart rate does). Every such append in `src/` is now a loop, and
  a test keeps the spread form out.
- **Wellness buckets are no longer loaded into the reconciler.** It has no
  matcher for them; a clinical import or `pod reconcile` now leaves them unread,
  and a write that routes a record into one is additive, never a replacement.
- **The type index and `index.ttl` are read by parsing.** A substring check
  matched the commented example in the file `pod init` writes, so
  `wellness/heart-rate.ttl` was never registered.
- `pod reconcile`'s undo and `pod add-record` file records through the same
  router as `pod import`; `pod info` counts wellness records as records, not
  days; a time zone alias (`US/Pacific`) counts as the zone it names when the
  day zone is chosen; Ctrl-C during a wellness import removes its encrypted
  scratch directory, and the next import sweeps any left by a killed one.

### Changed

**Bundled vocabulary: core 3.10 to 3.11** (`core.shapes.ttl` 1.10), synced from
spec: `cascade:podIdentifier` and `cascade:PodIdentifierShape` (at most one
value, `sh:Violation`; the lowercase version 4 `urn:uuid` form, `sh:Warning`).
Additive: every graph that validated under core 3.10 still does.

## [0.23.0] - 2026-09-26

Pod path safety: reads and writes inside a pod refuse symbolic links, and the encryption header
reader follows the pod encryption specification's strict number and text rules. Also ships
`--rotate-dek`, `pod doctor`'s re-key recovery, and version 1.1 headers for new encrypted pods.

### Security

**Pod reads and writes refuse symbolic links below the pod root.** Every read
and write of a file or folder inside a pod (records, settings, the encryption
header, attachments, walkers, import, export, extract, the MCP write tool,
advisory state and re-key staging) now resolves its path through one
chokepoint that checks each existing component with `lstat` and refuses a
link, refuses `..` and paths outside the pod, confirms the resolved path is
under the pod root, and opens files without following a link or blocking.
Before, a record file or container folder that was a link was followed: a read
returned the linked files' records, and a write could land outside the pod.
The pod root itself, and its ancestors, may still be links. A refused read
fails the command as a file it could not read (exit 2); a refused write names
the file and fails the command. `pod export` refuses a pod holding a link or
special file (`reason: "symlink-in-pod"`, exit 2).

**A `settings` folder that is a symbolic link makes the pod encrypted.** It was
read as "no header, not encrypted" when nothing was behind the link, so a
writer could treat an encrypted pod as plaintext. The pod is now encrypted and
its header refused (`manifest-malformed`), whether or not a header is behind
the link.

### Fixed

**The header reader checks how `t`, `m` and `p` are written.** They must be
plain decimal digits; `3.0`, `1e0`, `6.4e1`, `-0` and `"3"` are refused as
malformed, as the specification requires, instead of being read as the integer
they denote. The header is decoded as strict UTF-8: an invalid byte sequence,
or a byte order mark, refuses the header instead of being replaced with
U+FFFD.

### Added

**`cascade pod passphrase set <pod-dir> --rotate-dek`: a new data key, and
every sealed file re-encrypted under it.** A re-wrap changes only which
passphrase opens the data key; anyone who opened the pod before could have kept
the key itself. With `--rotate-dek` the pod gets a new data key and a 1.1 header
with exactly one wrap, for the new passphrase; other wraps are dropped. Both
passphrases come from `CASCADE_POD_PASSPHRASE` and `CASCADE_POD_NEW_PASSPHRASE`
only (a missing one is exit 1, `passphrase-missing`, nothing touched). A
re-encrypted copy is built beside the pod, verified with the new passphrase
file by file against the original's plaintext hashes, and swapped in with two
renames in the parent directory; on any failure the pod is left as it was. If
the process is killed part way, the next run of the command or
`cascade pod doctor --write` finishes or undoes it; at every point exactly one
of the two passphrases opens the pod. Symbolic links and special files inside
the pod are refused. `--json` prints `podDir`, `manifestVersion`, `wrapCount`,
`createdAt`, `dataKeyRotated` and `resources` (files re-encrypted). See
`docs/pod-encryption.md`.

**`cascade pod doctor` finds an interrupted re-key.** It reports the folders an
interrupted `--rotate-dek` left beside the pod (dry run, exit 1) and rolls back
or completes it with `--write`, without a passphrase.

### Changed

**`docs/pod-encryption.md` points at the specification.** The encryption
format is now specified in the protocol specification's `pod-encryption.md`
(version 1.0, Draft), so this document no longer restates the header schema,
its rules and the reader limits; it links the spec section for each and keeps
what is specific to this tool: commands, passphrase handling, `--json` output,
exit codes and `reason` strings, error messages, and where each rule lives in
the source. It also states the format's disclosed limitation (sealed files are
not bound to their paths), shows how to run the `conformance` repository's
pod encryption harness against this tool, and drops a stale limitation:
`pod conflicts` and `pod resolve` are encryption-aware.

**New encrypted pods get a version 1.1 header.** `pod init --encrypt` and
`pod encrypt` now write `settings/encryption.json` as version 1.1 with one
passphrase wrap (`label: "primary"`, `createdAt` set when the pod key is
created) instead of 1.0. Version 1.0 headers are still read, and still migrated
by `pod passphrase set`. A reader that only understands 1.0 cannot open a pod
created by this version.

## [0.22.0] - 2026-09-25

The first npm release since 0.20.4. The 0.21.0 and 0.21.1 versions were never tagged or
published, so everything listed below, including the entries marked 0.21.1, ships in 0.22.0.

### Changed

**An import that does not reconcile states its `--source-system`.** One file
into an empty pod (or `--no-reconcile`) wrote the converter's records with no
`cascade:sourceSystem`, so the next reconciling import read them back under the
placeholder `existing-pod`, and could persist that placeholder as if it were
provenance. The label is now stated on every such record, and the reconciler
never writes a placeholder (`existing-pod`, or the bucket path `pod reconcile`
read a record from) as a record's `cascade:sourceSystem`.

**`pod conflicts` says "Trust-preferred record:"** where it said "Surviving
record:", since both candidates now stay in the pod. The JSON field is still
`survivingRecordUri`.

**An unresolved conflict keeps both of its records.** A dose, frequency or
status disagreement the reconciler declines to settle (and any group the
opt-in cross-provenance guard flags) used to be written back as ONE record,
the trust winner, with the other folded into it: the losing side's record left
the pod before anyone had answered the question, and survived only as a string
on the queue row. Both records now stay, each marked
`cascade:reconciliationStatus "unresolved-conflict"`, with no `cascade:mergedFrom`
between them, until the conflict is answered. Pods with unanswered conflicts
hold more records than before (the pathology corpus's medication-chain scenario
goes from 5 medications to 9), and the conflict row is unchanged.

### Fixed

**A recorded conflict resolution is now carried out.** `pod resolve` wrote the
owner's decision to `settings/user-resolutions.ttl` and nothing read it back,
so the next `pod reconcile` or `pod import` asked the same question again and a
"keep this one" answer only took effect through a separate, unlinked
`pod retract --superseded-by`. Recorded resolutions are now an input to every
reconciliation (`runReconciliation`'s new `userResolutions` option):

- an answered conflict is never raised again, and a row an earlier run
  re-queued is cleared (`pendingConflicts.clearedByResolution`);
- `--keep source-a` / `--keep source-b` is carried out as the same
  `workbench:Retraction` + `workbench:supersededBy` overlay `pod retract`
  writes, in `annotations/retractions.ttl`, with `prov:wasDerivedFrom` the
  resolution record and `cascade:autoResolved true`. Both records stay;
- `--keep both` keeps both records and supersedes neither.

An answer covers the RECORDS it was given about, not every later record under
the same conflict id (the id is a match key). `pod resolve` now records
`cascade:candidateRecords` for every choice, `--keep both` included. A group is
settled only when the answers that bear on it name every one of its records; a
record no answer names (a third source under the same key) raises a NEW
conflict, naming only that record against the records the answers left
standing, under an id of its own (`<key>::pair-<digest>`) so that answering it
adds a decision rather than replacing the first. An answer whose discarded
record is not in the pod does not settle the pair it no longer describes.

Resolutions recorded by an earlier CLI carry no candidate records. A keep-one
answer from then still applies, because its kept and discarded records name the
pair. A `--keep both` answer from then names no record at all, so its question
is asked again once; answering it records the candidates.

The decision log holds one row per conflict id: when the same conflict is
answered twice, the last answer replaces the first, and
`pod conflicts --resolved` shows only that one.

The overlay's IRI and timestamp are derived from the resolution, so a second
run writes nothing and a pod rebuilt from the same records plus the same
`user-resolutions.ttl` gets the identical overlay. `pod reconcile --json` and
`pod import --json` report a `userResolutions` block (answered conflicts,
supersessions, overlays written). `pod resolve` says that the decision takes
effect at the next reconcile, and its `--json` result names the command
(`appliedBy`). A resolutions file that exists and cannot be read stops
`pod reconcile` and `pod import` at exit 2, as the conflict queue does.
`pod retract` is unchanged.

### Added

**`cascade pod passphrase set <pod-dir>`: change an encrypted pod's passphrase.**
Re-wraps the pod's data key under a new passphrase in one atomic write of
`settings/encryption.json`; no resource file is read or written. The current
passphrase comes from `CASCADE_POD_PASSPHRASE` or a hidden prompt, the new one
from `CASCADE_POD_NEW_PASSPHRASE` or a hidden prompt entered twice; neither is
accepted on the command line or printed. The current passphrase must open a wrap
before anything is written, the new manifest is read back and proven to open to
the same key before it replaces the old one, and every refusal leaves the
manifest byte-identical. A copy of the pod made before the change still opens
with the old passphrase.

**Encryption manifest version 1.1.** KDF parameters move into each passphrase
wrap, and each wrap gains a `label` and a `createdAt`. Every command now reads
both 1.0 and 1.1 through one normalized reader, and refuses a manifest version
it does not know as written by a newer tool. Every command that writes the
header writes 1.1; `pod passphrase set` migrates 1.0 in memory. See
`docs/pod-encryption.md`.

### Fixed

**The encryption manifest's KDF parameters are bounded before any key is
derived.** `settings/encryption.json` is plaintext, and its Argon2id parameters
were used as found, so one edited number made every open allocate gigabytes or
run for hours before the passphrase was checked. The reader (1.0 and 1.1) now
refuses a manifest outright when the file is over 65536 bytes, when it holds more than 16 wraps or more than 6
passphrase wraps, or when any passphrase wrap asks for `m` above 131072 KiB or
below `8 * p`, `t` outside 1 to 6, `p` outside 1 to 4, a salt that is not
canonical base64 of exactly 16 bytes, a `wrappedDek` that is not canonical
base64 of exactly 60 bytes, or a `kdf` other than `argon2id`. The refusal names
the field and not the value. Every manifest this tool writes is inside the
limits, and `buildPassphraseManifest` now refuses parameters outside them. See the limits table in
`docs/pod-encryption.md`.

**A malformed or newer encryption header is no longer reported as a wrong
passphrase.** Opening a sealed pod reported every header problem (bad JSON, a
strictness rule, a version this tool does not read) with reason
`passphrase-incorrect`. The header is now parsed before a passphrase is asked
for, and two reasons are added: `manifest-malformed` (bad JSON, a strictness
rule, a reader limit, or an unreadable header) and
`manifest-version-unsupported` (a version, or only wrap kinds, this tool does
not read). `passphrase-incorrect` now means only that the header parsed and no
wrap opened. **JSON consumers matching on `reason` may now see the two new
values**, including for a bad header with no passphrase set, which was
previously `passphrase-missing`. The exit code is unchanged: all of them are
exit 2. See the reason table in `docs/exit-codes.md`.

**`pod encrypt`, `pod decrypt` and `pod doctor --write` rewrites survive a
power cut.** Their per-file atomic write renamed a temporary file over the
target without an fsync, so after a power cut the rename could be on disk
before the data, leaving the target empty or partial with the old bytes gone.
The write now fsyncs the temporary file, renames, then fsyncs the directory,
using the same directory fsync as `pod passphrase set`. Measured cost on macOS
(where Node's fsync is a full flush): about 8 ms per file, about 0.12 s per
encrypt or decrypt pass on a 20-file pod. `pod import` does not use this write
and is unchanged.

**The encryption header must be a regular file, and is read with a bound.**
The header's size guard trusted the size of the path, which a device (size 0,
endless bytes) or a FIFO (size 0, blocks until a writer appears) defeats, so a
link to `/dev/zero` at `settings/encryption.json` read without bound and a FIFO
there hung every command. The header is now opened without blocking and
without following a symbolic link, its kind is checked on the open handle, and
anything but a regular file (a symbolic link, dangling or not, a FIFO, a
device, a directory, a socket, or a `settings` directory that is a link) is
refused as a malformed header (`manifest-malformed`). At most 65537 bytes are
ever read, whatever the handle reports. A dangling link at the header path now
marks the pod as encrypted and is refused, where it was read as "not
encrypted".

**Every write of the encryption header is atomic and durable.** `pod init
--encrypt` and `pod encrypt` wrote `settings/encryption.json` with a plain
write, so a crash mid-write could leave a truncated header over a pod that was
still plaintext, which every command then refused as malformed. The header is
now written through the same helper as `pod passphrase set` and the resource
rewrites: a new temporary file (create-new), fsync, rename, fsync of the
directory. A temporary header left in `settings/` by a killed earlier write is
removed by the next header write.

**A 1.0 encryption header reads with the labels its migration writes.** The
normalized reading of a 1.0 header gave every wrap `label: null`; its first
passphrase wrap now reads as `"primary"` and every other wrap as `null`, which
is what migrating it to 1.1 writes. The `by` rule is now documented and pinned:
an empty `"by"` makes the header malformed, and a non-empty kind this tool does
not implement is skipped.

**Keys and passphrase bytes are zeroed sooner.** The encoded passphrase bytes
are zeroed once the KEK is derived; the KEK is the derivation's own output
rather than a copy; `buildPassphraseManifest` zeroes its KEK; the decrypt step
zeroes its intermediate plaintext, so an unwrapped key leaves no second copy;
`pod init --encrypt`, `pod encrypt` and `pod decrypt` zero the pod key when
they finish. The model server `pod extract` starts no longer inherits
`CASCADE_POD_PASSPHRASE` or `CASCADE_POD_NEW_PASSPHRASE`.

**`pod reconcile --report <file>` now writes the file on a pod with no
reconcilable records.** That branch printed its report and returned before the
write, so the file was never created.

### Changed

**Medication status is classified by one shared table, not a hand-written set (0.22.0).**
Whether a medication is still being taken now comes from `cascade-knowledge`'s
`medication-status-lifecycle` and `medication-status-synonym` families, vendored
verbatim in `src/knowledge/medication-status.snapshot.json` and read by one
classifier, `src/lib/medication-status.ts` (every FHIR R4 MedicationRequest and
MedicationStatement status code to active, stopped, paused, unknown or entered-in-error,
plus legacy spellings and free text). `scripts/sync-knowledge-from-cascade-knowledge.mjs`
re-syncs it; `npm run check:knowledge-drift` (and a new `vendored-knowledge` CI
job) fails when it drifts. The reconciler's status split now asks the table
whether each side says the medication ENDED (stopped or entered-in-error):

- `not-taken` (any case or punctuation) now counts as ended. Before, it was read
  as active, so a `not-taken` record merged silently with an `active` one; it is
  now a status conflict.
- Statuses that only the synonym table recognizes now count as ended: `dc`,
  `dcd`, `d/c`, `stop`, `off`, and any status containing `discontinu`,
  `no longer`, `not taking`, `ceased`, `cancel`, `finished`, `expired`,
  `former`, `previously`, `prior med`, `past med`, `in the past`, `history of`,
  `hx of`, `historical`, `continued off` or `inactive`.
- Negated phrases count as ended, not active: `not active`, `not currently`,
  `never started`, `not started`, `never taken`, `did not start`. The bare words
  `prior` and `past` are not in the table, so `prior auth pending` and
  `past due` stay unknown rather than ended.
- `on-hold` (and `held`, `hold`, `suspended`, `on hold`) is its own class,
  `paused`. The split treats it as not ended, exactly as before.
- `entered-in-error` still counts as ended, so it merges silently with a
  `stopped` record of the same drug, as before this change.
- Case and punctuation variants of the old set (`Entered in error`,
  `NOT_TAKEN`) now match; before, only a lower-case, trimmed exact string did.
- An absent status is now classified `unknown`, not `active`. The split outcome
  does not change: an absent side still conflicts with a stopped side and still
  merges with an active one, because the split fires only when one side says the
  medication ended and the other does not.

**Shapes synced to spec d819bc2: core v3.9, health v2.9, clinical v1.19 (0.21.1).**
A catch-up sync of three releases spec published between 2026-09-05 and 2026-09-08,
which this repo never pulled; the vendored-shapes CI gate had been red since the
bump with no PR open to show it. health v2.9 adds `health:allergenCode` and
`health:manifestationCode` (IRI-valued, repeatable, optional) so a coded allergen
and a coded manifestation have somewhere to go; clinical v1.18 makes
`clinical:allergyType` and `clinical:criticality` writable on
`health:AllergyRecord` by dropping a domain on a deprecated class; clinical v1.19
rules the declared `clinical:` spellings canonical for the medication effective
dates and the condition abatement and category, opening a migration window with
two `sh:Warning` spelling shapes; core v3.9 mints nothing and adds
`cascade:ExtendedProfileShape` for the pod owner's name on `profile/extended.ttl`.

Every release is strictly widening and every new constraint is at `sh:Warning`,
so no converter behavior, fixture or expected output changes. Two consequences
are deliberately left to their own changes: this repo still writes
`health:startDate` and `health:endDate` on medications, so its output now raises
the new migration warning against its own bundled shapes; and the FHIR Patient
builder still reads `cascade:PatientProfile` only, so it emits a Patient with no
name even though the name now has a declared home.

**Shapes synced to spec 9b13ae4: clinical v1.17, coverage v1.6, core v3.8 (0.21.1).**
clinical v1.17 stops `sh:node` escalating the Warning-severity status bindings to
Violation on the six document subtypes (the warnings now fire named from
target-class shapes); coverage v1.6 admits `cascade:AIExtracted` provenance on
`InsurancePlanShape`; core v3.8 defines `cascade:PatientReported`, the provenance
individual seventeen shapes already accepted. No converter behavior changes;
validation verdicts on document-subtype statuses soften from spurious rejection
to the intended named warning.

### Added

**The FHIR converters now emit the thirteen predicates clinical v1.16 and coverage v1.5 authored,
so the facts that had nowhere to go stop being dropped.** Every one of these was a written-down
omission on a drop manifest; each manifest entry is deleted in the same change as the emission that
closes it.

`convertEncounter` — a visit record went from nine facts to the resource the server actually sent:

| Source element | Predicate |
|---|---|
| `Encounter.reasonCode` (all of them, `0..*`) | `clinical:encounterReason` |
| `Encounter.hospitalization.admitSource` | `clinical:admitSource` |
| `Encounter.hospitalization.dischargeDisposition` | `clinical:dischargeDisposition` |
| `Encounter.class.display` / `.system` | `clinical:encounterClassDisplay` / `clinical:encounterClassSystem` |
| `Encounter.participant[]` | `clinical:hasParticipant` → `clinical:EncounterParticipant` nodes carrying `participantName`, `participantRole`, `participantRoleCode`, `participantSpecialty` |
| `Encounter.identifier` (all of them, `0..*`) | `clinical:businessIdentifier` |

The class CODE is unchanged and still emitted: the display is stored alongside it, never instead of
it, because the code is what a round-trip export must restore. `clinical:providerName` is also
unchanged — it is the one-name summary slot an application displays, and the participations are the
full record.

Participation nodes are the first structured sub-node this converter mints, so their IRIs come from
a single chokepoint, `encounterParticipantUri`, and are a pure function of the encounter's subject
IRI and the participation's own stated content. Not the array index, which is a property of the
serialization rather than of the data: FHIR does not promise `participant[]` order across two reads,
and an index-keyed IRI would re-mint a node whose content never changed. Re-import therefore adds
nothing. `tests/encounter-participant-identity.test.ts` proves it across two processes run from two
different working directories against the built artifact, because an in-process check shares a
module cache and one `process.cwd()` and cannot see a defect keyed on either.

`convertClinicalDocument`:

| Source element | Predicate |
|---|---|
| `DocumentReference.status` | `clinical:documentReferenceStatus` |
| `DocumentReference.author` (every one) | `clinical:documentAuthorName` |
| `DocumentReference.authenticator` | `clinical:authenticatorName` |

`docStatus` stays on `clinical:status`. The two status elements are separate because
"entered-in-error" appears in BOTH value sets and means the filing was a mistake in one and the
clinical content is repudiated in the other; a reader seeing it on one shared predicate could not
tell which had been said. Authorship and attestation are separate for the same kind of reason: a
resident writes and an attending signs, and recording the signer as an author asserts they wrote
the content.

`convertCoverage` emits `coverage:status`. FHIR makes `Coverage.status` `1..1` with a required
binding and marks it a MODIFIER element, so a cancelled policy imported indistinguishably from an
active one was a wrong answer to the only question an insurance record is asked. No status is
defaulted anywhere above: a source that states nothing is stored stating nothing.

### Changed

**The encounter reconciler matches on `clinical:businessIdentifier`, keeping a compatibility read of
`cascade:sourceRecordId`.** One visit identifier is written in two spellings — FHIR token form
`{system}|{value}` with the system verbatim on the canonical predicate, and the frozen colon form
`{system}:{value}` with `urn:oid:` stripped on the compatibility one — so the same identifier is two
unequal strings. Identifier sets are therefore intersected PER PREDICATE, each in its own form, and
no code path converts between them. Comparing across the forms fails silently in both directions: it
misses real matches (`urn:oid:1.2.3|X` against `1.2.3:X`) and can manufacture false ones (a
system-less token value containing a colon, read as a colon-form `system:value`). Converters
dual-emit, so pods repaired before this release still converge on the frozen predicate and retiring
it is not yet schedulable.

**Reverse converters read back every predicate the import path writes.** `cascade convert --to fhir`
was discarding the pod's own corrections: `restoreLaboratoryReport` hardcoded `status: 'final'`,
`restoreClinicalDocument` hardcoded `'current'`, `restoreInsurancePlan` hardcoded `'active'`, and
nothing read `clinical:status` or `clinical:verificationStatus` on any type. An amended report, a
superseded filing, a cancelled plan and a REFUTED condition or allergy all exported as the confident
default. Now restored: both DocumentReference statuses, every author, the authenticator, the whole
`Encounter.class` Coding, every reason, the hospitalization pair, every participation with its role
and specialty, the business identifiers split back out of token form, `coverage:status`, and the
wave-1 statuses on Observation (lab and vital), DiagnosticReport, Condition and AllergyIntolerance.
The hardcoded literals survive only as fallbacks for records written before the predicates existed,
on the three elements FHIR makes `1..1`.

**Structural sub-nodes are stored and validated but not counted as records.** A participation is
routed into `clinical/encounters.ttl` beside the encounter that owns it — pods are partitioned by
type and `cascade validate` validates each file independently, so a `clinical:hasParticipant` edge
crossing a file boundary would be unresolvable — and it is excluded from "Records imported", the
per-type summary and the source breakdown. Counting it would have reported one Synthea bundle's 44
visits as 57 encounters.

**Embedded shapes re-synced from `spec`: core 3.6 → 3.7, health 2.7 → 2.8, clinical 1.15 → 1.16,
coverage 1.4 → 1.5.** spec PR the-cascade-protocol/spec#31; tags `vocab/core-v3.7`,
`vocab/health-v2.8`, `vocab/clinical-v1.16`, `vocab/coverage-v1.5`. All 20 files in `src/shapes/`
are byte-identical to `spec` (`npm run check:shapes-drift`), and `VOCAB_VERSIONS` records the
rationale per vocabulary.

What the release makes available to `cascade validate` and to the converters:

| Vocabulary | Added |
|---|---|
| `clinical` v1.16 | `encounterReason`, `admitSource`, `dischargeDisposition`, `encounterClassDisplay`, `encounterClassSystem`; the `clinical:EncounterParticipant` class reached by `clinical:hasParticipant`, with `participantName` / `participantRole` / `participantRoleCode` / `participantSpecialty`; `documentReferenceStatus`, `documentAuthorName`, `authenticatorName`; `businessIdentifier` |
| `coverage` v1.5 | `coverage:status` — FHIR `Coverage.status`, a required binding (`active` \| `cancelled` \| `draft` \| `entered-in-error`) that this vocabulary previously had nowhere to put |
| `core` v3.7 | The `cascade:Attachment` vocabulary for content-addressed binary storage. Bundled so it validates; no converter emits it yet |
| `health` v2.8 | SHACL only — no class or property added, removed or renamed |

`clinical.shapes.ttl` also declares `clinical:status` with a per-class FHIR value set on the five
shapes whose records already carried it, all at `sh:Warning` per the core v3.5 ratchet, and adds
`clinical:EncounterParticipantShape`. `clinical:observationStatus` is deprecated in favour of
`clinical:status`; it was emitted by no converter, so nothing changes on the write side.

Shapes-only in this commit. The converter work that emits the new predicates follows.

### Fixed

**Record `status` now reaches the pod, so an amended result is no longer identical to a final one.**
No FHIR converter emitted the resource's status, on any type that has one. An `amended` Observation
and a `final` one therefore produced byte-identical records, as did an `amended` DocumentReference
and a `final` one. Measured against one real vendor account: 1 amended Observation and 9 amended
DocumentReferences existed in the source and were indistinguishable after import. This is a
correctness distinction rather than an enrichment, and no new vocabulary was needed to carry it.

Emitted now, all on predicates that already existed:

| Source element | Predicate |
|---|---|
| `Observation.status` (lab and vital branches alike) | `clinical:status` |
| `DocumentReference.docStatus` | `clinical:status` |
| `DiagnosticReport.status` | `clinical:status` |
| `AllergyIntolerance.clinicalStatus` | `clinical:status` |
| `Condition.verificationStatus` | `clinical:verificationStatus` |

`clinical:status` carries four of the five because it declares no `rdfs:domain`, states in its own
definition that permitted values are constrained per-shape rather than on the property, and is
already how this repository spells FHIR `.status` on medications. It also gives a reader ONE
predicate to ask for: `convertObservationVital` re-routes non-canonical vitals into
`convertObservationLab`, so a per-branch predicate would mean the same source element landing under
two different names depending on a routing table.

A status is reported and never invented — no converter defaults one — because asserting `final`
about a record whose server never said so is the same defect in the opposite direction. Three
converters that DID default one are corrected below.

**`AllergyIntolerance.verificationStatus` now reaches the pod too**, on `clinical:verificationStatus`,
the same predicate `Condition` writes the same FHIR element on. `confirmed` and `refuted` are
opposite claims about whether the patient is allergic at all, and the pod stated neither, so a
refuted allergy narrowed treatment exactly as a confirmed one would. The field was already in
`allergySubjectUri`, so no IRI moves. The `sh:in` binding on this predicate lives on
`clinical:ConditionShape`, which does not target `health:AllergyRecord`, and nothing in the shape
set is `sh:closed`, so the allergy value set's extra `presumed` code validates.

**Three converters substituted a confident value where the source said nothing, and no longer do.**
An absent `Immunization.status` was imported as `completed`, an absent `Condition.clinicalStatus` as
`active`, and a `Coverage.relationship` that stated no coded value as `self`. A source that said
nothing was therefore stored indistinguishably from a source that asserted the value — the same
honesty defect as the amended/final collapse above, inverted: there the pod under-claimed, here it
over-claimed, on a dose that may never have been given, a problem list where every untyped entry
read as live, and a dependent's policy that read as the patient's own. Each triple is now omitted
when the source states nothing, and free text is not mapped onto a code set, because picking a
member of `ConditionClinicalStatusCodes` or the HL7 SubscriberPolicyholder system out of prose is
the same guess wearing a different hat.

Each shape was checked before the default came out: `health:ConditionRecordShape`,
`health:ImmunizationRecordShape` and `coverage:InsurancePlanShape` all constrain these paths with
`sh:maxCount 1` and a value set, and none asserts `sh:minCount`, so omitting validates. Had one
required the property, removing the default would have been a `spec` question rather than a
converter change.

**A clinical note names its writer and the organization holding it.**
`appendProvenanceQuads` exists precisely to recover the clinician and organization the per-type
converters dropped, and it read `performer` / `requester` / `recorder` / `asserter` /
`serviceProvider` — of which a `DocumentReference` states none. So the one pass built for this
recovered nothing at all for documents, while the source named both outright. It now also reads
`author` (falling back to `authenticator` when a document names no author) onto
`clinical:providerName`, and `custodian` onto `clinical:sourceEHR`. No new vocabulary: both
predicates are ones this pass already emits. The endpoint host still wins over the custodian display
for `sourceEHR`, unchanged, so one source axis does not split into two spellings.

**The `cascade:encounterType` dual-write is retired.**
`clinical:encounterType` became canonical when the C-CDA encounter learned to state its type at all,
and the `cascade:` spelling was dual-written for one release while its readers migrated. All three
readers were in this repository and all three now read the canonical predicate. `clinical:` is
canonical because `clinical:EncounterShape` constrains it and says nothing about the `cascade:` one,
so the retired spelling was a fact no shape could check. Pods written before this release still hold
the old triple; it is inert.

`cascade:sourceRecordId` on encounters is **not** part of that retirement and is not scheduled for
one. It is the cross-transport join key — the predicate the FHIR path writes `Encounter.identifier`
on and the reconciler's encounter matcher keys on — and `clinical:sourceRecordId` cannot take it
over, being `sh:maxCount 1` and already carrying the FHIR server's resource id. Deleting that single
line was measured to turn 12 tests RED across three files.

Two statuses are **acknowledged drops** rather than silent ones, each with a written reason in the
converter. `Coverage.status` has no predicate that can hold it truthfully: the coverage namespace
defines no status property for `coverage:InsurancePlan`, and `coverage:claimStatus` /
`coverage:adjudicationStatus` are domain-restricted to other classes. `DocumentReference.status`
(current | superseded) is a statement about the reference rather than about the document, and
sharing one predicate with `docStatus` would leave a reader seeing `entered-in-error` unable to
tell which element said it. Both need vocabulary. The Coverage case carries a tripwire that fails
the day a `coverage:status` term is authored.

**`Encounter` provider is now selected by declared role, not by array position.**
`convertEncounter` took `participant[0].individual.display` with no role check. On one real account
the first slot held an explicitly non-treating role on 18 of the 52 encounters that have
participants — an authorising physician 16 times, a referrer twice — so the pod named the wrong
clinician with nothing on the record to say so. Selection is now by HL7 v3 ParticipationType
preference (attender, primary performer, secondary performer, consultant, admitter, discharger),
reading both `type[].coding[].code` and `type[].text`, with ties broken by source order and an
unranked participant used only when the encounter names nobody better. The record still carries a
single `clinical:providerName`; emitting every participant with its role needs vocabulary.

**`Encounter` facility falls back to the location when the vendor omits `serviceProvider`.**
`clinical:facilityName` appeared zero times in an entire real pod: the converter sourced it only
from `serviceProvider`, which that vendor never populated, while `location[].location.display` was
present on all 54 encounters (24 distinct clinics). `serviceProvider` is still preferred; the first
non-empty location display is used when it is absent.

`Encounter.class.display` remains an acknowledged drop, documented in the converter. The class
*code* is what the reverse converter needs to rebuild `Encounter.class`, so overwriting it with the
display is not available, and no predicate exists for the display alongside it.

### Identity

`Observation.status` joins the lab Observation content key, per the completeness rule documented on
`conditionSubjectUri`: a serialized field outside the key is a field two records sharing an IRI can
disagree on. This moves IRIs only for id-less lab Observations that differ in status; a record
carrying an `id` is unaffected, and the two fields newly serialized on Condition and
AllergyIntolerance were already in their keys, so no IRI moves there at all. The mechanical audit in
`clinical-identity.test.ts` gained a row for each.

**Removing the three defaults moves no IRI either**, and the reason is structural rather than
lucky: all three identity keys read the RAW source element, never the serialized value.
`immunizationSubjectUri` keys `resource.status` and says so; `conditionSubjectUri` keys
`codeableConceptKey(resource.clinicalStatus)`; `convertCoverage` mints through `mintSubjectUri`,
which seeds from `resource.id` or a hash of the raw resource. The id-less IRIs were captured before
the change and are pinned as literals, so an edit that lets a serialized value back into a key fails
in the suite rather than in a pod. `AllergyIntolerance.verificationStatus` was likewise already
keyed, with a comment anticipating this exact change.

### Tests

`tests/fhir-field-coverage-wave1.test.ts` (27 cases). 16 were observed RED against the parent commit
with `dist/` rebuilt from it; the 11 that pass either way are labelled in place as stability pins or
acknowledged drops and are not counted as evidence. Two further cases in
`tests/clinical-identity.test.ts` were likewise observed RED. The role table was additionally
probed by deletion: removing a single rank entry, and removing the unranked fallback, each turns the
suite red.

`tests/fhir-absent-fields-and-attribution.test.ts` (23 cases) covers the four corrections above. 11
were observed RED before the converters changed; the 12 that pass either way are the stability pins
(a stated status is still emitted, unchanged) and the four identity pins, which had to be green
BEFORE the change for the no-IRI-movement claim to mean anything. One case in
`tests/fhir-field-coverage-wave1.test.ts` was amended: a stability pin in a block titled "a status is
reported, never invented" asserted `health:status` was `active` on a Condition that states no
clinical status, which was the invention itself.

One field-coverage fixture changed. `documentreference.json` named the same physician as `author`
and as `authenticator`, so with either element deleted the other produced the same output and the
differential could not observe the attribution fix at all — the manifest would have described the
fixture rather than the converter. The note is now authored by the resident and attested by the
attending, which is both the ordinary shape of a supervised note and the shape that lets the
instrument see the difference. The rule is written into `test-fixtures/field-coverage/FIXTURES.md`.

Drop manifests: 127 entries to 126 — six flipped to emitted and deleted, five added for narrower
losses the fixes exposed one level down, and `DocumentReference.authenticator` moved from pending to
acknowledged. Pending 67 to 63; acknowledged 60 to 63.

### Fixed

**A radiology report no longer enters the pod as a laboratory report (3.221).**
Every `DiagnosticReport` was dispatched to one converter whose first act was to assert
`clinical:LaboratoryReport`, so a radiology or pathology report was not merely mislabelled but
invisible: "what imaging do I have?" reads `clinical:ImagingReport` and `clinical:ImagingStudy`, and
the record was neither.

`DiagnosticReport.category` now routes the class, on the HL7 v2-0074 diagnostic service section
codes the element is bound to:

| Category | Class |
|---|---|
| `LAB`, `CH`, `HM`, `MB`, `BLB`, `SR`, `TX`, `VR`, `MYC`, `MCB`, `IMM`, `BG`, `OSL`, or absent | `clinical:LaboratoryReport` (unchanged) |
| `RAD`, `CT`, `CTH`, `CUS`, `MR`, `NMR`, `NMS`, `OUS`, `RUS`, `RX`, `US`, `VUS`, `XRC` | `clinical:ImagingReport` |
| anything else (`SP`, `CG`, `PF`, …) | `clinical:LaboratoryReport`, plus a warning naming the category, and NOT `cascade:FullyMapped` |

An absent category still means laboratory: that is what the pod already holds and what an
uncategorised `DiagnosticReport` overwhelmingly is, and retyping those on no evidence would trade
one silent miscategorisation for another.

No vocabulary is added. `clinical:ImagingReport` is ratified in `clinical.ttl` with a shape in
`clinical.shapes.ttl` and was already named in the converter's required-fields table. The third row
is the point of the change: pathology and cytogenetics have no ratified Cascade class, a converter
is not where one gets minted, and so those records say what they are missing instead of being filed
under a class that does not describe them.

Two consequences carried with it. `clinical:ImagingReport` is registered in the pod's `imaging`
bucket — an `rdf:type` no bucket claims falls through to `fhir-passthrough`, so a correctly typed
report would otherwise have been filed as an unmapped Layer 1 record and would not have appeared in
`pod info` at all. And the reverse converter restores both classes to `DiagnosticReport`
(`restoreLaboratoryReport` is renamed `restoreDiagnosticReport`, one function because there is one
FHIR resource); without that arm an imaging report would have been exported as an unknown Cascade
type. Subjects are unchanged: routing picks the class and never touches the identity door.

**A four-series MRI imported as one series stops calling itself fully mapped (3.222).**
`convertImagingStudy` reads the modality from `series[0]` and the retrieve URL from
`series[0].endpoint[0]`, and then asserted `cascade:layerPromotionStatus = cascade:FullyMapped`
regardless, so a partial import was indistinguishable from a complete one. Worse,
`clinical:numberOfSeries` sat next to the single modality saying "4", which reads as a fact about
the study rather than as the count of what was discarded.

A study that states more series than this record represents now carries
`cascade:PendingLayerTwoPromotion` and a conversion warning naming the count
(`kept series 1 of 4`). Both counts are consulted: an inlined `series` array of four, and one
inlined series beside `numberOfSeries: 3`, are the same loss. Single-series studies are unchanged
and still earn `cascade:FullyMapped`.

Only the statement is fixed. The record still carries series 1 alone — emitting every series needs a
decision about how a series is modelled in the pod, and that is sequenced separately. Making the
converter honest is separable from making it complete, and shipping the honesty first is what stops
the loss being silent in the meantime.

One existing test changed rather than being added to: `sampleImagingStudy` in
`tests/fhir-converter.test.ts` declares `numberOfSeries: 3` and inlines one series, and its
`should be annotated FullyMapped` case asserted exactly the claim this removes. The fixture written
to exercise the happy path was itself a partial import calling itself a complete one.

---

## [0.20.4] - 2026-08-21

### Security

**`adm-zip` is bumped past CVE-2026-39244, which was reachable from `cascade convert`.**
`package.json` declared `^0.5.16`, and the advisory (GHSA-xpcp-8h2w-3j85, CVSS 7.5) covers every
version below 0.6.0: `zipEntry.js` allocated `Buffer.alloc(_centralHeader.size)` from the ZIP
central directory's *declared* uncompressed size, with no bounds check and no comparison against
the actual compressed size, before validating the CRC. A ~120-byte archive could declare ~4GB and
get it.

This was not merely present in the dependency tree. `cascade convert` accepts a `.zip`
(`src/commands/convert.ts`), reads it into a Buffer, and the C/CDA converter calls `new AdmZip(...)`
then `entry.getData()` on each `.xml` entry (`src/lib/ccda-converter/index.ts`), and `getData()` is
one of the methods the advisory names. The IHE XDM adapter exists precisely so a user can hand the
tool a ZIP a hospital portal gave them, so untrusted input reaches that allocation by design.

Note that `^0.5.16` could never have resolved to the fix on its own: a caret range on a `0.x`
version pins the minor, so no lockfile refresh would have produced it.

`tests/adm-zip-declared-size.test.ts` pins the behaviour. It asserts on **allocation**, not on
whether the archive is rejected, because the obvious assertion is worthless here: a crafted archive
throws `CRC32 checksum failed` on the vulnerable version too. The difference is that 0.5.16 requested
67,108,864 bytes from a 121-byte file on the way to that outcome, exactly as the advisory describes
(the allocation happens *before* CRC validation, so the payload cannot be rejected early). Both
allocation tests were observed RED on 0.5.16 and GREEN on 0.6.0 before being trusted.

Two things were found while writing that test and are worth recording, since both would have
produced a tripwire that passed while the defect was live. The crafted entry must be named `*.xml`,
or the converter never calls `getData()` on it and the convert-path test is vacuous. And the
measurement must spy on `Buffer.alloc` rather than sample `process.memoryUsage()`, because when the
allocation is followed by a throw the orphaned buffer can be collected before the "after" sample,
which made the convert-path case measure ~0 on a version that demonstrably allocated 64 MB.

### Removed

**`pdfjs-dist` is dropped from `dependencies`.** It was referenced by no source file and appeared
nowhere in the built `dist/`, while carrying a HIGH advisory ("PDF.js: Arbitrary JavaScript execution
upon opening a malicious PDF") into every install of the package. There is no PDF path in the CLI
today; when one is built, the dependency comes back with the code that uses it.

**`@types/adm-zip` is dropped from `devDependencies`.** `adm-zip` 0.6.0 bundles its own
`types.d.ts`, where 0.5.16 shipped none, so the separate stub package is now redundant. Verified by
typechecking with it removed.

Together these take `npm audit --omit=dev` from 15 advisories to 13, and remove both of the two
DIRECT high-severity ones. The remainder are transitive and tracked separately.

---

## [0.20.3] - 2026-08-20

### Added

**A gate that fails when the vendored `src/shapes/` no longer matches the `spec` it was copied
from.** `src/shapes/` is a vendored copy of every ontology and shapes file authored in
[`spec`](https://github.com/the-cascade-protocol/spec), and until now nothing checked that the copy
was current. The existing `tests/shapes-sync.test.ts` checks the bundle is internally consistent,
which is a different question and stays green while the whole bundle is uniformly stale. That gap
is what let the `genomics:hasComponent` correction released in 0.20.1 sit unshipped for roughly
three weeks: the published package told a validator performing no entailment and one performing
RDFS entailment different things about the same star allele.

`scripts/check-shapes-drift.mjs` (`npm run check:shapes-drift`) compares each vendored file against
a `spec` checkout **it walks itself**. It shares no vocabulary list and no code path with
`scripts/sync-shapes-from-spec.sh`, deliberately: a checker that asks the generator what the
generator produced can only confirm the generator is self-consistent. It asserts that every `.ttl`
published under `spec/ontologies/` is bundled here, that every bundled file has an upstream, that
each pair is byte-identical, that both copies parse, and that `VOCAB_VERSIONS` agrees with
`spec/VOCAB_VERSIONS` and with the `owl:versionInfo` each bundled ontology declares. It fails rather
than passes when it cannot check, and refuses to report success from a walk that found implausibly
little.

CI runs it against `spec` `main` on every pull request as the `vendored-shapes` job, so drift fails
the build instead of being found by accident.

No vocabulary changed in this release: all 20 vendored files are byte-identical to `spec` at
core 3.6 / health 2.7 / clinical 1.15 / coverage 1.4 / checkup 3.3 / pots 1.4.

---

## [0.20.2] - 2026-08-20

### Fixed

**A fresh clone reported hundreds of test failures that had nothing to do with the code.**
`npm ci && npm test` on a clean checkout produced 313 failing tests across 65 files, because the
suite has prerequisites that CI satisfies as separate workflow steps and a developer does not:
a built `dist/`, which 25 of those files spawn instead of the sources, and a sibling `conformance`
checkout, which the other 40 read fixtures from. Nothing in the output named either one, so the
repository read as broken.

`npm test` now runs the build first via a `pretest` hook, which removes the `dist/` class of
failure outright. The remaining prerequisites are checked once, before the first test, and report
everything that is missing in a single message naming the exact command to clone or install
it (`tests/setup/preflight.ts`). Missing prerequisites fail rather than skip, so this cannot turn
into the false green the CI skip ratchet already guards against from the other direction.

**Fixture paths did not resolve from a git worktree.** All 42 fixture-backed suites hardcoded
`path.resolve(__dirname, '../../conformance/...')`, which from a worktree points inside the
worktrees directory rather than at the sibling checkout, so working in a worktree meant symlinking
the fixtures into place by hand. Resolution now goes through one helper
(`tests/helpers/conformance.ts`) that falls back to the main checkout's sibling when it is run from
a worktree. `CASCADE_CONFORMANCE_DIR` was previously honored by 5 of the 42 suites; it now
overrides all of them.

No shipped CLI behavior changes; `dist/` output is byte-identical.

---

## [0.20.1] - 2026-08-20

### Changed

**Draft vocabularies re-synced from spec; every draft term now carries `vs:term_status`.**
The five draft vocabularies in `spec` adopted per-term maturity annotations using
[W3C SemWeb Vocabulary Status](http://www.w3.org/2003/06/sw-vocab-status/ns#) (`vs:term_status`,
originating in FOAF): draft terms are `unstable`, terms already marked `owl:deprecated` are
`archaic`. The vendored copies in `src/shapes/` are updated to match. A consumer reading these
ontologies can now ask which individual terms are settled, instead of being told once per file that
the whole vocabulary is provisional. Ontology versions: advisory 1.0-draft.0.2,
evidence 1.0-draft.0.3, genomics 1.0-draft.0.5, workbench 1.0-draft.0.7. None of these vocabularies
is registered in `VOCAB_VERSIONS`, so that file is unchanged.

### Fixed

**`genomics:HaplotypeShape` and `genomics:DiplotypeShape` rejected a valid component variant.**
Not a change authored here: this shape was corrected in `spec` and the vendored copy in this package
was never re-synced, so the fix had not reached anyone installing the CLI. `sh:class
genomics:Variant` on `genomics:hasComponent` is resolved over instances in the DATA graph, so a
component typed `genomics:CopyNumberVariant` was rejected by a validator that performs no entailment
and accepted by one that does — the same star allele valid or invalid depending on the validator.
The acceptable classes are now enumerated with `sh:or` rather than left to subclass inference, per
`validation/index.md` rule S3.

The drift is the more interesting half: nothing checks that this package's vendored shapes match the
spec they were copied from, so a correction can sit unshipped indefinitely. Filed as a follow-up.

---

## [0.20.0] - 2026-08-18

### Added

**`pod add-record --type checkup:SupplementSummary` now has somewhere to write.**
The data-type map registered `clinical:Supplement` and nothing else, so adding a supplement by hand
failed outright with `No known bucket for type checkup:SupplementSummary` and there was no way to
record one at all. `checkup:SupplementSummary` is the patient-facing spelling, and the one carrying
`checkup:regulatoryStatus`, the classification that separates a dietary supplement or an OTC product
from an FDA-approved medication; its SHACL shape has shipped in this package the whole time and only
the route was missing. It is registered against the SAME `wellness/supplements.ttl` the importer
spelling uses, so "show me the supplements" stays one read and a reader does not have to know which
vocabulary the writer happened to use. `pod query --supplements`, `pod query --all` and `pod info`
all reach it, and `cascade validate` selects `SupplementSummaryShape` and reports nothing.

### Fixed

**`pod add-record` writes the datatype the vocabulary declares, instead of a bare string.**
Values arrive as strings, because JSON and a shell both hand one over, and every one of them was
written as a plain literal. A supplement carrying a boolean, a date and a decimal produced five
`sh:datatype` violations from `cascade validate` on a file that still reported PASS, because the
checkup shapes raise datatype at Info. Beyond the report, the pod held dates that sort lexically by
luck and decimals nothing could sum without re-deriving a schema the pod does not carry, and it
disagreed with itself: the same properties written by an IMPORT arrived correctly typed.

The literal is now built at one chokepoint (`src/lib/shape-datatypes.ts`) from the `sh:datatype` the
BUNDLED SHAPES declare for the property, so the writer and the validator cannot disagree and no
hand-maintained table of datatypes exists here to drift from `spec/` on the next sync. A property no
shape declares stays a plain string literal. `xsd:string` stays the short form, since RDF 1.1 makes
a plain literal `xsd:string` already. Lexical values are preserved exactly, so `"12.50"` does not
become `12.5` and a date is not shifted through a timezone. A value that cannot be its declared
datatype (a boolean given as `maybe`, a date given as `2026-02-30`) is REFUSED and nothing is
written, rather than coerced or silently written untyped: the same stance the command already takes
on an unwritable IRI, because the input is the only place either is still fixable. Two invariants
are pinned as tripwires for the next vocabulary sync: every datatype the shapes declare has a
lexical-form check, and no property is declared with two different datatypes.

**A DERIVED reference edge no longer reads as evidence that a re-import is a different record.**
`clinical:parsedIndicationReference` and `clinical:linkedCondition` are stated by no source. The
literal-lifting pass derives them at the END of an import, from a reason the converter captured or
from the UUIDs packed into a `clinical:linkedConditionIds` literal. Reconciliation runs BEFORE that
pass, so the two copies of one record it compares were caught at different stages of one pipeline:
the copy read back out of the POD is post-lift and carries the derived edge (or carries nothing,
because the reason matched no condition and the pass dropped it), while the copy from the BATCH is
pre-lift and carries an opaque placeholder holding the reason's codes, or nothing at all.

Compared as written, those never agree. So the content fingerprint declared them materially
different records that the identity layer had put on one IRI: a false identity collision, a split
onto a second IRI, and an unresolved conflict labelled `differs on
clinical:parsedIndicationReference` for two records identical in everything a source ever said,
source record id included. Measured on the reason-code fixture: three false conflicts, and a pod
that grew from 6 records to 9 on the second import of ONE unchanged file, and again on the third.
A record carrying linked-condition ids reproduced the same defect on `clinical:linkedCondition`.

Both sides are now put through the SAME derivation, and what is compared is the edge set the lift
will actually write. This is deliberately not an ignore-list: dropping the predicates from the
fingerprint would remove the false conflicts and the true ones with them, so two records whose
parsed indications genuinely point at different conditions would compare equal and one would be
discarded as a duplicate. Both directions are pinned by tests. The derivation is the lift's own
(`buildDerivedReferenceResolver`), exported rather than reimplemented, because a second copy would
drift and drift here is indistinguishable from the defect. `DERIVED_REFERENCE_PREDICATES` is the
chokepoint the next derived edge family joins, and a test fails if a predicate is added to it
without a re-derivation to match.

---

## [0.19.0] - 2026-08-17

### Added

**`pod query --include-bookkeeping`, and the default that made it necessary.**
`--all` swept every `.ttl` a pod holds except a short list of plumbing files, and
`settings/pending-conflicts.ttl` and `settings/user-resolutions.ttl` were not on that list. So the
pod's own paperwork about its records was returned AS records: every unresolved conflict and every
decision the user had already recorded arrived in the `other` bucket beside the medications, undated
and with no origin, and the pod grew one more of them each time a conflict was detected or resolved.
A consumer that renders query output as health records rendered the paperwork as mystery records.

Bookkeeping subjects are now excluded from the record output by default and returned by
`--include-bookkeeping`, which exists because the queue is real data a conflict UI has to be able to
ask for. The rule is stated over `rdf:type` rather than over filenames, because what makes a
`cascade:PendingConflict` not a record is what it IS, and a path list only excludes the files someone
remembered to add to it. The enumeration is `BOOKKEEPING_TYPE_IRIS` in `src/lib/pod-read.ts`:
`cascade:PendingConflict`, `cascade:UserResolution`, `solid:TypeIndex`, `solid:TypeRegistration`,
`pim:ConfigurationFile`.

A file that held nothing but bookkeeping produces no bucket at all rather than a bucket reporting
zero, so a pod with conflicts looks like a pod without them instead of growing an empty "Other"
section. For a pod that holds no bookkeeping the output is byte-identical with the flag and without
it. `pod conflicts`, `pod resolve`, `pod reconcile` and `validate` read the settings files directly
and are unaffected.

**`cascade pod reconcile <pod-dir> --undo`: the tier-0 journal is now replayable.**
Tier 0 merges one narrow class of duplicate without asking anyone, and the argument for that is not
that the rule is always right but that the merge stays a fact the pod holds: every one is written to
`settings/tier0-merge-journal.json` with the FULL content of every record it discarded. Until now
that made the merges reversible in principle and by hand. `--undo` replays the journal and puts the
records back:

- **Report first, exactly like the forward verb.** `--undo` alone prints what would be restored and
  writes nothing; `--undo --apply` writes.
- **Restoring withdraws the lineage it reverses.** The surviving record's `cascade:mergedFrom` edge
  is removed along with the merge, so no record reads as both live and absorbed.
- **Running it twice is safe.** The undo is journaled by APPENDING, never by removing the merge
  entry it reverses, so "merged on the 3rd and put back on the 9th" stays a different fact from
  "never merged" and a second run has nothing outstanding to do.
- **A pod that has moved on is refused per entry, not per run.** A live record already holding the
  IRI being restored, or a bucket that no longer exists, blocks that one entry with a named reason
  and exits 1, while the rest of the journal is replayed.

**`pod reconcile` reports what it does to the pending-conflict queue.**
The run report and `--json` now carry a `pendingConflicts` disposition: rows before, rows raised,
rows kept, rows cleared by merge, rows orphaned, rows after, with the conflict ids behind the last
two. A decision queue changing size is a fact the user is told rather than one they discover by
diffing a settings file.

**`pod resolve --by <actorIri>` records who answered a conflict, and `pod conflicts --resolved` reads
the decisions back.**
`settings/user-resolutions.ttl` carried WHEN a conflict was answered (`cascade:resolvedAt`) and never
by whom, and no verb listed the file at all, so a decision was write-only. `--by` mirrors
`pod annotate --by`: it writes `prov:wasAttributedTo` on the `cascade:UserResolution`, refuses an IRI
that could not be written back before the pod is opened, and is optional, so omitting it leaves the
row exactly as it was written before. `pod conflicts --resolved` emits the decision log (conflict id,
timestamp, choice, kept and discarded record IRIs, note, actor when present) as text or with
`--format json`. It exits 0 whenever the read succeeded: exit 1 is a CI signal about UNANSWERED
questions, and a decision log carries no such signal.

**`pod import --report` carries the pending-conflict disposition.**
The same block `pod reconcile --json` reports, on the verb that runs a reconciliation pass of its
own. Stated on a dry run too, where it is a preview of what the queue would look like.

### Fixed

**A raised conflict now names the two ORIGINS its sides came from, and keeps both of their values.**
Conflict rows were labelled with `cascade:sourceSystem`, the INGESTION axis. A pod-internal
`pod reconcile` reads every record back through one door, so both sides of a row arrived under one
string and the row said it twice; and for a record stating no `cascade:sourceSystem` of its own,
that string was the bucket path, so a dose disagreement between two organizations printed
`Source A: clinical/medications.ttl` / `Source B: clinical/medications.ttl`.

The second half lost data rather than merely failing to show it: the reconciler's map of the two
sides' values was keyed on that same string, so the two entries collapsed into one and only the
value assigned second survived. A levothyroxine disagreement between "50 mcg" and "75 mcg" reached
the pod as the single clause `clinical/medications.ttl: "75 mcg"`, with the surviving record's own
value gone.

Sides are now keyed and labelled by ORIGIN (`cascade:sourceIdentity` through the shared
`sourceLabel` derivation, falling back to the stated EHR name and then to the record IRI), and
carried as an ORDERED list that cannot collapse whatever the labels are. The reconciliation report
now states both axes: `sources` is unchanged and still the ingestion batch, `origins` is the new
fact. Matching, the same-source guard, merge ranking and identity minting are untouched, and the
pathology corpus scorecard is unmoved.

**A conflict row stays reviewable after its candidates merge.**
The row kept both candidate record IRIs, and a value or status conflict that resolves absorbs the
losing record, so a consumer following the two IRIs to show "this side says X, that side says Y"
found one of them gone. The disagreement is now written onto the row at raise time: the field in
dispute (`cascade:conflictField`), each side's value (`cascade:valueA` / `cascade:valueB`) beside
each side's origin, and which candidate survived (`cascade:survivingRecord`). These are additive app
bookkeeping in the namespace the file already uses, not protocol vocabulary; rows written before
them still parse with the new fields absent, and `pod conflicts --format json` emits them.

**`pod import` no longer discards pending conflicts it did not raise.**
`writePendingConflicts` replaces the file wholesale and import called it with the run's own
conflicts alone, so any import at all, including one that touched none of a pending row's records,
erased every question already in the queue. It is the defect `pod reconcile` was given a disposition
for, and import now goes through that same computation: pre-existing rows are kept, cleared by
merge, or orphaned and named, and the counts reach `--report`. A queue file that exists and cannot
be read refuses the import at exit 2 rather than being overwritten unseen. The `legacyConflictIds`
docstring, which asserted the wholesale rewrite as intended design, is corrected.
**A C-CDA encounter now imports with the time the document stated.**
`sections/encounters.ts` read `<effectiveTime>` only to build the record's IDENTITY. The one date
triple it wrote was `health:effectiveDate` as an untyped literal, on a predicate the Encounter shapes
do not look at, and `<high>` was never read at any site. `clinical:EncounterTemporalShape` asks for
`clinical:encounterStart`, `clinical:encounterEnd` or `clinical:encounterDate` and the converter
wrote none of the three, so EVERY encounter the C-CDA path produced fired the "should carry a start,
an end or an encounter date" warning, including the ones whose Encounters section states the visit
times outright. Measured on a real export: 123 of 123 encounters.

Each of the three shapes an Encounters section uses now gets the triple that says what it says, and
the literals go through `ccdaDateQuad`, the same typed-date chokepoint the labs, problems,
immunizations and vitals handlers use, so an encounter's precision rule is not a fifth opinion. An
interval becomes a start and an end, a single value becomes an encounter date, and an encounter the
document never dated stays undated: FHIR R4 `Encounter.period` is 0..1, and inventing a day to
silence a warning is the fabrication the date module exists to refuse. Across the committed fixture
corpus the warning family falls from 7 to 1, and the remaining one is the undated case.

The identity input is deliberately unchanged: the same field, in the same order, formatted the same
way, because an encounter IRI that moves is a duplicate visit on every pod that already holds the
record plus a dangling `clinical:hasEncounter` edge from everything that pointed at it. Golden pins
in `tests/ccda-encounter-dates.test.ts` hold that, measured against the converter before the change.
Both call sites are covered: the Encounters section and the `<entryRelationship>` form the Results
walk uses.

**A prescription that states only `authoredOn` no longer imports undated.**
`convertMedicationStatement` already treated `authoredOn` as the record's date where it counted most,
as the FIRST input to the subject IRI, and never wrote it as a triple: `health:startDate` came only
from `effectivePeriod.start` or `effectiveDateTime`. A `MedicationRequest` carrying `authoredOn` and
no effective date is the ordinary shape of a prescription order, so the ordinary prescription reached
the pod with NO date predicate at all, undated in every consumer and keyed on a date the record did
not state. Across the committed FHIR fixtures, medications carrying a date rise from 7 of 32 to 31 of
32; the remaining one states no date of any kind.

The fallback order is deliberately not the identity order. Identity takes `authoredOn` first because
the date an order was written survives a re-export unchanged, and reordering it would re-mint every
medication in every existing pod. The triple takes it last because a stated effective period is when
the patient took the drug while `authoredOn` is when a clinician typed it. Golden pins over 353 typed
subjects across 21 FHIR fixtures, regenerated from a separate checkout of the previous release, hold
that no record IRI moved.

**One health system now resolves to ONE display label whichever transport carried it.**
`cascade:sourceIdentity` already converged. `clinical:sourceEHR` did not: the C-CDA path labelled
records with the custodian's stated organization name and the FHIR path fell back to the endpoint's
registrable domain, which is what a patient-facing export leaves it with because such exports
routinely carry no `Organization` resource at all. Measured on a real pod, one system occupied two
rows with 1,175 records under one label and 938 under the other, and every source-scoped consumer
inherited the split. Preferring a stated name over the domain cannot fix it, because in that shape
there is no stated name to prefer.

The label is now computed FROM the canonical origin, so two records with one origin cannot carry two
labels. A curated crosswalk in `src/lib/source-identity.ts` supplies canonical display names, and
folds the host/name pairs that share no token and that no string transform could relate. Corpus
scenario P13 reproduces the case a per-transport rule cannot reach.

**`pod reconcile --apply` no longer discards pending conflicts it did not raise.**
The queue was rewritten from the run's own conflicts alone, so every unanswered question already in
it was dropped whether or not anything about it had changed. Measured on a real pod: eight conflict
subjects before an `--apply`, zero after. Rows whose candidate records merged are now cleared, rows
whose candidates are still distinct are kept with their original id and detection time, and rows
whose records are gone entirely are counted and named. A queue file that exists and cannot be read
refuses the run at exit 2 rather than being overwritten unseen.

**Suggested command lines are shell-quoted.**
Every verb that prints a command to copy (`pod reconcile`, `pod doctor`, `pod conflicts`,
`pod resolve`, `pod import`, `pod info`, `pod init`, `pod export`) interpolated the pod path raw, so
on the primary desktop platform, where the default pod location contains a space, the printed line
split into two arguments and the paste failed. All of them now route through one quoter.

---

## [0.18.0] - 2026-08-15

### Added

**`cascade pod reconcile --undo`: tier-0 merges can now be replayed back out of the journal.**
Every tier-0 merge already appended the discarded records' full content to
`settings/tier0-merge-journal.json`; this verb restores them. Dry run is the default, matching
`pod reconcile` itself. Restoring puts each discarded record back in its bucket, withdraws the
kept record's merge lineage, and appends an undo entry to the journal rather than rewriting
history. A journal entry whose bucket is gone, or whose record now collides with a live record,
refuses loudly per entry instead of silently per run. Running undo twice is safe. Undo covers
tier-0 merges only: trust-resolved near-duplicate merges are not journaled with discarded
content and cannot be replayed.

**Pending-conflict disposition is now computed and reported.** Applying a reconciliation
previously rewrote `settings/pending-conflicts.ttl` from scratch, so conflicts could leave the
review queue without a word. The queue is now written from an explicit disposition: a conflict
whose candidate records both survive is KEPT, one whose candidates merged is CLEARED BY MERGE,
and one whose candidates are simply gone is ORPHANED. The run report and `--json` output carry
the three counts, because items leaving a review queue is a fact the user is told, not one they
discover in a later census.

### Fixed

**One health system now yields one source label and one origin slug regardless of transport.**
A system whose C/CDA documents state an organization name while its FHIR bundles carry only an
endpoint host used to split into two unrelated sources. The origin slug is now the canonical
identity, folded through a curated organization crosswalk (host aliases converge onto the
organization's slug), and the display label is derived from that origin instead of being taken
verbatim from whichever spelling the transport happened to carry. No record identity moves:
golden pins verify the IRIs minted before and after are byte-identical.

**Every user-facing command suggestion now shell-quotes the paths it prints.** The reconcile
dry-run footer printed the pod path unquoted, so pasting the suggested `--apply` command failed
on any path containing a space, including the default location every macOS pod lives in. The fix
is a shared helper applied across the verbs that print suggestions, with a class gate in the
suite that fails on any new unquoted hint.

## [0.17.0] - 2026-08-14

### Added

**`cascade pod reconcile <pod-dir>`: a pod can now be reconciled against itself.**
`pod import --reconcile-existing` compares ARRIVING records against stored ones and deliberately
never compares two stored records with each other, which is the right restriction for an import:
rewriting records the user did not just hand over must not be an invisible side effect of importing
an unrelated file. The consequence was that duplicates already IN a pod were permanent. Nothing in
the tool ever compared them, so no sequence of imports could ever clear them.

This verb is the same reconciler, the same matching and the same conflict machinery, pointed at pod
content and named honestly as the mutation it is:

- **Dry run is the DEFAULT.** With no flags it reads the pod, runs the full reconciliation, prints
  what WOULD merge and what WOULD be raised for review, writes nothing, and exits 0. `--apply` is a
  separate typed decision made after reading that report. `--json` gives the same report machine
  readable, `--report <file>` writes it to disk.
- **A record file it cannot read refuses the whole run**, dry run included, at exit 2. Every count
  this verb prints is a claim about the pod's WHOLE record set, and a file that was never opened
  could hold a third copy, so a confident report over a partial read is a wrong answer rather than a
  small one. An unparseable file that is NOT a registered record bucket is warned about and stepped
  over: a pod legitimately keeps notes and analyses alongside its records.
- Unresolved conflicts go into the same `settings/pending-conflicts.ttl` queue that `pod conflicts`
  and `pod resolve` already read. It is covered by the pod read-conformance matrix as a read verb.

**Tier 0: cross-source exact lab duplication merges without raising a conflict, and is journaled.**
Two organizations reporting one draw is the commonest thing a multi-source pod holds, and queueing a
question for each one does not produce caution, it produces a queue nobody finishes with the
genuinely disagreeing pairs buried in it. The class is drawn narrowly and every clause is load
bearing: same LOINC, the same exact INSTANT (never day level, because a same-day repeat draw is a
real second measurement), byte-identical content on every non-provenance predicate, and two DIFFERENT
origins that both name a real organization (`org:` / `ns:`). A `transport:` or absent origin is
unknown rather than different and is excluded, so a pod written before origins existed reconciles
exactly as it did before. Measured over 144 candidate groups at a 22% duplicate base rate: zero false
positives.

Silent means not interrupting, not unrecorded. Every tier-0 merge is counted in the run report as
`tier0MergesApplied`, itemized in `report.tier0Merges` with the surviving IRI and every IRI it
absorbed, and appended to `settings/tier0-merge-journal.json` with the FULL content of each discarded
record, so any merge can be found and undone without the originals. Tier-0 groups are exempt from the
opt-in cross-provenance guard, which otherwise flagged every benign cross-source duplicate, since two
organizations reporting one draw differ on provenance class as a matter of course.

### Fixed

**A batch's own internal duplicates imported un-reconciled whenever the pod held any content.**
On the `--reconcile-existing` fast path, which is the default, the cross-batch pass called
`assigned.add()` on EVERY new record, matched or not, before the new-against-new pass ran. That pass
had no unassigned record left to seed from, so it and its same-source guard site were structurally
dead code, and two duplicates arriving in one import were never compared with each other. The
single-batch path merged the same pair: 3 records against 1 on identical inputs.

The two passes are now ONE pass whose candidate list is the union of both pools, which makes the fast
path run the same algorithm the single-batch path runs, restricted so that only new records seed a
group. Deferring assignment, or running the within-batch pass first, were both considered and
rejected: each fixes one pair and leaves a different pair un-merged (three copies of one result, one
in the pod and two in the batch, reach 2 records under either and 1 only under a single pass). The
restriction that two records already in the pod are never compared with each other is KEPT
deliberately, and is what `pod reconcile` now exists to do on purpose.

**`--json` output is guaranteed RFC 8259 valid; `pod query --all --edges --json` could emit a
document jq refused to parse.** Measured on a real pod: 3.7 MB to stdout, exit 0, empty stderr, and
jq rejected all of it. Turtle admits `\uXXXX` escapes, so a pod literal can hold an UNPAIRED
surrogate; nothing on the read path rejects it, and `JSON.stringify` (well-formed since ES2019)
faithfully re-emits it as `\ud800`, which `JSON.parse` accepts, Python's `json` accepts, and jq
rejects. Two of three parsers accepting is how a corrupt payload looks healthy.

Every JSON-emitting surface now goes through one encoder (`src/lib/json-output.ts`), which replaces
unpaired surrogates with U+FFFD in string values AND in object keys. Well-formed surrogate pairs,
C0 escapes and every already-valid document are byte-unchanged. Routed: `pod query`, `pod conflicts`,
`validate`, `advisory`, the `--report` files written by `pod import` and `reconcile`, the `pod
extract` sidecars, and the shared error/warning envelopes.

---

## [0.16.0] - 2026-08-14

### Added

**A record's source identity is declared, canonical across transports, and never the transport label.**
Cascade records carried two source-shaped properties and needed three, and both of the two were being
read as the third. `clinical:sourceEHR` is a display LABEL. `cascade:sourceSystem` is the INGESTION
batch, which defaults to the file name. Neither is an origin, and using either as one fails in a
different direction, both measured on the pathology corpus:

- The reconciler's same-source guard keyed on `cascade:sourceSystem`, so on a pod imported under ONE
  batch label no pair of records was ever compared. Scenario `P07-SHARED-LABEL` — two health systems'
  exports under one label, the ordinary shape when a consumer health app exports several connected
  accounts — held **12 records and performed 0 merges** where 7 and 5 are right. On one real corpus the
  same defect hid 148 cross-source duplicates.
- The two converters derived the display label by different rules, so ONE health system rendered as
  TWO sources the moment a patient downloaded both transports. Scenario `P01`.

`cascade:sourceIdentity` (core v3.5) is the ORIGIN axis: a canonical, transport-independent identity
for the organization a record came from, minted at ONE chokepoint (`src/lib/source-identity.ts`) that
both converters call. Its value is scheme-prefixed so a consumer can always tell how much the producer
knew — `org:{slug}` when an organization was derivable, `ns:{namespace}` when only an identifier
assigning authority was (the FHIR server base URL, or the C-CDA `<id>` root OID), and
`transport:{label}` as an honestly-labelled last resort that is explicitly not an origin claim. The
slug normalization reduces an organization name or a registrable domain to its leading distinctive
token, so `Meridian Health System` and `meridianhealth.example` both give `org:meridian`. It is
deliberately biased toward collapsing two organizations rather than splitting one: a collapse leaves
duplicates in the pod, visible and recoverable, while a split lets records an organization
deliberately kept apart be compared and merged.

### Changed

**The reconciler's same-source guard reads the ORIGIN and the ingestion together.** Two records are
held apart from comparison only when they are two things ONE organization stated in ONE ingestion,
which is what the guard was always for: three blood-pressure readings hours apart in one download are
three readings. One organization's two exports, or its two transports, are the re-sync case
reconciliation exists to handle. The new rule suppresses a STRICT SUBSET of what the old one
suppressed, so nothing that merged before stops merging; the only pairs newly admitted are those with
different KNOWN origins under one batch label. A record with no origin, or one whose origin honestly
landed on the `transport:` tier, falls back to the batch label alone — the pre-v3.5 behaviour — so a
pod written by an older CLI reconciles exactly as it did.

**Both converters emit the origin, and the FHIR path derives its display label per BUNDLE.** The FHIR
converter previously derived `clinical:sourceEHR` per resource from whatever each one carried, so a
single export produced two labels depending on which resources happened to have a `recorder.display`.
It is now derived once for the whole input, preferring a stated organization NAME over the endpoint
host — which is the rule the C-CDA path already used, and what makes one system resolve to one label
across both transports. `cascade:sourceSystem` and `clinical:sourceEHR` keep their meanings.

### Fixed

**A C-CDA `<id>` contradicted by the document's own content stops identifying.** The public HL7
Continuity of Care Document sample distributes ONE root-only `<id>` across every observation in its
Results section, and vendors that copied it inherited the shape. Believing the id outright folded
three observations that disagree about their LOINC code, name, value, unit and reference range onto one
subject: scenario `P02` held **2 lab records where the document stated 4**, with two SHACL maxCount
violations naming the symptom and two results simply gone. When one id is claimed by entries whose
content contradicts, each claimant now mints `{type}:{id}#{fingerprint}`. Entries that share an id and
are content-identical still mint one subject, because those are one act restated. The scope is built
by pre-scanning the parsed document rather than by disambiguating the second and later claimants, so an
IRI never depends on the position of an entry in the document. `deterministicUuid` is untouched: this
composes around minting by choosing what to hash.

**Corpus outcomes.** `P01` resolves to one origin and one label across two transports while keeping its
2 merges; `P02` yields 4 lab records, 4 edges and 0 violations; `P07-SHARED-LABEL` yields 7 records and
5 merges, and its reconciliation-scorecard recall moves 0.0 to 1.0. The three corresponding
`KNOWN_OUTCOMES` entries are removed and their expectations folded into the scenarios, which is the
ledger's designed retirement path. The ledger now carries five entries.

**Vocabulary.** `src/shapes/core.ttl` and `core.shapes.ttl` synced to spec core v3.5 /
core.shapes.ttl v1.5; `VOCAB_VERSIONS` `core=3.5`. Absence of `cascade:sourceIdentity` is not a
validation finding at any severity, so every pod written before v3.5 validates unchanged.


**A regression corpus of real-world import pathologies, and an end-to-end harness that runs it.**
`test-fixtures/pathology/` holds thirteen scenarios, each reproducing ONE named phenomenon that
appears in real health-data exports: the dual-label split (one health system landing under two
`clinical:sourceEHR` labels because the FHIR path reads an endpoint domain and the C-CDA path reads a
custodian name), a single `<id>` reused across three distinct lab observations, narrative-only test
names including one dangling reference, date-precision variety, HL7 interpretation codes across the
accepted set plus one outside it, indication absence, cross-source exact lab duplicates, same-source
repeat vitals with a clock-skew duplicate from a second source, medication chains (dose supersession
and stale-active), allergy sentinels, panel display-name variants over shared results, and a set of
vendor-shipped defects (an unsubstituted template placeholder used as a document id, a malformed
nine-digit date, an empty `nullFlavor` section, and `nullFlavor` variety on values). Every fixture is
100% synthetic: invented people, organizations, endpoints, identifiers, dates and values. What is
reproduced is the shape of the phenomenon, never the content of any document.

`tests/pathology-corpus.test.ts` runs each scenario through the pipeline a person actually runs —
`cascade convert`, `pod init`, `pod import --reconcile-existing` once per batch, `pod conflicts`,
`cascade validate` — and pins the census: records in, records out, merges, conflicts, edges,
violations, warnings.

Fixture tiers are directory-discovered: a tier is any directory containing a `scenarios.json`
manifest, so an additional corpus arrives as a sibling directory and needs no change to the harness.
Tiers that must not be committed are passed as absolute paths in `CASCADE_PATHOLOGY_TIERS`.

Two gates run over the result. `tests/pathology-known-outcomes.ts` is a known-defect ledger built as
a ratchet rather than a filter: each entry records what the pipeline does today AND what it must do
once fixed, and the gate fails in both directions, so a new deviation is caught and a silently
corrected one is caught too. The ledger can only shrink deliberately. It carried seventeen entries
when it landed and carries eight now; the nine that were retired are the subject of the Fixed
section below. `tests/pathology-reconciliation-baseline.json` is a report-only scorecard: for the
scenarios that carry a constructed ground truth about which records denote the same clinical event,
the harness measures the reconciler's precision and recall over merge pairs and compares them to a
committed baseline. It does not assert the numbers are good — one of the recalls is still 0. It
asserts they are known, so a change to matching has to move the baseline on purpose.

No converter or reconciler behaviour changes in this entry. The harness documents; fixes come
separately.

**A slot in the fixture manifest for the values a scenario expects, not only the counts.** A
scenario's `expect` block may now carry `values` (per-predicate object values on subjects of a named
class) and `sourceBreakdown`. Retiring a ledger entry has to MOVE its expectation into the scenario
rather than delete it, and several of the retired entries were about one predicate's values, which a
record census cannot check. Without somewhere to put them, "the ledger is allowed to shrink" would
quietly have meant "the pin is allowed to disappear". The harness also now asserts, for every
scenario and every batch, that `sourceBreakdown` accounts for every record the batch imported.

### Fixed

**A prescription's dose was read from a field MedicationRequest does not have, and the loss was
silent in both directions.** FHIR R4 gives `MedicationStatement` a `dosage` array and
`MedicationRequest` a `dosageInstruction` array; they are the same `Dosage` datatype under two field
names. The converter read `resource.dosage` only, so every prescription reached the pod with no
dose. Dose is deliberately not part of the medication identity key, so two doses of one drug match
as one drug and it is the dose-disagreement check that is supposed to raise the difference for a
person to answer. With both doses absent, that check compared two undefineds, found no disagreement,
and merged a dose change away as a near-duplicate, with no conflict and no warning — while the
identical change expressed as a `MedicationStatement` raised its conflict correctly. Which of two
ordinary FHIR shapes the source used decided whether a dose change survived the import.

**`pod import --reconcile-existing` never took the cross-batch path.** `loadExistingPodData` labelled
its inputs `existing-pod`, but that label is only the DEFAULT source system for records that state
none, and every record a pod holds states one (the reconciler re-states `cascade:sourceSystem` on
every write). So the `hasExistingPod` test was permanently false and every import fell through to
the single-batch branch. The marker is now carried on the input itself (`ReconcilerInput.existingPod`)
rather than inferred from a label a record can overwrite. A new record whose subject IRI the pod
already holds is now dropped in favour of the stored copy, so a re-import does not re-stamp
`clinical:importedAt` or re-resolve edges that were already resolved.

**Four matcher defects, each a lookup of a predicate no converter writes.** None of them could
produce a wrong record, which is why a green suite held all four: a matcher that never fires produces
no output, and "these two did not merge" reads the same as "there was nothing to merge".

- `matchVitalSigns` read `health:testCode`, `health:effectiveDate` and `health:value`. Both
  converters write `clinical:loincCode`, `clinical:effectiveDate` and `clinical:value`, so every
  lookup returned undefined and no two vital signs in any pod had ever matched. It now reads the
  predicates that are written, and matches on a THIRTY-MINUTE window rather than a calendar day: a
  vital sign is an instant, so a day-wide rule merges a morning and an evening blood pressure while a
  zero-width one keeps one cuff reading forwarded to a second system seventeen minutes later as two
  records. A disagreement beyond the value tolerance inside the window is two measurements, and both
  are kept.
- `matchImmunizations` read `health:cvxCode`, which only the C-CDA importer writes; the FHIR importer
  writes `health:vaccineCode` carrying `CVX-<code>`. Both spellings are now read and normalized, so a
  C-CDA immunization and a FHIR one for the same shot can compare at all. The name tier is unchanged.
- `codeFromUri` was `uri.split('/').pop() ?? uri.split('#').pop()`, whose second operand is
  unreachable because the first is always truthy. Every LOINC URI this repo mints
  (`http://loinc.org/rdf#3094-0`) came back as `rdf#3094-0`, so a FHIR lab never matched the same lab
  from a C-CDA (`http://loinc.org/3094-0`), and the mangled form was interpolated into the conflict
  ids persisted in `settings/pending-conflicts.ttl`. It now delegates to `extractCodeValue`, the
  definition shared with the SDK.
- `matchMedications` reported the bare constant `partial-name` for a containment match, and
  `generateConflictId` builds the stored id out of that string, so every partial-name medication
  conflict in a pod shared ONE id. `settings/user-resolutions.ttl` is keyed by conflict id and cannot
  hold two rows under one key, and `pod resolve` removes every pending conflict whose id matches, so
  answering one question overwrote the record of another and cleared the rest of the queue
  unanswered. The id now names the drug.

Conflict ids written by an earlier version are read, not orphaned: `legacyConflictIds` reproduces the
pre-fix id for both changed shapes, and `findUserResolution` looks up the current id first and falls
back to the older spelling. New decisions are always recorded under the new id, so a pod converges as
its conflicts are answered. `settings/pending-conflicts.ttl` needs nothing, since every import
rewrites it wholesale.

**Six places a converter stated something the source had not.**

- A malformed `effectiveTime` past the calendar day (`201102013`) was salvaged down to its first
  eight digits and the day was then emitted as though the source had stated it, with no warning. The
  day is still emitted; the import now says it was salvaged and names the value.
- A C-CDA section carrying a `nullFlavor` was queued for LLM extraction. The section had already
  said, in the ratified way, that it holds no information; queueing it offers a model the sentence
  "No information available." and asks what allergies it contains. Sections that made no such
  statement are still queued.
- A narrative `<reference>` pointing at an ID the section does not declare resolved to nothing in
  silence, so in the pod it was byte-indistinguishable from a record that was never named anywhere.
  The record still gains no name; the import now warns, naming the unresolved reference.
- `cascade convert --json --from c-cda` reported `resourceCount` as documents-and-sections while the
  FHIR importer reported records, so one field meant two things depending on `--from`. A C-CDA
  `<entry>` routinely wraps an organizer holding several observations, so a document producing eight
  records reported two. It now reports the records the conversion produced.
- The import report's `sourceBreakdown` omitted every record whose EHR of origin could not be
  determined, so a FHIR bundle with only `urn:uuid:` references imported eight records and accounted
  for none of them, which reads as "this pod has no data" rather than "we could not tell where this
  came from". Unattributed records are now counted under the ratified `unknown` data-absent token,
  the same one the C-CDA path already writes. This is a change to the REPORT, not to what is stored.
- `health:labCategory` dropped the value `laboratory`, on the reading that the record's type implies
  it. An Observation categorised both laboratory and procedure therefore carried only `procedure`:
  the category that decided the routing was the one dropped, and a pod filtered by `labCategory`
  omitted a record filed as a lab. Every category the source stated is now carried, which
  `health:labCategory` has accepted since health v2.6.

**An unmappable interpretation code and a source that stated none are no longer the same string.**
An `Observation.interpretation` outside the set `health:interpretation` accepts was written as
`unknown`, which is the data-absent-reason code and means exactly one thing: the source carried no
interpretation. Writing it for a local flag asserts something the source never said, and the import
warning that distinguished them lasts only as long as the import while the pod is what survives. The
unmappable case now writes no `health:interpretation` at all and keeps its warning; `unknown` is
reserved for the source that reported nothing. The record does not carry the source's own
uninterpretable code, because no ratified Cascade property exists to carry it under.

---

## [0.15.0] - 2026-08-09

### Fixed

**C-CDA date properties are emitted as typed literals, at the precision the source stated.** Five
section handlers each sliced `<effectiveTime value="20250311"/>` down to `2025-03-11` with their own
copy of the same expression and wrote it with `literal(dateStr)`, which is a PLAIN literal and
therefore `xsd:string`. health 2.6 / clinical 1.14 constrain those properties to `xsd:date` or
`xsd:dateTime`, so every C-CDA-converted record carrying one failed validation on a date the
document had stated perfectly well. The sites now build the literal through one helper,
`src/lib/ccda-converter/dates.ts`, which reads the datatype off the source precision:

- `20250311143000-0500` becomes `"2025-03-11T14:30:00-05:00"^^xsd:dateTime`
- `20250311` becomes `"2025-03-11"^^xsd:date`

A day-precision value is not promoted to `T00:00:00`. Appending midnight would satisfy the datatype
check by asserting a time of day the source never gave, and a fabricated 00:00 is indistinguishable
downstream from a real one. A value coarser than a calendar day (`202503`) is not emitted at all,
because neither accepted datatype can express it. Affects `health:performedDate` (results,
procedures, and the vital-sign-to-lab fallback), `health:onsetDate` (problems) and
`health:administrationDate` (immunizations). Identity keys are untouched: they still read the
day-truncated string, so no record IRI moves.

**C-CDA record names are recovered from the section narrative when the structured code omits them.**
C-CDA lets an entry name its concept in the attested narrative and point at it from the structured
data (`<code><originalText><reference value="#result1"/></originalText>`) instead of repeating the
name as a `@displayName` attribute. The results, problems and procedures handlers read
`@displayName` only, so those records reached the pod with no name at all — and `health:testName`
and `health:conditionName` are `sh:minCount 1`, so each was invalid for missing a name the document
stated one dereference away. The resolver that `medications.ts` already carried privately moved to
`src/lib/ccda-converter/narrative-reference.ts`, unchanged, and the three sites call it. A
structured `@displayName` still wins where both are present.

When a reference does not resolve — no element declares that ID, or the element it names is empty —
nothing is emitted and the `minCount` violation stands, because it is then a true statement about
the document. Substituting a placeholder would turn a visible failure into a plausible-looking
record.

**FHIR `Observation.interpretation` codes are carried through instead of flattened.** The importer
mapped nine HL7 v3 codes onto four English words (H and L both to "abnormal", HH and LL both to
"critical") and wrote `unknown` for everything else — which is where susceptibility (S/I/R),
detection (POS/NEG/DET/ND), reactivity (RR/WR/NR) and change (B/D/U/W) results went. "The organism
is resistant to this antibiotic" and "the source reported nothing" arrived as the same string.
health 2.6 binds `health:interpretation` to that code system, so a code in the accepted set is now
written verbatim, and `unknown` means one thing: the source Observation carried no interpretation. A
code outside the accepted set keeps the previous nearest mapping and raises a warning naming the
code. The accepted set is a copy of the `sh:in` list in the bundled shapes, and a test reads the
shapes file and fails if the two ever disagree.

### Changed

`tests/known-shacl-gaps.ts` shrinks: the date-datatype gap it documented is closed by the emitter
fix above, so the two suites that referenced it assert zero violations again. The file now records
the one finding that remains — `clinical:ProcedureShape` requires `clinical:procedureName` while
`sections/procedures.ts` writes the name to `health:procedureName`, so a procedure record violates
the name constraint while carrying a name. Moving that predicate is a data change for every existing
consumer and wants its own release note, so it is pinned rather than folded in here.

### Verification

Full suite 133 files / 619 suites / 1983 tests, 0 failed, 0 skipped (from 130 / 602 / 1931 before).
Three synthetic C-CDA fixtures under `test-fixtures/` cover the date precisions, the resolvable
narrative references and the unresolvable ones; the typed-date fixture converts, imports and
validates through the CLI with zero violations.

## [0.14.0] - 2026-08-08

### Changed

**Bundled shapes synced to health 2.6 / clinical 1.14 / coverage 1.4 / checkup 3.3, so a conformant
FHIR record validates.** Real-world Epic FHIR exports, and C-CDA documents through the same
pipeline, were failing `cascade validate` on records that are correct at source. Every failure was a
Cascade constraint narrower than the standard the data had been converted from, not a defect in the
converter and not a defect in the data.

Measured on a synthetic Epic-shaped bundle carrying one susceptibility lab, one dual-coded
problem-list entry, one visit, one employer-sponsored policy and one Category III procedure: **7
violations and 1 warning before, 0 and 0 after**, and the Encounter went from "no applicable shape"
to checked. What the old shapes rejected:

- `interpretation` accepted five words invented in `spec` (normal / high / low / abnormal /
  critical). FHIR R4 binds `Observation.interpretation` to the HL7 v3 ObservationInterpretation code
  system, which also carries susceptibility (S/I/R), detection (POS/NEG/DET/ND/IND), reactivity
  (RR/WR/NR) and change (B/D/U/W) results. The converter writes the data-absent-reason code
  `unknown` when a source Observation carries no interpretation, and that was not in the enum
  either, so the single most common value in a real export was also a Violation.
- `labCategory` was single-valued while `Observation.category` is 0..\*, and `testCode`,
  `icd10Code` and `snomedCode` were single-valued while `CodeableConcept.coding` is 0..\*. Records
  were rejected for preserving what the source sent.
- `cptCode` required five digits, which is CPT Category I only.
- `coverageType` enforced a closed four-member enum at Violation severity on an element FHIR binds
  extensibly, and `subscriberRelationship` held five of the seven codes in the value set it points
  at.
- `clinical:Encounter` had no shape at all, so `validate` reported PASS on encounters having
  evaluated zero constraints. clinical v1.14 adds `EncounterShape` and `EncounterTemporalShape`.
- Date properties carried over from a source document now accept `xsd:date` as well as
  `xsd:dateTime`, because FHIR's `dateTime` primitive is explicitly partial-precision and C-CDA
  `effectiveTime` commonly states a calendar day and nothing more.

New `tests/fhir-standards-alignment.test.ts` converts that bundle through the real converter and
validates it against the real bundled shapes, asserting zero violations and full shape coverage. It
also pins what the converter EMITS, which is what separates "the shapes were widened" from "the
converter started dropping the values that used to fail". Verified RED against the previous shapes
before being kept: 3 of its 6 assertions fail there.

`tests/known-shacl-gaps.ts` is updated rather than deleted. It had argued that the C-CDA
day-precision emitters could not be fixed until the vocabulary decided how to express partial
precision; that decision is now made, in the direction it argued for. The gap it records is smaller
and sharper: the five emitters write a PLAIN literal, which is `xsd:string`, and `xsd:string` is
neither `xsd:date` nor `xsd:dateTime`. Typing the literal `xsd:date` now validates with no invented
time and no further shape change. That emitter fix is still deliberately out of scope for a
vocabulary sync.

Not synced in this pass: the sync script also produces diffs for the draft `evidence.ttl` and
`genomics.shapes.ttl`, which are pre-existing drift from spec's 2026-08-03 Validation Profile
release. They are left for their own sync so that a genomics `sh:class` semantics change is not
folded into a clinical alignment.


**`cascade capabilities` is generated from the command registry instead of being maintained by
hand.** The document is what an AI agent reads to learn what this CLI can do, and the hand-written
version described 12 of the 34 invocable commands: every write verb and every recovery verb was
invisible, including `pod doctor`. It also listed 12 of `pod query`'s 23 options, so whole queryable
data types (`--insurance`, `--claims`, `--benefits`, `--documents`, `--lab-reports`, `--imaging`,
`--devices`, `--medication-administrations`, `--fhir-passthrough`) and the graph surface
(`--neighbors`, `--hops`, `--edge`, `--edges`) could not be discovered at all.

All 40 registered commands and command groups are now described, with every argument, option,
default and choice list read from the registry that `cascade` parses with. Examples, output schemas
and safety semantics remain hand-authored in a decoration table that can only add to a command the
registry produced — it cannot introduce one. `--json` and `--verbose` are described once as root
options rather than repeated per command, with a correct statement of where they may appear.

### Fixed

- **`cascade capabilities` advertised an MCP tool, `cascade_pod_import`, that has never existed.**
  Both capabilities documents now derive their tool list from `registerTools`, so the advertised set
  cannot differ from the registered set.
- **The `cascade_capabilities` MCP tool reported `version: "0.2.0"`** while the package was on
  0.13.0. Both documents now read the version from `package.json`.
- **`pod doctor`'s description claimed `--json` had to be placed before `pod`.** Root options are
  accepted in any position.
- **The document claimed the CLI makes zero network calls** (backlog 3.34), in both
  `securityModel.networkCalls` and the top-level description, while `advisory feed pull` fetches the
  feed URL it is given and `pod extract` posts narrative text to the local cascade-agent. The claim
  survived partly because neither command was described here. Both are now named as the exceptions,
  and a test greps `src/` for outbound calls so a third one cannot appear while the claim stands.
  The MCP server's own document keeps a zero-network claim, now scoped to the tools it exposes,
  which is true: none of the six touches the network.
- **`cascade serve` was described without the word MCP, and `--mcp` was shown as optional.**
  Commander's one-liner is "Start local agent server" and the flag is enforced in the action handler
  rather than by the parser, so a purely generated entry told agents that `cascade serve` starts the
  server. It exits 1. `serve`, `conformance run`, `pod annotate` and `pod add-record` all enforce
  requirements the parser does not, and each now states its own in `notes`; the document explains
  that `required` reflects parse-time enforcement only.

## [0.13.0] - 2026-08-08

**Upgrade from 0.12.0 is recommended for anyone who has ever added a record by hand to a pod they
imported into.** That combination could leave a bucket unreadable, and a later import could then
replace it. Both are fixed below, and `pod doctor` repairs pods already affected.

### Added

**`cascade pod doctor <pod-dir> [--write]` — a recovery path for a pod the write commands refuse.**
Scans every `.ttl` file in a pod and repairs the ones whose only defect is that the header is
missing `@prefix` declarations the body uses — the damage the `pod add-record` bug below produced.
Everything else is reported with a next step rather than repaired.

It is a dry run by default; `--write` is required to change anything. A repair only ever PREPENDS
the missing declarations, so every existing byte survives verbatim and the command is safe on the
comment-anchored scaffolding files (`settings/publicTypeIndex.ttl`, `index.ttl`, `profile/card.ttl`,
`profile/extended.ttl`) as well as on record buckets. The repaired text must pass a strict parse
before it is written, the original is backed up beside the file as `*.doctor-backup` and restored if
the post-write read-back does not verify, and a prefix the tool does not know is a refusal naming
the prefix — it will never invent a namespace. Encrypted pods are handled transparently and stay
ciphertext.

Reported but deliberately not repaired, because each needs a human decision: empty and truncated
files (an interrupted write leaves both), IRIs holding a character Turtle forbids, and resources
that do not decrypt — the last of which says so plainly instead of blaming a passphrase that
demonstrably worked on the rest of the pod.

Exit codes follow the existing convention: `0` when nothing is wrong or everything found was
repaired, `1` when damage remains, `2` when the pod itself could not be opened. `--json` prints a
report distinguishing repaired / repairable / refused / unreadable with a per-file reason.

### Fixed

**`pod add-record` no longer destroys prefix declarations it did not author.** Adding a record to a
bucket an importer had written stripped every `@prefix` line out of the file and re-emitted a
narrower header of its own, deleting the `rxnorm:`, `sct:`, `loinc:`, `fhir:` and `vcard:`
declarations while keeping the CURIEs in the body that used them. The file stopped parsing, and
because one unreadable bucket fails the whole-pod read, `pod query` and `pod info` failed for the
entire pod. A pod that had imported medications and then had one record added by hand reported
`Undefined prefix "rxnorm:"` and could not be read at all. The same command also bricked a pod with
no import involved, by accepting a `core:` CURIE it never declared.

**An unparseable bucket is no longer silently replaced by the next `pod import`.** Import caught the
parse failure, treated the file as empty, and wrote over it — so a bucket with a damaged header lost
every record it held, at exit 0, reported as a normal import. The same command on its default flag
path instead died with an uncaught parser exception and a stack trace. Both paths now refuse that
single bucket by name, exit non-zero, leave the file byte-unchanged, and continue writing the
healthy buckets in the same import.

**`pod erase` no longer rewrites relative IRIs in records it was not asked to touch.** Erasing one
record rewrote the surviving records' `prov:wasAttributedTo </profile/card.ttl#me>` to
`<undefined/profile/card.ttl#me>`, silently corrupting patient attribution. `pod import`'s merge
path did the same and additionally demoted the term from an IRI to a string literal.

**`pod add-record` validates `--by` values and property CURIEs before writing.** A value containing
a character that cannot appear in an IRI produced an unparseable bucket at exit 0; it is now
rejected with a message naming the offending value.

### Changed

Every record-data merge (`pod add-record`, `pod import`, `pod erase`, and the amend/annotate/retract
overlays) now writes through a single graph re-serializer rather than by manipulating Turtle text.
The writer owns the whole document including its header, and emits a full `<IRI>` for any namespace
it has no prefix for, so a bucket carrying an undeclared CURIE can no longer be produced. The
prefixes a file already declared are preserved, so a bucket keeps the prefix names it was written
with. Human-curated files (`settings/publicTypeIndex.ttl`, `index.ttl`, `profile/card.ttl`,
`profile/extended.ttl`) are deliberately not routed through it and are unchanged.

**Upgrade note.** A bucket already damaged by the first bug above will now be refused by
`add-record`, `erase` and `import` rather than silently appended to or overwritten. That is
deliberate — the previous behaviour is what turned a broken header into lost records — but it means
an already-damaged file must be repaired before those commands will touch it. The records themselves
are intact; run `cascade pod doctor <pod-dir>` to see what is wrong and `--write` to restore the
missing `@prefix` lines.

## [0.12.0] - 2026-08-04

**If you are upgrading from 0.10.0, this release also contains everything described under 0.11.0
below.** 0.11.0 was tagged in git but never published to npm, so 0.12.0 is the first release since
0.10.0 that you can install. Read the 0.11.0 notes too: that is the release that changed how record
IRIs are derived, and re-importing a document you have already imported will behave differently
because of it.

### Changed

**Vocabulary and shapes synced to core v3.4, health v2.5 and clinical v1.13.** health v2.5 defines
five record classes the CLI has been emitting for a long time without any definition or constraint
behind them — `health:LabResultRecord`, `health:AllergyRecord`, `health:ConditionRecord`,
`health:ImmunizationRecord`, `health:FamilyHistoryRecord` — and gives each a SHACL shape. clinical
v1.13 deprecates the four duplicated `clinical:*` equivalents (they are not removed, and nothing
stops emitting them) and adds a shape for consultation notes, which were the one document subtype
validating against nothing. core v3.4 models the pod export manifest on
[DCAT 3](https://www.w3.org/TR/vocab-dcat-3/) and [VoID](https://www.w3.org/TR/void/).

**Records that used to validate against nothing are now actually validated, and some of them will
report findings. That means the validator improved, not that your data degraded.** These records
have not changed. Before this release, `cascade validate` had no constraints for them, and a SHACL
report over zero constraints conforms — so they were reported as passing without being examined.
Concretely, on the 19-file reference pod the number of Cascade-typed subjects that no shape applied
to falls from **122 to 1**, and subjects actually checked rises from **156 to 277** of 448. The
reference pod reports zero violations after the change; a pod carrying data the new shapes disagree
with will report violations it did not report before, and those findings were always true.

A worked example of what this buys, because it is not paperwork: a single bundle carrying two
same-day glucose readings — a fasting 95 and a post-prandial 310, an entirely routine pairing —
produced ONE subject asserting both `health:resultValue "95"` and `health:resultValue "310"`.
`cascade validate` returned PASS on that, because nothing constrained the cardinality, and reading
it back gave `"health:resultValue": "95, 310"`, a single string no consumer can interpret. The
`sh:maxCount 1` on the new lab shape catches it at write time.

**Known finding after upgrading: three date properties.** The C-CDA converter reads
`<effectiveTime value="20250311"/>` and writes `2025-03-11` as a plain string literal on
`health:performedDate`, `health:onsetDate` and `health:administrationDate`. All three are declared
`rdfs:range xsd:dateTime` and are now constrained with `sh:datatype xsd:dateTime`, so C-CDA imports
will report violations on them. The constraint is not new and not an overreach — it is the same one
`clinical:onsetDate` has always carried — but the emitters have disagreed with it for as long as
they have existed and nothing was checking. It is deliberately not patched in this release: the
source carries DAY precision, and typing it as `xsd:dateTime` means appending `T00:00:00`, which
invents a time that downstream date arithmetic will treat as real. FHIR R4's `dateTime` primitive
accepts `YYYY-MM-DD` precisely to avoid that, so the correct fix is a vocabulary change first and
an emitter change second, in a release of its own.

**`cascade validate` now reports how many subjects it actually checked.** Before this change it
returned PASS on records it had no constraints for, and there was no way to tell the difference
from the output. A file whose subjects match no `sh:targetClass` runs zero constraints, and a
SHACL report over zero constraints conforms — so "PASS" meant "nothing was found wrong", which
is not the same as "this was checked".

Every result line now carries a count:

```
PASS clinical/medications.ttl (192 triples; 8 of 8 subjects checked)
PASS clinical/lab-results.ttl (187 triples; 0 of 11 subjects checked; 11 subjects of type
     health:LabResultRecord had no applicable shape)
```

and a directory validation ends with a pod-wide `Coverage:` line naming every type no loaded
shape applies to. The same figures are available under `coverage` in `--json` output.

**If your validation output changes after upgrading, the validator got more accurate — your data
did not get worse.** Nothing that passed before now fails: unshaped subjects are counted and
named, but they do not affect the exit code, because a class with no shape is a gap in the
vocabulary rather than a defect in your data. On a 19-file reference pod this surfaced 292
previously unreported subjects, 122 of them carrying Cascade-namespace types, that were being
reported as passing while nothing ran against them. The vocabulary sync in this same release then
closes 121 of those 122; what remains unshaped is almost entirely subjects typed only in foreign
vocabularies (`prov:`, `fhir:`, `solid:`, `foaf:`, `ldp:`), which Cascade shapes are not written to
constrain.

### Fixed

- **`Shapes:` no longer names shape files that ran nothing.** The reported shapes were derived
  from which vocabulary prefixes a file declared, so a file using `health:` predicates printed
  `Shapes: health.shapes.ttl` even when no shape in it targeted any subject present. Reporting is
  now derived from the shapes that actually selected a focus node. A conditions file that
  previously listed three shape files now correctly lists none, and `--json` gains `shapesFired`
  naming the individual shapes that ran.
- **Class targets now honour `rdfs:subClassOf`.** Shape applicability is resolved per
  [SHACL 2.1.3.1](https://www.w3.org/TR/shacl/#targetClass), so a shape targeting a superclass is
  correctly reported as covering subclass-typed subjects, transitively. Nodes reached through a
  parent shape's `sh:node` are counted as checked rather than reported as unconstrained.
- **A file whose only findings are advisories is no longer counted as failed.** `sh:conforms` is
  false whenever a SHACL report carries any result at all, including `sh:Info`, and the summary was
  reading it directly — so a file with zero violations and one Info advisory printed `WARN` and was
  tallied under **failed**, while the exit code (computed from violations alone) said 0. On a pod
  with no defects the summary read `19 total, 15 passed, 4 failed` and the process exited 0, so one
  of the two was always lying. A file now fails if and only if it carries at least one
  `sh:Violation`; warnings and info are printed per file and counted on the `Issues:` line but do
  not move the pass/fail column, which is what makes the tally and the exit code agree. The same pod
  now reports `19 total, 19 passed, 0 failed` with `4 info`.
- **The vocabulary sync script only ever copied half of what it should have.** It kept two separate
  lists: one naming the vocabularies whose `.shapes.ttl` to copy, and one naming the vocabularies
  whose ontology to copy. The second list had three entries and never grew. `health.ttl` had
  therefore never been synced at all — 928 lines against the 1489 it should have been — and
  `checkup`, `pots` and all four draft vocabularies had no ontology bundled either. The measured
  consequence: **52 of 89 `sh:targetClass` values in Cascade namespaces resolved to a class that the
  CLI's own loaded vocabulary did not define**, meaning the validator was loading shapes that could
  select nothing and report nothing, silently. The script now drives both files from one list per
  maturity tier and exits non-zero if any expected file is missing, and `tests/shapes-sync.test.ts`
  asserts the invariant directly: every Cascade-namespace `sh:targetClass` in the bundled shapes
  must resolve to a class defined in the bundled vocabulary, every shapes file must have a matching
  ontology, each `VOCAB_VERSIONS` row must equal the `owl:versionInfo` of the ontology actually
  bundled, and `dist/shapes` must match `src/shapes` byte for byte.
- **Family-history records no longer land in the FHIR passthrough bucket.**
  `health:FamilyHistoryRecord` was registered in no data-type entry, so import routing fell through
  to its unmapped-type branch and every family-history record a C-CDA import produced was written to
  `clinical/fhir-passthrough.ttl` instead of `clinical/family-history.ttl`. Nothing looked wrong:
  the import succeeded and the section summary counted the records. They were simply filed under
  "type we could not map", which is the one bucket a reader is entitled to skip — and the class now
  has a ratified shape whose consumers look for the file that did not exist.

## [0.11.0] - 2026-08-03

**This release is about record identity — the IRI each record gets, which decides whether a
re-import updates a record or duplicates it, and whether two records stay two records.** Three
things changed. The first two pull in opposite directions, so it is worth being clear which is
which:

1. **Records the source never identified used to get a RANDOM IRI**, so re-importing the same
   document duplicated them, forever. They now get an IRI derived from their own content, so
   they reconcile. **No IRI that a source identifier already determined moves because of this.**
2. **Many kinds of record were identified too coarsely, and ignored the identifier their own
   source assigned them** — lab results by patient, test code and calendar day; conditions,
   allergies, immunizations and patient profiles by a similarly short list; and on the C-CDA
   path, EVERY record type, because the identifier was passed in a position the code reads only
   when nothing else is present, and something else always was. So two genuinely different
   records merged into one and one of them was silently lost. Fixing that necessarily moves
   those IRIs. **These are the release's IRI-breaking changes**, and the upgrade notes below
   say what to do about them.
3. **Whole clinical sections were never imported at all**, and this is not an identity change.
   On a C-CDA document whose custodian organization named a recognized EHR vendor — which is
   what a downloaded portal export is — **lab results, vital signs, family history and
   implanted devices each imported as ZERO records**, and the import reported success. On every
   document, vendor-recognized or not, an allergy written in C-CDA's standard nesting produced
   no record, and a procedure produced a record with no name, date or code. All of these are
   fixed here. **So expect your record count to go UP after re-importing, not merely to see
   IRIs move.** See Fixed, below, and the note on what is still not imported.

### Upgrade notes

- **Breaking for lab results, from EVERY import source.** Lab result IRIs change in this
  release, whether the results came from a FHIR source (a SMART on FHIR connection, a FHIR
  bundle, an Apple Health export) or from a downloaded C-CDA document (a MyChart-style portal
  export). If you have imported labs with an earlier version, records imported by this one
  will not match them.

  What was wrong: a lab result's identity was built from the patient, the test code and the
  calendar DAY, and from nothing else. The measured result was not part of it, the time of day
  was thrown away, and the lab's own identifier from your provider's system was ignored. So two
  different results for the same test on the same day — a fasting glucose in the morning and a
  post-prandial one before lunch — were treated as one record, and one of the two values was
  silently discarded. Which one survived depended on the order the files happened to be read
  in. Serial same-day labs are ordinary medicine (glucose curves, troponin series, repeat
  potassium, before-and-after dialysis), so this did not need unusual data to happen.

  **Both importers carried the same defect, in the same shape, and both are fixed here** —
  together, deliberately, so that lab identity changes exactly once rather than once per
  importer across two releases.

  A lab result now takes its identity from the identifier your provider's system assigned it,
  the same way vital signs already did. When a result carries no identifier, its identity comes
  from the patient, the test code, the FULL timestamp and the measured value, plus the specimen
  and category where the source records them — everything that actually tells two results
  apart.

  **What to do.** Re-import the sources your labs came from, into a fresh pod, and use that.
  Alternatively, keep the pod you have and accept that labs imported before and after this
  release sit side by side as separate records. Records that were merged by the old behavior
  cannot be recovered from the pod — the discarded value was never written — so a re-import
  from the original source is the only way to get them back.

  Measured on the published FHIR Genomics IG example bundles that ship with the conformance
  fixtures: 16 groups of records, 49 records in total, shared an IRI with a record they
  differed from — including six distinct HLA observations collapsed onto a single identity.
  After this change no lab observation collides with another; the only records that still
  share an IRI are the same record appearing in two files, which is correct.

  **What this particular change moved.** Across the FHIR conformance corpus, 46 of 91 converted
  resources were unchanged by it and every one of the 45 that moved was a lab observation;
  across the C-CDA corpus, 40 of 43 identities were unchanged and all 3 that moved were lab
  results. Four more FHIR record types move for their own reason, described in the next note,
  and the whole C-CDA path moves for a third reason described in the note after that.

  **Lab PANELS keep their IRIs, with one narrow exception.** A panel read from a C-CDA document
  whose source gave it neither an identifier nor a test code was previously indistinguishable
  from any other panel drawn for the same patient on the same day, so several genuinely
  different panels shared one record and pooled their results. Such a panel now takes its
  identity from its full timestamp and the set of results it contains, and so moves. A panel
  that carries an identifier — the common case — is unchanged.

- **Breaking for conditions, allergies, immunizations and patient profiles, from FHIR
  sources.** These four kinds of record change IRI in this release, for the same reason lab
  results do and as part of the same one-time change. If you have imported them with an earlier
  version, records imported by this one will not match them.

  What was wrong: each was identified by a short list of fields and by nothing else — a
  condition by patient, one SNOMED code, one ICD code and a calendar day; an allergy by
  patient and a single code read WITHOUT the coding system it came from; an immunization by
  patient, a similarly system-blind vaccine code and a calendar day; a patient by birth date,
  sex, surname and FIRST given name. And in all four, the identifier the source's own system
  had assigned the record was passed in a position the code only reads when every one of those
  fields is empty, which never happens on a real record. So the identifier was discarded on
  every record that carried one, and two records the source had deliberately kept apart became
  one.

  What that cost, concretely:

  - A penicillin allergy recorded as a **mild rash** and one recorded as an **anaphylaxis**
    were one record, and which survived depended on the order the files were read in. Nothing
    about the reaction was part of the identity at all.
  - A condition marked **active and confirmed** and the same code marked **resolved and
    refuted** were one record, on the same terms.
  - Two immunizations of the same vaccine on one day — a **left-arm** and a **right-arm**
    injection, or a dose that was **given** and an entry saying one was **not done** — were one
    record. Lot number, dose, site, route and status were all outside the identity.
  - Two people sharing a first name, a surname, a sex and a birthday were one patient profile,
    and every record belonging to either of them hung off it. Medical record numbers, middle
    names and suffixes were not consulted.

  Each of these takes its identity from the source's identifier now. Where a record carries
  none, the identity is built from everything the importer stores about it, so two records that
  differ in anything the pod will show also differ in identity.

  **What to do.** The same as for lab results: re-import the sources into a fresh pod and use
  that, or accept that records imported before and after this release sit side by side.

  **The merge that was wanted still happens, one layer up.** Two exports of one person from two
  different systems now arrive as two records rather than one, and the reconciler merges them —
  matching a condition on its SNOMED code, an allergy on the allergen, an immunization on the
  vaccine code and date, and a patient on date of birth and sex. The difference is that the
  merge is now counted in the import summary, attributed to the sources it came from, and
  raised as a conflict when the two disagree, instead of happening inside a hash where nothing
  could see it. Measured: importing one person's records from two EHRs into one pod previously
  left TWO patient profiles and an unresolved conflict that `cascade pod conflicts` reported as
  an identity collision — a question invented by the identity layer about two records that were
  never ambiguous. It now leaves one profile and no conflict.

  Measured across the conformance fixture corpus, 121 FHIR resources: **18 moved** (7 patients,
  5 conditions, 3 allergies, 3 immunizations) and 103 were byte-identical. Groups of records
  sharing an IRI with a record they differ from fell from **9 covering 21 records to 6 covering
  13**, and all 6 that remain are the same record appearing in two fixture files, which is
  correct. The worst case in the corpus was in published HL7 example data: one stock example
  patient appears in three Genomics IG bundles under three different server-assigned ids, one
  of them carrying a donor-registry identifier the others do not, and all three collapsed onto
  a single profile — a merge across three documents decided by four demographic fields and
  nothing else, which no test noticed.

  **Nothing else moves ON THE FHIR PATH.** Vital signs, medications, procedures, encounters,
  documents, coverage and claims all keep the IRIs they had when they arrive as FHIR. Verified
  across the same corpus: every one of the 18 resources that moved was one of the four types
  named here. The C-CDA path is a separate matter and is covered by the next note.

- **Breaking for EVERY record type read from a C-CDA document.** If you have imported a
  downloaded portal export — a MyChart or HealtheLife C-CDA, or an IHE XDM zip of them — every
  record from it changes IRI in this release. Not one type: all of them. **Re-importing such a
  document will also produce MORE records than before** — substantially more, if your export
  came from a recognized vendor, because its lab results, vital signs, family history and
  implanted devices were previously dropped in their entirety; that is the third change above,
  and it is a recovery rather than a break.

  What was wrong, and why it was all of them at once: every C-CDA section built its record's
  identity from a list of fields that began with the DOCUMENT'S PATIENT, and passed the source
  record's own `<id>` in a position the code consults only when every one of those fields is
  empty. The patient field was never empty. So the identifier your provider's system assigned
  the record was read on no record at all — not "usually ignored", never read — at all ten
  places a C-CDA record gets an identity. Measured: two entries identical in every field except
  their `<id>` produced ONE record, in all ten sections, and one of the two was discarded.

  It also failed in the opposite direction, from the same cause. That patient field was not
  your patient identifier; it was a value derived from four demographic fields — birth date,
  sex, surname and FIRST given name. So one document recording "John" and another recording
  "Johnny", for the same person with the same medical record number, produced two different
  patient values, and every clinical record in both documents was re-identified along with
  them. Measured: a byte-identical procedure carrying the SAME source identifier became two
  records. So the same design both merged records your provider kept apart and split records
  that were the same.

  And on most real documents there was no identifier left to read anyway. C-CDA's ordinary form
  for a locally minted identifier is `<id root="9a6d1bac-…"/>` with no `extension` attribute,
  which is what Epic and Cerner emit, and nine of ten sections extracted an identifier ONLY
  when `extension` was present. On those records the identifier was discarded outright — which
  is also why `cascade:sourceRecordId` was missing from them, a loss visible in pod output
  today and not only in identity.

  What it is now: a C-CDA record takes its identity from the `<id>` its source assigned it, in
  all four of the forms a real export uses (root plus extension, extension alone, root alone,
  and several `<id>` elements where the first may be a `nullFlavor` placeholder). Where a
  record carries no identifier, identity comes from what the record IS — its codes, its full
  timestamp, its measured value and unit, and the other fields the pod will display. The
  derived patient value is in no key at all: within a pod it either never varies, and so told no
  two records apart, or varied, and every variation was one of the splits above.

  **The patient profile from a C-CDA now uses the medical record number.** It is in
  `patientRole/id` in every real export and was not consulted at all, so two different people
  sharing a birth date, a sex, a surname and a first given name were one profile. Where a
  document carries no MRN, the profile is identified by the whole name (every given name, not
  the first), the whole address and the contact details — all of which the pod displays and none
  of which were in the old key.

  **What to do.** The same as for the FHIR changes above: re-import your C-CDA documents into a
  fresh pod and use that, or accept that records imported before and after this release sit
  side by side. Re-importing the same document twice still produces one record set, before and
  after — that behaviour is unchanged and is held by a test.

  **The scale, measured.** Across the nine C-CDA documents in the conformance corpus and this
  repo's own fixtures, which convert to 56 records: **28 move and 28 do not.** The 28 that keep
  their IRIs are the 19 section-narrative document nodes and the 9 lab results that already
  carried an identifier — a lab result identified by its `<id>` mints exactly the IRI it did
  before, deliberately. Everything else moves: 9 patient profiles, 5 allergies, 5 lab panels,
  3 conditions, 3 immunizations, 2 medications and 1 encounter. Counted as distinct IRIs rather
  than per document, 17 of 44 move. **The FHIR import path is untouched by this change**: 266
  distinct IRIs across the same fixtures, 0 moved.

### Added

- **The import summary now states, per section, how many structured entries it read and how many
  records it wrote.**

  ```
  Structured sections (entries read -> records imported):
    - Allergies: 1 -> 0  <-- NOTHING IMPORTED
    - Family History: 2 -> 2
    - Results: 2 -> 9
    - Vital Signs: 1 -> 8
  ```

  A section that offers structured entries and produces no records is also named in the
  warnings, whatever the cause — a nesting the importer cannot read, a section type it does not
  support, or entries that were genuinely empty. Previously the summary printed a record count
  and a per-type breakdown that simply OMITTED the empty buckets, so an import that dropped four
  entire clinical sections was indistinguishable from one that dropped none. The numbers are in
  `--json` output and in `--report` as `sectionCensus`.

  This is reported on its own merits and independently of every fix below: had it existed, the
  section losses fixed in this release would have been visible the first time anyone imported a
  portal export.

### Known limitations in this release

- **An allergy whose allergen is named only in the section narrative is still not imported —
  but it is now reported.** Some exports code the allergen as absent (`<value nullFlavor="NI"/>`
  with a `<code nullFlavor=…>` whose `<originalText><reference value="#…"/>` points into the
  section's narrative table) and write the substance in words in the narrative only. The
  importer reads structured data, finds no allergen, and writes no record.

  That was silent. It is not any more: the entry is named in the warnings, with its source
  identifier, and the section census shows the section as `1 -> 0`. Recovering the substance
  itself — by resolving the narrative reference, and/or by emitting the record with a
  data-absent reason — is a separate change and is not in this release. **If your export
  records allergies this way, check the import warnings; those allergies are not in your pod.**

### Fixed

- **Lab results, vital signs, family history and implanted devices imported as ZERO records
  from any document whose custodian named a recognized EHR vendor.** This is the largest data
  loss fixed in this release and it affected the most common real input there is: a C-CDA
  downloaded from a patient portal.

  A repeatable C-CDA element — one the CDA R2.1 schema declares `0..*` — is an array when the
  importer forces it to be one and a plain object otherwise, and that forcing was decided in
  two places that did not agree. The XML parser forced thirteen element names on every
  document. Each vendor shim then forced a DIFFERENT set, on documents from that vendor only.
  `<organizer>` and `<supply>` were in the vendor lists and not the parser's.

  So `entry.organizer` was an object on most documents and an array on documents from a
  recognized vendor, and four section handlers read it as an object. Reading a property of an
  array yields nothing, so on those documents the results section, the vital signs section, the
  family history section and the medical equipment section each produced no records at all —
  and nothing said so. **The same document imported 30 records when its custodian was
  unrecognized and 10 when it named a vendor.**

  There is now ONE list of repeatable elements, applied by the parser to every document. Vendor
  normalization can no longer change the shape of anything, a test asserts that it does not,
  and a second test fails the build if any handler reads a property off one of these containers
  again. That last one is the point: this was the third time the same mistake shipped.

- **Allergies written in C-CDA's standard nesting were dropped entirely.** An allergy in a
  C-CDA document is normally recorded as a concern act wrapping the allergy observation
  (`act` → `entryRelationship` → `observation`), which is what Epic and Cerner emit. The
  importer only walked the looser `act` → `observation` shape, so on a standard document it
  produced NO allergy records at all — not a wrong allergy, none. Both shapes are read now.

- **Family history was dropped entirely, for two independent reasons.** The section handler
  read an organizer's component observations as a single object where the parser always
  produces a list, so every field came back empty. On a vendor-recognized document the
  organizer itself was also unreadable, for the reason above. Both are fixed; on such a
  document the first fix alone recovered nothing.

- **Procedure records were written with no name, no date and no code.** The handler read
  `entry.procedure` (and its `entry.act` fallback) as an object where both are always lists, so
  every field it went on to read came back empty — but nothing stopped it writing the record.
  A procedure therefore imported as a bare typed node with none of its content, on EVERY
  document. This was harder to see than the zero-record sections precisely because the record
  count looked right.

- **A resolved problem imported as active, on every document.** A problem's status sits in a
  status observation under `<entryRelationship>`, which is always a list; the handler read it as
  an object, so the status the source stated was never read and the displayed status fell back
  to the "active" default every time. A problem your provider marked resolved is now imported as
  resolved.

- **An allergy's severity, and the allergen name the source wrote for a human, were both
  discarded.** The severity observation sits under `<entryRelationship>` and the allergen name
  in `<playingEntity><name>`; both are lists and both were read as objects. The allergen fell
  back to the coded concept's display name, which names the same substance but is not the string
  your provider chose to show you, and the severity was simply lost. Measured across the C-CDA
  conformance fixtures: every allergy in the corpus had a severity in its source (mild, moderate
  and severe) and NONE of them reached the pod. Both are read now. Severity is part of an
  allergy's identity — a mild rash and an anaphylaxis to one substance are two claims — so an
  allergy that carries no `<id>` of its own moves; every allergy in the corpus carries one, and
  none of their IRIs move.

- **A drug named only in `<manufacturedMaterial><name>` fell through to the narrative and RxNorm
  fallbacks.** Same cause: `<name>` is a list and was read as an object.

- **A root-only `<id>` is no longer discarded, so `cascade:sourceRecordId` survives.** Nine of
  ten C-CDA sections read a record's identifier only when it carried an `extension` attribute,
  so `<id root="9a6d1bac-…"/>` — the ordinary form for a locally minted identifier — was thrown
  away and the record was stored with no `cascade:sourceRecordId` at all. This is the same fix
  as the identity change above and is listed separately because the loss was visible in pod
  output independently of identity.

- **Two C-CDA identity keys were missing the record's own source object.** The vital-sign
  observation re-routed to a lab result, and every medication, passed no source object to the
  last identity tier, so a record with nothing else to go on landed on a shared per-type
  sentinel instead of a hash of itself.

- **A missing drug name no longer merges unrelated medication records.** When a
  `MedicationStatement` or `MedicationRequest` named no drug, the importer substituted the
  literal text "Unknown Medication" and then used it to build the record's identity. Every
  medication with no name therefore got the SAME identity, so they merged into one record
  without warning. The substituted text is still what the record displays; it is no longer
  what the record is identified by, so such records now stay separate and, when they carry
  nothing at all to tell them apart, say so. **A medication that names a drug is unaffected
  and its IRI does not move.**

- **A collapse notice now names the resource type you imported.** Medications are identified
  under a single shared key regardless of which FHIR resource they arrived as, and the notice
  reported that shared key — telling someone who imported a `MedicationStatement` to go
  looking for a `MedicationRequest`.

- **A code the importer did not recognize no longer erases a record's identity.** A condition
  coded in anything other than SNOMED or ICD — a local hospital code, or nothing but the
  problem's name in `code.text`, which is ordinary in portal exports — contributed nothing at
  all to its own identity, so every such condition recorded for one patient on one day was one
  record. Allergies and immunizations had a narrower version of the same fault: they read only
  the FIRST code on the record and read it WITHOUT the coding system it came from, so two
  systems that happen to reuse a number were indistinguishable. All the codes now count, each
  paired with the system it belongs to.

- **A placeholder name is no longer part of what a record IS.** "Unknown Condition", "Unknown
  Allergen" and "Unknown Vaccine" are still what a record with no name DISPLAYS. Widening the
  identity keys above could have pulled them into identity, where a placeholder turns "we do
  not know" into "these are the same record"; the keys read the source's own fields instead,
  and a test now holds each of the three to displaying the placeholder while still telling the
  records apart.
- **Two records that share one subject IRI but disagree on content are no longer silently
  reduced to one.**

  Cascade subject IRIs are content-hashed, so the reconciler treated a second arrival of an
  IRI as a re-import of the same record and passed over it. That is right for a re-import
  and wrong for an identity COLLISION — two genuinely different records that an identity key
  narrower than the records themselves minted onto one IRI. A fasting glucose of 95 and a
  post-prandial of 310, drawn the same day, are exactly that shape, and serial same-day
  results are ordinary clinical practice (glucose curves, troponin series, repeat potassium,
  pre/post dialysis).

  The consequence was silent clinical data loss on the primary import path: one of the two
  values was discarded, the loss was reported as successful deduplication, no conflict was
  written, nothing was printed — and WHICH value survived was decided by the order the
  inputs happened to be enumerated, i.e. by the filesystem. The same two files imported on
  two machines could leave a normal glucose in one pod and a critical hyperglycemia reading
  in the other.

  The reconciler now compares the records behind a shared IRI:

  - **Identical content is still a re-import**, handled exactly as before. Per-run
    bookkeeping (`clinical:importedAt`, `cascade:reconciliationStatus`, merge lineage,
    ingestion source labels) is not content, and neither is the difference between a
    reference edge stored resolved in the pod and the same edge carried as an unresolved
    placeholder by a fresh conversion. Nothing here changes for an ordinary re-sync.
  - **Differing content is a COLLISION**, and it is split rather than merged: every distinct
    content keeps its own record. This follows the rule the identity layer already states —
    when identity is uncertain, prefer a split, because a duplicate is recoverable and a
    merge is not. The IRI the identity layer minted stays occupied by one of them, so
    nothing that referenced it starts dangling, and which one that is depends only on the
    records' own contents, never on input order. Reversing the input order now produces a
    byte-identical pod.
  - **The collision is raised as an unresolved conflict** through the existing queue:
    `settings/pending-conflicts.ttl`, `cascade pod conflicts` (which exits 1), and
    `cascade pod resolve`. The conflict names which predicates disagree. `pod import` prints
    a warning rather than reporting the collision as a duplicate, and the two split records
    are kept out of each other's match candidates for that run, so a question raised for a
    person is not answered by an automatic merge in the same breath.

  The import summary gains `identityCollisionsSplit`, and `duplicateSubjectsDropped` now
  means only what it says: a record the pod already held, byte for byte.

  **No IRI moves for any pod that has no collision in it.** Where a collision does exist,
  the record that previously survived keeps its IRI and the record that was previously
  DELETED reappears under a new derived one, so this recovers data rather than relocating
  it.

- **`src/lib/reconciler.ts` is searchable again.** It used NUL as a key delimiter written as
  a raw byte rather than as an escape, which made `file(1)` classify the source as binary
  and made `grep` and `ripgrep` skip all 1,339 lines of it without saying so — a content
  search returned "no matches" for symbols the file demonstrably contains. The three sites
  now use `\u0000`, which is the same string, and a test rejects a raw NUL anywhere under
  `src/`.

- **Re-importing a document no longer duplicates the records in it that carry no `id`.**
  This closes the known limitation named in 0.10.0.

  Every importer minted a subject IRI from the source resource's `id`, and when a resource
  had none, made one up: a random UUID on the FHIR clinical path, `Math.random()` in the
  genomics converters, and a per-run import timestamp in the phenopacket and C-CDA
  converters. Because a fresh IRI is indistinguishable from a new record, importing the same
  document twice produced a second copy of every id-less record in it, on every import,
  with no warning. `Resource.id` is optional in FHIR, so this was reachable from real
  payloads — transaction Bundles, contained resources, exported and hand-authored documents,
  and C-CDA files whose `ClinicalDocument` carries no `<id>`.

  Identity for these resources now comes from the resource's own content: the same record
  yields the same IRI across runs, across machines, across working directories, and
  regardless of its position in a bundle. Different records still yield different IRIs.

  **This change moves no IRI that a source identifier already determined** — see point 1 of
  the summary at the top of this section. Where a source resource carries an identifier, the
  IRI it produces here is byte-for-byte what previous versions minted. The lab-result change
  under Upgrade notes is a separate change and is the release's only IRI break.

  Server-assigned volatile fields are excluded from the content hash — `meta.lastUpdated`,
  `meta.versionId` and `meta.source` — so a resource re-fetched from an EHR keeps its
  identity even though the server stamped it with new metadata. Generated narrative (`text`)
  is excluded too wherever structured fields exist, since servers re-render it freely.

  **When identity is uncertain, this errs toward a duplicate rather than a merge.** A
  duplicate is recoverable: all the data is present and can be reconciled later. A merge is
  not: the second record's content is gone. So a resource with no structured content still
  takes its identity from its narrative — two Conditions whose only content is
  "Type 2 diabetes mellitus" and "Metastatic breast cancer" remain two records. The cost is
  that a server which re-renders such a narrative can produce a duplicate, which is the
  failure worth preferring.

  A resource with genuinely nothing — no id, no structured content, no narrative — does
  collapse onto a shared IRI, because there is no content to lose and splitting would mint a
  fresh IRI on every sync. That case now emits a warning naming what happened rather than
  passing silently.

---

## [0.10.0] - 2026-08-02

**If you are upgrading from 0.5.11, this release contains everything since.** 0.6.0, 0.6.1
and 0.7.0 were written up below but never published to npm, and the 0.8/0.9 line was never
cut at all, so the registry went straight from 0.5.11 to here. Their notes remain in their
own sections; this section covers the work that had not been released under any number.

From this release onward every publish is tagged `v<version>` on its release commit, so the
registry, `package.json` and the git tags cannot drift apart again.

### Upgrade notes

- **Breaking for genomics data only.** VCF import now derives `genomics:SequencingRun`
  identity from file CONTENT rather than the file's absolute path (see below). Variants and
  runs imported by an earlier version carry path-derived IRIs and will not match records
  imported by this one. Re-import affected VCFs, or accept that old and new records sit side
  by side. Nothing outside the VCF path changes identity.
- **`pod export` now refuses an encrypted pod** unless you pass `--allow-encrypted`. If you
  script exports of encrypted pods, add the flag; the export is stamped with a note
  explaining what the ciphertext is.
- **Read verbs now exit 2 when they cannot read a pod** instead of exiting 0 with an empty
  answer. If you consume this CLI programmatically, treat exit 2 as "could not read what
  exists", which is not the same as "nothing is there". The full contract is in
  `docs/exit-codes.md`.
- **`pod info` prompts for a passphrase** when run interactively against an encrypted pod;
  previously it read the environment only.
- **`pod extract` refuses its write path on an encrypted pod** rather than writing plaintext
  into a sealed one. Its read path works. See the known limitations below.

### Known limitations in this release

Stated plainly rather than discovered later:

- **`pod extract` cannot write to an encrypted pod.** Its five output files and the index
  append are still plaintext-only, so extraction is unavailable on encrypted pods and now
  refuses rather than corrupting. Tracked as backlog 3.68.
- **Identity minting is non-deterministic for source resources that carry no `id`.** Several
  importer paths fall back to a random value when a FHIR resource or phenopacket element has
  no identifier, so re-importing such a resource mints a new IRI each time instead of
  reconciling. FHIR servers assign ids to searched resources, so this is reached mainly by
  hand-authored, exported, or contained resources. The VCF path described below is now immune
  to this by construction. Tracked as backlog 3.74 and being addressed next.
- **`--json` success payloads state readability only on `pod info`.** Other read verbs report
  the negative case in the same vocabulary but do not state the positive one. Tracked as
  backlog 3.69.

### Added

- **One pod read layer, and a test that forbids going around it** (backlog 2.33). Encryption was retrofitted onto a CLI whose read verbs each walked the pod's files and parsed them independently, so the DEK was an argument every caller had to remember rather than a property of the open pod. Every verb had to be taught about it one incident at a time, and each one that had not yet been taught shipped the same lie: an encrypted pod reported as an empty one. A new module, `src/lib/pod-read.ts`, is now the single door. `openPod()` resolves the key ONCE per invocation (`CASCADE_POD_PASSPHRASE`, then a hidden TTY prompt when interactive, then a clean typed failure) and returns a `PodReader` through which every record read flows; a verb that forgets the key cannot be written, because no read call takes one. Failures are typed (`decrypt` / `parse` / `io`), each carrying the pod-relative path and a tidied reason, and `PodReadLedger` applies the weighting settled in the previous release so no caller restates it: a decrypt failure is ALWAYS fatal (the pod's key is wrong for that file and nothing about its contents is known), a parse failure is fatal only for a REGISTERED record file (`clinical/…`, `wellness/…`) and a loud warning for any other `.ttl` a pod holds (notes, analyses, literature, app resources), and an I/O failure is fatal. The pieces that used to be three separate spellings of the same idea are absorbed into it: `parseDataFile`, `readPatientProfile`, `resolvePodDekIfEncrypted`, the graph loader's `dek ? readResource : fs.readFile` branch, and the reporting helpers. The record-file registry moved to `src/lib/pod-data-types.ts` so the layer can consult it without importing a command module; `commands/pod/helpers.ts` re-exports both, so no existing import path changed. `tests/pod-read-layer-chokepoint.test.ts` greps `src/` and FAILS if `parseTurtleFile` / `parseDataFile` — or a hand-composed `parse*(readResource(...))` record read — appears outside a short, commented allowlist, so a new verb cannot quietly take the old path.

- **A verb-agnostic read-honesty battery** (backlog 2.33). Per-verb regression tests only ever protect the verb that already broke, and this class of bug arrived once per verb. `tests/pod-read-conformance.test.ts` builds ONE encrypted fixture pod and runs the same five-state matrix — correct passphrase, passphrase unset, wrong passphrase, one plaintext stray among sealed files, `settings/encryption.json` missing — across every read verb **by enumeration**: it walks the commander registry and fails if a registered `pod` subcommand is not classified in its table, so a new verb inherits coverage by existing rather than by someone remembering. The assertions are the contract: the correct passphrase produces real data (nonzero counts where the fixture has records), every unreadable state produces a nonzero exit naming the reason, and nothing ever exits 0 with an empty answer over a pod that has data. Exit codes are pinned with it — 0 success, 1 user/input error, 2 could not read what exists. The MCP read tools run the same matrix in-process. Verbs run as real subprocesses because some call `process.exit` directly and the exit code is the thing under test; the fixture re-wraps its own DEK under cheap Argon2id parameters so ~30 invocations cost seconds rather than minutes. 44 tests.

- **Full-scale Synthea bundle == split regression corpus**. R5's committed synthetic fixture (9 files) proves the once-per-invocation cross-file resolution mechanism, and the real Apple Health export measures the real source (which structurally carries no Encounter resource, so its `hasEncounter` answer is a permanent zero and it cannot be committed). This adds the missing integration-grade, PHI-free corpus with full relationship richness in the one-resource-per-file layout: a small committed splitter (`scripts/2026-07-23-split-fhir-bundle.mjs`) deterministically splits a FHIR Bundle into the Apple Health shape, and a new test (`tests/synthea-split-corpus.test.ts`) splits the committed Synthea specimen (Grant908_Haley279, 254 resources) at test time and imports BOTH layouts into fresh pods, asserting they are equivalent: identical 236 record subjects and identical 249 resolved edge triples across all four families (`clinical:hasEncounter` 181, `clinical:hasLabResult` 31, `clinical:indicationReference` 19, `coverage:relatedClaim` 18), with nonzero encounter resolution the real export cannot exercise, and the split import byte-deterministic across runs. The bundle is committed once, minified (`test-fixtures/synthea-grant908-bundle.json`); the 254-file split is generated at test time so the repo carries one artifact, not 254. This makes the bundle == split equivalence a committed invariant that catches any future per-batch or per-file resolution regression at full scale.

- **Relations trapped in literals are lifted into real edges at import** (graph-meaning slice M1). Two relation families were present in real pods but stranded in strings no graph query can follow, and one of them was being discarded outright. (1) `clinical:linkedConditionIds`, the literal Cascade Checkup packs related-condition UUIDs into, is now parsed and materialized as real `clinical:linkedCondition` edges. The parser accepts comma AND space delimiters: Checkup emits comma-separated lowercased UUIDs, while the clinical v1.10 deprecation comment describes them as space-separated (the comment is wrong; filed separately). Each UUID resolves against a pod-wide condition index built from subject IRIs (both the `urn:uuid:` and Checkup's `<#condition-{uuid}>` fragment forms) and `sourceRecordId` literals; an unresolvable UUID is counted and NOT written, and a self-link is never written. The deprecated source literal is retained this slice, so nothing is lost ahead of Checkup's own data migration. (2) A record's coded clinical reason (`reasonCode` on MedicationRequest, MedicationStatement, MedicationAdministration, and Procedure) was previously dropped by the converter entirely. It is now retained as a `clinical:indication` literal (one per record, joined, because `clinical:MedicationShape` caps it at `sh:maxCount 1`) AND matched against the condition records in scope to materialize `clinical:parsedIndicationReference` (new in clinical v1.12), a subproperty of `clinical:indicationReference` so one traversal over the superproperty returns both stated and parsed indications while the predicate itself carries the basis. Matching is code-first (exact coding-system + code identity, skipping unmappable systems such as ICD-9) with an exact normalized-name fallback; an edge is written only when EXACTLY ONE candidate matches, and ambiguous, unmatched, and already-stated cases are counted in the import report rather than guessed. A record that already states the same indication via `reasonReference` never gets a parsed restatement of it. Free-text `clinical:indication` / `clinical:reasonForUse` / `checkup:reasonForUse` literals arriving through the Turtle passthrough path are lifted by the same name fallback. **The lift runs once over the merged, reconciled result** (every input file plus the existing pod), not per file, because the condition a literal names is routinely in another file of the same import or already in the pod: an Apple Health export is one FHIR resource per file, so an in-batch-only match would find nothing. `convert()` gains a `deferLiteralLifting` flag for that caller; by default it resolves against its own batch and drops what does not match, so no placeholder can reach serialized output on the standalone path. The pass is idempotent (a re-import reports already-present edges as redundant instead of duplicating them) and deterministic (candidate sets are sorted before the unambiguity check). The new predicates are not in the Workbench edge-ranking allowlist, so the app cannot see them and the verdict path is untouched by construction. Verified: on a real provider export reached via Apple Health, which carries **0** `reasonReference` and would otherwise yield no indication edge at all, the import materializes **26** `parsedIndicationReference` edges (plus 9 ambiguous and 15 unmatched, all counted) and preserves 27 reason literals that were previously discarded; traversal reaches them in both directions (`--neighbors --edge clinical:parsedIndicationReference` returns the indicated conditions from a medication, and 16 medications/procedures back from one condition) and `--all --edges` projects all 26. Fresh Synthea specimen: every existing edge family unchanged (181 `hasEncounter`, 19 `indicationReference`, 31 `hasLabResult`, 18 `relatedClaim`), 9 previously-dropped reasons now retained as literals, 0 lifted (its 9 reason codes genuinely match none of its 17 condition codes, confirmed against the source bundle). `cascade validate` clean on all three specimens (20/20, 17/17, 11/11); both corpora byte-deterministic across runs (timestamps excepted); `pod query` with no flags byte-identical to before.

- **Record-to-encounter and medication/procedure-indication edges** (b/c). The FHIR converters carried the visit context (`resource.encounter`) and the clinical reason (`reasonReference`) as source data but dropped both: a fresh Synthea import materialized zero encounter or indication edges even though the bundle holds 168 top-level encounter references and 19 `reasonReference` links. Two new record-to-record edge families now flow through R1's end-of-batch reference-resolution machinery (emit a placeholder, then rewrite to the target's real minted subject at end of batch, or drop and count when the target is absent): (1) `clinical:hasEncounter` from `resource.encounter` on Observation (lab and vital), Procedure, Condition, DiagnosticReport, MedicationRequest, Immunization, and ImagingStudy, plus the nested `DocumentReference.context.encounter[]` array; (2) `clinical:indicationReference` from `reasonReference` on Procedure, MedicationRequest, and MedicationAdministration. Two shared helpers keep every site on the one placeholder path, so resolution, the drop-and-count policy, and the per-predicate import-summary tally all come for free, and the edges traverse through the graph query surface (`--neighbors`, `--all --edges`) unchanged. `reasonCode`/`indication` free-text mapping is untouched, so no indication is duplicated. Needs the clinical v1.11 domain widen (below) so an indication edge on a Procedure does not imply the Procedure is a medication. Verified: fresh Synthea specimen resolves 181/181 `hasEncounter` (168 top-level + 13 DocumentReference) and 19/19 `indicationReference`, zero dangling, zero leaked placeholders; `hasLabResult` (31) and `relatedClaim` (18) are unchanged; two imports produce byte-identical clinical containers.
- **C-CDA encounter extraction completeness and panel-to-visit edges** (c/d). Two defects, verified against a retained Epic export. (1) The Encounters-section extractor read `entry.encounter` (which the C-CDA parser always normalizes to an array) as a single object, so every field came back undefined and all encounters collapsed into one bare, content-hash-identical record. It now iterates the array and mints one populated `clinical:Encounter` each, with a display-name fallback (`@_displayName`, then a `translation`'s display name, then a plain-text `originalText`; a narrative `<reference>` `originalText` is a pointer, not a literal, and is skipped rather than misrecorded as a type). (2) The patient's real visit history lived nowhere in the output: the fully-defined `<encounter>` elements (dozens of references resolving to 20 distinct visits) sit nested inside the Results section's lab organizers, which no extractor read. The results extractor now collects each organizer's encounter(s), mints one `clinical:Encounter` per distinct visit (a shared `buildEncounterRecord`, deduped across the section), and links each lab panel to its visit with `clinical:hasEncounter`. `CCDA_FORWARD_EDGES` gains `clinical:hasEncounter` so the import-summary census counts the new family. Verified: fresh re-import of the retained export produces 20 populated encounter records (was 1 bare) and 55 resolving `hasEncounter` edges, `hasLabResult` (498) and the 55 lab-reports unchanged, `cascade validate` clean (14/14 files).
- **Graph-aware pod query surface**. A pod is a typed RDF graph, but `pod query --all` flattened it to per-type record buckets with every edge discarded. Two read-only, additive flags now expose the record-to-record edges the importer materializes (`clinical:hasLabResult`, `coverage:relatedClaim`, and any future edge, generically), built on the `n3.Store` already shipped (no new dependencies): (1) `pod query --neighbors <iri> [--hops N] [--edge <pred>...]` returns the typed neighborhood of a record as JSON, traversing stored forward edges in **both** directions (a lab result reaches its report via the inverse of `hasLabResult`, reported as `direction: "in"`); `--hops` defaults to 1 and caps at 3; `--edge` is repeatable and accepts a full IRI or a `prefix:local` CURIE; an unknown seed or bad flag is a clean error. (2) `pod query --all --edges` adds a top-level `edges` array of `{ subject, predicate, object }` restricted to record-to-record edges, alongside the existing flat buckets. An edge is defined generically (any triple whose subject and object are both record subjects), so no predicate is hardcoded and future reason/encounter edges flow through unchanged; `rdf:type`, code-system IRIs, and vocab terms fall out because their objects are not record subjects. Output is deterministic (stable ordering by predicate then subject/direction then neighbor IRI) and strictly additive: `pod query --all` **without** `--edges` is byte-identical to before (locked in by a test), and encrypted pods traverse through the same decrypt path. JSON contract documented in `docs/2026-07-16-graph-query-json-shapes.md`. This is the protocol-side prerequisite for graph-native retrieval in Workbench (seed-then-expand over typed edges). Verified: fresh Synthea specimen reports 49 edges (31 `hasLabResult` + 18 `relatedClaim`); a report's neighborhood is exactly its results at hop 1, a result reaches its report (in) and its siblings at hop 2; byte-deterministic across runs.
- **C-CDA lab panels are materialized as records with membership edges**. The C-CDA results section (`templateId 2.16.840.1.113883.10.20.22.2.3.1`) previously walked a BATTERY organizer as a mere wrapper: it emitted the member `health:LabResultRecord` observations and discarded the panel identity, so a real MyChart export with 55 lab panels imported 461 lab-results and zero lab-reports (no record-to-record edge on the C-CDA path at all). The converter now mints one `clinical:LaboratoryReport` per BATTERY organizer, with a `clinical:hasLabResult` edge to each of its member results, so C-CDA imports carry the same panel-to-result edge family the FHIR path does. Each edge object is a member's real minted subject computed in the same walk, so every edge resolves by construction; the import summary now tallies the C-CDA edges alongside the FHIR ones. The panel subject is content-hashed from patient + panel LOINC code + clinical date + the organizer's own id (root:extension), so re-importing the same document yields the same subject (an exact re-import dedupes rather than doubling the panels) and two imports produce byte-identical panel subjects. The organizer id is a first-class identity field because real Epic organizers routinely omit the organizer-level `<code>` (47 of 55 in the acceptance export), and keying on code + date alone would collapse distinct same-day panels and pool their members. Panel records carry `clinical:panelName`, the LOINC `clinical:loincCode` when the organizer code is LOINC, `clinical:documentDate` (the organizer's `effectiveTime`, falling back to the earliest member result date, then to the import timestamp only when the document carries no date at all), and the `ClinicalDocument` shape's required `importedAt` / `fhirResourceId` / `fhirResourceType` fields, so they validate. CLUSTER organizers in the results section are left as standalone member results (no panel), and standalone observations are untouched. Verified: fresh import of the retained MyChart export yields 55 lab-reports and 498 `hasLabResult` edges, all resolving with zero dangling or placeholder IRIs, `cascade validate` clean; a double import stays at 55 panels; the FHIR path is unchanged (Synthea specimen still 31/31 `hasLabResult` + 18/18 `relatedClaim`).

### Changed

- **BREAKING for genomics data: VCF import now derives `genomics:SequencingRun` identity from the file's content instead of its path** (backlog 3.7). The run IRI was minted by hashing `ImportContext.inputPath`, and every `genomics:Variant` and sample IRI derives from the run IRI, so the identity of an entire imported genome moved with the file. Importing the same VCF from a second location — after moving it, renaming it, copying it to another machine, or re-downloading it to a different directory — minted a second `SequencingRun` and a duplicate set of Variants rather than reconciling with the records already in the pod. Measured on identical bytes at two paths: runs `b3f1b1b5-…` and `5726393c-…`, 1725 variants each, nothing in common. The run IRI is now `deterministicUuid("SequencingRun|sha256:<digest>")` where the digest is a SHA-256 over the DECOMPRESSED VCF content, so the same logical VCF yields the same identity whether it is stored plain, gzipped, or re-gzipped at a different compression level (gzip output is not byte-stable across compressors, so hashing the raw file bytes would have reproduced a subtler version of the same defect). The header coordinates the old key also carried (`fileDate`, `source`, `reference`) are read out of the content and so are already determined by the digest; they were dropped rather than restated. The input path is still recorded as `sourceId` on the import-manifest entry, which is where "where did these bytes come from" belongs — provenance, not identity.

  **What this means if you already hold imported VCF data:** every `genomics:SequencingRun`, `genomics:Variant`, and sample IRI minted by an earlier release was derived under the path-based scheme and will NOT match what this release mints for the same file. Re-importing a VCF into an existing pod will therefore add a fresh set of records alongside the old ones instead of reconciling with them. There is no automatic migration. If you are carrying genomics data forward, re-import into a clean pod, or map the old run IRI to the new one yourself and rewrite the derived IRIs. This is deliberately being done now, while the change is cheap: it only gets more expensive the longer path-derived genomics IRIs stay in circulation. Non-genomics importers are unaffected — no other format derived identity from the input path.

  The conformance oracle (`conformance` repo, `fixtures/genomics/vcf/sample-clinvar.expected.ttl`) was regenerated against the new scheme and verified to be isomorphic to the old one modulo IRI renaming: 21,891 triples both sides, 1725 Variants, identical predicate and literal multisets, and a unique structural bijection over all 1726 minted IRIs under which the old graph replays exactly onto the new one. The two `tests/vcf-conformance.test.ts` cases that had been quarantined out of CI because the oracle only reproduced at one absolute path are un-quarantined, and `tests/vcf-content-addressed-identity.test.ts` pins the invariant directly.

- **`pod export` refuses an encrypted pod unless `--allow-encrypted`, and stamps the export when you use it** (backlog 3.67; decision D-CLI-2). This command copies bytes rather than parsing them, so it was the one read verb that "worked" on an encrypted pod: it produced a zip or directory full of ciphertext, reported success, and was indistinguishable from a healthy export until somebody opened it. Exporting a sealed pod is now an explicit choice. Without the flag the command exits **1** (not 2 — nothing failed to be read; the user has a decision to make) and says what the alternatives are; the refusal does not need the key, so it is the same answer in every passphrase state. With `--allow-encrypted` the export proceeds AND carries an `ENCRYPTED-EXPORT-README.md` explaining that the files are ciphertext rather than damaged, where the wrapped key lives, and what is needed to read them — so a clinician handed the archive gets an explanation instead of a brick. Plaintext pods export exactly as before, with no flag and no notice.

- **`pod info` resolves the passphrase the same way every other read verb does.** It previously read `CASCADE_POD_PASSPHRASE` only, and only for the owner's name. It now uses the shared resolution (env var, then a hidden prompt when interactive), so an interactive `pod info` on an encrypted pod asks for the passphrase instead of silently degrading. Scripted callers that relied on the env-only path are unaffected when the variable is set; those that relied on getting exit 0 and an empty summary without it will now get exit 2 and a stated reason, which is the point of the fix above.

- **Embedded clinical shapes synced to spec clinical v1.12** (spec tag `vocab/clinical-v1.12`). Adds `clinical:parsedIndicationReference`, an `rdfs:subPropertyOf clinical:indicationReference` marking an indication edge the importer DERIVED by parsing a coded or free-text reason on a record and matching it to a condition, as distinct from `clinical:indicationReference` proper, which restates a `reasonReference` the source explicitly carried. Modeled as a subproperty so traversal over the superproperty returns both families while the predicate remains the machine-readable basis: no reification and no RDF-star, so the edge stays a plain triple every existing consumer already reads. It deliberately carries no confidence score, because this is a deterministic parse of what the record says and not structural or temporal inference (which stays out of the pod and is computed at query time). `ParsedIndicationReferenceEdgeShape` is warning-only and `sh:nodeKind`-only, with no `sh:class`, matching `IndicationReferenceEdgeShape` and the v1.11 per-file-validation rationale. `VOCAB_VERSIONS` now reads `clinical=1.12`. Verified: `cascade validate` clean on pods carrying the new edges (20/20, 17/17, 11/11 files).

- **Embedded clinical shapes synced to spec clinical v1.11** (spec tag `vocab/clinical-v1.11`; two edge-vocabulary refinements the R3 importer needs). (1) `clinical:indicationReference` dropped its restrictive `rdfs:domain clinical:Medication` in favor of the broad-domain comment + SHACL pattern the other cross-class edges use: FHIR carries `reasonReference` on Procedure, MedicationRequest, MedicationAdministration, Encounter, and other event resources, not only medications (Procedure is 17 of the 19 links in the Synthea specimen), and the old domain would have made an OWL reasoner infer those Procedures are medications. (2) `HasEncounterEdgeShape` and `LinkedConditionEdgeShape` dropped their `sh:class` constraints (`clinical:Encounter` / `clinical:Condition`), keeping `sh:nodeKind sh:IRI`. Cascade stores records in per-type files and the reference validator checks each file independently, so an edge whose target lives in a sibling file (a lab result pointing at an encounter) can never satisfy `sh:class`: it produced a `sh:Warning` on every well-formed, fully-resolving edge (all 181 `hasEncounter` edges of the specimen) and never caught a real error. Target class stays guaranteed at import time (an edge is written only when it resolves to a real record) and can be re-checked by a future pod-wide validator; this aligns both shapes with the always-open `IndicationReferenceEdgeShape`. Shapes-only sync (no `clinical.shapes.ttl` change was needed for the domain widen, which the edge shape never encoded). `VOCAB_VERSIONS` now reads `clinical=1.11`. Verified: `cascade validate` is clean (20/20 files, 0 violations, 0 warnings) on a fresh Synthea pod carrying the R3 edges.
- **Embedded clinical shapes synced to spec clinical v1.10** (graph edge vocabulary; spec PR the-cascade-protocol/spec#9, tag `vocab/clinical-v1.10`). `scripts/sync-shapes-from-spec.sh` refreshed `src/shapes/clinical.ttl` and `src/shapes/clinical.shapes.ttl` so `cascade validate` knows the new record-to-record edge terms: `clinical:hasEncounter` (record to encounter), `clinical:indicationReference` (medication to condition/observation), and `clinical:linkedCondition` (condition to condition, replacing the now `owl:deprecated` `clinical:linkedConditionIds` literal). The `clinical:hasLabResult` range was also corrected from `clinical:LabResult` to `health:LabResultRecord` to match what both importer paths actually type panel members. The three new edges get open-world `sh:targetSubjectsOf` PropertyShapes (IRI nodeKind, `sh:class` where the range is committed, `sh:Warning`, no `minCount`), so validation is strictly additive: a fresh Synthea import still validates clean, and pods carrying none of these predicates are unaffected. Shapes-only sync; no importer or CLI behavior change here (the importer materializes these edges in a later slice). `VOCAB_VERSIONS` now reads `clinical=1.10`.

### Fixed

- **`pod info` no longer prints a summary of nothing over an encrypted pod** (backlog 3.20). Every data file was parsed as PLAINTEXT, and the DEK was resolved for the owner's name only — non-interactively, best-effort, and silently abandoned on a wrong or absent key. On an encrypted pod that meant every parse failed, every failure was swallowed by a `continue`, and the command printed "This pod has no data files yet" at exit 0; in `--json` it produced `"patient": {}` with empty `clinical` / `wellness` arrays and an extraction status of all zeros, which is byte-for-byte what a genuinely empty pod produces. `analysis/review-queue.json` was read with a plain `fs.readFile` even though it is inside the encrypted set, so the pending-review count was a silent zero for the same reason. Every read now goes through the pod read layer. A pod that cannot be opened exits **2** with a message naming the state ("this pod is encrypted and the passphrase was not provided / did not open it") and, under `--json`, an envelope carrying `encrypted: true`, `readable: false` and a machine-readable `reason`; a pod that opens but holds a file that will not read exits **2** naming the files. The successful `--json` payload now states `encrypted` and `readable: true` positively, so a consumer can branch on the state instead of inferring health from the absence of an error.

- **MCP `cascade_pod_read` and `cascade_pod_query` no longer hand an agent an empty pod** (backlog 3.65). Both handlers called `parseDataFile(filePath)` with no DEK, and `pod_read` read the patient profile the same way, so on an encrypted pod they returned a SUCCESSFUL result with `totalRecords: 0`, `recordCounts: {}` and `"name": "Unknown"`. An agent restates whatever it is handed, so that was not a soft failure but a confident false statement about someone's health record. Each handler now opens the pod once through the read layer and returns a TYPED error instead of a hollow success: `code: "pod-unreadable"` with `reason: "passphrase-missing" | "passphrase-incorrect"` when the pod will not open, and `code: "pod-files-unreadable"` with the offending file list when it opens and a file inside it does not. No successful payload is emitted in either case, and the audit entry is no longer written for a read that did not happen.

- **`pod erase` no longer says "not found" about a file it could not open** (backlog 3.66). The search loop did `catch { continue }` past any file it failed to read, so on an encrypted pod read without the key EVERY bucket was skipped and the command reported "Record not found in any bucket file" — about a record sitting right there — at exit 1. For an erasure verb the direction of the error is the whole point. Read failures are now collected instead of stepped over: if the record is not found AND any file was unreadable, the command exits **2** with a message naming those files and stating explicitly that the record was not found in the files that COULD be read, which is not the same as the record not existing, and that nothing was erased. If the record IS found while other files were unreadable, the erasure proceeds and a warning names the files that were not searched, so the claim "this record is gone from the pod" is bounded by what was actually looked at. The scan no longer stops at the first match (only the first match is still erased), so whether the user is warned does not depend on where an unreadable file happens to sort. A pod that will not open exits 2 rather than 1.

- **`pod extract` reads `clinical/documents.ttl` through the pod key** (discovered while sweeping 3.20; same defect, previously unfiled). The narrative-block scan used a plaintext `parseTurtleFile`, so on an encrypted pod it parsed ciphertext and exited 1 with "Failed to parse clinical/documents.ttl". The read now goes through the read layer; a pod that will not open, or a documents file that will not read, exits **2** with a message saying what it is NOT. The extraction WRITE path (`clinical/ai-extracted.ttl`, the review queue, the discard log, the index append) is still plaintext-only, so the command now refuses the mutating path on an encrypted pod with an explanation rather than dropping readable files into a sealed one; `--dry-run` is read-only and works normally.

- **`pod query` no longer reports a pod it could not read as a pod with nothing in it.** Every read in the command goes through `parseDataFile`, which answers a decrypt failure or a parse failure with `{ records: [], error }`. That error travelled in a per-bucket `error` field on an otherwise successful payload, so on an encrypted pod the command exited **0** with all fifteen registered buckets present, every `count` zero, and the reason buried where no consumer looked. Measured on a throwaway encrypted pod holding 236 records: with the passphrase, exit 0 and the real counts; with the manifest removed so the command did not know to ask for a key, exit **0** and 15 buckets of zero; with one sealed file left in the clear, exit **0** and that bucket zero. Any caller reading `count` — which is what a record count is — saw an empty pod and said so. This is the same lesson `pod conflicts` learned in the previous release, applied to records: a read failure now exits **2** with a message that names the files and ends by saying what it is NOT. Two failures are weighed differently, because failing on anything would be its own outage: a file that will not DECRYPT is a key problem and is always fatal, while a file that opens and is not valid Turtle is fatal only for a registered record file (`clinical/…`, `wellness/…`) and is a loud warning for the unregistered `.ttl` files a pod also holds (notes, investigations, reports, analysis bundles) — one stray file must not blank a whole record list. The `--all --edges` projection and `--neighbors` traversal take the same guard, so "this record has no edges" and "no record found with that IRI" are no longer answers given over files that never opened. Exit 2 also replaces exit 1 when the pod itself cannot be opened (no passphrase, wrong passphrase), so a caller can tell a read failure from a usage error. Covered by 8 new regression tests on a real encrypted pod.

- **A re-import no longer appends duplicate stated-edge triples, and says honestly that nothing was new** (3.53, 3.52). Re-importing the same data is the normal update path, and it grew the pod on every run. A record-to-record edge reaches the reconciler in two spellings: already RESOLVED, as the pod holds it, and still a PLACEHOLDER, as a fresh conversion emits it (reference resolution is deferred to once per import invocation, R5). Full quad-identity dedup cannot see they are one statement, so both survived, the import's resolution pass rewrote the placeholder to the very same target, and the subject ended up stating the edge twice. Measured before the fix on this repo's fixtures: one bundle's 11 stated edges became 17 statements and Turtle grew 19,282 to 20,807 bytes (+7.9%), with `cascade:reconciliationStatus` growing without bound (0, 5, 10 across three imports) because the reconciler re-derives it while the previous run's copy arrives as an ordinary parsed property. The reconciler now keys each passthrough edge on where its object RESOLVES TO rather than on the object's current spelling, keeping one quad per `(subject, predicate, resolved-target)` and preferring the already-resolved copy; it does NOT drop placeholders merely because a predicate already carries a resolved value, so a lab report that genuinely gains a third result keeps it. Bookkeeping the reconciler re-derives is no longer carried in from the pod, and merge lineage (`cascade:mergedFrom`, `prov:wasDerivedFrom`) is de-duplicated at emission rather than dropped, so a run in which nothing merged still preserves it. Two reporting defects on the same path are fixed with it: a 100%-duplicate import reported every record as freshly imported and `0` duplicates, and its `edgeResolution` deltas fell toward zero in a way that read as edge loss. The report now carries `recordsNew` / `recordsAlreadyPresent`, the reconciler summary carries `duplicateSubjectsDropped`, and `edgeResolution.totalInPod` (per-predicate too) gives the stable "edges the pod holds" number a linked-record count needs, while `resolved`/`unresolved` keep their per-run-delta meaning. A prefixes-only `settings/pending-conflicts.ttl` is no longer created when there are no conflicts (an existing file is still rewritten, so resolving the last conflict still clears it). And `--report <file>` is now written under `--dry-run`, where a machine-readable preflight matters most; it was silently ignored before, with no file and no warning. `--dry-run` still writes nothing to the pod. Verified: importing the multi-file fixture three times leaves the pod byte-identical after every import (16,781 bytes each; previously 17,360 then 17,843, with 8 distinct edges stated 12 times), the single-bundle path is byte-identical from the second import onward and never duplicates an edge at any step, single imports are byte-identical to before this change apart from the wall-clock `importedAt` and the no-longer-created empty conflicts file, and the reconciler is a fixed point on its own output. Full suite 1171 passed / 21 skipped.
- **`cascade pod decrypt` no longer destroys every pod resource outside four directories** (and 4.25). `enumerateResources` walked an allowlist of `clinical/`, `wellness/`, `profile/`, `settings/` plus `index.ttl` and two named files, and BOTH `pod encrypt` and `pod decrypt` used it, so both agreed on the same wrong answer. DEK-aware writers grew up outside that list: `src/lib/annotations.ts` seals `<pod>/annotations/*.ttl`, and the Cascade Workbench's migrate-on-open seals essentially the whole pod, so `notes/`, `analysis/`, `literature/`, `reports/`, `sources/` and `investigations/` are ciphertext on any pod the app has opened. `pod decrypt` enumerated none of them, left them as ciphertext, then deleted `settings/encryption.json`, the only wrapped copy of the DEK: the data was unrecoverable from that moment, the command exited 0, and the "Resources decrypted: N" count came from the same allowlist, so the count itself was the lie. A new module, `src/lib/pod-resources.ts`, is now the single authority for what a pod resource is, and the rule is inverted: it WALKS the pod and excludes only the three by-design plaintext paths (`README.md`, `settings/encryption.json`, and `provenance/egress-log.jsonl`, which is append-only and cross-process). A new container is covered the day it is created rather than when someone remembers to extend a list. Both directions are now byte-level (`readResourceBytes`/`writeResourceBytes`), so a retained source PDF round-trips exactly instead of being mangled through a UTF-8 string; both are idempotent (a file already in the target state is left untouched and counted separately, so a re-run after an interruption finishes the job rather than double-sealing, which would be unrecoverable); and each rewrite is a temp-file-plus-rename, so an interruption leaves every file fully in one state or the other. `pod decrypt` classifies the whole pod BEFORE writing anything: a file that does not open with the pod key aborts the run with nothing written and the manifest kept, so the pod stays recoverable, unless the new `--force` is passed (which decrypts the rest, leaves those files untouched, and warns on stderr naming them). Each decrypted file is read back and confirmed plaintext on disk, and only then is the manifest removed. Reported counts now say what actually happened: decrypted, already plaintext, plaintext by design, left unchanged. Verified end to end against the built CLI with a canary sealed into `annotations/` and `notes/`: pre-fix it stayed ciphertext with the key gone; now it comes back readable and the reported count covers it. Regression tests in `tests/pod-encrypt-decrypt-roundtrip.test.ts` fail against the pre-fix command.

- **The conflict store is DEK-aware, and a read failure is no longer reported as zero conflicts**. `settings/` is inside the encrypted set, so on an encrypted pod both `settings/pending-conflicts.ttl` and `settings/user-resolutions.ttl` are ciphertext, and `src/lib/user-resolutions.ts` had no DEK awareness in either direction. Reading, the Turtle parser failed on ciphertext and both loaders swallowed it behind a bare catch ("soft failure, return empty"), so `cascade pod conflicts <encrypted-pod>` printed "No unresolved conflicts" and exited 0 with the conflict sitting right there, indistinguishable from a genuinely clean pod, and recorded user resolution decisions were silently forgotten the same way. Writing, `writePendingConflicts` did a plain `writeFile(..., 'utf-8')` and `pod import` calls it unconditionally whenever reconciliation runs, so every import into a sealed pod dropped a plaintext file into it holding record types, source EHR names, normalized drug names and candidate record IRIs. Every read and write now takes the pod DEK, routed through the existing `readResource`/`writeResource` chokepoint. An ABSENT file is still a legitimate empty list, and is the only absence tolerated; anything else (unreadable, undecryptable, unparseable) throws the new `ConflictStoreError`, so a caller can always tell "no conflicts" from "could not read the conflicts". `pod conflicts` and `pod resolve` resolve the key through a new `resolvePodDekIfEncrypted` helper and exit **2** on a read failure, distinct from the existing 0 (none) and 1 (conflicts present); `pod import` passes the DEK it had already resolved. Verified end to end against the built CLI: one synthetic `cascade:PendingConflict` reported 1 before encryption, the file became ciphertext after `pod encrypt`, and it still reports 1 (pre-fix: 0, exit 0). Regression tests in `tests/user-resolutions-encrypted.test.ts` fail against the pre-fix module.

- **Cross-file reference edges resolve on the Apple Health import path** (found during M1 acceptance, PRE-EXISTING on main, not an M1 regression). Reference resolution (`resolveReferenceEdges`) ran once per CONVERSION BATCH, and an Apple Health export is one FHIR resource per file (1,267 files in the real specimen), so a reference's target was almost never in the same batch and EVERY reference edge dropped: the real export imported 1601 of 1601 edges as unresolved (732 `clinical:hasLabResult`, 869 `clinical:hasEncounter`, 0 resolved). Synthea hid the defect because it is a single 254-entry bundle where everything resolves in-batch. Resolution now runs once per IMPORT INVOCATION. The FHIR converter defers via a new `convert()` flag `deferReferenceResolution` (a sibling of M1's `deferLiteralLifting`), leaving each edge as its placeholder in the per-file output; `pod import` then resolves every placeholder in one pass over the merged, reconciled quad set, rewriting it to the referenced record's real minted subject or dropping-and-counting it when the target is genuinely absent. The R1 resolve-or-drop semantics are unchanged (an edge is written only when it resolves, unresolved ones are counted in the import report, never dangling). The end-of-import index is rebuilt from the merged records' persisted `sourceRecordId` (the join the 2026-07-16 audit measured at 100%) rather than an accumulated conversion-time list, which is what keeps it reconciliation-safe: a record the reconciler merged away is not in the merged quads, so its id is absent from the index and a reference to it drops-and-counts instead of resolving to a discarded subject. **Scope is same-invocation resolution only.** Resolving a new reference against a record already in the pod from a PRIOR import is a separate follow-up, because it pairs with the `--reconcile-existing` re-import semantics; this slice does not change it. The C-CDA path is untouched (a C-CDA document is a self-contained bundle, so it keeps resolving in-batch and `deferReferenceResolution` is never set for it), and the standalone `cascade convert` path is untouched (the flag defaults false, so it resolves against its own batch and no placeholder can ever reach serialized output). Verified: on the real Apple Health export, `clinical:hasLabResult` goes from 0/732 resolved to **648 of 732 resolved** (the 84 residual references target lab observations the reconciled export does not carry), and `clinical:hasEncounter` stays 0 resolved because the export contains no `Encounter` resource at all (the 799 references are honest residue against a resource type the export genuinely lacks, down from 869 because reconciliation collapsed duplicate carriers); M1's parsed-indication lift is unchanged at 26; the pod validates clean (17/17 files) with zero placeholder leaks, and `pod query --neighbors` traverses a newly resolved lab edge in both directions. Fresh Synthea specimen: byte-identical to pre-fix output (249/249 edges resolve exactly as before across all four families, `cascade validate` 20/20, `pod query` with no flags byte-identical), because a single-bundle import resolves the whole batch in one merged scope either way. Retained MyChart C-CDA re-import: byte-identical (the C-CDA path is proven untouched). A synthetic multi-file fixture reproducing the Apple Health layout resolves all 8 of its cross-file edges (2 `hasLabResult`, 4 `hasEncounter`, 1 `indicationReference`, 1 `relatedClaim`) and drops-and-counts the 1 reference whose target is absent; both corpora are byte-deterministic across double runs.

- **Record-to-record edges survive reconciliation** (and the bundled lineage decision 3.13). R1 resolves every edge (`clinical:hasLabResult`, `coverage:relatedClaim`, `clinical:hasEncounter`, `clinical:indicationReference`) at conversion time, before reconciliation. The reconciler then merges near-duplicate records and discards the losing subjects, but it never rewrote other records' edge objects, so an edge pointing at a merged-away duplicate re-dangled on exactly the paths real users hit monthly: overlapping exports and `--reconcile-existing` re-imports (fresh single imports and exact re-imports were unaffected, which is why R1's clean-import acceptance held). The reconciler now builds one discarded-subject to canonical-subject map over every merge decision in the run (in-batch merges and merges against existing pod content), then during serialization redirects any edge object that points at a discarded subject to its surviving canonical subject, across both reconciled groups and passthrough quads (the edge-holding `clinical:LaboratoryReport` / `coverage:BenefitStatement` records ride the passthrough path). The redirect follows the map transitively (A to B to C lands on C) with a cycle guard, and the import summary reports the count of repaired edges. **Lineage is dangling by design:** `cascade:mergedFrom`, `prov:wasDerivedFrom`, `cascade:discardedRecords`, and `workbench:erasedRecord` are excluded from the rewrite (redirecting `mergedFrom` to the survivor would self-loop and destroy the provenance it exists to record); these predicates reference historical, non-materialized subjects, and a graph-query surface should treat them as such. Verified: a controlled two-bundle re-import where a referenced lab near-duplicate-merges now redirects the report's `hasLabResult` to the surviving lab on disk (it dangled before); the Synthea specimen is unchanged on a fresh import (249/249 edges resolve across four families, `cascade validate` 20/20) and stays fully resolving after a reconciled overlapping re-import (69 records merged, zero re-dangled edge-family objects; the merge lineage dangles as designed); the reconciled re-import path is byte-deterministic (timestamps excepted). Full suite 1050 passed / 21 skipped.
- **Re-import no longer duplicates `clinical:importedAt` (SHACL failure on the monthly update path)**. Re-importing a portal export is the normal monthly update, but the passthrough record types (`clinical:ClinicalDocument`, `clinical:LaboratoryReport`) are carried through reconciliation verbatim and deduplicated only by full quad identity. `clinical:importedAt` is stamped `new Date().toISOString()` on every conversion run and is deliberately excluded from the record's identity hash, so a re-import lands a second timestamp on the same content-stable subject, and both shapes require exactly one (`cascade validate`: "Clinical document must have exactly one importedAt timestamp"). The reconciler now collapses single-cardinality passthrough predicates to one value per subject, keeping the earliest (the record's original import time, which stays stable across any number of later re-imports so the field does not churn). Scope is deliberately `importedAt`-only; the sibling predicates that can hit the same trap (`prov:generatedAtTime`, `clinical:sourceEHR` on a cross-source re-import, the genomics `GeneticTest` timestamp) are catalogued with dispositions in `docs/2026-07-16-single-cardinality-passthrough-survey.md`. Reconciled record types are unaffected (they already collapse to one canonical), and single imports are unaffected (no reconciliation runs). Verified: a double import of the Synthea specimen left all 37 document-family subjects with two `importedAt` values and failed validation before; now each carries exactly one, `cascade validate` is clean, and the kept timestamp is byte-stable across a third and fourth re-import. Full suite 1044 passed / 21 skipped.
- **Cross-record reference edges now resolve on import**. The FHIR converters wrote `clinical:hasLabResult` (DiagnosticReport to Observation) and `coverage:relatedClaim` (ExplanationOfBenefit to Claim) as `urn:uuid:<last-path-segment>`, which dangled 100% of the time: referenced records get content-hashed or deterministically minted subjects (never the raw id), and `urn:uuid:` fullUrl references got a second `urn:uuid:` prepended. Both edge families now go through one path. Converters emit each edge as a placeholder carrying the raw reference; at the end of a conversion batch, when every record's minted subject is known, the reference is rewritten to that real subject IRI. An edge is written only when it resolves; a reference whose target is absent from the batch is dropped and counted, and the import summary reports the tally (total plus per-predicate). Reference normalization handles `Observation/<id>`, `urn:uuid:<id>` (no double prefix), absolute URLs, and `/_history/` suffixes. Subject minting is unchanged. Verified: fresh Synthea specimen census shows 31/31 `hasLabResult` and 18/18 `relatedClaim` resolving as real subject IRIs with zero dangling or placeholder IRIs anywhere (was 0/49); two imports of the specimen produce byte-identical clinical containers (timestamps excepted); full suite green.
- **Type index is valid Turtle after a claims import**. When `cascade pod import` appended a `solid:TypeRegistration` block, it self-healed only the `fhir:` prefix, so registering a coverage class (Claim / ExplanationOfBenefit) wrote `coverage:...` into a file with no `@prefix coverage:` declaration. The result was an unparseable `settings/publicTypeIndex.ttl` (`Undefined prefix "coverage:"`) on every fresh pod that touched claims data, which broke any strict-Turtle consumer (validators, other Cascade apps, the coming graph-query surface). The self-heal now declares any Cascade prefix the appended block uses and the file lacks, and `pod init` seeds the index templates with `coverage:` (public) and `fhir:` (private) so new pods start complete. Verified: fresh Synthea import's `publicTypeIndex.ttl` parses under n3 strict mode (it failed on line 46 before).

### Changed

- **Draft shapes synced from spec** (`sync-shapes-from-spec.sh`; batched per `spec/PENDING_DOWNSTREAM_SYNC.md`): `evidence.shapes.ttl` now carries the verdict-taxonomy v2 facet model (spec evidence v1-draft.0.2 — facet-consistency constraints + the generalized SHACL-Core grounding invariant), and `workbench.shapes.ttl` gains the Web Annotation note shapes (spec workbench v1-draft.0.5 — `WebAnnotationShape` / `CommentingBodyShape` / `FollowUpShape`, so `cascade validate` enforces target + motivation + PROV attribution on `oa:Annotation` notes, a body on commenting notes, and the RFC 5545 `ical:status` enum on follow-ups by default). Verified: full suite green (992 passed); positive/negative note fixtures pass/fail as intended against the embedded shapes.

---

## [0.7.0] - 2026-06-26

### Added

- **Folder and vendor-export import (source-adapter layer).** `cascade pod import` now accepts a directory, not just files. A new source-adapter registry detects the container shape and expands it into importable files: an **Apple Health export** folder imports its `clinical-records/` FHIR and skips the multi-GB device exports (`export.xml`, `export_cda.xml`) and ECG/workout-route folders with a clear reason; any other folder is walked recursively for supported files (FHIR JSON, Turtle, C-CDA XML/zip). This is the first slice of the streaming-ingestion architecture: the container layer above the per-file FormatImporters. Verified on a real Apple Health export (1,267 files in, 1,160 records imported, both device exports skipped).

### Fixed

- **Import is resilient to a single bad file.** A file the converter cannot handle is now skipped with a reason in the import report, instead of aborting the whole import. Essential for folder imports of hundreds of files.
- **`contentHashedUri` coerces non-string content fields.** Real-world FHIR (an Apple Health Patient) could carry a non-string field where the URI derivation expected a string, throwing `v.trim is not a function`. Values are coerced with `String(v)`; the derived URI is unchanged for valid string inputs, so existing URIs are stable.
- **Whole-file read guard.** A file over ~2 GiB (Node's `fs.readFile` cap) is skipped with a clear reason rather than failing with an opaque "Cannot read file." Streaming import will lift this.

---

## [0.6.1] - 2026-06-23

### Fixed

- `cascade pod resolve` now honors the global `--json` flag. It emits a single machine-readable result object (`{ resolved, conflictId, keep, resolution, keptRecordUri, discardedRecordUris, remainingConflicts }`) and JSON-shaped errors, instead of human-readable text. It was the only `pod` subcommand that ignored `--json`, which forced programmatic callers (the desktop apps) to parse a success string out of stdout. Human-readable output is unchanged when `--json` is not set.

---

## [0.6.0] - 2026-06-22

### Added

- **Append-only record-amendment commands.** Original Pod records are now never modified in place; every edit/delete is a new provenanced overlay resource written to a new `<pod>/annotations/` directory (one `.ttl` per kind) and auto-discovered by `pod query --all`. All writes route through the encryption chokepoint (ciphertext on disk when the pod is encrypted), mint `urn:uuid:` ids, stamp `dct:created`, tag `cascade:dataProvenance cascade:SelfReported`, and are SHACL-validated before they are written (a malformed overlay fails and nothing is persisted). New subcommands:
  - `cascade pod amend <pod> --record <uri> --property <curie> --value <val> [--reason] [--by]` writes a `workbench:Amendment` (overrides one property value). Result: `{ amended, amendmentUri, recordUri, property, value }`.
  - `cascade pod annotate <pod> --record <uri> [--text] [--property --value] [--by]` writes a `workbench:Annotation` (adds a note / extra attribute). Result: `{ annotated, annotationUri, recordUri }`.
  - `cascade pod add-record <pod> --type <curie> --json '<propsJson>' [--by]` writes a NEW self-reported record into its canonical bucket (`clinical/...` or `wellness/...`) via the same type-to-file map `pod import` uses. `propsJson` is read from the argument or the `CASCADE_RECORD_JSON` env var. Result: `{ added, recordUri, type }`.
  - `cascade pod retract <pod> --record <uri> [--reason] [--superseded-by <keptUri>] [--by]` writes a `workbench:Retraction` (soft-delete / supersede). Result: `{ retracted, retractionUri, recordUri, supersededBy }`.
  - `cascade pod erase <pod> --record <uri> --confirm [--reason] [--by]` HARD-deletes: removes the subject from its bucket file, computes the sha-256 `contentHash` of its triples, and writes a `workbench:Tombstone` audit marker. Requires `--confirm`. The only records command that mutates a base bucket file. Result: `{ erased, tombstoneUri, recordUri, contentHash }`.
- `workbench:` is now a recognized Cascade namespace for vocabulary detection, so `cascade validate` applies the workbench shapes to overlay resources.

### Shapes

- Synced `workbench.shapes.ttl` from spec (`workbench@v1-draft.0.2`): SHACL shapes for `workbench:Amendment` / `Annotation` / `Retraction` / `Tombstone`. Per D-PATH, the draft is not registered as a `VOCAB_VERSIONS` row until v1.0 graduation.

---

## [0.5.11] - 2026-06-17

### Added

- **`cascade:AIExtractionActivity` now routes to `clinical/ai-extraction-activities.ttl`.** When `cascade pod import` ingests an AI-extraction Turtle batch (a clinical record plus the `cascade:AIExtractionActivity` it links to via `prov:wasGeneratedBy`), the activity node previously fell through to the `fhir-passthrough` bucket because it had no `DATA_TYPES` route. That mis-filed the activity as a FHIR resource and, as a side effect, wrote a `solid:forClass fhir:` registration into `settings/publicTypeIndex.ttl` using a `fhir:` prefix that file never declares, leaving the type index unparseable. The activity now has its own registry entry, so it lands in `clinical/ai-extraction-activities.ttl`, registers cleanly, and is queryable via `pod query --all`. (Needed by the Cascade Workbench document-extraction write path.)
- **`clinical:SocialHistoryRecord` now routes to `clinical/social-history.ttl`.** Same class of bug: social-history records had no `DATA_TYPES` route and fell to `fhir-passthrough`. They now route to their own file and register cleanly.

### Shapes

- Synced clinical v1.9 from spec (`vocab/clinical-v1.9`): every `dataProvenance` `sh:in` enum now includes `cascade:AIExtracted`, so a clinical record carrying AI-extraction provenance validates. `VOCAB_VERSIONS` clinical 1.8 -> 1.9.

## [0.5.10] - 2026-06-11

### Fixed

- **Reconciliation no longer drops non-reconcilable records.** `cascade pod import` reconciliation (multi-file or `--reconcile-existing`) silently discarded every subject outside the reconciler's known record types: `clinical:ClinicalDocument` narrative documents (with their `cascade:requiresLLMExtraction` flags), encounters, imaging studies, procedures, FHIR passthrough nodes, and untyped child nodes. Such subjects now pass through reconciliation verbatim, deduplicated by quad identity across inputs. The reconciliation report gains a `passthroughSubjects` count. (Found building the cascade-dmt demo; previously the only workaround was `--no-reconcile-existing`.)
- **Deterministic ClinicalDocument URIs for root-only document ids.** A C-CDA `<id root="..."/>` without an `extension` fell through to the import-timestamp fallback, so every re-import minted a new document URI and duplicated the document. Per HL7 II semantics the root alone is the document id; the timestamp fallback now applies only when the document carries no id at all.

## [0.5.9] - 2026-04-10

### Added

- `LICENSE` file (Apache 2.0). Previous published versions declared `"license": "Apache-2.0"` in `package.json` and listed `LICENSE` in the `files` array but had no `LICENSE` file in the repo, so npm packages shipped without one. This release ships the file.

---

## [0.4.0] - 2026-03-27

### Added

- `cascade convert --from c-cda` — native C-CDA R2.1 to Cascade Turtle converter. Handles IHE XDM zip bundles. Preserves CVX, LOINC, SNOMED, RxNorm, and ICD-10 codes from native C-CDA positions (no FHIR intermediary). Supports 12 section types: Allergies, Medications, Problems, Immunizations, Vital Signs, Results (Labs), Social History, Procedures, Encounters, Family History, Implanted Devices, and Plan of Care (narrative).
- Vendor detection and normalization: Epic MyChart (singleton-vs-array normalization, `urn:oid:` prefix handling) and Cerner PowerChart.
- `cascade pod import --reconcile-existing` — cross-batch deduplication. Loads existing pod records as a baseline before reconciling the new import batch. Makes repeated imports idempotent.
- `cascade pod conflicts <pod-dir> [--format text|json]` — read-only view of unresolved conflicts. Reads from `settings/pending-conflicts.ttl`. Exits 1 if any conflicts are present (CI-friendly).
- `cascade pod resolve <pod-dir> --conflict <id> --keep <source>` — records a conflict resolution decision to `settings/user-resolutions.ttl`. Stored resolutions are applied automatically on the next import.
- CDP-UUID deterministic IDs via `contentHashedUri()` — all record types now use content-hashed stable URIs derived from clinical identity fields. Re-importing the same clinical fact always produces the same URI.
- Document-type-aware deduplication thresholds: summarization documents (LOINC 34133-9) use a 0.50 similarity threshold; transactional records use 0.65.
- Patient profile deduplication: DOB + sex + name matching at 0.95 confidence; DOB-only fallback at 0.75.
- Immunization multi-tier matching: CVX + date (1.0), name + date (0.80), name-only (0.60).
- Vital sign reconciliation with LOINC + date matching and +/-5% / +/-15% value tolerance tiers.
- Conflict resolution persistence: `settings/user-resolutions.ttl` stores user decisions; re-imports apply stored resolutions automatically.
- `health:SocialHistoryRecord`, `cascade:UserResolution`, and `cascade:PendingConflict` vocabulary terms (synced from `spec/`).
- O(n*k) reconciler performance: type-indexed matching for cross-batch mode replaces the previous O(n^2) nested loop.
- `discardedRecordUris` fully deserialized from `settings/user-resolutions.ttl`.
- Conformance fixtures: CDP-UUID cross-SDK test vectors and C-CDA conversion fixtures.

### Changed

- `--reconcile-existing` is now `true` by default for `cascade pod import`. Disable with `--no-reconcile-existing`.

### Fixed

- `cascade convert` no longer mixes status messages with Turtle output on stdout. All progress/summary output is directed to stderr.
- `deterministicUuid()` algorithm fully documented with a cross-SDK test vector: `deterministicUuid("hello") === "aaf4c61d-dcc5-58a2-9abe-de0f3b482cd9"`.

---

## [0.3.6] - (previous release)

Previous release — see git history.

---

[0.14.0]: https://github.com/the-cascade-protocol/cascade-cli/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/the-cascade-protocol/cascade-cli/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/the-cascade-protocol/cascade-cli/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/the-cascade-protocol/cascade-cli/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/the-cascade-protocol/cascade-cli/compare/v0.5.10...v0.10.0
[0.4.0]: https://github.com/the-cascade-protocol/cli/compare/v0.3.6...v0.4.0
[0.3.6]: https://github.com/the-cascade-protocol/cli/releases/tag/v0.3.6
