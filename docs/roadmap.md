# Documentation Roadmap

This roadmap describes publication and learning-documentation work. It does not promise infrastructure changes or certify live state.

## Available now

- [Architecture overview](architecture/overview.md): sanitized logical hosting, DNS, access, GitOps, observability, recovery, and evidence boundaries.
- [Journey](journey/README.md): curated historical stories about DNS, stateful GitOps, and recovery.
- [Documentation map](README.md): public areas and ownership.

Architecture details are available for [compute and storage](architecture/compute-and-storage.md), [networking and DNS](architecture/networking-and-dns.md), [access and security](architecture/access-and-security.md), [backup and recovery](architecture/backup-and-recovery.md), and [automation and GitOps](architecture/automation-and-gitops.md).

## Later: beginner guides

Beginner-friendly guides are future work. They should be tested, ordered procedures with prerequisites, checkpoints, failure recovery, and links back to architecture references. Until then, this repository is editorial documentation.

## Learning environment

The documented Debian learning VMs have user-supplied evidence for direct workstation SSH and initial Ansible connectivity, but their baseline remains incomplete. They share one physical host and are not a highly available cluster.

Docker and k3s are **planned learning work; installation is not verified**. This preserves the evidence boundary rather than claiming software is absent or operational.

## Boundaries

Future pages preserve historical dates and qualifiers and omit real addresses, domains, hostnames, hardware and guest identifiers, private paths, secrets, fingerprints, and raw logs. Documentation progress is not a promise to alter infrastructure.
