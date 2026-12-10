# Critical NAS Outage: EXT4 Filesystem Recovery and NFS Service Restoration

Category: Infrastructure incident response · Storage recovery · Linux administration  
Incident date: December 9, 2026 (PST)  
Environment: Castellum cybersecurity homelab  
Severity: High operational impact (retrospective assessment)  
Disposition: NFS service restored; follow-up validation and resilience improvements remain open

> Public portfolio case study: Hostnames, addresses, filesystem identifiers, detailed export permissions, and other internal configuration details have been omitted. This was an operational storage incident, not a confirmed cybersecurity attack. The report describes the observations and actions recorded during recovery; it does not claim that the initiating cause of corruption was proven.

## Executive Summary

Following an OpenMediaVault upgrade and reboot, my primary NAS failed to mount its main EXT4 filesystem. The missing filesystem mount caused a dependency failure in the NFS server, interrupting shared storage availability to multiple homelab systems.

This was a high-pressure incident because the NAS supports an interconnected environment with media services, backups, and virtualized and containerized workloads. A storage failure could affect systems that appeared otherwise healthy. My immediate priorities were to protect the data, regain limited access for dependent systems, determine the failed layer, and restore full service without making the corruption worse.

The four-disk RAID5 array itself was assembled and reported healthy. The failure was instead associated with inconsistent EXT4 metadata. Standard filesystem repair could not proceed because quota initialization encountered a block-bitmap checksum error.

I restored temporary read-only NFS access, then repaired an isolated device-mapper snapshot using a narrowly modified e2fsck build, verified the repaired view, and only then merged the changes into the original array. Afterward, I removed unnecessary internal EXT4 quota features on the data filesystems and restored NFS read/write exports.

The strongest result was not just that the shares came back online; it was that recovery followed a data-preservation-first sequence with explicit validation before committing changes.

## Environment and Dependency Impact

| Component               | Role in the incident                                                                   |
|-------------------------|----------------------------------------------------------------------------------------|
| OpenMediaVault on Linux | NAS management, mounts, and NFS exports                                                |
| Four-disk RAID5 array   | Approximately **16.37 TiB** usable filesystem capacity                                 |
| EXT4                    | Main data filesystem containing approximately **8.4 TiB** of data                      |
| Separate SSD filesystem | Additional NFS-backed storage; it was mounted, but the shared NFS service was affected |
| NFSv4                   | Shared storage for systems across the homelab                                          |
| Dependent workloads     | Media, backup, and other remote storage consumers                                      |
| Linux storage utilities | `mdadm`, `e2fsck`, `debugfs`, device-mapper, `rsync`, and systemd diagnostics          |

The immediate service dependency mattered: one unavailable export mount prevented the NFS server from starting, impacting access to both the main array and the separate SSD export. The incident demonstrated how a storage fault can create an outage larger than the single filesystem that failed.

The exact downtime of each application was not recorded, so I have not estimated per-service outage duration.

## What Failed

The failure appeared during the boot-time filesystem check. Early diagnostics established four important facts:

1. RAID membership was intact. All four members were active; the array reported clean, and sampled disk health checks passed.
2. The main EXT4 filesystem was not mounted. Filesystem metadata and allocation accounting were inconsistent.
3. Standard repair was blocked. Boot-time fsck exited with unresolved errors, and a later manual repair ended in an operational error while initializing internal quota data.
4. NFS failed because of a missing mount dependency. Its configuration expected the unavailable main export path.

The pivotal error was:

```text
Error initializing quota context in support library:
Block bitmap checksum does not match bitmap
UNEXPECTED INCONSISTENCY; RUN fsck MANUALLY.
Dependency failed for nfs-server.service
```

Importantly, the available evidence does not prove that the OpenMediaVault upgrade caused the corruption. The upgrade and reboot exposed the problem during filesystem checking; the earlier event that made the EXT4 metadata inconsistent remains unknown.

## Incident Timeline

All times below are Pacific Standard Time on December 9, 2026.

