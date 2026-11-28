## Name of the project

TrustMyDegree

## Team Members

- Benloulou Nadjah Cirine
- Khelil Ikram
- Arar Bouchra Manel

## Type of software

Web application

## Description

TrustMyDegree is a platform that issues and verifies academic certificates on the blockchain, so anyone can check a degree's authenticity without relying on paper documents. Built with a Node.js/Express/PostgreSQL (Prisma) backend, a React frontend, and Ethereum JS for the blockchain layer. Features include certificate request handling, dashboards, and secure account flows like password recovery.

## Draw.io diagrams

To view the project diagrams in Visual Studio Code, install the **Draw.io Integration** extension.

## Project structure

```text
TrustMyDegree-Team-SE-2026/
|-- README.md
|-- TMD-backend/
|   |-- prisma/                    # Prisma schema and database migrations
|   `-- src/
|       |-- config/                # Database settings and contract ABIs
|       |-- controllers/
|       |-- middleware/
|       |-- routes/
|       |-- services/
|       |-- templates/
|       |-- uploads/
|       `-- utils/
|-- TMD-blockchain/
|   |-- contracts/                 # Solidity smart contracts
|   |-- ignition/modules/
|   |-- scripts/                   # Contract deployment
|   `-- test/                      # Smart contract tests
|-- TMD-frontend/
|   |-- public/                    # Static assets
|   `-- src/
|       `-- component/
|           |-- admin/
|           |-- home/
|           |-- login/
|           `-- student/
|-- activity-diagram/              # Activity diagram images
|-- class-diagram/                 # Class diagram images
|-- sequence-diagram/              # Sequence diagram images
`-- use-case-diagram/              # Use-case diagram images
```
## Overall Conclusion & Project Reflections

### 1. Overall Quality of the Project
TrustMyDegree achieves a strong balance between **security, usability, and real-world administrative applicability**. Rather than storing heavy PDF files directly on-chain—which would be prohibitively expensive and slow—the hybrid architecture stores structured records and generated PDFs off-chain in PostgreSQL while anchoring a tamper-evident **SHA-256 cryptographic fingerprint** on the blockchain. Combined with strict Role-Based Access Control (`Student`, `Admin`, `SuperAdmin`), batch Excel issuance with row-level error reporting, and a zero-friction public verification portal, the platform delivers a cohesive, production-oriented solution tailored to university registries.

### 2. How UML Diagrams Helped Clarify the System Architecture
Designing and refining the UML suite before and alongside implementation provided critical architectural clarity:
* **Separating Control from Infrastructure (Sequence Diagrams):** Transitioning from endpoint-centric diagrams to strict class-and-controller Sequence Diagrams (`:AdminInterface`, `:CertificateController`, `:Certificate`, `:BlockchainService`, `:EmailService`) enforced clean separation of concerns in the backend codebase, preventing business logic from leaking into route handlers.
* **Uncovering Concurrency & Synchronization (Activity Diagrams):** Modeling multi-swimlane Activity Diagrams with explicit **Fork and Join bars** highlighted which operations could run concurrently (such as generating the QR-embedded PDF in parallel with anchoring the hash on the smart contract) and where synchronization was mandatory before notifying the student.
* **Mapping Edge Cases & Loops Early:** Modeling validation diamonds, `[No]` retry loops, and batch iteration regions (`<loop> for each row`) exposed failure modes—such as malformed Excel rows, missing student records, or rejected document requests—ensuring graceful error handling across both the UI and API.

### 3. Room for Improvement & Future Perspectives
While the core issuance, verification, and document-request lifecycles are complete, several areas offer meaningful room for future enhancement:
* **Certificate Revocation & Expiration Lifecycle:** Adding an on-chain revocation registry (`revokeCertificate(uniqueCode, reason)`) so administrators can invalidate compromised or erroneously issued credentials while preserving a transparent audit trail.
* **W3C Verifiable Credentials (VC) & DID Integration:** Extending the current SHA-256 hash verification to support standardized **W3C Verifiable Credentials** and Decentralized Identifiers (DIDs) for cross-border interoperability with international academic networks.
* **Asynchronous Message Queues for Large Batches:** Offloading large Excel batch issuances (e.g., thousands of graduating students at once) to a background job queue (such as BullMQ/Redis) with real-time WebSocket progress updates to prevent HTTP timeouts and manage blockchain gas nonces reliably.
* **Multi-Signature Administrative Approval:** Requiring cryptographic multi-signature approval (e.g., Dean + Registrar) before high-stakes diplomas are committed to the blockchain.
