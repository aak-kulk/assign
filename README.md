
## Objective

Design and optimize a SQL Server database that captures operational events, telemetry, and incident data for a fleet of long-range vessels. You will implement a clean schema, ingest realistic volumes of data, and demonstrate query tuning and indexing by taking a “slow” analytics query and making it fast and reliable.

## Brief

A fleet operations control system records:
- vessels and their assignments,
- jump events (travel between sectors),
- telemetry readings (high-volume time series),
- incidents that may occur during or after travel,
- cargo manifests.

You will build the database schema, load sample data, and optimize a set of queries. You’ll also modernize a small “legacy” telemetry table into a new structure while maintaining backwards compatibility.

---

## Task 1 — Schema Design (Core Model)

Create the following tables in SQL Server (T-SQL). Use appropriate datatypes, keys, constraints, and defaults. Assume SQL Server 2019+.

### 1.1 Create `Sector`
Fields:
- `SectorId` (int, IDENTITY, PK)
- `SectorCode` (varchar(12), NOT NULL, UNIQUE) — e.g., `A12-NEB`
- `DisplayName` (nvarchar(100), NOT NULL)
- `RiskLevel` (tinyint, NOT NULL) — 1..10
- `CreatedAtUtc` (datetime2(0), NOT NULL, default: `sysutcdatetime()`)

### 1.2 Create `Vessel`
Fields:
- `VesselId` (bigint, IDENTITY, PK)
- `RegistryCode` (varchar(20), NOT NULL, UNIQUE) — e.g., `FRN-2049`
- `VesselName` (nvarchar(120), NOT NULL)
- `Class` (nvarchar(40), NOT NULL) — e.g., `Hauler`, `Explorer`
- `CommissionedOn` (date, NULL)
- `IsActive` (bit, NOT NULL, default: 1)
- `CreatedAtUtc` (datetime2(0), NOT NULL, default: `sysutcdatetime()`)

### 1.3 Create `CrewMember`
Fields:
- `CrewMemberId` (bigint, IDENTITY, PK)
- `ExternalRef` (varchar(30), NOT NULL, UNIQUE) — stable external identifier
- `FullName` (nvarchar(120), NOT NULL)
- `Role` (nvarchar(50), NOT NULL) — e.g., `Pilot`, `Engineer`
- `ClearanceLevel` (tinyint, NOT NULL) — 1..5
- `CreatedAtUtc` (datetime2(0), NOT NULL, default: `sysutcdatetime()`)

### 1.4 Create `VesselAssignment`
Represents which crew member is assigned to which vessel during a time range.

Fields:
- `VesselAssignmentId` (bigint, IDENTITY, PK)
- `VesselId` (bigint, NOT NULL, FK → `Vessel(VesselId)`)
- `CrewMemberId` (bigint, NOT NULL, FK → `CrewMember(CrewMemberId)`)
- `AssignedFromUtc` (datetime2(0), NOT NULL)
- `AssignedToUtc` (datetime2(0), NULL) — NULL means currently assigned
- `AssignmentRole` (nvarchar(50), NOT NULL) — role on that vessel

Constraints:
- Add a CHECK constraint enforcing `AssignedToUtc` is NULL or `AssignedToUtc > AssignedFromUtc`.

### 1.5 Create `JumpEvent`
A travel event from one sector to another.

Fields:
- `JumpEventId` (bigint, IDENTITY, PK)
- `VesselId` (bigint, NOT NULL, FK → `Vessel`)
- `FromSectorId` (int, NOT NULL, FK → `Sector`)
- `ToSectorId` (int, NOT NULL, FK → `Sector`)
- `DepartedAtUtc` (datetime2(0), NOT NULL)
- `ArrivedAtUtc` (datetime2(0), NULL)
- `JumpDurationSeconds` (int, NULL) — store a computed value during load
- `Status` (varchar(12), NOT NULL) — `PLANNED`, `IN_FLIGHT`, `COMPLETED`, `ABORTED`

