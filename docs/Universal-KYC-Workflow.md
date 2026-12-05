# Universal KYC Workflow Design

## Overview

The goal is a single KYC verification that unlocks all MetaMask services requiring identity proof, preventing repetitive checks and sign-offs.

## User Journey Steps

1. **Initiate Identity Verification**: User enters MetaMask Passport and opts to verify identity.
2. **Submit KYC Documents Once**: User submits ID, selfie, data points.
3. **Verification Process**: Validate documents and biometric checks with privacy-preserving methods.
4. **MetaMask Passport Issuance**: Upon success, a signed passport token is issued.
5. **Universal Access**: Token reused transparently to unlock other MetaMask products.
6. **Re-Verification Trigger**: Only triggered on expiration, regulatory changes, or risk flags.

## Key Principles

- **Privacy by Design**: Minimized data sharing; data never leaves user's control beyond compliance.
- **User Control**: Users manage permissions to share verification with services.
- **Modular Architecture**: Standards and adapters for diverse documents and jurisdictions.

## Friction Points Addressed

- Eliminates multiple identity submissions.
- Consistent user experience across services.
- Transparent status and controls for the user.

---

(See Compliance details in `docs/Compliance-And-Standards.md`)
