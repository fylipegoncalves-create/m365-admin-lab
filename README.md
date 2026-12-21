\# Microsoft 365 Administration Lab


Hands-on lab covering Microsoft 365, Entra ID and Intune. Synchronized with the Active Directory Lab through Microsoft Entra Connect Sync.





\## Lab Architecture



\*\*Tenant:\*\* Microsoft 365 trial with 7 accounts, security groups, role assignments and policies
\*\*On-Prem:\*\* Windows Server 2022 (AD DS, DNS, DHCP, File Services)
\*\*Endpoint:\*\* Windows 11 Enterprise, Entra Joined, Intune Managed 
\*\*Policy:\*\* Compliance, Conditional Access, MFA
\*\*Apps:\*\* 7-Zip deployed via Intune

\###Organizational Structure

\*\*Accounts:\*\* 6 Standard users, 1 Administrator
\*\*Security Groups:\*\* Dynamic: `SG-IT`, `SG-Sales`, `SG-Marketing`, `SG-Finance` | Assigned: `Intune-Test-Devices`
\*\*Roles:\*\* `Global Administrator`, `Directory Readers`
\*\*Policy Scope:\*\* Applying to all: MFA, Require Compliant Device

\###Screenshots

![Users](screenshots/users.png)
![Directory Sync](screenshots/directory-sync.png)
![VM Sync](screenshots/VM-sync.png)
![Policies](screenshots/Policies.png)
![7Zip](screenshots/7zip.png)

\---



\## Resolved Tickets





\### Ticket 1: Lost phone, locked out of MFA (TAP)

\*\*Problem:\*\* User reports they lost their phone and can no longer approve sign-in prompts. Their only registered MFA method was the Authenticator app on a phone they no longer have access to, so they cannot sign in to Microsoft 365 and cannot register a new method on their own. Password is known and correct.

\*\*Root Cause:\*\* User can’t pass MFA or register a new method.

\*\*Fix:\*\* Issued a Temporary Access Pass in the Entra Admin Center. User signed in with the TAP and registered a new authentication method.

\*\*Screenshots:\*\*

&#x20;-TAP Created: !\[TAP Created](screenshots/tap-created)

&#x20;-TAP User Side: !\[TAP User Side](screenshots/enter-tap)

&#x20;-Jira Ticket: !\[Resolved Lockout Ticket](screenshots/jira-ticket-tap.png)



\---


\### Ticket 2: User cannot reset password via SSPR

\*\*Problem:\*\* User cannot sign in. Password reset page shows “You can’t reset your own password because password writeback isn’t turned on for your organization”. Account is synced from the on-premises domain.

\*\*Root Cause:\*\* Password writeback was not enabled in Entra Connect, so password reset in the cloud couldn’t be written back to the on-premises directory.

\*\*Fix:\*\* Confirmed the account is a synced on-premises user, so its password is managed in Active Directory. Reset the password in Active Directory Users and Computers, waited for password hash sync to run, and confirmed user could sign in to Microsoft 365 with the new password.

\*\*Screenshots:\*\*

&#x20;-User can't SSPR: !\[User can't SSPR](screenshots/cant-reset)

&#x20;-Turned on SSPR !\[Turned on SSPR](screenshots/sspr-okay)

&#x20;-Jira Ticket: !\[Resolved Lockout Ticket](screenshots/jira-ticket-sspr)





