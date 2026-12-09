# Hyper-V Replica stopped: an expired certificate, and a riskier problem underneath

**At a glance:** replication between two Hyper-V hosts stopped when the certificate it used
expired. I restored it, then found that the domain controllers were being replicated too, which
risks corrupting Active Directory if a replica is ever brought up. Replication is healthy again,
and I've set out a safer way to protect the DCs.

## Problem

- The two Hyper-V hosts used **Hyper-V Replica with certificate-based (HTTPS) authentication**, so
  the disaster-recovery copies of the virtual machines depended on one certificate on each host.
- The certificate expired and replication stopped for every replicated VM.
- So the DR copies were going stale, and the site's recovery plan relied on them.

## Approach

1. **Diagnosis.** `Get-VMReplication` / `Measure-VMReplication` showed replication in a critical
   state on every VM, and the Hyper-V VMMS event log showed authentication failures. The host
   certificate had expired.
2. **New certificates.** Issued certificates with the right properties for Hyper-V Replica:
   Server *and* Client Authentication purposes, the host's fully qualified name as the subject
   and in the SAN, trusted by both hosts.
3. **Pointed Hyper-V at them.** Updated the replica server settings and each VM's replication
   to the new thumbprint (`Set-VMReplicationServer`, `Set-VMReplication -CertificateThumbprint`),
   then resumed replication and let it resynchronise.
4. **Reviewed what was being replicated.** Domain controllers were among the replicated VMs.
   Bringing up an older copy of a DC can cause *USN rollback*: the DC stops replicating correctly
   and AD becomes inconsistent. AD already replicates itself between DCs, so the right DR plan for
   a DC is another live DC, not a VM replica. I've recommended taking the DCs out of Hyper-V Replica
   and covering AD recovery with its own plan.
5. **Monitoring.** Replication health on every VM is now part of the regular server health
   checks. An alert before any replication certificate expires is planned.

## Result

- Replication healthy again on all nine replicated VMs. It also resynchronised by itself after
  later power cuts.
- The USN rollback risk is on record, with a clear recommendation for the DCs.
- A replication failure is now picked up by routine checks instead of going unnoticed.
- The fix fed into a wider review of server backup and DR, including plans for a regular test
  failover.

## What I learned

- **Anything with a certificate needs an expiry alert.** That's cheap to set up and prevents a
  whole class of outages.
- Fixing the visible fault is half the job: the review afterwards found the bigger risk.
- Know what *not* to protect a certain way. Hyper-V Replica is great for application servers;
  domain controllers need a different approach.
- DR you haven't tested is a hope, not a plan. Schedule test failovers.

**Skills:** Hyper-V, Hyper-V Replica, PKI and certificates, Active Directory (USN rollback, DC
recovery), PowerShell, disaster recovery, monitoring.
