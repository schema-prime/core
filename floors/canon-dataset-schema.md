# CANON Dataset Schema — v1.0 (2026-12-08)

The conversion-time contract: one dataset record per
VKO, extracted by the CANON gear from a Schema PRIME
object. This record is the underwriter's first floor —
observed characteristics only. No risk opinion, no
eligibility judgment, no pricing factor stands in this
record; interpretation is the insurer's own layer,
versioned by the insurer (Underwriter Round ruling,
2026-12-08).

Field sources are marked: PRIME (carried in the object
from birth), CANON (computed by the gear at extraction),
CLASS (owned by the class schema), PLATFORM (bound at
publication). Status marks what canon-0.6 emits today;
TARGET fields are specified here because fields not
captured at conversion can never be recovered later —
several TARGET fields are change requests DOWN to
Schema PRIME, ruled on separately by the owner.

## The record

- vko_id (string, PRIME), vko_sha256 (hash, PRIME),
  source_sha256 (hash, PRIME — TARGET: not yet carried
  by every object), schema_prime {version, sha256}
  (PRIME lineage).
- converter {gear: "canon", gear_version, key_sha256}
  (CANON); ruleset_hash and vocab_hash TARGET (PRIME
  lineage: the object carries its own making).
- doc_class (CLASS, closed list): STATUTE, REGULATION,
  CASE_LAW, CONTRACT, CORPORATE_FILING,
  FINANCIAL_STATEMENT, RESEARCH_PAPER, TECHNICAL_MANUAL,
  PARTS_CATALOGUE, STANDARD_SPEC, RESUME, DATASET,
  INVOICE, POLICY_TERMS, UNCLASSED. (DATASET added to
  the underwriters' list: our corpus proves the class.)
  UNCLASSED is a value, never a blank.
- profile (CANON): general | professional | manual.
- name {value, source} (CANON).
- description {value | null, absence_kind when null}
  (CANON + CLASS).
- coverage (CANON): read_coverage (decimal),
  coverage_unit (CHAR | TOKEN | ELEMENT | PAGE),
  classified_coverage {fact_type: decimal} — by fact
  type, never one blended number (Underwriter Round).
  canon-0.6 emits token_share_in_key as the interim
  read/classified pair; the by-fact-type split is the
  0.7 build.
- fact_type_counts (CANON, TARGET): {PARTY,
  MONETARY_AMOUNT, DATE, DURATION, JURISDICTION,
  OBLIGATION, PROHIBITION, CONDITION, QUANTITY_UNIT,
  TOLERANCE_SPEC, PART_NUMBER, IDENTIFIER, CITATION,
  DEFINED_TERM} — volumes, not mere presence.
- absences (PRIME + CLASS): every null in the record
  carries {field, absence_kind, rule_id, location_ptr}.
  absence_kind (closed): NA_BY_CLASS (asserted ONLY by
  the class schema's na_fields, never per-object),
  NOT_DECLARED_BY_SOURCE, REDACTED_BY_SOURCE,
  ILLEGIBLE_SOURCE, NOT_READ, READ_UNCLASSIFIED,
  AMBIGUOUS_MULTIVALUE, CONFLICTING_IN_SOURCE.
  A null with no absence_kind is a consistency failure.
- unmapped (CANON, emitted): {total, terms[] {word,
  occurrences, passages[]}} — terms the gear surfaced
  and did not classify, with where they stand.
  Identification is the agent's work (owner's ruling).
- structure (CANON, manual profile): {groups, rows,
  tables, structure_coverage, tables_with_sequence_gaps}.
- currency (PRIME, TARGET): issued_date, effective_date,
  expiry_date — each a date or an absence_kind'd null;
  supersedes_hash, superseded_by_hash, currency_status
  (CURRENT | AMENDED | SUPERSEDED | WITHDRAWN_REPEALED
  | UNCHECKED), status_asserted_by, status_checked_at.
- publisher (PLATFORM, TARGET): publisher_id,
  publisher_declaration_hash, publisher_authority
  (ORIGINATOR | OFFICIAL_REPUBLISHER |
  LICENSED_REDISTRIBUTOR | UNVERIFIED_REPUBLISHER).

The machine-readable form is canon-dataset-schema.json
beside this file; SCHEMAS.md pins both by hash.
