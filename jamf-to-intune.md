# Moving 470 Apple devices from Jamf to Intune

**At a glance:** about 450 iPads and 20 Macs moved from Jamf Pro to Microsoft Intune at a UK
secondary school. That's one management console instead of two, single sign-on on the Macs,
and about **£3,700 a year saved** on licences.

## Problem

- Windows devices were already in Intune, but Apple devices were in Jamf. Two consoles, two sets of
  policies, and two places to check when something went wrong.
- Jamf was a separate yearly licence cost for features Intune (already paid for in Microsoft 365)
  could cover.
- Conditional Access couldn't see whether an iPad or Mac was compliant, because Jamf held that
  information.
- Mac users had separate local accounts that didn't match their Microsoft 365 identity.

## Approach

1. **Inventory and mapping.** Exported every Jamf configuration profile, app and restriction, and
   decided for each one: rebuild in Intune, replace with a built-in Intune setting, or drop.
   [TODO: number of profiles / apps]
2. **Apple Business Manager.** Created the Intune MDM server in ABM, then reassigned devices in
   batches, so each device enrolled into Intune automatically (Automated Device Enrolment) when
   it was reset.
3. **Rebuilt the setup in Intune.** Supervised iPad enrolment profiles, Wi-Fi, restrictions,
   home-screen layouts, and apps through Apps and Books (VPP) licences assigned in Intune.
4. **Macs with Platform SSO.** Enrolled the Macs with Entra ID Platform SSO, so staff sign in to the
   Mac with their Microsoft 365 account and get single sign-on to Microsoft apps and the browser.
5. **Scheduled around the school day.** iPads were wiped and re-enrolled in batches
   [TODO: confirm batching (by year group?) and timeline], so no class was without devices.
6. **Compliance and Conditional Access.** Compliance policies (OS version, passcode, not
   jailbroken) feed Conditional Access, so a non-compliant device can't reach school data.

## Result

- 450 iPads and 20 Macs managed in Intune; Jamf retired.
- About **£3,700 a year** saved on licences.
- One place to manage, report and troubleshoot every device.
- Apple devices now report compliance to Entra ID, ready for Conditional Access and Cyber
  Essentials evidence.
- [TODO: any outstanding devices, help desk impact, time saved]

## What I learned

- Map every Jamf profile before moving anything. The "small" ones (Wi-Fi certificates,
  home-screen layouts) are what users notice first.
- ABM reassignment plus a reset is the clean route. Trying to move a device without wiping it
  causes more trouble than it saves.
- Platform SSO is worth doing at the same time: users get something better, which makes the
  change easier to accept.
- Keep a short rollback window: don't cancel the old licence until the last batch has been in
  daily use for a while.

**Skills:** Microsoft Intune, Apple Business Manager, Automated Device Enrolment, Entra ID Platform
SSO, Conditional Access, compliance policies, project planning.