Constraints:
- CHECK: `Status` IN the 4 allowed values.
- CHECK: `ArrivedAtUtc` is NULL or `ArrivedAtUtc >= DepartedAtUtc`.

### 1.6 Create `Incident`
An incident tied to a vessel and optionally to a specific jump event.

Fields:
- `IncidentId` (bigint, IDENTITY, PK)
- `VesselId` (bigint, NOT NULL, FK → `Vessel`)
- `JumpEventId` (bigint, NULL, FK → `JumpEvent`)
- `ReportedAtUtc` (datetime2(0), NOT NULL)
- `Severity` (tinyint, NOT NULL) — 1..5
- `Category` (varchar(20), NOT NULL) — `NAV`, `POWER`, `HULL`, `COMMS`, `OTHER`
- `Summary` (nvarchar(300), NOT NULL)
- `ResolvedAtUtc` (datetime2(0), NULL)

Constraints:
- CHECK: `Severity` between 1 and 5.
- CHECK: `Category` IN the 5 allowed values.
- CHECK: `ResolvedAtUtc` is NULL or `ResolvedAtUtc >= ReportedAtUtc`.

### 1.7 Create `CargoManifest`
Fields:
- `CargoManifestId` (bigint, IDENTITY, PK)
- `VesselId` (bigint, NOT NULL, FK → `Vessel`)
- `LoadedAtUtc` (datetime2(0), NOT NULL)
- `CargoType` (nvarchar(50), NOT NULL) — e.g., `Medical`, `Ore`, `Food`
- `MassKg` (decimal(12,2), NOT NULL)
- `DeclaredValueCredits` (decimal(18,2), NOT NULL)

Constraints:
- CHECK: `MassKg > 0`
- CHECK: `DeclaredValueCredits >= 0`

---

## Task 2 — Telemetry: High-Volume Table + Legacy Modernization

Telemetry is a time-series dataset. You’ll implement a modern structure and then migrate a small legacy structure into it while keeping a compatibility surface.

### 2.1 Create the modern `TelemetryReading` table
Fields:
- `TelemetryReadingId` (bigint, IDENTITY, PK)
- `VesselId` (bigint, NOT NULL, FK → `Vessel`)
- `RecordedAtUtc` (datetime2(0), NOT NULL)
- `MetricCode` (varchar(30), NOT NULL) — e.g., `FUEL_RATE`, `CORE_TEMP`
- `MetricValue` (decimal(18,6), NOT NULL)
- `Unit` (varchar(12), NOT NULL) — e.g., `kg/s`, `C`
- `IngestedAtUtc` (datetime2(0), NOT NULL, default: `sysutcdatetime()`)

Rules:
- `MetricCode` must be uppercase letters, numbers, underscore only. Implement with a CHECK constraint using a LIKE pattern (keep it simple; document any limitations).
- Prevent duplicate readings for the same vessel/metric/timestamp with a UNIQUE constraint on (`VesselId`, `MetricCode`, `RecordedAtUtc`).

### 2.2 Create a legacy table and then modernize it
Create a legacy table exactly as below:

`Telemetry_Legacy`
- `LegacyId` (int, IDENTITY, PK)
- `VesselRegistry` (varchar(20), NOT NULL) — matches `Vessel.RegistryCode`
- `RecordedAt` (varchar(30), NOT NULL) — stored in ISO-like strings, e.g. `2049-07-12T03:04:05Z`
- `Metric` (varchar(30), NOT NULL) — mixed case
- `ValueText` (varchar(50), NOT NULL) — numeric stored as text
- `Unit` (varchar(12), NOT NULL)

Then implement modernization with minimal disruption:

