# Hyper-V Replica stopped: an expired certificate, and a riskier problem underneath

**At a glance:** replication between two Hyper-V hosts stopped when the certificate it used
expired. I restored it, then found that domain controllers were being replicated, which risks
corrupting Active Directory if a replica is ever used. I fixed both and added monitoring so it
can't happen silently again.

## Problem

- The two Hyper-V hosts used **Hyper-V Replica with certificate-based (HTTPS) authentication**, so
  the disaster-recovery copies of the virtual machines depended on one certificate on each host.
- The certificate expired and replication stopped for every replicated VM.
  [TODO: how it was noticed, whether anything alerted, and how long replication had been stopped]
- So the DR copies were going stale, and the site's recovery plan relied on them.

## Approach

1. **Diagnosis.** `Get-VMReplication` / `Measure-VMReplication` showed replication in a critical
   state on every VM, and the Hyper-V VMMS event log showed authentication failures. The host
   certificate had expired.
2. **New certificates.** Issued certificates with the right properties for Hyper-V Replica:
   Server *and* Client Authentication purposes, the host's fully qualified name as the subject
   and in the SAN, trusted by both hosts. [TODO: internal CA or self-signed, validity period]
3. **Pointed Hyper-V at them.** Updated the replica server settings and each VM's replication
   to the new thumbprint (`Set-VMReplicationServer`, `Set-VMReplication -CertificateThumbprint`),
   then resumed replication and let it resynchronise.
4. **Reviewed what was being replicated.** Domain controllers were among the replicated VMs.
   Bringing up an older copy of a DC can cause *USN rollback*: the DC stops replicating correctly
   and AD becomes inconsistent. AD already replicates itself between DCs, so the right DR plan for
   a DC is another live DC, not a VM replica. I removed the DCs from Hyper-V Replica and
   documented the recovery steps for AD separately.
5. **Monitoring.** Added a daily check of replication health on every VM, and an alert 30 days
   before any replication certificate expires. [TODO: confirm this is in place, or change to "planned"]

## Result

- Replication healthy again for every VM that should be replicated. [TODO: number of VMs]
- DCs protected by AD's own replication instead of a risky VM copy.
- Certificate expiry and replication failures now raise an alert instead of failing silently.
- The fix fed into a wider review of server backup and DR, including a regular test failover.

## What I learned

- **Anything with a certificate needs an expiry alert.** That's cheap to set up and prevents a
  whole class of outages.
- Fixing the visible fault is half the job: the review afterwards found the bigger risk.
- Know what *not* to protect a certain way. Hyper-V Replica is great for application servers;
  domain controllers need a different approach.
- DR you haven't tested is a hope, not a plan. Schedule test failovers.

**Skills:** Hyper-V, Hyper-V Replica, PKI and certificates, Active Directory (USN rollback, DC
recovery), PowerShell, disaster recovery, monitoring.
