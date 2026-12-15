# The Floors Above Schema PRIME

Plain terms, for any third party — developer, auditor,
underwriter — meeting this system cold.

## What stands here

Schema PRIME (this repository) is the ground floor: it
defines what a Verified Knowledge Object (VKO) is — a
document converted once into a structured, hash-sealed
record of claims, evidence and passages.

Two schemas stand on it. They were written on
2026-12-08 and are published here, in the open, on
purpose: anyone holding a record from this system must
be able to fetch the contract it was written under,
without asking anyone's permission.

1. **The CANON Dataset Schema** (conversion time).
   When a VKO is created, a deterministic gear called
   CANON reads it and extracts a catalogue record:
   what the document is, what it declares, what it
   does not contain — with every absence labelled by
   kind. No model, no judgment: the same VKO always
   produces the same record.

2. **The Reliance Schema** (act time). When an agent
   fetches a VKO and acts on it, the platform writes a
   reliance record at that moment: who acted, which
   claims they relied on, for what declared use, at
   what declared value at risk, and a snapshot of the
   object as it stood at fetch. The reliance record is
   matched against an invoice written by a second,
   independent hand — a double-entry pair. A one-sided
   entry is the alarm.

CANON populates the first schema. The platform
populates the second. Neither writes the other's
records.

## What the records are for — four surfaces

1. **Human confirmation.** A publisher sees the name
   and short description CANON extracted and confirms:
   yes, this VKO is the document I uploaded.
2. **Machine catalogue.** Agents search and retrieve
   across many VKOs using the dataset records, without
   opening the documents.
3. **The receipt.** Each act of reliance produces a
   receipt that must tally, field for field, with its
   invoice — auditable at machine speed.
4. **Underwriting and audit.** The dataset records,
   aggregated, describe a whole book of objects; the
   reliance records describe every act taken on them.
   An underwriter prices from the aggregate; an
   adjuster audits a loss from the single act's
   snapshot. Interpretation is the underwriter's own
   layer — these schemas carry observations only,
   never a risk opinion.

## How to verify anything here

Every record carries a **contracts block**: the ids,
versions and SHA-256 hashes of every schema it was
written under. Verification needs no portal and no
account:

1. Take the hash from the record's contracts block.
2. Fetch the schema file (from this repository, or
   any mirror).
3. Hash the bytes you received. If the hash differs
   from the one in the record, you do not have the
   contract the record was written under.
4. Validate the record against the JSON Schema
   (draft 2020-12) and recompute any field you rely
   on from the object it names.

This is designed for realtime, machine-to-machine
auditing: records are self-describing, schemas are
content-addressed, and every check above is a
recomputation, not a request.

## The pins

- Schema PRIME 5.1.0 —
  sha256:c4ca5e7f02efa782f28ff3baf6c83aae2dfa91efe7039ea5ea15b8932a7e8c4d
- canon-dataset-schema.md —
  sha256:1f967996fb67a8dac8f9bd370e7eccbd083aa53924f1517acb9213168331407b
- canon-dataset-schema.json —
  sha256:9e869ba839feba5bb9f6ac499aa915a600d7173ee7786c1ecb914ad207732f51
- reliance-schema.md —
  sha256:c1ed0ffe7ee196bbc21426f6d722a2ca396ec44b3d3c28dbe2df01a90c434fe5
- reliance-schema.json —
  sha256:ff1fffcfd0ef0fb52fb8bc3b67b4ee09f7ff67eff9e15f4e2e2dbf4ae5c1d9

The machine-readable form of this page is manifest.json
beside it. If the two ever disagree, the hashes win.
