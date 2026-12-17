# Data Retention Policy

**Effective date:** 17 December 2026  
**Last updated:** 17 December 2026

This Data Retention Policy describes the baseline approach to retaining and deleting information in software, websites, applications, APIs, AI agents, bots, integrations, and other digital projects developed or operated under the **Kelly / kelly26ici** GitHub account (collectively, the “Projects”).

This is a shared framework, not a claim that every Project collects or retains every category of information described here. Each Project must document its actual data types, purposes, retention periods, storage locations, and deletion procedures. A Project-specific retention notice or schedule takes precedence for that Project where it is more specific or legally required.

## 1. Core retention principle

A Project should keep personal information only for as long as it is reasonably necessary for the purpose for which it was collected or otherwise lawfully processed. Retention must also account for applicable legal obligations, security needs, dispute resolution, and the rights of individuals.

Information must not be kept indefinitely merely because storage is inexpensive or because it might be useful someday. When information is no longer needed, it should be securely deleted, anonymised, or otherwise put beyond use, unless a lawful reason requires it to be retained.

## 2. Retention schedule

The operator of each Project must establish and publish or otherwise make available a project-specific schedule. The following table describes the baseline treatment; it does not set universal fixed periods.

| Data category | Retention approach |
| --- | --- |
| Account and contact information | Retain while the account or service relationship is active and for a limited period afterward where needed for account administration, security, disputes, or legal obligations. |
| User-submitted messages, prompts, files, and form entries | Retain only as long as needed to provide the requested feature, maintain necessary conversation or workflow context, or meet a disclosed operational or legal need. Provide deletion controls where feasible. |
| AI prompts, context, and generated outputs | Retain only where needed for the feature, user-requested history, safety, debugging, or another disclosed purpose. Apply the same minimisation principle to copies held by AI and infrastructure providers, subject to their terms and configurations. |
| Messaging-platform data and events | Retain only what is needed to operate the integration, process a request, maintain necessary delivery records, address disputes, or meet legal requirements. Avoid storing message content when metadata is sufficient. |
| Technical, access, and security logs | Keep for a defined, proportionate security and troubleshooting period. Restrict access and avoid logging message contents, credentials, tokens, or unnecessary personal information. |
| Support requests and correspondence | Retain while resolving the request and for a proportionate period afterward where needed for follow-up, audit, dispute handling, or legal obligations. |
| Transaction and billing records, if applicable | Retain for the period required by applicable tax, accounting, consumer, or other laws, and restrict use to those purposes. |
| Backups and disaster-recovery copies | Retain under a documented backup rotation. Deleted information may remain in protected backups until the relevant backup is overwritten or expires, and must not be restored to active use except for recovery. |
| Aggregated or anonymised information | May be retained longer if it no longer identifies an individual and cannot reasonably be used to re-identify them. |

A Project must replace vague descriptions such as “for as long as necessary” with operationally meaningful periods or criteria wherever practicable. The schedule should identify the event that starts the retention period, such as account closure, message processing, log creation, or completion of a support case.

## 3. Deletion and anonymisation

When the applicable retention period ends, the Project operator should:

- securely delete the information from active systems, or irreversibly anonymise it where continued statistical use is justified;
- delete or expire copies held by processors and service providers where the Project controls that process or can request it;
- remove associated indexes, caches, exports, and derived records where reasonably practicable;
- ensure deletion jobs are monitored and failures are investigated; and
- retain only the minimum information necessary where a legal obligation, valid legal hold, or documented dispute requires continued retention.

Deletion from active systems may not immediately remove information from immutable logs, disaster-recovery copies, or rotating backups. Those copies must remain protected, inaccessible for ordinary use, and subject to a defined expiry or overwrite cycle.

## 4. Requests to delete information

Where applicable law provides a right to erasure or deletion, the Project operator should provide a practical way to submit a request and respond within the legally required timeframe.

Before completing a request, the operator may need to verify the requester's identity and identify the relevant Project or account. A request may be limited where information must be retained by law or is otherwise subject to a lawful exception. The requester should be told about any material limitation where required.

Deleting an account or disconnecting a third-party integration does not necessarily delete information independently retained by that third-party provider. Users may need to use that provider's own privacy and account controls as well.

## 5. Legal holds and required records

If information is reasonably required for a legal claim, investigation, regulatory request, or other binding legal obligation, the operator may preserve the relevant information for the required period. Any preservation should be limited to the information and duration necessary, access-restricted, and reviewed periodically.

When the reason for preservation ends, the information should return to the normal deletion process.

## 6. Service providers and international processing

Projects may use hosting, database, storage, AI inference, messaging, analytics, monitoring, and other service providers. Those providers may have their own retention, backup, and deletion practices.

For each Project, the operator should review provider terms and configuration, choose retention settings appropriate to the data, and document material differences between the Project's deletion process and a provider's deletion or backup lifecycle. Where available and appropriate, contractual and technical controls should require providers to delete or return information when the service ends or the information is no longer needed.

A Project should not promise immediate or complete deletion across third-party systems unless that outcome has been verified.

## 7. Access control and secure disposal

Retained information must be protected with safeguards appropriate to its sensitivity and risk. Access should be limited to people and systems that need it for an authorised purpose. Credentials, API keys, access tokens, and secrets must not be stored in ordinary application logs or public repositories.

When physical media or devices containing Project information are retired, they should be securely wiped or destroyed using an appropriate method.

## 8. Retention reviews and accountability

Each Project operator should:

1. maintain an inventory of personal information and where it is stored;
2. record the purpose and lawful basis for each relevant processing activity, where required;
3. define a retention period or objective deletion trigger for each data category;
4. configure automated expiry or deletion where practical;
5. review retention settings when features, providers, or legal requirements change;
6. periodically check that deletion and backup-expiry processes work; and
7. document exceptions, legal holds, and any decision to retain information beyond the normal period.

A Project-specific schedule should be completed before the Project is launched with real personal information, and updated when its data flows change.

## 9. Relationship with the Privacy Policy

This document supplements the shared [Privacy Policy](./PRIVACY_POLICY.md). The Privacy Policy explains the kinds of information Projects may process and why. This document explains the principles and controls for how long that information should be kept and how it should be deleted.

If a Project publishes its own privacy notice or retention schedule, users should consult that notice for the actual practices of that Project.

## 10. Contact

For a data-retention or deletion request, use the contact details published on the official GitHub profile **[kelly26ici](https://github.com/kelly26ici)** or in the relevant Project. Do not post sensitive personal information in a public GitHub issue or discussion.

---

**Important:** This is a general operational framework, not legal advice. Retention obligations vary by jurisdiction, data type, industry, and Project functionality. Before relying on this document, review the Project's real data flows, applicable laws, provider contracts, backup settings, and deletion implementation. Do not publish a specific retention promise unless the Project actually enforces it.