1) Create a stored procedure `dbo.MigrateLegacyTelemetryBatch`
   - Input parameters:
     - `@BatchSize` int (default 5000)
   - Behavior:
     - Reads the next `@BatchSize` rows from `Telemetry_Legacy` that have not been migrated yet.
     - Converts `VesselRegistry` → `VesselId` via `Vessel.RegistryCode`.
     - Converts `RecordedAt` → `datetime2(0)` (UTC).
     - Normalizes `Metric` to uppercase into `MetricCode`.
     - Converts `ValueText` → `decimal(18,6)` (skip/track rows that fail conversion).
     - Inserts into `TelemetryReading`.
   - Add a lightweight tracking mechanism:
     - Add column `MigratedAtUtc` (datetime2(0), NULL) to `Telemetry_Legacy`.
     - Successfully migrated rows get `MigratedAtUtc = sysutcdatetime()`.
     - Failed rows remain NULL but should be logged into a new table `Telemetry_MigrationError` with fields:
       - `ErrorId` (bigint, IDENTITY, PK)
       - `LegacyId` (int, NOT NULL)
       - `ErrorAtUtc` (datetime2(0), NOT NULL, default `sysutcdatetime()`)
       - `ErrorReason` (nvarchar(200), NOT NULL)

2) Create a compatibility view `dbo.vTelemetryLegacyCompatible`
   - It must expose the legacy columns (`VesselRegistry`, `RecordedAt`, `Metric`, `ValueText`, `Unit`)
   - But the data should come from `TelemetryReading` joined to `Vessel`
   - Format `RecordedAt` back into an ISO-like string (document your approach)

---

## Task 3 — Seed Data Generation (Enough Volume to Tune)

Write a T-SQL script that seeds data so performance work is meaningful. Keep it deterministic/repeatable (e.g., clear tables first, or insert with fixed patterns).

Minimum targets:
- 20 sectors
- 200 vessels
- 1,000 crew members
- 2,000 vessel assignments (time-ranged)
- 50,000 jump events (spread across the last 60 days)
- 30,000 incidents (distributed across vessels; some linked to jump events, some not)
- 300,000 telemetry readings (across multiple metrics, spread across the last 30 days)
- 10,000 rows in `Telemetry_Legacy` with a mixture of:
  - valid numeric values
  - invalid numeric values (e.g., `N/A`)
  - invalid timestamps for a small portion (to exercise error handling)

Notes:
- You may use set-based inserts with `CROSS JOIN`/tally table patterns; avoid RBAR loops where possible.
- It’s OK if data realism is approximate; prioritize volume and variety.

---

## Task 4 — Baseline Queries + Performance Tuning (Show Your Work)

You will implement baseline queries, then tune one of them substantially using indexing + query rewrite + rationale.

### 4.1 Create these analytic queries (as views or standalone .sql)
**Query A — Vessel reliability leaderboard**
Return the top 10 active vessels by *lowest* incident rate in the last 30 days.
- Incident rate = `incident_count / jump_count` (treat jump_count 0 as NULL)
- Output columns: `RegistryCode`, `VesselName`, `jump_count`, `incident_count`, `incident_rate`
- Only include vessels with at least 50 completed jumps in last 30 days.

**Query B — Risky sector transitions**
Return the top 15 sector-to-sector routes with the highest average incident severity within 2 hours after arrival.
- Use `JumpEvent.ToSectorId` and `ArrivedAtUtc`.
- An incident counts if:
  - `Incident.VesselId` matches,
  - and `Incident.ReportedAtUtc` is between `ArrivedAtUtc` and `ArrivedAtUtc + 2 hours`.
- Output columns: `FromSectorCode`, `ToSectorCode`, `jump_count`, `incident_count`, `avg_severity`

**Query C — Telemetry spike detection**
For metric `CORE_TEMP`, identify vessels that had any reading exceeding 900.0 in the last 7 days.
- Output columns: `RegistryCode`, `last_spike_at_utc`, `max_value`

### 4.2 Make Query B “fast”
Treat Query B as the workload to tune.

