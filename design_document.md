# Viral tMRCA Database — Design Document

5-table SQL design (`taxon`, `study`, `source_publication`, `ingest_run`, `tmrca_estimate`) for **SQLite** (dev) and **PostgreSQL** (deploy).

---

## (a) Entity-Relationship Model & Grain

**Grain (one sentence):** I agree with your view — one active row in `tmrca_estimate` represents one published estimate per pathogen per study (so a study with four estimates produces four active rows).

**Recovering study-level coupling:** Rows from the same study share `study_id`, and rows produced inside the same solver run (sharing a posterior substitution rate) share `analysis_run_key`.

```mermaid
erDiagram
    study {
        uuid study_id PK
    }
    source_publication {
        uuid source_id PK
        uuid study_id FK
        uuid supersedes_source_id FK
    }
    taxon {
        int ncbi_taxid PK
    }
    ingest_run {
        uuid ingest_run_id PK
    }
    tmrca_estimate {
        uuid estimate_row_id PK
        uuid study_id FK
        uuid source_id FK
        int ncbi_taxid FK
        uuid ingest_run_id FK
    }

    study ||--o{ source_publication : "study_id"
    source_publication |o--o| source_publication : "supersedes_source_id"
    study ||--o{ tmrca_estimate : "study_id"
    source_publication ||--o{ tmrca_estimate : "source_id"
    taxon ||--o{ tmrca_estimate : "ncbi_taxid"
    ingest_run ||--o{ tmrca_estimate : "ingest_run_id"
```

---

## (b) Runnable SQL DDL

### SQLite (Development)

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE taxon (
    ncbi_taxid  INTEGER PRIMARY KEY,
    taxon_name  TEXT NOT NULL
);

CREATE TABLE study (
    study_id     TEXT PRIMARY KEY,
    title        TEXT NOT NULL,
    first_author TEXT NOT NULL,
    pub_year     INTEGER
);

CREATE TABLE source_publication (
    source_id            TEXT PRIMARY KEY,
    study_id             TEXT NOT NULL REFERENCES study(study_id),
    doi                  TEXT UNIQUE,
    version_type         TEXT NOT NULL CHECK (version_type IN ('preprint', 'journal')),
    is_canonical         INTEGER NOT NULL DEFAULT 1 CHECK (is_canonical IN (0, 1)),
    supersedes_source_id TEXT REFERENCES source_publication(source_id)
);

CREATE UNIQUE INDEX uq_one_canonical_source
    ON source_publication(study_id) WHERE is_canonical = 1;

CREATE TABLE ingest_run (
    ingest_run_id    TEXT PRIMARY KEY,
    pipeline_version TEXT NOT NULL,
    executed_at      TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    source_sha256    TEXT NOT NULL,
    operator         TEXT NOT NULL
);

CREATE TABLE tmrca_estimate (
    estimate_row_id     TEXT PRIMARY KEY,
    logical_estimate_id TEXT NOT NULL,
    revision_no         INTEGER NOT NULL DEFAULT 1 CHECK (revision_no >= 1),
    is_current          INTEGER NOT NULL DEFAULT 1 CHECK (is_current IN (0, 1)),
    study_id            TEXT NOT NULL REFERENCES study(study_id),
    source_id           TEXT NOT NULL REFERENCES source_publication(source_id),
    ncbi_taxid          INTEGER NOT NULL REFERENCES taxon(ncbi_taxid),
    ingest_run_id       TEXT NOT NULL REFERENCES ingest_run(ingest_run_id),
    analysis_run_key    TEXT NOT NULL,
    genomic_region      TEXT NOT NULL,
    tmrca_year          REAL,
    tmrca_lower         REAL,
    tmrca_upper         REAL,
    tmrca_interval_type TEXT CHECK (tmrca_interval_type IN ('95_HPD', '95_CI', 'range', 'none')),
    num_sequences       INTEGER CHECK (num_sequences > 0),
    sampling_start_date TEXT,
    sampling_end_date   TEXT,
    sub_rate            REAL CHECK (sub_rate > 0),
    sub_rate_unit       TEXT NOT NULL DEFAULT 'substitutions/site/year'
                        CHECK (sub_rate_unit = 'substitutions/site/year'),
    sub_rate_mode       TEXT CHECK (sub_rate_mode IN ('estimated', 'fixed')),
    clock_model         TEXT,
    tree_prior          TEXT,
    software_name       TEXT,
    software_version    TEXT,
    UNIQUE (logical_estimate_id, revision_no),
    CHECK (tmrca_lower IS NULL OR tmrca_upper IS NULL OR tmrca_lower <= tmrca_upper),
    CHECK (sampling_start_date IS NULL OR sampling_end_date IS NULL OR sampling_start_date <= sampling_end_date)
);

CREATE UNIQUE INDEX uq_one_current_estimate
    ON tmrca_estimate(logical_estimate_id) WHERE is_current = 1;
