# Microsoft 365 & Azure Help Desk Administration Lab

## Project Overview

This project demonstrates hands-on experience administering a simulated corporate Microsoft 365 environment for NovaTech Solutions.

I configured Microsoft Entra ID, Exchange Online, Microsoft Intune, and Microsoft 365 administrative services to practice common Tier 1 and Tier 2 IT support responsibilities.

The lab includes user provisioning, license management, security groups, MFA policy configuration, shared mailbox administration, device enrollment, compliance troubleshooting, password resets, employee onboarding/offboarding, and Teams, SharePoint, and OneDrive administration.

**Environment:** Microsoft 365 Business Premium Trial  
**Organization:** NovaTech Solutions  
**Tenant:** `novatechhelpdesk.onmicrosoft.com`  
**Device:** Windows 11 Pro on Oracle VirtualBox

**Section 10 environment:** Microsoft 365 Business Premium Trial  
**Organization:** Northstar Information Systems  
**Tenant:** `northstarnis26.onmicrosoft.com`

## Technologies Used

- Microsoft 365 Admin Center
- Microsoft Entra ID (Azure Active Directory)
- Microsoft Exchange Online
- Microsoft Intune
- Microsoft Defender Antivirus
- Microsoft Teams Admin Center
- SharePoint Online Admin Center
- OneDrive for Business
- Conditional Access
- Microsoft Authenticator
- Windows 11 Pro
- Oracle VirtualBox

## 1. Microsoft 365 Tenant and User Administration

Configured a Microsoft 365 Business Premium tenant and provisioned eight fictional employee accounts across IT, Human Resources, Finance, and Sales.

Assigned Microsoft 365 licenses and maintained standard user permissions.

### Microsoft 365 Admin Dashboard

![Microsoft 365 Admin Center](screenshots/01-Microsoft-365-Admin-Dashboard.png)

### User Creation

![User Creation](screenshots/02-Microsoft-365-User-Creation.png)

### Active Users

![Active Users](screenshots/03-Microsoft-365-Active-Users.png)

### Department Employees

![Employee Accounts](screenshots/04-Microsoft-365-Employee-Accounts.png)

## 2. Microsoft Entra ID — Identity and Access Management

Created departmental security groups and configured assigned membership to organize user access.

**Security Groups:**
- SG-IT-Staff
- SG-HR-Staff
- SG-Finance-Staff
- SG-Sales-Staff

### Microsoft Entra Dashboard

![Microsoft Entra Dashboard](screenshots/05-Microsoft-Entra-Dashboard.png)

### Security Groups

![Security Groups](screenshots/06-Entra-Security-Groups.png)

### Group Membership

![Group Membership](screenshots/07-Entra-Group-Membership.png)

## 3. Multi-Factor Authentication and Conditional Access

Configured Microsoft Authenticator as an authentication method for IT employees.

Created a Conditional Access policy targeting the IT security group.

**Policy Configuration:**
- Policy: `CA-Require-MFA-IT-Users`
- Target: SG-IT-Staff
- Resources: All resources
- Grant control: Require multifactor authentication
- Policy state: Report-only

The policy was evaluated in Report-only mode without enforcing MFA through that policy.

### Authentication Methods

![MFA Authentication Methods](screenshots/08-MFA-Authentication-Methods.png)

### Conditional Access Policy

![Conditional Access Policy](screenshots/09-Conditional-Access-Policy.png)

### Conditional Access Configuration

![Conditional Access Configuration](screenshots/10-Conditional-Access-Configuration.png)

## 4. Exchange Online Administration

Created an IT Support shared mailbox and configured delegated access for department employees.

**Shared Mailbox:** `support@novatechhelpdesk.onmicrosoft.com`

Configured:
- Full Access permissions
- Send As permissions
- Departmental email distribution list
- Internal distribution group membership

### Shared Mailbox

![Shared Mailbox](screenshots/11-Exchange-Shared-Mailbox.png)

### Full Access Permissions

![Full Access](screenshots/12-Shared-Mailbox-Full-Access.png)

### Send As Permissions

![Send As](screenshots/13-Shared-Mailbox-Send-As.png)

### Distribution List

![Distribution List](screenshots/14-Exchange-Distribution-List.png)

### Distribution List Members

![Distribution List Members](screenshots/15-Distribution-List-Members.png)

### Email Delivery Testing

