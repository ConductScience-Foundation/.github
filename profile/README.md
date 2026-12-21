<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ConductScience-Foundation/.github/main/assets/org-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ConductScience-Foundation/.github/main/assets/org-banner-light.svg">
    <img alt="ConductScience Foundation: Open Science Infrastructure and Reproducible AI" src="https://raw.githubusercontent.com/ConductScience-Foundation/.github/main/assets/org-banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <sub>SUPPORTED BY &amp; CREATED WITH</sub>
  <br/><br/>
  <a href="https://conductscience.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ConductScience-Foundation/.github/main/assets/cs-badge-dark.svg"><img alt="ConductScience" src="https://raw.githubusercontent.com/ConductScience-Foundation/.github/main/assets/cs-badge-light.svg" height="40" align="middle"></picture></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/ShuhanCS"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ConductScience-Foundation/.github/main/assets/shuhancs-badge-dark.svg"><img alt="Shuhan He (@ShuhanCS)" src="https://raw.githubusercontent.com/ConductScience-Foundation/.github/main/assets/shuhancs-badge-light.svg" height="40" align="middle"></picture></a>
</p>

---

## What We Build

**ConductScience Foundation** publishes open scientific standards, reproducible reference implementations, and zero-friction research tools developed alongside **ConductScience** (https://conductscience.com) and **Shuhan He** (https://github.com/ShuhanCS).

Every repository in this organization ships with deterministic tests, explicit versioned contracts, cryptographic SHA-256 verification where applicable, and permissive OSI-approved licenses (MIT or Apache-2.0).

---

## Flagship Open-Source Projects

### 1. SHARE: Open Scientific Data Sharing Quality Standard

Built for transparent, reproducible evaluation of scientific datasets across public repositories, powering the open methodology behind https://sharescore.org.

| Repository | Role | License | Highlights |
| --- | --- | --- | --- |
| **share-framework**<br>https://github.com/ConductScience-Foundation/share-framework | Core Python scoring library (`0.3.0`) | Apache-2.0 | 25 deposit-time signals across 5 buckets (`S, H, A, R, E`), strict 6-state semantics, canonical SHA-256 result contracts, zero outcome contamination |
| **share-implementation**<br>https://github.com/ConductScience-Foundation/share-implementation | Reference scoring & validation pipeline (`0.5.0`) | Apache-2.0 | Streaming shard runner, repository-native Tier-1 rich scorer, resumable byte-offset checkpoints, 229 automated verification tests |
| **share-pledges**<br>https://github.com/ConductScience-Foundation/share-pledges | Open repository capability registry (`0.7.0`) | MIT / CC0 | Machine-readable capability pledges for 11 major repositories plus the CCDI Data Catalog collection pledge |
| **share-check**<br>https://github.com/ConductScience-Foundation/share-check | Pre-deposit dataset linter, GitHub Action & zero-upload browser app (`0.1.0`) | MIT | 0 runtime dependencies, instant local SHARE 2.0 score (`0-100`), SHA-256 `datapackage.json` scaffolding, live demo at https://conductscience-foundation.github.io/share-check/ |

### 2. Reproducible Research & AI Developer Tools

| Repository | Role | License | Highlights |
| --- | --- | --- | --- |
| **lab-notebook**<br>https://github.com/ConductScience-Foundation/lab-notebook | ConductScience Notebook: Open-Source Electronic Lab Notebook, Sample/Cryobox QR Registry, `.eln` RO-Crate Bridge & Manuscript Studio (`1.0.0`) | Apache-2.0 | Signed experiment entries (`entry/1`), runnable SOP protocols with reagent scaling, Ed25519 seals + two-person witnessing + RFC 3161 timestamps, sample/cryobox QR registry, plasmid & reaction blocks, RO-Crate 1.1 `.eln` & Benchling import/export, 600-DPI publication figures, 0-dep `notebook` CLI & MCP server, hosted cloud at https://conductscience.org/notebook |
| **open-research-bundle**<br>https://github.com/ConductScience-Foundation/open-research-bundle | NIH DMS 2026 & `cs-bundle.v1` CLI, GitHub Action, REDCap importer & MCP server (`0.1.2`) | MIT / CC0 | 0 runtime dependencies, local HIPAA Safe Harbor PHI gate, NIH CDE / OMOP / ARRIVE crosswalk, REDCap metadata-only DOI conversion, RPPR Section C.5.c reporter, Crossref 5.3.1 XML export, hosted hub at https://conductscience.org/dms |
| **conducttraining**<br>https://github.com/ConductScience-Foundation/conducttraining | End-to-end dataset curation, blind LLM jury, 3-second flashcard UI & Colab A100 trainer (`0.3.0`) | MIT | 1 runtime dependency (`pydantic>=2.0`), CSV/TSV/JSONL/TXT/image ingestion, exact Cohen & Fleiss kappa receipts, live browser app at https://conductscience-foundation.github.io/conducttraining/ |

### 3. Advance Program: High School Research Protocols & Grants

Grant-in-kind behavioral research apparatus (Y-mazes) and no-cost research software licenses (including ConductCognition Academic Research licenses provided at no cost by ConductScience, Inc.) for US secondary school science research and AP Research courses. Apply at https://conductsciencefoundation.org/advance.

| Repository | Role | License | Highlights |
| --- | --- | --- | --- |
| **advance-protocols**<br>https://github.com/ConductScience-Foundation/advance-protocols | Open high school study protocols, Stroop analyzer & anonymized award ledger (`0.1.0`) | MIT / CC-BY-4.0 | Zero-dependency Python Stroop trial analyzer (`analysis_template.py`), AP Research ethics & data-cleaning guide, invertebrate Y-maze protocol, schema-verified award ledger |

---

## Ecosystem Links

| Surface | URL | Purpose |
| --- | --- | --- |
| **ConductScience Foundation** | https://conductsciencefoundation.org | Foundation overview, Advance Program (school research apparatus and no-cost software grants), and open science initiatives |
| **ConductScience Open Research** | https://conductscience.org | Open publishing, reproducible code and data library, and research infrastructure |
| **ConductScience** | https://conductscience.com | Scientific instrumentation, behavioral software, and research engineering partner |
| **ShareScore Live Platform** | https://sharescore.org | Scored scientific datasets, S-Index researcher profiles, and public API (https://api.sharescore.org/docs) |
| **Principal Author** | https://github.com/ShuhanCS | Shuhan He, founder of ConductScience (ORCID: https://orcid.org/0000-0002-9902-5077) |

---

## Engineering Standards

Repositories maintained under https://github.com/ConductScience-Foundation follow shared reliability rules:

- **Reproducibility first:** pinned contract schemas, deterministic random seeds, and SHA-256 verification digests for scored outputs and model/data manifests.
- **Zero-leakage hygiene:** automated secret and local-path checks run on every pull request alongside full unit test suites.
- **Honest scope and limitations:** every repository documents both what it supports and what it intentionally leaves out of scope.
- **Citable software:** `CITATION.cff` metadata and semantic release tags (`vMAJOR.MINOR.PATCH`) so researchers can cite exact software versions in manuscripts.

---

## Get Involved

- **Apply for the Advance Program:** US high school science research and AP Research teachers can apply for no-cost behavioral apparatus or research software licenses at https://conductsciencefoundation.org/advance.
- **Submit a repository pledge:** Data repository maintainers can open a pull request on https://github.com/ConductScience-Foundation/share-pledges to register or update signal coverage.
- **Report bugs or request features:** Open an issue in the specific repository rather than sending email so the community benefits from the discussion.
- **Contribute code or benchmarks:** Read our organization-wide [Contributing Guide](https://github.com/ConductScience-Foundation/.github/blob/main/CONTRIBUTING.md), [Code of Conduct](https://github.com/ConductScience-Foundation/.github/blob/main/CODE_OF_CONDUCT.md), and [Security Policy](https://github.com/ConductScience-Foundation/.github/blob/main/SECURITY.md).
- **Institutional inquiries:** `foundation@conductscience.com`

---

<sub>Open-source software and standards maintained by ConductScience Foundation, attributed to ConductScience (https://conductscience.com) and Shuhan He (https://github.com/ShuhanCS).</sub>
