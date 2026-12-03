# Workflow: Literature Discovery

## Objective
Find a relevant, reasonably balanced set of scholarly work for a defined research question. Do not imply that a small search is exhaustive.

## 1. Clarify scope
Define:
- research question
- domain and application context
- years/date range
- paper types (conference, journal, preprint, standard, patent)
- languages
- must-have constraints (e.g. packet metadata only, online detection, production deployment)

If the user has already supplied these constraints, do not ask again.

## 2. Build query families
Construct 3-6 complementary query families:
1. Exact problem phrase and synonyms
2. Attack/defense or task terminology
3. Algorithm/method terminology
4. Deployment/system terminology
5. Evaluation/dataset terminology
6. Known key papers/authors and backward/forward citation leads

Use Boolean operators and quoted phrases where supported. Avoid overly broad single queries.

## 3. Choose sources
Prefer sources appropriate to the field:
- IEEE Xplore, ACM Digital Library
- USENIX proceedings
- SpringerLink, ScienceDirect
- arXiv for recent preprints
- Google Scholar or Semantic Scholar for discovery
- Crossref for metadata/DOI verification
- official standards and vendor technical documents when the research question requires them

Treat search indexes as discovery tools. Verify details against the paper or publisher record where possible.

## 4. Search log
Record for each query:
- source/database
- exact query
- search date
- filters
- result count if provided
- relevant result IDs/URLs
- notes on coverage

## 5. Screen
### Include if
- directly addresses the research question
- provides a method, dataset, system, evaluation, or useful theoretical result
- source quality and provenance are sufficient for the intended use

### Exclude or mark lower priority if
- only tangentially related
- duplicate version
- insufficient technical detail
- unsupported claims or unclear provenance
- outside the stated time/scope window

Use two stages: title/abstract screening, then full-text screening.

## 6. Deduplicate and version
Prefer DOI as canonical identity. Otherwise use normalized title + first author + year. Keep preprint and published versions linked rather than silently merging materially different versions.

## 7. Deliver
Provide:
- search scope
- sources queried
- query families
- inclusion/exclusion rules
- shortlisted papers with relevance rationale
- missing areas and next iteration

## Search coverage warning
Use phrases such as "初步检索结果" or "在本次检索范围内". Do not say "全部论文" or "完整综述" unless the search protocol justifies it.