![Distribution List Test](screenshots/16-Distribution-List-Email-Test.png)

## 5. Microsoft Intune Device Management

Configured automatic MDM enrollment for an assigned Microsoft Entra security group.

Created a Windows 11 Pro virtual machine and joined it to Microsoft Entra ID.

Verified that the workstation was successfully managed through Microsoft Intune.

**Device Name:** `M365-WIN01`  
**Operating System:** Windows 11 Pro  
**Primary User:** James Wilson  
**Management Platform:** Microsoft Intune

### Intune Dashboard

![Intune Dashboard](screenshots/17-Intune-Device-Dashboard.png)

### Automatic Enrollment

![Automatic Enrollment](screenshots/18-Intune-Automatic-Enrollment.png)

### Windows Virtual Machine

![Windows VM](screenshots/19-Intune-Windows-VM.png)

### Microsoft Entra Device Join

![Entra Device Join](screenshots/20-Microsoft-Entra-Device-Join.png)

### Intune Device Enrollment

![Intune Device Enrollment](screenshots/21-Intune-Device-Enrollment.png)

## 6. Device Compliance and Troubleshooting

Created a Windows device compliance policy to enforce fundamental endpoint security requirements.

**Policy:** `Windows 11 - Corporate Compliance`

Configured requirements for:
- Windows Firewall
- Antivirus
- Antispyware
- Microsoft Defender Antimalware
- Real-time protection
- Up-to-date Defender security intelligence

Initially encountered a noncompliant device status caused by outdated Microsoft Defender security intelligence.

Investigated the failed compliance setting, updated Defender security intelligence, synchronized the device, and verified that the workstation returned to a compliant state.

### Compliance Policy

![Compliance Policy](screenshots/22-Intune-Compliance-Policy.png)

### Successful Compliance Verification

![Intune Compliance](screenshots/23-Intune-Compliance-Verification.png)

## 7. Help Desk Password Reset

Simulated an employee password reset request through the Microsoft 365 Admin Center.

Reset a fictional employee's password, configured a temporary password, and required a password change at the next sign-in.

### Password Reset

![Microsoft 365 Password Reset](screenshots/24-Microsoft-365-Password-Reset.png)

## 8. Employee Onboarding

Simulated onboarding a new employee, Kevin Anderson, in the Sales department.

Completed:
- Microsoft 365 user provisioning
- Department and job title configuration
- Business Premium license assignment
- Security group membership
- Standard user permission assignment

### Employee Onboarding

![Employee Onboarding](screenshots/25-Microsoft-365-Employee-Onboarding.png)

### Security Group Assignment

![Security Group Assignment](screenshots/26-Employee-Group-Assignment.png)

## 9. Employee Offboarding

Simulated offboarding the same fictional employee by:

1. Blocking Microsoft 365 sign-in.
2. Revoking active sign-in sessions.
3. Removing the employee from the Sales security group.
4. Removing the Microsoft 365 Business Premium license.

### Block User Sign-in

![Blocked Sign-In](screenshots/27-Employee-Sign-In-Blocked.png)

### Revoke Sessions

![Session Revocation](screenshots/28-Employee-Session-Revocation.png)

### Group Membership Removal

![Group Removal](screenshots/29-Employee-Group-Removal.png)

### License Removal

![License Removal](screenshots/30-Employee-License-Removal.png)

## 10. Teams, SharePoint & OneDrive Administration

This section uses a second tenant, `northstarnis26.onmicrosoft.com`, for **Northstar Information Systems**, the company in my on-premises home lab, because the original NovaTech trial expired.

Moved Northstar's four departments into Microsoft 365 collaboration tools: bulk user import, a team for each department with channels, guest and external access rules, least-privilege SharePoint sharing, OneDrive settings, and a deleted-file recovery ticket.

### Microsoft 365 Admin Center
![Admin Center](lab5-screenshots/lab5-01-admin-center-home.png)

### Bulk User Import (CSV)
Imported 8 users across IT, HR, Finance and Sales from a CSV file, with **Microsoft 365 Business Premium** licenses assigned during the import. The temporary passwords were not captured.

| Department | Manager (team owner) | Staff (team member) |
|---|---|---|
| IT | Priya Nair | Daniel Carter |
| HR | Emily Brooks | James Wilson |
| Finance | Marcus Reed | Olivia Chen |
| Sales | Kevin Patel | Maria Lopez |