```

### PostgreSQL (Deployment)

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TYPE source_version_type AS ENUM ('preprint', 'journal');
CREATE TYPE interval_type_enum  AS ENUM ('95_HPD', '95_CI', 'range', 'none');
CREATE TYPE rate_mode_enum      AS ENUM ('estimated', 'fixed');

CREATE TABLE taxon (
    ncbi_taxid  INTEGER PRIMARY KEY,
    taxon_name  TEXT NOT NULL
);

CREATE TABLE study (
    study_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title        TEXT NOT NULL,
    first_author TEXT NOT NULL,
    pub_year     SMALLINT
);

CREATE TABLE source_publication (
    source_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id             UUID NOT NULL REFERENCES study(study_id),
    doi                  TEXT UNIQUE,
    version_type         source_version_type NOT NULL,
    is_canonical         BOOLEAN NOT NULL DEFAULT TRUE,
    supersedes_source_id UUID REFERENCES source_publication(source_id)
);

CREATE UNIQUE INDEX uq_one_canonical_source
    ON source_publication(study_id) WHERE is_canonical IS TRUE;

CREATE TABLE ingest_run (
    ingest_run_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pipeline_version TEXT NOT NULL,
    executed_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    source_sha256    CHAR(64) NOT NULL,
    operator         TEXT NOT NULL
);

CREATE TABLE tmrca_estimate (
    estimate_row_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    logical_estimate_id UUID NOT NULL,
    revision_no         INTEGER NOT NULL DEFAULT 1 CHECK (revision_no >= 1),
    is_current          BOOLEAN NOT NULL DEFAULT TRUE,
    study_id            UUID NOT NULL REFERENCES study(study_id),
    source_id           UUID NOT NULL REFERENCES source_publication(source_id),
    ncbi_taxid          INTEGER NOT NULL REFERENCES taxon(ncbi_taxid),
    ingest_run_id       UUID NOT NULL REFERENCES ingest_run(ingest_run_id),
    analysis_run_key    TEXT NOT NULL,
    genomic_region      TEXT NOT NULL,
    tmrca_year          NUMERIC(10, 4),
    tmrca_lower         NUMERIC(10, 4),
    tmrca_upper         NUMERIC(10, 4),
    tmrca_interval_type interval_type_enum,
    num_sequences       INTEGER CHECK (num_sequences > 0),
    sampling_start_date DATE,
    sampling_end_date   DATE,
    sub_rate            DOUBLE PRECISION CHECK (sub_rate > 0),
    sub_rate_unit       TEXT NOT NULL DEFAULT 'substitutions/site/year'
                        CHECK (sub_rate_unit = 'substitutions/site/year'),
    sub_rate_mode       rate_mode_enum,
    clock_model         TEXT,
    tree_prior          TEXT,
    software_name       TEXT,
    software_version    TEXT,
    UNIQUE (logical_estimate_id, revision_no),
    CHECK (tmrca_lower IS NULL OR tmrca_upper IS NULL OR tmrca_lower <= tmrca_upper),
    CHECK (sampling_start_date IS NULL OR sampling_end_date IS NULL OR sampling_start_date <= sampling_end_date)
);

CREATE UNIQUE INDEX uq_one_current_estimate
    ON tmrca_estimate(logical_estimate_id) WHERE is_current IS TRUE;
```

### SQLite vs. PostgreSQL Dialect Differences
- **Foreign keys:** SQLite needs `PRAGMA foreign_keys = ON` per connection; Postgres enforces them by default.
- **UUIDs:** SQLite uses `TEXT` (generated in app); Postgres uses `UUID` with `gen_random_uuid()`.
- **Booleans:** SQLite uses `INTEGER` (`0`/`1`) and `WHERE is_current = 1`; Postgres uses `BOOLEAN` and `WHERE is_current IS TRUE`.
- **Enums:** SQLite uses `TEXT CHECK (col IN (...))`; Postgres uses `CREATE TYPE ... AS ENUM`.
- **Dates & timestamps:** SQLite uses ISO-8601 `TEXT` (`YYYY-MM-DD`); Postgres uses `DATE` and `TIMESTAMPTZ`.
- **Decimals / rates:** SQLite only has `REAL`; Postgres separates `NUMERIC(10,4)` for decimal years and `DOUBLE PRECISION` for small rates (`10⁻⁴`).

---

## (c) Column-by-Column Justification (`tmrca_estimate`)

*(Source DOI lives on `source_publication`, pathogen name on `taxon`, and provenance details on `ingest_run`, all linked by `NOT NULL` foreign keys.)*