| Time             | Action or observation                                                                                                                  | Why it mattered                                                               |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| **13:29**        | Boot-time filesystem check failed; NFS could not start.                                                                                | Established the shared-storage outage.                                        |
| **13:32–13:36**  | Checked RAID health, mounts, service dependencies, and disk status.                                                                    | Narrowed the issue to filesystem metadata rather than a failed RAID member.   |
| **Before 13:53** | Examined the filesystem read-only and successfully mounted an isolated read-only view without replaying its journal.                   | Established that directory data was accessible without modifying the origin.  |
| **13:55:44**     | Reconstructed export access and restored temporary NFS service with the main array read-only.                                          | Recovered limited access for clients while protecting the damaged filesystem. |
| **14:03–14:05**  | Built a targeted repair utility and ran repair against a writable copy-on-write snapshot, with the original array protected read-only. | Separated a risky repair operation from the original data.                    |
| **Before 14:29** | Verified the repaired snapshot with stock `e2fsck` and compared original versus repaired filesystem metadata.                          | Checked repair results before committing them.                                |
| **14:29**        | Completed snapshot merge to the original array.                                                                                        | Applied verified filesystem corrections.                                      |
| **14:30:49**     | Original filesystem passed the standard check; read/write NFS exports were restored.                                                   | Re-established full server-side storage service.                              |
| **14:38–14:42**  | Removed internal quota features from the data filesystems while unmounted; verified them clean.                                        | Addressed the quota-related obstacle encountered during recovery.             |
| **14:42:53**     | NFS started with both exports read/write and no failed systemd units.                                                                  | Confirmed final server-side service restoration for the incident session.     |

Measured restoration milestones, counted from the logged NFS dependency failure at 13:29:05:

| Milestone                                       |                       Elapsed time |
|-------------------------------------------------|-----------------------------------:|
| Temporary NFS restoration (main data read-only) |         **26 minutes, 39 seconds** |
| First full read/write NFS restoration           |   **1 hour, 1 minute, 44 seconds** |
| Final service restart after quota remediation   | **1 hour, 13 minutes, 48 seconds** |

These are milestones from incident onset, not a claim of uninterrupted downtime: service was partially restored earlier and was intentionally stopped again for controlled maintenance.

## Recovery Decisions Under Pressure

### 1. Triage the dependency chain before attempting repair

My first objective was to identify whether the fault was in the disks, RAID layer, filesystem, mount system, or NFS service itself. This prevented me from treating an NFS dependency failure as merely an NFS configuration problem.

I used RAID status, disk health, filesystem state, mount information, and systemd logs to isolate the actual failure layer. This reduced unnecessary changes to healthy components.

### 2. Restore useful access without exposing data to more damage

A read-only view of the main filesystem was accessible. Rather than immediately forcing repair on the production array, I used that access to reconstruct temporary NFS exports.

This was an explicit tradeoff: read-only access did not restore backup writes, but it gave dependent clients some access while reducing the risk of further filesystem changes. Maintaining a limited but safe service was preferable to a rushed destructive repair.

### 3. Protect the original data during filesystem repair

Ordinary e2fsck could not complete because of a quota-initialization failure. Instead of replacing the system's e2fsprogs package or running uncontrolled repairs against the original array, I:

- Preserved the failed repair output and other diagnostic evidence.
- Kept the original array unmounted and protected at block level.
- Compiled a separate upstream e2fsck build with a narrowly scoped change to bypass quota initialization when the filesystem already had its error flag set.
- Created a 256 GiB copy-on-write device-mapper snapshot on independent local storage.
- Executed the repair only against the writable snapshot.

The snapshot was a controlled repair workspace, not an independent backup. If the proposed changes had looked unsafe, the original array had not yet been overwritten by the repair.

### 4. Validate first, merge second

After the snapshot repair, the unmodified system e2fsck completed verification successfully. I also created separate read-only views of the original and repaired filesystems and performed a dry-run comparison of their contents and metadata.

The comparison examined 1,140,556 entries, including regular files, directories, links, ownership, permissions, ACLs, and extended attributes. The validated comparison reported zero created, deleted, or transferred entries.

Only after those checks did I merge the repaired snapshot into the original array. A direct stock e2fsck check of the original filesystem then passed.

Validation limit: The comparison was metadata-oriented and did not cryptographically hash every file's contents. It supports a strong recovery result, but not a claim that every byte of every file was independently verified.

