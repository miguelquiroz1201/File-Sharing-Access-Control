# Windows Server 2022 — File Sharing & Access Control
Windows Server 2022 and Active Directory project focused on department file shares, security groups, NTFS permissions, and access control. Tested from a Windows 11 client.

## Personal IT Project

### Project Focus

I expanded my existing Windows Server 2022 and Active Directory homelab by adding department file shares and access control. I configured the shares on DC01, used Active Directory security groups for access, and tested the results from a Windows 11 client.

### Environment

- Windows Server 2022
- Windows 11 Client
- Active Directory
- VMware
- Domain: homelab.local
- Domain Controller: DC01
- File Share Location: C:\Shares

---

## 1. Project Overview

This project adds Windows file services to the Active Directory lab I had already built. I created department folders, made them available as network shares, connected them to security groups, and tested the results from Windows 11.

### What I Configured

| Component | What I Configured |
|---|---|
| Existing Platform | Used the existing Windows Server 2022 domain controller, DC01, in the homelab.local domain. |
| File Share Location | Created the department folder structure under C:\Shares. |
| Department Shares | Created shares for Finance, HelpDesk, HR, IT, and Sales. |
| Access Control | Used Active Directory security groups with NTFS permissions to control folder access. |
| Client Testing | Used Windows 11 to open the shares, create test files, and check a denied access result. |

---

## 2. Access Control Design

I used a group-based permission setup instead of assigning access directly to individual users. The domain account makes the access request, the security group represents the department or role, and the NTFS permissions control access to the folder.

| Layer | How I Used It |
|---|---|
| User Identity | The Windows domain account is the account making the access request. |
| Security Group | Department or role-based groups are used so access can be managed through group membership. |
| Network Share | Each department folder is available through a Windows UNC path. |
| NTFS Permissions | The department security group is assigned permissions in the folder's security settings. |
| Client Validation | Windows 11 is used to confirm whether the share opens and whether a test file can be created. |

---

## 3. Department File Shares

I created separate folders under C:\Shares for each department and configured them as Windows network shares.

The department shares were:

- Finance
- HelpDesk
- HR
- IT
- Sales

Each share can be accessed through a UNC path using the server name and share name.

Example:

`\\DC01\HR`

This keeps the department folders organized and allows users to access them from a Windows client over the network.

---

## 4. Active Directory Security Groups

I used Active Directory security groups to manage which users could access each department share.

Instead of assigning permissions to individual users, users can be placed into the appropriate department group. The group is then used when configuring the folder permissions.

This makes the access setup easier to manage as the environment grows.

---

## 5. NTFS Permissions

I configured NTFS permissions on the department folders to control access.

The department security groups were added to the folder's Security settings and given the required permissions for that department.

The permissions were then tested from the Windows 11 client to make sure the configuration produced the expected access results.

---

## 6. Client Testing & Validation

After configuring the shares and permissions on DC01, I tested the environment from a Windows 11 client.

I used the client to:

- Access department shares through the network.
- Create test files in authorized shares.
- Confirm that authorized access worked.
- Test a department share where access was not allowed.

### Validation Results

The HR share opened successfully from the Windows 11 client, and an HR test document was created.

The Finance share returned an access denied message when accessed without the required permissions.

The Sales share opened successfully, and a test file was created.

These tests confirmed that the configured permissions affected the actual access results from the client.

---

## 7. Project Results

The project successfully added department file sharing and access control to my existing Windows Server 2022 and Active Directory homelab.

I configured the folder structure, created network shares, used Active Directory security groups, applied NTFS permissions, and validated the configuration from a Windows 11 client.

The project gave me hands-on experience with managing shared resources and controlling access in a Windows domain environment.

---

# Technical Skills Demonstrated

| Technical Skill | Demonstrated Experience |
|---|---|
| Windows Server 2022 | Configuring department folders and network shares on DC01 |
| Active Directory | Working with users, security groups, and the existing domain |
| Security Groups | Using department groups to manage folder access |
| NTFS Permissions | Configuring folder-level permissions for department access |
| Windows File Sharing | Creating and accessing department network shares |
| Access Control | Allowing department access and blocking unauthorized access |
| Windows 11 Administration | Testing the shares from the client workstation |