| Column | Units | Nullable? | Justification |
|---|---|---|---|
| `estimate_row_id` | — | NOT NULL | Primary key for each stored row. |
| `logical_estimate_id` | — | NOT NULL | Same ID across revisions of the same estimate. |
| `revision_no` | count (≥1) | NOT NULL | Version counter for append-only history. |
| `is_current` | boolean | NOT NULL | Marks the active row (unique index allows only one `TRUE`). |
| `study_id` | — | NOT NULL | Links to `study`; groups non-independent rows from one paper. |
| `source_id` | — | NOT NULL | Links to `source_publication` (provides source DOI & preprint/journal status). |
| `ncbi_taxid` | NCBI TaxID | NOT NULL | Standard pathogen ID (e.g. `277944` for HCoV-NL63). |
| `ingest_run_id` | — | NOT NULL | Links to `ingest_run` provenance (pipeline version, timestamp, file hash, operator). |
| `analysis_run_key` | — | NOT NULL | Groups rows co-estimated in the same run (recovers tMRCA ↔ rate coupling). |
| `genomic_region` | gene / coords | NOT NULL | Region dated (e.g. `S`, `ORF1b 13093-20198`, `WGS`). |
| `tmrca_year` | decimal year CE | NULL | Point tMRCA (decimal year covers both calendar dates and years; BCE negative). Nullable if only a range is printed. |
| `tmrca_lower` / `tmrca_upper` | decimal year CE | NULL | Uncertainty bounds; nullable when papers only show bounds in figures. |
| `tmrca_interval_type` | — | NULL | Type of interval (`95_HPD`, `95_CI`, `range`, `none`). |
| `num_sequences` | count | NULL | Sequences in alignment; nullable if paper only reports a pooled total. |
| `sampling_start_date` / `_end_date` | `YYYY-MM-DD` | NULL | Earliest and latest sample dates; nullable when omitted or only in supp tables. |
| `sub_rate` | subst/site/year | NULL | Substitution rate; nullable when a paper reports tMRCA without printing the rate. |
| `sub_rate_unit` | `substitutions/site/year` | NOT NULL | Fixed unit enforced by `CHECK` so rates cannot be mixed. |
| `sub_rate_mode` | — | NULL | Whether rate was `estimated` or `fixed`. |
| `clock_model` | — | NULL | Molecular clock (e.g. `strict`, `UCLN`); nullable for non-clock methods. |
| `tree_prior` | — | NULL | Coalescent/tree prior (e.g. `constant`, `bayesian_skyline`); NULL for ML tools. |
| `software_name` / `_version` | — | NULL | Software and version (e.g. `BEAST`, `1.10.4`); version nullable when omitted. |

---

## (d) Ingest Pipeline & Stage Failure Modes

```mermaid
flowchart TD
    A["1. Search NCBI (esearch -> JSON)"] --> B["2. Filter & Preprint Match (esummary + Crossref)"]
    B --> C["3. Fetch Full Text (efetch -> XML)"]
    C -- "Full XML" --> D["4. Extract Fields (Table Parser + LLM)"]
    C -- "Abstract only" --> M["Manual PDF / Figure Check"]
    D --> E["5. Validate (Types, Units, Bounds, TaxID)"]
    E -- "Fail" --> M
    M --> F["6. Load to DB (Hash Check + Append Rev)"]
    E -- "Pass" --> F
```

| Stage | Failure Mode | Handling |
|---|---|---|
| **1. Search** | API rate limit (HTTP 429) or missed keywords | Use NCBI API key, backoff retries, synonym queries |
| **2. Filter & Match** | Reviews pass filter; preprint not linked yet in Crossref | Skip papers without dating methods; flag fuzzy title/author matches for human check |
| **3. Fetch XML** | Publisher blocks full XML (abstract only) | Detect missing `<body>` tag and send to manual PDF queue |
| **4. Extract** | Bounds only in figures/supp files; LLM misreads a number | Require exact source quote; route figure-only rows to manual check |
| **5. Validate** | `lower > upper`, wrong unit, invalid `ncbi_taxid` | Reject row and send to manual queue |
| **6. Load** | Mid-write crash, duplicate insert, or silent edit | Roll back transaction on crash; skip unchanged hash; append `rev + 1` on change |

---

## (e) Idempotency & Versioning

- **Re-running an unchanged source:** Compare `source_sha256` and extracted fields against the active row (`is_current = TRUE`) for that `logical_estimate_id`. If identical, do nothing to `tmrca_estimate` and log only a check in `ingest_run`.
- **When a source silently corrects a number:** The hash and values differ. In one transaction, set `is_current = FALSE` on the old row, insert a new row with `revision_no + 1` and `is_current = TRUE`, and alert a human to verify the diff.
- **Append-only revisions vs. overwrite + audit log:** We use **append-only revisions** because past snapshots are reproducible directly from typed columns (no JSON diff parsing) and it works identically in SQLite and PostgreSQL without DB-specific triggers.

---

## (f) Preprint → Journal Deduplication Rule

1. **Detect match:** Match preprint and journal DOIs automatically via Crossref (`is-preprint-of` / `has-preprint`) or bioRxiv API; fall back to matching `ncbi_taxid` + first/last author + similar title (≥ 0.85) + sampling dates for quick human confirmation.
2. **Update database:** Keep both rows in `source_publication` under the same `study_id`. Set the preprint to `is_canonical = FALSE`, and set the journal to `is_canonical = TRUE` with `supersedes_source_id` pointing to the preprint.
3. **Update estimates:** For each matching estimate, flip the preprint row to `is_current = FALSE` and append the journal row under the same `logical_estimate_id` as `revision_no + 1`. Add new journal estimates at `revision_no = 1`, and keep preprint-only estimates linked to the non-canonical preprint so they are excluded by default (`WHERE sp.is_canonical = 1`) without deleting history.
