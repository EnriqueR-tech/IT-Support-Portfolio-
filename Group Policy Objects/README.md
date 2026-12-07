## Summary

Group Policy Objects allow tighter security controls what users should and should not do.
This goes from password complexity such as: character length, a digit, and a symbol.
To preventing USB read & Write Access on sensitive computers, for example, computers in HR departments handling sensitive employee's info to prevent *data exfiltration*
and Finally preventing Task Manager for standard users to prevent system tampering.

## The Lesson

GPO (Group Policy) saves time and the hassle of enforcing security in groups, instead individual users or computers which is a nightmare to configure, manage, and patching if there is a security hole.

I structure the Organizational Unit (**OU**) to link these security rules into groups.
The Hierarchy of *RavenIT* are:

RavenIT.com
    -Company Site
        -Company Computers
        -HR/IT/Manager/Personnel
        -Groups
    Domain Controllers