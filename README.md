# Active Directory Identity and Access Management Lab

## Project Overview
Built a small enterprise-style Active Directory environment using Windows Server 2022 and Windows 11 virtual machines. The lab focuses on user account management, department-based security groups, shared folders, and access control using the principle of least privilege.

## Lab Environment
- Windows Server 2022 – Active Directory Domain Services
- Windows 11 Home – SMB client using domain credentials
- VMware Workstation
- PowerShell
- NTFS permissions and Access Control Lists (ACLs)

## Tasks Completed

### 1. Active Directory Structure
- Created the `corp.lab` domain.
- Created organizational units for IT, HR, and Finance.
- Created separate organizational units for department groups and computer accounts.

### 2. User and Group Management
- Created department security groups: `IT_Team`, `HR_Team`, and `Finance_Team`.
- Created user accounts and assigned them to the appropriate department groups.
- Verified group membership using PowerShell.

### 3. Shared Folder Permissions
- Created department folders for IT, HR, and Finance.
- Configured NTFS permissions using `icacls`.
- Assigned Modify permissions to the relevant department groups.
- Restricted access between departments.

### 4. Access Testing
- Tested folder access using different domain user accounts.
- Confirmed that authorized users could access their department folders.
- Confirmed that unauthorized users received access-denied messages.

## Security Concepts Demonstrated
- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Active Directory user and group administration
- NTFS permissions and ACL management
- Department-based access restrictions
- Access validation and troubleshooting

## Screenshots
Screenshots documenting the domain setup, organizational units, user accounts, group membership, folder permissions, and access tests are available in the `screenshots/` directory.

## Outcome
Successfully configured and tested a department-based access control environment using Active Directory security groups and NTFS permissions. This lab demonstrates practical experience with Windows Server administration, identity management, and access control.

## Disclaimer
This project was completed in a virtual lab environment for educational purposes. All users, accounts, and domain resources are fictional.
