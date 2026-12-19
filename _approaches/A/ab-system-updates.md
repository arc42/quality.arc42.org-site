---
layout: approach
title: "A/B System Updates"
tags: [operable, reliable]
aka: [Dual-Bank Update, Seamless Update, Trial Boot]
supported_qualities: [updateability, recoverability, atomicity, availability]
supported_qualities_notes:
  updateability: "Installation runs in the background while the device keeps working; activating the new version takes one restart."
  recoverability: "A version that crashes, hangs, or fails its health check gives way to the last confirmed one, without network access or a site visit."
  atomicity: "A power cut at any point leaves a complete old or a complete new image to boot; data outside the slots has no such guarantee."
  availability: "The outage shrinks to one restart, or to a bounded series of restarts when the new version fails."
tradeoffs: [resource-utilization, security, code-complexity]
tradeoff_notes:
  resource-utilization: "A second full slot doubles the flash reserved for the system on every unit produced. On cost-sensitive hardware it displaces application data or forces a larger chip, and the partition layout is hard to change once devices are in the field."
  security: "While the fallback slot stays bootable, an attacker who forces a revert brings back the old vulnerabilities. Advancing the anti-rollback counter locks the old version out, but also ends the automatic fallback until the next update. Every security release has to weigh one against the other."
  code-complexity: "Both slots share one data partition, so each release must leave data its predecessor can still read, and format changes stretch across two releases. The alternative, a data snapshot restored on revert, discards everything written during the trial."
intent: "Keep a complete, bootable system on the device throughout an update, and return to the previous version automatically when the new one fails."
mechanism: "Write the signed image to the inactive slot, verify it, and start it on trial. The new system must pass a health check and confirm itself. Otherwise a reset, forced by a hardware watchdog if it hangs, returns control to the bootloader, which reverts after a limited number of attempts."
applicability: "Use for devices that are costly to reach, such as vehicles, industrial gateways, and medical equipment. Skip when flash cannot hold two images, when the bootloader cannot be adapted, or when instances are disposable and simply replaced."
related: [dead-mans-switch, watchdog-supervision, blue-green-deployment]
related_notes:
  dead-mans-switch: "Both revert a change that nobody confirms in time: a dead man's switch asks the accountable person, a trial boot asks the updated system itself."
  watchdog-supervision: "The watchdog turns a hang into a reset; A/B slots turn repeated failed starts into a return to the previous version."
  blue-green-deployment: "Both prepare the new version beside the old: blue-green switches traffic between two running environments, A/B slots switch which image one device boots."
related_requirements: [fleet-ota-updates-with-safe-rollback, fast-rollout-of-changes]
related_requirements_notes:
  fleet-ota-updates-with-safe-rollback: "The previous version restarts from local flash; attempt limit and watchdog timeout must fit the two-minute rollback budget."
  fast-rollout-of-changes: "A device that rejects a faulty security update keeps running, so operators can send a corrected one within the four-week window."
permalink: /approaches/ab-system-updates
---

A/B updates keep two bootable system slots on a device. One runs while the other receives the new version and then starts on trial. The old version stays bootable until the new one confirms itself; a bad update costs restarts, not a technician's visit. The letters name device slots, not variants for users as in [A/B Testing](/approaches/ab-testing).

Only the image switch is atomic. User data, configuration, and peripheral firmware lie outside the slots and need their own way back.

![Four states of a device with slots A and B above shared data. Install: version 1 runs in slot A while the updater writes version 2 to slot B. Trial boot: the bootloader counts the attempt, arms the watchdog, and starts slot B; a crash, hang, or missed deadline leads to a reset and the next attempt. Confirmed: slot B is active. Reverted: no attempts are left, so the bootloader starts slot A again, while shared data is not reverted.](/assets/img/approaches/ab-system-updates.svg)

## How It Works

1. The running system writes the image to the inactive slot and verifies its signature.
2. One power-fail-safe write selects that slot for a limited number of attempts. The device restarts at a safe moment.
3. The bootloader verifies the image, counts down one attempt, and arms the hardware watchdog before starting the new system, because a hung system never returns control.
4. The new system checks application, peripherals, and network link within a short deadline, and server contact within a longer one that outlasts backend outages. It confirms or resets.
5. Without confirmation, the bootloader retries until no attempts remain, then starts the old slot.
6. Destructive data migrations and the anti-rollback counter wait for confirmation.

## Failure Modes

- The health check only proves that the kernel boots; a version that cannot update gets confirmed.
- The health check depends on the backend or times out on a slow first boot; healthy devices revert.
- The trial has no deadline; weeks later a power cut restores the old version.
- The trial system migrates shared data; the old version cannot read it.
- The anti-rollback counter advances before confirmation; if the new version fails, the device boots neither.
- A fault appears days after confirmation; no automatic revert follows.
- An update overwrites the only bootloader; a power cut makes both slots unbootable.

## Verification

- After power cuts at 1,000 random points during updates, the device boots a complete image.
- After a seeded panic, hang, application crash, or dead network link, the old version runs within 2 minutes and reads all data.
- A backend outage shorter than the server-contact deadline reverts zero healthy devices; a version that never reaches the server reverts at that deadline.
- An old signed image boots as fallback before confirmation and is rejected after the counter advances.
- A [canary](/approaches/canary-deployment) wave stops when its revert rate exceeds e.g. 1%.

## Variants and Related Tactics

- If code runs only from a fixed address, the bootloader swaps the images, which prolongs the restart.
- One slot plus a rescue image saves flash, but installation interrupts service and no previous version remains.
- Snapshots save flash by sharing unchanged blocks; damage there hits both versions, and merging the snapshot removes the way back.

## Example

A gateway updates from version 1 in slot A to version 2 in slot B, with two attempts and a 40-second watchdog. Version 2 hangs while loading a driver.

| Time | Actor | Action |
|-----:|-------|--------|
| 0 s | Bootloader | Counts attempts down from 2 to 1, arms the watchdog, starts slot B |
| 40 s | Watchdog | Resets the hung device |
| 45 s | Bootloader | Counts down from 1 to 0, arms the watchdog, starts slot B again |
| 85 s | Watchdog | Resets the hung device |
| 90 s | Bootloader | Finds no attempts left, starts slot A, records the reason |
| 110 s | Version 1 | Runs again, reports the revert, declines version 2 from now on |

A third attempt would add 45 seconds and break the two-minute limit of the [fleet update requirement](/requirements/fleet-ota-updates-with-safe-rollback). A version that passes the local checks but never reaches the server misses that limit as well: it reverts only when the longer server-contact deadline expires.

## References

- [RFC 9019: A Firmware Update Architecture for Internet of Things](https://www.rfc-editor.org/rfc/rfc9019) — B. Moran, H. Tschofenig, D. Brown, M. Meriac (2021) — recovery strategies and the bootloader's role, sections 4 and 4.1
- [NIST SP 800-193: Platform Firmware Resiliency Guidelines](https://csrc.nist.gov/pubs/sp/800/193/final) — Andrew Regenscheid (2018) — rollback as recovery and as attack path, section 4.2.1.3
- [EMB3D MID-030: Firmware Rollback Protections](https://emb3d.mitre.org/mitigations/MID-030.html) — MITRE — when to advance the anti-rollback version
