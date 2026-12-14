[200~
# ClusterSupply

**An open-source toolkit for software supply-chain metadata correlation and verification.**

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Project-Planning%20%2F%20Development-orange.svg)]()
[![License](https://img.shields.io/badge/License-TBD-lightgrey.svg)]()

## Overview

ClusterSupply is an open-source project designed to improve the correlation, consistency, and verification of software supply-chain metadata collected from heterogeneous sources.

Software Bill of Materials (SBOM) documents, package repositories, vulnerability databases, and build systems may describe the same software component using different identifiers, naming conventions, and version formats. These inconsistencies make it challenging to reliably associate security information with the correct software package.

ClusterSupply proposes a **Multi-Stage Package Identity Resolution (MPIR)** mechanism to correlate package records, evaluate identifier consistency, detect discrepancies, and preserve uncertainty when package identity cannot be established with sufficient confidence.

The project also aims to integrate existing software signature and provenance verification tools and provide a Kubernetes admission-control integration for policy-based software supply-chain verification.

## Key Objectives

- **SBOM Ingestion:** Support CycloneDX and SPDX SBOM formats.
- **Metadata Normalization:** Normalize package names, versions, ecosystems, and identifiers.
- **Package Identity Resolution:** Implement the Multi-Stage Package Identity Resolution (MPIR) mechanism.
- **Metadata Correlation:** Associate package records collected from different supply-chain sources.
- **Conflict Detection:** Identify matched, probable, unresolved, and conflicting package records.
- **Signature Verification:** Integrate existing software artifact signature verification tools.
- **Provenance Verification:** Support software provenance verification using established standards and tools.
- **REST API:** Expose correlation and verification results through an API.
- **Kubernetes Integration:** Demonstrate integration with Kubernetes admission control.

## Architecture Overview

The proposed ClusterSupply architecture consists of several logical components:

1. **SBOM Ingestion Layer** – receives and parses CycloneDX and SPDX documents.
2. **Metadata Normalization Layer** – standardizes package metadata and identifiers.
3. **MPIR Engine** – performs multi-stage package identity resolution and correlation.
4. **Verification Layer** – integrates signature and provenance verification mechanisms.
5. **API Layer** – exposes correlation and verification results through REST endpoints.
6. **Kubernetes Integration Layer** – enables admission-control workflows based on verification results.

Detailed architectural information is available in the documentation.

## Documentation

Project documentation and architectural diagrams:

- [Problem Statement](docs/problem-statement.md)
- [Technical Architecture](docs/technical-architecture.md)
- [System Architecture Diagram](docs/figures/01-system-architecture.md)
- [MPIR Workflow Diagram](docs/figures/02-mpir-workflow.md)
- [Kubernetes Integration Diagram](docs/figures/03-kubernetes-integration.md)

## Planned Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| API Framework | FastAPI |
| Database | PostgreSQL |
| SBOM Standards | CycloneDX, SPDX |
| Package Identification | Package URL (PURL) |
| Signature Verification | Sigstore |
| Provenance Verification | in-toto |
| Orchestration | Kubernetes |

The technology stack may evolve during implementation.

## Project Status

**Current stage: Design and Development Planning**

ClusterSupply is currently in the design and development planning stage.

The project focuses on defining the system architecture, developing the MPIR methodology, and establishing the integration approach for existing software supply-chain security tools.

Implementation, testing, benchmarking, and evaluation results will be documented as development progresses.

### Planned Development Activities

- [ ] Define the MPIR matching stages and resolution criteria.
- [ ] Implement CycloneDX and SPDX SBOM ingestion.
- [ ] Develop package metadata normalization.
- [ ] Implement the MPIR correlation engine.
- [ ] Integrate signature verification.
- [ ] Integrate provenance verification.
- [ ] Develop the REST API.
- [ ] Implement PostgreSQL persistence.
- [ ] Develop Kubernetes admission-control integration.
- [ ] Conduct functional and performance evaluation.

## Contributing

Contributions, suggestions, and discussions are welcome.

As the project evolves, contribution guidelines and development instructions will be added to the repository.

## License

The licensing terms have not yet been finalized. License information will be provided in the `LICENSE` file.

---

**ClusterSupply** — improving software supply-chain transparency through package identity resolution and verification.
~
