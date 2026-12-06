# ONLYOFFICE Docs Community

## Role
Browser-based editor for supported Seafile documents in the office pilot.

## Why chosen
The source records a familiar office-style UI, document-format coverage, and Seafile integration as the supported reasons. Collabora Online was considered but not selected for the user's interface preference.

## Placement and dependencies
Runs as part of the office stack under Komodo. Seafile remains the document authority; ONLYOFFICE supplies editing. Front-gate authentication is not complete backend protection; resource planning, backend access controls, and recovery require separate assessment.

## Integration
Seafile provides editor configuration, the browser loads ONLYOFFICE, and the editor requests and saves the document through Seafile. The source reports editing and saving working after an access-configuration correction; broader format and reopen testing remains unverified.

## Configuration approach
Keep the Seafile API hostname, integration JWT relationship, image version, and Compose ownership aligned. Store JWT values only as matching secret variables. Do not publish editor endpoints, raw configuration, or credentials.

## Reliability and recovery
Editor availability does not prove save-back. An access-configuration mismatch can open the editor but prevent saving. Capacity planning should account for upstream free-space guidance, and recovery assessment should validate document opening, editing, and save-back.

## Lessons / related docs
- [Seafile CE](seafile.md), [Nginx Proxy Manager](nginx-proxy-manager.md), [Backup and recovery](../architecture/backup-and-recovery.md).
