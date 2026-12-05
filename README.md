# MetaMask Passport Reusable Identity Workflow Prototype

This repository contains a prototype and documentation for a unified, reusable KYC (Know Your Customer) identity verification workflow designed for the MetaMask Passport product. The prototype demonstrates how a single verification process can unlock multiple MetaMask services, reducing onboarding friction while maintaining compliance and trust.

## What this is

MetaMask currently has fragmented identity verification processes across its products. This prototype shows a streamlined user journey enabling one KYC check to be reused universally across MetaMask’s products, focusing on privacy, trust, and regulatory compliance.

## How to use this prototype

- Read `README.md` for overview and usage.
- View the detailed design and workflow in `docs/Universal-KYC-Workflow.md`.
- The user journey prototype is a simple interactive story in `prototype/UserJourney.md`.
- Compliance considerations and identity standards are documented in `docs/Compliance-And-Standards.md`.

You can read all Markdown files directly on GitHub.

## Architecture diagram

```mermaid
flowchart TD
    A["Current Fragmented KYC Processes (Analysis)"] --> B[Identify Repetitive Friction Points]
    B --> C[Design Unified KYC Workflow]
    C --> D["Prototype User Journey: Seamless Reuse"]
    D --> E["Define Identity Standards & Primitives"]
    E --> F[Documentation on Privacy, Trust, Compliance]
```

## How it was made

1. Reviewed public MetaMask documents and known market patterns to analyze existing fragmented KYC processes.
2. Synthesized friction points from this analysis.
3. Designed a reusable unified KYC workflow addressing these points.
4. Created a Markdown-based prototype illustrating a user journey through the new workflow.
5. Defined key standards and primitives for identity reuse, balancing usability and compliance.
6. Compiled detailed documentation on privacy, trust, and global compliance considerations.

## Assumptions

- MetaMask aims to reduce friction in its identity verification workflows across all products.
- The new workflow must comply with global KYC/AML regulations while respecting user privacy.
- Public MetaMask documents and general market understanding are used due to lack of internal access.
- The prototype is a conceptual user journey showing functionality, not a live software build.

---

This package is intended as a tangible example of capability to handle the Senior Product Manager role focused on Universal KYC at MetaMask.
