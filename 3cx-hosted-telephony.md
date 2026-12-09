# Replacing an unreliable phone system with hosted 3CX

**At a glance:** about 65 handsets moved from an unreliable on-site phone system to 3CX hosted
in the cloud. Calls became reliable, the old PBX hardware was retired, and the firewall no longer
needed inbound rules for voice, which closed a toll-fraud risk.

## Problem

- The on-site phone system was unreliable.
- It needed on-site hardware with no clear support route.
- Inbound firewall rules let SIP traffic reach the phone system from the internet, a well-known
  target for toll fraud (criminals routing expensive calls through a hacked PBX).

## Approach

1. **Hosted, not on-site.** Chose 3CX hosted with a cloud provider: no PBX to patch or replace on
   site, and the phones connect *outbound* to it, so no inbound firewall rules are needed.
2. **SIP trunk and numbers.** Arranged the SIP trunk with a UK provider and kept the existing
   numbers, so callers saw no change.
3. **Network.** Put the handsets on their own voice VLAN, separate from staff and student
   traffic, with phones told their VLAN automatically (LLDP-MED).
4. **Handsets.** About 65 desk phones provisioned automatically from 3CX, plus the softphone app
   for staff who need it.
5. **Call flows.** Rebuilt reception queues, ring groups, out-of-hours messages and holiday
   schedules with the office team, and tested them before cutover.
6. **Firewall clean-up.** After cutover, reviewed the firewall and removed the old inbound
   phone-system rules.

## Result

- About 65 handsets on hosted 3CX; old system and hardware retired.
- Every 3CX user account signs in with two-factor authentication.
- No inbound firewall exposure for voice; toll-fraud risk from the old rules removed.
- Call flows are easy to change from the 3CX console, without a support call.

## What I learned

- Hosted telephony is mostly a *network* project. Voice VLAN, QoS and outbound-only firewall rules
  decide whether calls sound good.
- Get the people who answer the phones to design the call flows. They know the edge cases.
- After any migration, go back and remove what the old system needed. Leftover firewall rules are
  how old risks survive a new system.

**Skills:** VoIP / SIP, 3CX, number porting, VLANs and QoS, firewall rule review, supplier
management, user training.
