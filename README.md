# Active Directory Identity and Access Management Lab

## Project Overview

Built a small enterprise-style Active Directory environment using Windows Server 2022 and a Windows 11 Home client. The lab demonstrates user account management, department-based security groups, shared folder permissions, and access control based on the principle of least privilege.

## Lab Environment

- Windows Server 2022 – Active Directory Domain Services
- Windows 11 Home – SMB client using domain credentials (not domain-joined)
- VMware Workstation
- PowerShell
- NTFS permissions and Access Control Lists (ACLs)
- SMB File Sharing

## Tasks Completed

### 1. Active Directory Structure

- Created the `corp.lab` domain.
- Created organizational units for IT, HR, and Finance under `CorpUsers`.
- Created separate organizational units for department groups and computer accounts.

### 2. User and Group Management

- Created department security groups: `IT_Team`, `HR_Team`, and `Finance_Team`.
- Created user accounts and assigned them to the appropriate department groups.
- Verified user account status and group membership using PowerShell.

### 3. Shared Folder Permissions

- Created department folders for IT, HR, and Finance.
- Configured NTFS permissions using `icacls`.
- Assigned Modify permissions to the relevant department security groups.
- Restricted access to department folders based on group membership.

### 4. Access Testing

- Accessed SMB shared folders from a Windows 11 Home client using domain credentials.
- Verified that authorized users could access and modify their department files.
- Tested cross-department access restrictions and confirmed access-denied responses for unauthorized attempts.

## Security Concepts Demonstrated

- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Active Directory user and group administration
- NTFS permissions and ACL management
- SMB file sharing and access control
- Access validation and troubleshooting

## Screenshots

Screenshots documenting the domain setup, organizational units, security groups, user accounts, folder permissions, and access testing are available in the `screenshots/` directory.

- [01 – Domain and OU Setup](screenshots/01-domain-and-ou-setup/)
- [02 – Security Groups](screenshots/02-security-groups/)
- [03 – User Accounts](screenshots/03-user-accounts/)
- [04 – Folder Permissions](screenshots/04-folder-permissions/)
- [05 – Access Testing](screenshots/05-access-testing/)

## Outcome

Successfully configured and tested a department-based access control environment using Active Directory security groups, NTFS permissions, and SMB file sharing. This project demonstrates practical experience with Windows Server administration, identity and access management, and access control.

## Disclaimer

This project was completed in a virtual lab environment for educational purposes. All users, accounts, and domain resources are fictional.
