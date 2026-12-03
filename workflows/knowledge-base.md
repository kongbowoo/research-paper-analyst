# Workflow: Research Knowledge Base

## Purpose
Maintain a structured, searchable corpus of papers and evidence, not a pile of unstructured summaries.

## Record structure
Use `schemas/paper.schema.json` and `templates/paper-record.json`.

Minimum fields:
- paper_id
- title
- authors
- year
- venue
- DOI or canonical URL
- version
- abstract
- research_questions
- domain_tags
- method_families
- threat_model
- input_visibility
- datasets
- metrics
- key_findings
- limitations
- implementation_notes
- evidence_items
- related_papers
- analysis_status
- last_reviewed

## Stable identifiers
1. DOI when present: normalized DOI.
2. Otherwise: `local:<slug>-<year>-<first-author>`.
3. Do not use a URL with tracking parameters as the only identity.

## Relationships
Use explicit relation types:
- `supports`: evidence supports a claim or direction
- `extends`: later work extends earlier work
- `compares_with`: direct comparison
- `contradicts`: findings or assumptions conflict
- `uses_dataset`: shares a dataset
- `replicates`: attempts to reproduce results

## Update policy
- Append new analysis; do not silently replace extracted facts.
- Track version and last_reviewed.
- Mark records as `abstract_only`, `partial_full_text`, or `full_text_reviewed`.
- When correcting a record, retain a change note.
- Preserve source citations for every key finding.

## Knowledge-base queries
Support questions such as:
- Which papers use packet-level metadata only?
- Which methods report online throughput?
- Which papers evaluate cross-dataset generalization?
- Which approaches correlate request behavior with resource feedback?
- Which gaps recur across multiple papers?

Answer only from stored records and cite the underlying paper records. If the corpus is incomplete, state that.

## Storage
Use a user-approved file, folder, database, or connected knowledge system. Never claim persistence unless a write operation succeeds. If no persistent storage tool is available, provide JSON/CSV/Markdown records for the user to save.