### 5. Restore service, then address the recovery obstacle

Read/write NFS service came back after the repaired filesystem was merged and checked. I then performed separate offline maintenance to remove unnecessary internal EXT4 quota features from both data filesystems and verified that both remained clean.

This addressed the known repair blocker without claiming it explained the original metadata corruption. I preserved the original NFS access scope rather than expanding access during the outage.

## Outcome and Evidence

| Validation                      | Recorded result                                                                                   |
|---------------------------------|---------------------------------------------------------------------------------------------------|
| RAID condition                  | Four active members; array clean at inspection                                                    |
| Filesystem repair verification  | Stock `e2fsck` exit code **0** after repair                                                       |
| Original filesystem after merge | Direct filesystem check passed                                                                    |
| Original/repaired comparison    | **1,140,556 entries**; no reported missing or changed entries in the validated dry-run comparison |
| Main filesystem data            | Approximately **8.4 TiB** accessible during recovery                                              |
| NFS service                     | Both data exports restored read/write at the server                                               |
| Systemd                         | No failed units reported at final check                                                           |
| Network clients                 | Eight connected clients were observed at an intermediate restoration point                        |

I considered the incident operationally recovered at the end of the session, while keeping the final verification and prevention tasks open.

### Outstanding Work and Honest Limitations

At incident handover, the following had not been established:

- A controlled successful reboot and automatic NFS/mount startup after all maintenance.
- Fresh application-level read/write tests from each authorized remote client.
- A complete content-hash comparison of every file.
- The original event that caused the filesystem metadata inconsistency.
- Completion and restore testing of the planned independent backup system.

These distinctions matter: an active NFS service and a clean filesystem check demonstrate meaningful recovery, but they do not substitute for an end-to-end service test or a proven backup/restore process.

## What I Learned

Prioritization under pressure. I needed to manage the urgency of restoring a shared dependency without sacrificing data integrity. Restoring restricted access first created room to investigate methodically.

Understand the entire failure chain. The visible symptom was an NFS outage, but the actual failure was lower in the stack: EXT4 consistency checking, mount availability, and systemd service dependencies. Troubleshooting the whole path was essential.

A healthy RAID is not a healthy filesystem. RAID protects against certain disk failures; it does not eliminate metadata corruption or replace tested backups.

A successful repair must be verified independently. I avoided relying solely on the patched repair tool's success indication. A stock filesystem check and a separate metadata comparison provided more credible evidence.

Resilience is part of security engineering. Availability, recovery planning, dependency mapping, access controls, and data preservation are security-relevant operational capabilities, even when the triggering incident is not malicious.

Separate restoration from long-term corrective action. Returning service was the urgent goal. Independent backup, reboot testing, monitoring, and root-cause investigation remain necessary to reduce the risk of recurrence.

## Follow-Up Improvements

- Build an independent backup NAS and perform documented restore tests.
- Verify remote NFS reads and writes from authorized clients.
- Schedule and document a controlled reboot and post-boot service validation.
- Monitor RAID, filesystems, NFS, and backup jobs through the existing observability and alerting environment.
- Review power/UPS, storage error history, memory health, and other possible contributors to the initial corruption.
- Review NFS export privilege settings as a separate hardening task, without making unrelated changes during an active outage.

## Skills Demonstrated

- High-pressure incident triage and prioritization
- Linux systemd dependency analysis and troubleshooting
- RAID and EXT4 filesystem diagnostics
- NFS service restoration and validation
- Read-only recovery and device-mapper copy-on-write snapshots
- Controlled maintenance and change-risk management
- Data-integrity checks and evidence-based decision-making
- Root-cause analysis with explicit confidence limits
- Backup/disaster-recovery planning and technical documentation

## Related Portfolio Projects

- [Network Architecture](docs/architecture/network-design.md)
- [Proxmox VE and Centralized Infrastructure](docs/infrastructure/proxmox.md)

---

This public case study was adapted from an internal nine-page incident report prepared from terminal records and the December 9, 2026 troubleshooting session. The internal report is retained separately because it includes infrastructure-specific information unsuitable for the public portfolio.
