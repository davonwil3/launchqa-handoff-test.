# Demo fixture

This directory is an explicitly labeled local fixture. It is not customer data and it is not evidence that LaunchQA has tested anything.

`index.html` is a static placeholder for the browser runner in a later phase. This release does not start a browser and does not request the file.

`npm run db:seed:fixture` inserts two localhost-only organizations when `LAUNCHQA_ALLOW_FIXTURE=1` and `DATABASE_MIGRATION_URL` points at `localhost`. The seed password is `fixture-only-password` and must not be reused outside a local database. The seeded application is badged **Demo fixture** in the UI. Org B is empty so the two organizations can be compared by signing in as each fixture user.

## Security fixture (S0/S1)

`security-policy.json` documents the allow/deny matrix. Synthetic accounts:

- `admin-a@fixture.test` — admin of tenant-a
- `member-a@fixture.test` — member of tenant-a
- `member-b@fixture.test` — member of tenant-b
- `member@fixture.test` — legacy journey member (tenant-a)

Intentional defect: while the permission leak flag is on (default), `member-a` can read `/tenants/tenant-b/records` and see `RECORD_B_BETA`. Healthy control: `member-a` is denied at `/admin`. Toggle the leak with `POST /__launchqa/deploy` `{ "permissionLeak": false }` using the fixture token.