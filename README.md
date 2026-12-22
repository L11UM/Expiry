# Expiry

Expiry is a workforce credential management product being built to help teams keep employee certifications, licenses, and other time-sensitive credentials organized and renewed on time.

## The problem

Credential records are easy to scatter across spreadsheets, inboxes, and calendar reminders. When an expiry date is missed, employees may be unable to perform their work and organizations can face operational or compliance disruption. Expiry is being built around a simple goal: make it easier to know what credentials a team holds, when they expire, and what needs attention next.

## Product direction

Expiry began as a broader workforce credential management idea and has narrowed toward the recurring workflow around employee certifications, licenses, expiration dates, and renewals. The product is progressing toward a subscription SaaS offering for organizations that need a straightforward way to manage these obligations.

The current proposed price is **$29/month for up to 50 employees**. This is a proposal, not an active public offer. Public registration and live billing remain disabled.

## Capabilities and progress

Development reports describe work on employee credential records and renewal tracking, account security and email verification, onboarding, and a Stripe-based subscription flow. Stripe sandbox testing reportedly covered checkout, renewals, declined payments, cancellation, resubscription, and the customer portal. Ten regression tests were reported passing.

Those milestones are historical reports, not a live-system verification. Release 004 was reported deployed and healthy at the time; release 005 was reported implemented and staged, but still needs a production deployment. Current production health, production email verification, and the hosted billing portal have not been independently confirmed. See [Launch status](docs/LAUNCH-STATUS.md) for the distinctions and outstanding work.

## Development status

Expiry is not presented as open for public self-service signup or live payment. Work is continuing on production readiness, confirmation of the account and billing journeys, and branding and website polish. This repository currently contains the public project introduction and development documentation; it does not contain application source code or production deployment configuration.

## Project documentation

- [Product vision and workflows](docs/PRODUCT.md)
- [Build log](BUILD_LOG.md)
- [Technical overview](docs/TECHNICAL-OVERVIEW.md)
- [Roadmap](docs/ROADMAP.md)
- [Launch status](docs/LAUNCH-STATUS.md)

## Building in public

This log separates repository-verifiable facts from historical development reports and planned work. No secrets, environment files, production data, or old production patch scripts belong in this public repository.