Deliverables for tuning:
1) Provide the initial (baseline) implementation of Query B.
2) Create an indexing strategy to improve it:
   - Include at least 2 nonclustered indexes (or 1 filtered + 1 non-filtered) across the involved tables.
   - Explain key choices: leading keys, include columns, selectivity assumptions.
3) Provide an improved version of Query B (if you rewrite it).
4) Provide a short write-up (bullet points are fine) describing:
   - What you expect to see in the execution plan before vs after (e.g., scans → seeks, reduced key lookups, join strategy changes)
   - Any tradeoffs (write overhead, storage, maintenance)
   - What statistics you rely on and any considerations for parameter sensitivity (even if your query is not parameterized)

You do **not** need to paste actual plan XML, but your reasoning should be specific.

---

## Task 5 — Operational Guardrails (Correctness + Maintainability)

### 5.1 Data integrity checks
Add at least 5 integrity-focused items across the schema, such as:
- CHECK constraints (beyond the ones required above),
- FOREIGN KEY behaviors (e.g., NO ACTION vs CASCADE—justify choices in comments),
- NOT NULL decisions,
- UNIQUE constraints.

### 5.2 Stored procedure for “latest vessel status”
Create `dbo.GetVesselStatus`
- Input: `@RegistryCode` varchar(20)
- Output (single row):
  - `RegistryCode`, `VesselName`
  - `LastJumpDepartedAtUtc`, `LastJumpArrivedAtUtc`, `LastJumpToSectorCode`
  - `OpenIncidentCount` (incidents with `ResolvedAtUtc` IS NULL)
  - `LastCoreTempAtUtc`, `LastCoreTempValue`
- Requirements:
  - Must return quickly for a single vessel.
  - Must behave sensibly if a vessel has no jumps/incidents/telemetry (return NULLs/0s appropriately).
  - Add any supporting indexes you think are appropriate (include rationale in comments).

---

## Testing requirements

Provide a script `00_smoke_tests.sql` that runs a small set of assertions using plain T-SQL. For example:
- Verifies row counts meet the minimum targets after seeding.
- Verifies `TelemetryReading` uniqueness rule works (attempt duplicate insert and confirm it fails).
- Verifies `MigrateLegacyTelemetryBatch` migrates rows and logs at least some errors.
- Verifies Query A/B/C return results (non-empty) on seeded data.

(You can implement tests as “SELECT CASE WHEN ... THEN 'PASS' ELSE 'FAIL' END” statements, and/or use `TRY...CATCH` to confirm expected failures.)

---

## Bonus objectives (optional)

Choose **up to two**:
1) **Partitioning proposal for TelemetryReading**: Provide a short plan for partitioning by time (e.g., monthly) including what partition key you’d choose and why.
2) **Columnstore**: Add (or justify not adding) a nonclustered columnstore index for analytics queries, and discuss impact on ingestion.
3) **High availability sketch**: Provide a concise design note describing how you would support read-only analytics workloads without impacting ingestion (e.g., readable secondaries, replication patterns). No infrastructure setup required—just a clear proposal.
4) **Incremental modernization**: Provide an approach to keep legacy writers working while gradually shifting to the modern table (e.g., INSTEAD OF triggers on a view, dual-write strategy) and explain pros/cons.

---

### Evaluation Criteria

- **Schema quality**: correct datatypes, sensible normalization, constraints, and relationships.
- **Performance engineering**: indexing choices, query rewrites, and plan-level reasoning.
- **Modernization approach**: safe migration mechanics, error handling, backwards compatibility via views.
- **Maintainability**: clear naming, consistent conventions, and well-commented tradeoffs.
- **Correctness**: smoke tests pass; procedures and queries return accurate results.

### CodeSubmit

Please organize, design, test, and document your code as if it were
going into production - then push your changes to the master branch.

Have fun coding! 🚀

The Frontline Data Solutions Team
