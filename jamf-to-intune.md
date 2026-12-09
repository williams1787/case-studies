# Moving Apple devices from Jamf to Intune

**At a glance:** at a UK secondary school I'm moving the Apple estate from Jamf Pro to Microsoft
Intune. The pupil iPads and the new Mac minis are done, with single sign-on on the Macs. Staff
iPads are next, and the old iMacs are being replaced instead of migrated. Once Jamf is retired the
school saves about **£3,700 a year** on licences and manages every device from one console.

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
2. **Apple Business Manager.** Created the Intune MDM server in ABM, then reassigned devices in
   batches, so each device enrolled into Intune automatically (Automated Device Enrolment) when
   it was reset.
3. **Rebuilt the setup in Intune.** Supervised iPad enrolment profiles, Wi-Fi, restrictions,
   home-screen layouts, and apps through Apps and Books (VPP) licences assigned in Intune.
4. **Macs with Platform SSO.** Enrolled the new Mac minis with Entra ID Platform SSO, so users sign
   in to the Mac with their Microsoft 365 account and get single sign-on to Microsoft apps and the
   browser. The old iMacs are near the end of their life, so they are being replaced, not migrated.
5. **Scheduled around the school day.** iPads were wiped and re-enrolled in batches, so no class
   was without devices.
6. **Compliance.** Compliance policies (OS version, passcode, not jailbroken) report each device's
   state to Entra ID, ready for Conditional Access.

## Result

- Pupil iPads and the new Mac minis managed in Intune, with hundreds of iPads reporting as
  compliant.
- One place to manage, report and troubleshoot those devices.
- Apple devices report compliance to Entra ID, ready for Conditional Access and Cyber Essentials
  evidence.
- **Next:** move the staff iPads, then retire Jamf and its licence (about £3,700 a year).

## What I learned

- Map every Jamf profile before moving anything. The "small" ones (Wi-Fi certificates,
  home-screen layouts) are what users notice first.
- ABM reassignment plus a reset is the clean route. Trying to move a device without wiping it
  causes more trouble than it saves.
- Platform SSO is worth doing at the same time: users get something better, which makes the
  change easier to accept.
- Don't migrate hardware that's about to be replaced. Spend the effort on the devices that will
  still be here next year.
- Keep a short rollback window: don't cancel the old licence until the last batch has been in
  daily use for a while.

**Skills:** Microsoft Intune, Apple Business Manager, Automated Device Enrolment, Entra ID Platform
SSO, Conditional Access, compliance policies, project planning.
