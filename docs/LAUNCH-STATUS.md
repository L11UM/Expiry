# Launch status

## At a glance

**Public registration: disabled. Live billing: disabled.** Expiry should not be treated as open for public self-service signup or paid subscriptions.

The status below separates historical development reports from what can be independently verified in this repository. No production server or live billing account was accessed for this documentation work.

## Production and releases

- **DigitalOcean:** Production infrastructure was reported established.
- **Release 004:** Reported deployed and healthy at the time of the historical report. Its present health and availability are not independently confirmed.
- **Release 005:** Reported implemented and staged. It still requires production deployment; no deployment was performed here.
- **Current production status:** Unknown from this repository. The public checkout contains no deployment configuration, monitoring evidence, or application source.

“Reported healthy” describes the historical release report; it is not a claim that the service is healthy now.

## Testing

- Ten regression tests were reported passing. Test source, output, and coverage were not available to reproduce the result in this checkout.
- Stripe sandbox testing reportedly exercised checkout, renewals, declined payments, cancellation, resubscription, and customer portal workflows.
- Sandbox results do not confirm live payment processing or production customer-portal behavior.

## Outstanding launch requirements

- Confirm production email verification end to end.
- Confirm the hosted billing portal and its production configuration.
- Review release 005 and complete an approved production deployment and post-deployment checks.
- Re-run and retain reproducible regression-test results against the release candidate.
- Make an explicit launch decision before enabling public registration or live billing.
- Continue branding and website polish and review the public-facing product and pricing language.

The proposed price is **$29/month for up to 50 employees**; it is not currently a live offer.

## Safety and scope

This status page does not authorize or perform a production change. Public registration and live billing remain disabled. No secrets, credentials, production data, backups, environment files, or old production patch scripts should be added to this repository.
