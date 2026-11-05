Each record holds one decision: the situation, what was decided, and what follows from it. An accepted record is not
rewritten; a new record replaces it, and the old one gets the status "Superseded by NNNN". The date is when the
decision was made; the records were written down on 2026-10-29.

To add one, copy the newest record, take the next number and keep the three sections: Context, Decision,
Consequences. Add it to the table below and, if it changes the big picture, to the [high-level design](High-level-design).

| Number | Decision | Date |
| --- | --- | --- |
| [0001](ADR-0001-Scans-only-read) | Scans only read | 2026-10-20 |
| [0002](ADR-0002-Managed-identity-first) | Managed identity first | 2026-10-20 |
| [0003](ADR-0003-Secrets-typed-in-Settings-go-to-Key-Vault-never-into-Terraform) | Secrets typed in Settings go to Key Vault, never into Terraform | 2026-10-21 |
| [0004](ADR-0004-Access-by-area-and-by-tenant-with-roles-in-Entra) | Access by area and by tenant, with roles in Entra | 2026-10-28 |
| [0005](ADR-0005-Each-customer-tenant-has-its-own-app-registration) | Each customer tenant has its own app registration | 2026-10-21 |
| [0006](ADR-0006-One-process-one-instance-no-database) | One process, one instance, no database | 2026-10-20 |
| [0007](ADR-0007-Four-part-app-version-semver-for-the-module) | Four-part app version, semver for the module | 2026-10-23 |
| [0008](ADR-0008-AGPL-3.0-only-for-the-app) | AGPL-3.0-only for the app | 2026-10-28 |
| [0009](ADR-0009-Signed-images-and-deployment-without-the-publishing-password) | Signed images, and deployment without the publishing password | 2026-10-31 |
