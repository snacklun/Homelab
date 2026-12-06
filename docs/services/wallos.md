# Wallos

## Role
Private subscription and recurring-expense tracker with SQLite state and uploaded logos.

## Why chosen
The documented reasons are local control of finance-adjacent subscription data, lightweight SQLite state, and Komodo GitOps deployment. No broader alternative evaluation was recorded.

## Placement and dependencies
Runs as a Komodo-managed application stack. Front-gate authentication and backend network protection are separate controls; this doc does not establish that all access paths are protected. Implementation hardening status is private.

## Integration
The browser reaches an access-layer path according to policy, and Wallos then applies its own application login. The app reads its SQLite database and logo data from durable persistent storage.

## Configuration approach
Keep database and logo state outside replaceable containers and manage the stack through GitOps. Do not publish login data, restore tokens, addresses, or private filesystem paths.

## Reliability and recovery
Do not access the application before database bootstrap completes. An existing SQLite file may still lack required tables. Preserve malformed state for diagnosis and validate schema/migrations before declaring recovery. Restore tests are distinct from a listed backup.

## Lessons / related docs
- Documented/user-reported: a recovery test was recorded; this is not a current blanket recovery claim.
- [Authelia](authelia.md), [Komodo](komodo.md), [Backup and recovery](../architecture/backup-and-recovery.md).
