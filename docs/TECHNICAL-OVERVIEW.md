# Technical overview

## Scope and evidence

This overview is deliberately limited to what can be verified. The public checkout inspected for this document contains only `README.md` and `.gitignore`; its available Git history contains a single initial commit. There is no application source, dependency manifest, database schema, deployment configuration, or test suite here.

Historical project reports provide some operational context, but they do not establish implementation details. The table below distinguishes those reports from repository evidence.

| Area | What is known | Evidence status |
|---|---|---|
| Production infrastructure | DigitalOcean production infrastructure was established; release 004 was reported deployed and healthy at the time. | Historical development report; current state and topology are not independently verified. |
| Release process | Release 005 was reported implemented and staged, awaiting production deployment. | Historical development report; no release artifacts or deployment configuration in this repository. |
| Application | Expiry is intended to manage employee certifications, licenses, expiry dates, and renewals. | Product direction; application components and framework are not visible in this repository. |
| Database and storage | No database engine, schema, or storage design can be verified. | Not documented or present in this checkout. |
| Authentication and account security | Account security and email verification improvements were reported as developed. | Historical report; authentication provider, protocols, controls, and production verification are unknown. |
| Billing integration | Stripe sandbox tests reportedly covered checkout, renewals, declined payments, cancellation, resubscription, and customer portal workflows. | Historical report; live billing is disabled and the hosted portal needs confirmation. |
| Testing | Ten regression tests were reported passing. | Historical report; test code and output are not present for independent reproduction. |
| Public repository | The checkout contains the project README and Git ignore rules. | Verified by repository inspection. |

## Architecture diagram

An application architecture diagram would imply knowledge of services and data flows that is not available in the public source. No components, protocols, database, hosting topology, or trust boundaries are invented here. This section should be expanded when current source or approved architecture materials are published.

## Operational and security boundaries

This repository is a documentation surface, not a deployment mechanism. It must not be used to publish credentials, environment files, customer data, backups, production databases, or old production patch scripts. Public registration and live billing remain disabled. No production system was accessed or changed while preparing this overview.
