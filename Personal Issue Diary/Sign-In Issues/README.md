# Troubleshooting: Standard Users blocked from Workstations (RavenIT Homelab)
## Summary
Standard users in groups: HR, IT, Manager, and Personnel. Cannot log-in to DESKTOP-1 or DESKTOP-2 with an error message: "The sign-in method you are trying to use isn't allowed.
The Administrator accounts still worked remotely for Desktop 1 and 2.
The Root cause was a **Default Domain Controllers** Policy linked to Company Site OU. Removing this link fixed the issue on both desktop.s

<picture>
    <img src="images/Failure1.PNG">
</picture>

## Diagnosis
1. Check Event Viewer: I connect Desktop-1 in Event Viewer to find clues on why standard users cant log in.
I review Event ID 4625, login denied, in the secuirty log. 
<picture>
    <img src="images/Failure2.PNG">
</picture>

2. Checked **Local Security Policy** on *Remote Assitance* to find out the cause and why standard users cannot log in.
I discovered only Administrators and Domain Controllers can log in, but not *Domain users* 
<picture>
    <img src="images/Failure2.PNG">
</picture>


## What Causes this error
* I might've accidentally linked the GPO on *Company Site*, while I toyed around
Group Policy Sub-OU's.
* Made the first change by instinct- I broke every standard diagnosising knowledge by fixing first before confirming the cause.

## The fix
* Unlinked the **Default Domain Controller** Policy from Company Site OU. Other GPO's were kept.
Users can now log in their workstations




<picture>
    <img src="images/Preview.jpg">
</picture>
