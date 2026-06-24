# Active Directory Password Reset Lab

## Project Description
This project demonstrates a common Help Desk task: resetting a user's password in Active Directory after
they have forgotten their credentials.
The lab was built entirely in a virtualized environment using VirtualBox, with a Windows Server 2022
Domain Controller and a Windows 11 client joined to the domain. The exercise simulates a real-world IT
support scenario where a user contacts the Help Desk for account access assistance.


## Lab Environmen

### Virtualization Platform
• Oracle VirtualBox

### Infrastructure
Machine       Operating System             Role
DC01          windows server 2022        Domain Controller
CLIENT01      Windows 11                 Domain-Joined Workstation

### Services Configured
Active Directory Domain Services (AD DS)
DNS
Domain Authentication
User Account Management
Domain-Joined Workstatio


## Scenario
A domain user forgot their password and was unable to access their Windows 11 workstation.
As the IT Support Technician, the objective was to:
• Locate the user account in Active Directory.
• Reset the password.
• Force a password change at next logon.
• Verify successful authentication from the client workstation.
• Confirm that the incident was resolved.


## Steps Performed

### 1.Open Active Directory Users and Computers
Logged into the Windows Server 2022 Domain Controller and opened the Active Directory Users and
Computers management console.
📸 Screenshot: ADUC Console 

### 2.Locate the User Account
Navigated to the appropriate Organizational Unit (OU) and selected the user account requiring support.
📸 Screenshot: User Account

 ### 3.Reset User Password
Used the Reset Password option to assign a temporary password.
📸 Screenshot: Password Reset

### 4.Force Password Change at Next Logon
Enabled the option:
User must change password at next logon
This ensures the user creates a personal password before logging in
📸 Screenshot: Password Options

### 5.Create a New Password
Windows prompted the user to create a new password before granting access to the desktop.
📸 Screenshot: Password Change Prompt

### 6.Verify Successful Access
Confirmed successful authentication and access to the user profile.
📸 Screenshot: Successful Login
    

## Results
The password reset procedure was completed successfully.
The user regained access to their domain account and was required to create a new secure password
during the login process.


## Skills Demonstrated

### Help Desk & IT Support
• Password Reset Procedures
• User Account Administration
• Incident Resolution
• End-User Support
• Troubleshooting User Login Issues

### Microsoft Technologies
• Windows Server 2022
• Windows 11
• Active Directory Domain Service
• Active Directory Users and Computers
• Domain Authentication

### Documentation
• Technical Documentation
• Step-by-Step Procedures
• Troubleshooting Validation

## Author
Miguel Corona Flores