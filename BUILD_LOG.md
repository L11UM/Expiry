# Expiry build log

This journal records the product's progression from its initial idea toward a working SaaS release. Development milestones below were provided in historical project reports; this repository does not include the application source or deployment records needed to independently verify them. The phases are presented in sequence, not assigned dates, because dated evidence for individual milestones is not available here.

## 1. Starting with workforce credential management

Expiry began as an idea for managing workforce credentials. The problem was that teams need to keep track of employee qualifications and know when a credential needs attention.

## 2. Narrowing the product around expiry and renewal

The product direction sharpened around employee certifications, licenses, expiration dates, and renewals. This gives the product a recurring, practical workflow: maintain records, spot upcoming expirations, and follow through on renewals.

## 3. Establishing production infrastructure

Historical reports say DigitalOcean production infrastructure was established. The exact topology, services, and configuration are not present in this repository and are intentionally not inferred.

## 4. Building the SaaS foundation

The project progressed from the concept toward a working SaaS product, including account and onboarding work. The available reports do not specify the application stack or provide implementation artifacts, so this log does not claim details about the interface, database, or internal service design.

## 5. Improving account security and verification

Account security improvements and email verification work were developed. Production email verification still requires confirmation. The specific security controls and their implementation have not been independently inspected in source code.

## 6. Exercising subscription and billing journeys

Stripe sandbox testing reportedly covered:

- Checkout and subscription renewals
- Declined payments
- Cancellation and resubscription
- Customer portal workflows

These are sandbox test reports, not evidence that live billing is enabled. Live billing remains disabled, and the hosted billing portal still needs confirmation.

The current proposed commercial model is $29/month for up to 50 employees. This remains a proposal rather than an active offer.

## 7. Testing and regression work

Ten regression tests were reported passing. The test suite, test output, and exact coverage are not included in this repository, so the result is recorded as a historical report rather than a result independently reproduced here.

## 8. Release milestones

- **Release 004 — reported deployed:** Historical project reporting said release 004 was deployed to DigitalOcean and healthy at that time. This repository cannot confirm its current status.
- **Release 005 — reported staged:** Historical project reporting said release 005 was implemented and staged. It still requires a production deployment. No deployment was performed as part of this documentation work.

## 9. Branding and public presentation

Branding and website polish are ongoing. This public repository is a first step toward explaining the product, its development history, current limitations, and next priorities clearly.

## What is verified here

The public Git history available during preparation contains one initial commit dated 2026-12-17. The repository at that point contained a short README and `.gitignore`, but no application code, test suite, deployment manifests, or architecture documentation. The project history above should therefore be read as a transparent record of reported progress, not as claims independently validated from this checkout.
