## Project Overview

This lab demonstrates practical Windows user and group management, using CLI administration and package installation using Chocolatey.
The objective was to:

- Create and manage local users
- Implement group-based access control
- Verify user membership
- Deploy software using a Windows package manager (Chocolatey)
- Validate installation and system changes

All tasks were performed using **PowerShell running as Administrator**.

---

# Environment Details

- Operating System: Windows 10 / 11
- Shell: PowerShell (Administrator)
- Package Manager: Chocolatey
- Privilege Level: Local Administrator

---

# User & Group Administration

## 1 Create a Local User Account

```powershell
Command used: net user intern2 Password123 /add
```
<img width="752" height="852" alt="intern 2" src="https://github.com/user-attachments/assets/790c01b1-18fa-49ee-a824-e129964b9f0d" />

✔ Creates a new local user account  
✔ Password assigned at creation  
✔ Account stored in local SAM database  

---

## 2 Create a Security Group

```powershell
Command used: net localgroup supportteam /add
```
<img width="832" height="727" alt="local group created" src="https://github.com/user-attachments/assets/5bf61499-c927-41aa-a309-b344bd3df1fc" />

✔ Creates a local security group  
✔ Used to manage permissions collectively  
✔ Follows the principle of group-based access control  

---

## 3 Assign User to Security Group

```powershell
Command used: net localgroup supportteam intern2/add
```
<img width="732" height="765" alt="local group intern 2" src="https://github.com/user-attachments/assets/05c76d9c-0f6d-4807-a076-6d292521463c" />

✔ Adds user to group  
✔ Enables centralized permission management  

---

## 4 Verify User Configuration

```powershell
Command used: net user intern2
```
<img width="940" height="602" alt="intern2 confirmation" src="https://github.com/user-attachments/assets/3bb5fc59-80eb-42fc-945e-9daf3edd8637" />

Verification confirms:

- Account status
- Local group membership
- Account properties

---

# Part 2: Software Deployment Using Chocolatey

## Why Chocolatey?

Chocolatey is a Windows package manager that enables:

- Automated software installation
- Version control
- Scripted deployments
- Scalable administration

---

## 1 Install Software Package

Package installed: GitHub

```powershell
choco install Git -y
```
<img width="1476" height="842" alt="installing github" src="https://github.com/user-attachments/assets/7d6931c8-82ae-4b7a-be45-39c280016cf4" />

✔ Fetches package from repository  
✔ Resolves dependencies automatically  
✔ Installs silently using `-y` flag  

---

## 2 Validate Installation
Chocolately verification:

```powershell
Command used: choco list --installed
```
<img width="862" height="655" alt="Choco list installed" src="https://github.com/user-attachments/assets/3bb6720c-e2a2-4c7c-a923-0a3d81c9f480" />

GitHub verification:

```powershell
Command used: Git --version
```
<img width="845" height="725" alt="github installed" src="https://github.com/user-attachments/assets/27b75bb0-831e-4df7-914e-979cbad6004f" />

✔ Confirms package installation  
✔ Displays installed version 
---

# 🔐 Administrative Concepts Demonstrated

- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Local Account Management
- CLI-Based System Administration
- Package Lifecycle Management
- Software Verification & Validation

---

# 🧠 Technical Competencies Applied

| Skill Area | Demonstrated Ability |
|------------|---------------------|
| User Administration | Created and configured local accounts |
| Group Management | Implemented group-based access control |
| Command Line Proficiency | Executed administrative commands in PowerShell |
| Package Management | Installed and verified software via Chocolatey |
| System Validation | Confirmed system changes using verification commands |

---

# Evidence of Execution

The following screenshots are included:

- User creation output
- Group creation output
- User-to-group assignment
- User configuration verification
- Chocolatey installation output
- Installed package verification

---

# Professional Relevance

These tasks reflect real-world responsibilities of:

- IT Support Specialist
- Junior System Administrator
- Desktop Support Engineer
- Infrastructure Support Technician

The ability to manage users, assign permissions, and deploy software via CLI is critical in enterprise environments where automation and centralized control are required.

---

# Author

**Jabulile Ngomane**  
IT Support Trainee | Aspiring IT Support Specialist  
Johannesburg, South Africa
