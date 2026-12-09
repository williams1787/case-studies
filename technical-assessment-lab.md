# A hands-on technical assessment for hiring IT engineers

**At a glance:** to replace an engineer, I built a one-hour technical test: written questions plus
real tasks in an isolated virtual lab that candidates reach from a browser. A script marks most
of it, so every candidate is marked the same way and weak applicants are filtered out before
interview. It was built on hardware we already had, at no cost.

## Problem

- CVs and interviews didn't show whether someone could actually fix a problem, or how they would
  escalate one.
- Candidates must never come near the real network or real user data.
- It had to be quick to run on the day: send an email, the candidate signs in, and that's it.

## Approach

**The lab**
- A spare Hyper-V host on its own internet-only network, cut off from everything else.
- A small Windows domain (domain controller and client PCs) built from Microsoft
  evaluation media, with an open-source firewall in front of it.
- Candidates reach the desktops through a browser-based remote desktop gateway behind an
  identity-aware proxy: no VPN, nothing to install.

**The test**
- Two papers, for first-line and second-line roles: questions on the page, then tickets to fix in
  the lab (accounts, permissions, group policy, DHCP and DNS, a firewall fault).
- Cloud skills (Entra ID, Intune) are tested with evidence-based questions instead of a live tenant,
  so no candidate ever touches a real tenant.
- Names, addresses and group names change for each candidate, so answers can't be shared.

**Marking and reset**
- PowerShell checks the state of the lab and marks the hands-on tasks; a short checklist covers
  what a script can't judge, such as how the candidate escalated.
- Every candidate starts from the same clean checkpoint, with user profiles built in advance so the
  first sign-in is fast.
- Candidates are referred to by code, never name, and their data is deleted after six months.

## Result

- A full practice run scored 45 out of 45, with the script's marks, timeline and logs matching what
  was actually done, so the marking is proven end to end.
- Every candidate gets the same test and the same marking.
- No new spend: existing hardware, evaluation licences and open-source tools.

## What I learned

- Test escalation, not just fixes: knowing when to stop and ask is part of the job.
- Make the candidate's first five minutes smooth. Slow sign-ins and cluttered desktops cost them
  time and tell you nothing.
- Practise the whole run yourself before a real candidate sees it.

**Skills:** Hyper-V, Active Directory, Group Policy, DHCP/DNS, firewalls, PowerShell automation,
remote desktop gateways, Zero Trust access, assessment design.