![Active Users](lab5-screenshots/lab5-02-active-users.png)

### Department Teams
Created a **private** team for each department (NIS-IT, NIS-HR, NIS-Finance, NIS-Sales), with the manager as owner and staff as members.

![Teams List](lab5-screenshots/lab5-03-teams-list.png)

### Channels
- NIS-IT: `Help Desk Tickets` (standard) and `Admins Only` (**private**)
- NIS-HR: `Onboarding`
- NIS-Sales: `Leads`

A private channel is visible only to the people added to it, and it gets its own separate SharePoint site.

![IT Channels](lab5-screenshots/lab5-04-it-channels.png)

### Guest Access
**Guest access:** an outside person (such as a vendor) is *added into* a team and gets a guest account. I set it explicitly to **On** instead of relying on the service default.

![Guest Access](lab5-screenshots/lab5-05-guest-access.png)

### External Access
**External access** (federation) lets users *chat and meet* with other organizations without adding anyone to the tenant.
- Allowed domains: **contoso.com only** (an approved partner)
- Unmanaged (personal) Teams accounts: **Off**

![External Access](lab5-screenshots/lab5-06-external-access.png)

### SharePoint Sites Created by Teams
Every team creates a Microsoft 365 Group, which comes with a SharePoint site. Files shared in Teams are stored there. NIS-IT shows **1 channel site**, which is the private channel's separate site.

![SharePoint Active Sites](lab5-screenshots/lab5-07-sharepoint-active-sites.png)

### Org-Wide Sharing Policy
| Setting | Value |
|---|---|
| SharePoint external sharing | New and existing guests |
| OneDrive external sharing | Existing guests |
| Default link type | Specific people |

"Anyone" links are disabled because they work without a sign-in and can be forwarded freely.

![Sharing Policy](lab5-screenshots/lab5-08-sharepoint-sharing-policy.png)

### Least Privilege for Sensitive Sites
A site's settings can be stricter than the org-wide policy, but never looser. **HR and Finance** are restricted to **people in the organization only**, while IT and Sales still allow guests.

![Site Sharing Restricted](lab5-screenshots/lab5-09-site-sharing-restricted.png)

### OneDrive Settings
- Default storage limit: **100 GB** (the license allows 1 TB; increases are requested per user)
- Deleted user OneDrive retention: **90 days** (time to recover files after an employee leaves)

### Help Desk Ticket: Restore a Deleted File
A user deleted `NIS-Help-Desk-Procedures.docx`. I restored it from the **OneDrive Recycle bin** and confirmed it was back in My files. Deleted files stay in the recycle bin for **93 days**, and an admin can often still recover them from the second-stage recycle bin after that.

![OneDrive Recycle Bin](lab5-screenshots/lab5-10-onedrive-recycle-bin.png)

## Skills Demonstrated

- Microsoft 365 Administration
- Microsoft Entra ID Identity Management
- User Provisioning and License Management
- Security Group Administration
- Multi-Factor Authentication Configuration
- Conditional Access Policy Configuration
- Exchange Online Shared Mailbox Management
- Mailbox Delegation and Distribution Lists
- Microsoft Intune Device Enrollment
- Windows Endpoint Management
- Device Compliance Troubleshooting
- Microsoft Defender Security Intelligence Updates
- Employee Onboarding and Offboarding
- IT Help Desk Password Resets
- Bulk User Import (CSV)
- Microsoft Teams Administration (teams, private channels, guest and external access)
- SharePoint Online Administration (sharing policies, least privilege)
- OneDrive Administration (storage, retention, file recovery)
- Technical Troubleshooting and Documentation

## Project Outcome

Successfully built a cloud-based Microsoft 365 IT administration lab using Microsoft Entra ID, Exchange Online, and Microsoft Intune.

Provisioned fictional employee accounts, configured identity and access management policies, managed shared mailboxes and distribution lists, enrolled a Windows 11 device, and resolved an actual Microsoft Intune compliance issue.

Completed hands-on employee onboarding, offboarding, and password reset procedures to demonstrate practical IT Help Desk and cloud administration skills.

Extended the lab with Microsoft 365 collaboration administration: built department Teams with private channels, controlled guest and external access, enforced least-privilege SharePoint sharing for sensitive departments, configured OneDrive storage and retention, and recovered a user's deleted file.
