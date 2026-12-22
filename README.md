# Security-and-Governance
Demonstrates practical IAM security and governance using Microsoft AD DS, applying Least Privilege, RBAC, Separation of Duties, and Privileged Account Protection to secure identities, control access, and protect organizational resources.
<br><br />

# Program Walk-Through:

<p align="center">
Protecting Administrator Account: <br/>
 
Security objective: Protect privileged identities that can make changes to domain users, groups, policies, and infrastructure.
<br><br />

Risk: If an administrator account is compromised, an attacker could gain unauthorized control over domain resources.
<br><br />
Business impact: Reduces privileged identity compromise and limits unauthorized administrative changes.
<br><br />
Admin Account and Properties
<img src="https://i.imgur.com/n8SyXV2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Verification of Admin Membership of Domain Admin
<img src="https://i.imgur.com/sfQ8TtY.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

<p align="center">
Secure Standard Employee Accounts: <br/>
 
Security objective: Protect employee identities and prevent unnecessary privileges.
<br><br />
Risk: Ordinary users may gain unauthorized access to sensitive resources or administrative functions.
<br><br />
Business impact: Protects organizational information and prevents ordinary employees from receiving excessive privileges.
<br><br />
Standard Employee Account
<img src="https://i.imgur.com/PbqNTG1.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Access to an Authorized Departmental resource validated
<img src="https://i.imgur.com/dUoAcbW.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Validating that an attempt to perform an Administrative Task by a Standard User Failed
<img src="https://i.imgur.com/KDUOxoV.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<p align="center">
Group Managed Service Account (gMSA): <br/>
 
Security Objective: Implement secure service identity management through automated password rotation, restricted credential retrieval, and least-privilege access.
<br><br />
Risk: Weak password management, unauthorized credential access, excessive privileges, and service authentication failures.
<br><br />
Business Impact: Reduces credential compromise risks, minimizes administrative workload, improves service reliability, and strengthens organizational IAM security governance.
<br><br />
Group Managed Service Account OU (gMSA) created
<img src="https://i.imgur.com/kk5ZbGY.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Creating a security group for authorized computers and adding the application server to the group. The security group determines which computers are allowed to retrieve the gMSA password
<img src="https://i.imgur.com/mKCqpYL.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Creating the kdsRoot Account
<img src="https://i.imgur.com/Us6YcGp.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Creating the gMSA Account
<img src="https://i.imgur.com/gXLEjcN.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Command used to install the gMSA
<img src="https://i.imgur.com/NX5TV31.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Account Tested and Result
<img src="https://i.imgur.com/YJqbqOl.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Configuring IIS Application Pool
<img src="https://i.imgur.com/hPLbThm.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Assigning the gMSA (FALEYIAMtestgmsa$) to the Application Pool
<img src="https://i.imgur.com/HgqCK7F.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

<p align="center">
Configuring password policy: <br/>

Security objective: Protect domain identities against password guessing and credential compromise.
<br />
<br />
Risk: Weak or reused passwords can enable unauthorized access.
<br />
<br />
Business impact: Improves resistance to password-based attacks and promotes consistent identity security.
<br />
<br />
Configuring a suitable password policy. A reasonable lab baseline. 
<img src="https://i.imgur.com/A5QlyUw.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Validation of The Password Policy 
<img src="https://i.imgur.com/NNZlwdg.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Test password changes with a controlled account. Testing for password length requirement.
<img src="https://i.imgur.com/hHv6xfu.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


<p align="center">
Configure Account Lockout Policy: <br/>
 
Security objective: Reduce repeated password-guessing attempts against domain accounts.
<br />
<br />
Risk: Attackers may repeatedly attempt to authenticate using guessed passwords.
<br />
<br />
Business impact: Reduces automated password-guessing attempts and improves protection of employee identities.
<br />
<br />
Account lockout configuration. 
<img src="https://i.imgur.com/3tEpaCx.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Inspecting the resultant policy 
<img src="https://i.imgur.com/Z0f42Qe.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Verification of account lockout.
<img src="https://i.imgur.com/hHv6xfu.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
The account becomes available again after the authorized administrative unlock.
<img src="https://i.imgur.com/nizhF8e.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<p align="center">
Configure Workstation Security: <br/>
<br><br />
 
Security objective: Protect organizational workstations from unauthorized use.
<br><br />
Risk: Unsecured workstations may expose business information and provide attackers with opportunities to compromise domain identities.
<br><br />
Business impact: Improves endpoint protection and reduces unauthorized workstation access.
<br><br />
Configure screen lock and inactivity timeout. Automatically lock inactive workstations to prevent unauthorized access
<img src="https://i.imgur.com/bZIqQGe.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Configure Windows Defender Firewall
<img src="https://i.imgur.com/j4TbdmA.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Verification of the configuration of Windows Defender Firewall on windows pc
<img src="https://i.imgur.com/XDLimwu.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


<p align="center">
Kerberos configuration: <br/>
 
Security objective: Demonstrates that the Domain Controller provides Kerberos authentication services.

<br />
<br />

KDC service running. 

<img src="https://i.imgur.com/xHsY4E2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
DNS Kerberos SRV records
<br />
<br />
Security objective: Demonstrates that domain clients can discover Kerberos services through DNS.
<img src="https://i.imgur.com/6OyixJL.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos Group Policy
<br />
<br />
Security objective: Demonstrates centralized authentication policy management.
<img src="https://i.imgur.com/N2y6i84.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos encryption configuration
<br />
<br />
Security objective: Demonstrates awareness of cryptographic protection for Kerberos tickets.
<img src="https://i.imgur.com/YiOfVTD.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Service Principal Names (SPNs)
<br />
<br />
Security objective: Demonstrates service identity registration for Kerberos authentication.
<img src="https://i.imgur.com/P0L9TPl.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos Ticket Granting Ticket (TGT)
<br />
<br />
Security objective: Demonstrates service-level Kerberos authentication
<img src="https://i.imgur.com/Bq8eAQO.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos authentication events
<br />
<br />
Security objective: Demonstrates authentication monitoring and auditing.
<img src="https://i.imgur.com/BKsOVMP.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
