# Turing Screen reference

## Role
USB dashboard displaying Proxmox and DNS health. The canonical source is an operational monitoring runbook, not a service reference, so this page is a catalog reference only.

## Why chosen
The source supports a physical USB screen for at-a-glance Proxmox status. No alternative evaluation is recorded.

## Placement and dependencies
The display application reads Proxmox through a read-only API role. It depends on an attached USB display, the application service, Proxmox API reachability, and DNS checks. The screen is physically coupled to its display environment.

## Integration
Custom sensors and a ProxmoxMini theme render node, guest, storage, and DNS indicators. The service is intentionally read-only toward Proxmox. It does not form part of the Proxmox control plane.

## Configuration approach
Keep the API role read-only, run the app with least privilege, and preserve the display-device mapping and theme configuration. Do not publish identifiers, paths, token data, or raw screen output.

## Reliability and recovery
Moving the application without moving the USB device breaks the display but does not endanger Proxmox. Debug the application independently, then validate device attachment and boot ordering. A blank or stale screen is not proof that the underlying platform is down.

## Lessons / related docs
- Source: canonical operational monitoring runbook (reviewed for this catalog entry).
- [Beszel](beszel.md), [Uptime Kuma](uptime-kuma.md), [Compute and storage](../architecture/compute-and-storage.md).
