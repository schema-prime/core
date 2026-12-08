# Reliance Schema — v1.1 (2026-12-08)

The reliance-time contract: one record per act of
reliance on a VKO, written at the act, in the CVS
layer. This is the underwriters' missing floor: the
risk lives at reliance, not conversion, and exposure
is value at risk on the act — the fetch price is
revenue, never exposure (Underwriter Round, 2026-12-08).

Doctrine carried in from the platform's own law:
the price stands on the proof; a DENY is $0; the
receipt and the invoice are two entries by two
disjoint hands, and a one-sided entry is the alarm.

## The record

- reliance_id (ID), timestamp (TIME, UTC),
  time_source (RFC3161_TSA | ROUGHTIME_MULTI |
  PLATFORM_CLOCK — a platform clock alone is a
  declared weakness, never hidden).
- actor {agent_id, agent_operator_id} — the relying
  agent and the operator who answers for it.
- witness {witness_operator_id,
  independence_attestation_ref} — the witness may not
  be the insured nor under common control with either
  side; the attestation reference stands in the record.
- object {vko_id, vko_sha256} and snapshot — the
  object's state AT THE MOMENT OF FETCH, frozen into
  the record: {currency_status, absence_counts by
  kind, classified_coverage by fact type,
  fitness_result}. A claim is adjudicated against
  the snapshot, never against the object's later state.
- relied_claim_ids[] — the claims the agent consumed.
  Without this, every loss can be blamed on every
  object fetched before it.
- use_class (closed): INFORMATIONAL,
  HUMAN_REVIEWED_ADVISORY, AUTOMATED_DECISION,
  AUTOMATED_FINANCIAL_EXECUTION,
  AUTOMATED_PHYSICAL_ACTUATION,
  COMPLIANCE_DETERMINATION, EMPLOYMENT_DECISION.
- fitness {matrix_version, result: FIT |
  UNFIT_OVERRIDDEN | UNFIT_BLOCKED | NOT_EVALUATED} —
  judged against the published use-fitness matrix in
  force at fetch. FIT then loss is the insurable
  case; UNFIT_OVERRIDDEN is the operator's own risk.
- declared_value_at_risk {amount_minor, currency
  (ISO 4217)} — declared by the relying operator at
  the act; the claim cap and the pro-rata basis.
- declared_price {amount_minor, currency} — the price
  on the proof. outcome: SERVED | DENIED | REFUSED;
  a DENIED outcome carries price 0.
- invoice {invoice_id, match_status: MATCHED |
  MISMATCHED | ONE_SIDED, mismatch_fields[],
  match_latency_ms} — the other hand's entry, and
  the tally against this one.
- downstream_act_receipt_hash (hash | null) — the act
  the reliance led to; the causation chain's next link.

Retention: the policy period plus a seven-year tail
(Underwriter Round). The machine-readable form is
reliance-schema.json beside this file; SCHEMAS.md
pins both by hash. This schema is a contract written
in the CANON workshop; its home repo is the CVS
layer's, and it moves there when that work opens.

## The contracts block (added 2026-12-08, owner's question)

Every reliance record carries a `contracts` block naming,
by hash, every schema it was written under: this reliance
schema, the CANON dataset schema, Schema PRIME, the
use-fitness matrix, and the catalogue gear + key that
produced the object's dataset record. A receipt that does
not name its contracts cannot be audited against them.

Discovery, for an adjuster meeting this record cold:
the record is self-describing — schema ids, versions and
hashes stand inside it. Schemas are published, versioned
artefacts in a registry, retrievable BY hash; the auditor
fetches each one and checks the bytes hash to the value
the record carries. No out-of-band knowledge is needed:
receipt -> object -> dataset record -> schemas, the
whole stack is walkable from the hashes in the receipt.
At binding, the policy schedules the exact schema hashes
it covers; at audit, a receipt naming an unscheduled
hash is itself a finding. A record cannot carry its own
schema's hash inside itself — that binding is done by
the record one level up (the receipt names the dataset
schema; the registry and SCHEMAS.md name this one's).
