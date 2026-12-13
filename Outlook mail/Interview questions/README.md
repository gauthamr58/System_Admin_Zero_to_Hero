# ✉︎ Outlook Interview Questions

## Q1. How do you configure an Outlook profile?

In Classic Outlook, I open Control Panel, select Mail, click Show Profiles and create a new profile. I enter the user's email address and complete authentication. In Microsoft 365, Outlook uses Autodiscover to configure the Exchange Online mailbox automatically.

In manual configuration, I provide the email address, incoming mail server using POP3 or IMAP, outgoing mail server using SMTP, port numbers, encryption and authentication settings.

Nowadays, most Microsoft 365 organizations use automatic configuration with Exchange Online and Autodiscover.

Practical path:

Control Panel → Mail → Show Profiles → Add → Enter profile name → Add account → Authenticate → Finish.

## Q2. What is PST? 
   PST stands for Personal Storage Table. It is an Outlook data file used to store emails, contacts, calendars, attachments and other Outlook items locally on a computer.

PST files are commonly used for email backup, archiving, exporting mailbox data and POP3 account configurations.

File extension: .pst

Common location:

C:\Users\Username\Documents\Outlook Files

## Q3. What is the difference between PST and OST?
| Feature | PST | OST |
| --- | --- | --- |
| Full Name | Personal Storage Table | Offline Storage Table |
| Purpose | Standalone local storage or archive | Offline copy synced with mail server |
| Server Sync | No automatic sync | Syncs automatically when online |
| Account Types | POP3, archives, exports | Microsoft 365, Exchange, IMAP, Outlook.com |
| Portability | Easy to move or import | Tied to one profile and mailbox |
| Deleting the File | Risk of data loss if no backup | Safe to recreate from server |
| Default Windows Folder | `Documents\Outlook Files` | `%LOCALAPPDATA%\Microsoft\Outlook` |

## Q4. What mail client are you using in your office?

I have hands-on experience with Microsoft Outlook as an email client and Exchange Online as the backend email service. I have configured Outlook profiles, managed Microsoft 365 user accounts and explored mailbox administration in my Microsoft 365 lab environment.

## Q5. What Outlook version are you using?

I'm currently using the New Outlook for Windows (latest Microsoft 365 version).

I also have Classic Outlook installed alongside it, which I'm familiar with for legacy features like local .pst/.ost management

## Q6. What is the difference between Outlook and Outlook Express?

Microsoft Outlook is a full-featured email and personal information management application that supports emails, calendars, contacts, tasks and Exchange integration.

Outlook Express was a lightweight email and newsgroup client included with older Windows operating systems. It mainly supported POP3 and IMAP email accounts and has been discontinued.

## Q7. What is OST?

OST stands for Offline Storage Table. It is an Outlook data file that stores a synchronized local copy of the user's mailbox.

It allows users to access previously synchronized emails, calendars and contacts even when they are offline. When the internet connection is restored, Outlook synchronizes changes with the Exchange server.

Default location:
C:\Users\Username\AppData\Local\Microsoft\Outlook

## Q8. How do you fix corrupted PST files?

To repair a corrupted PST file, I use the Microsoft Inbox Repair Tool, also known as SCANPST.EXE. First, I close Outlook and take a backup of the PST file. Then I open SCANPST, select the corrupted PST file, scan it and repair the detected errors. Finally, I reopen Outlook and verify whether the data is accessible.

## Q9. What is the PST file size in Outlook 2013?
50 GB

## Q10. How do you back up a PST file?
Practical steps in Classic Outlook:
1. Open Outlook.
2. Click File.
3. Select Open & Export.
4. Click Import/Export.
5. Select Export to a file.
6. Select Outlook Data File (.pst).
7. Select the mailbox and enable Include subfolders.
8. Select the backup location and click Finish.

## Q11. What is Archive?

Archiving is the process of moving older emails from the primary mailbox or active folders to an archive location for future reference. It helps organize emails and, depending on the archive method, can reduce primary mailbox storage usage.

## Q12. What is POP3?

POP3 stands for Post Office Protocol version 3. It is an incoming mail protocol used to download emails from a mail server to a local computer.

POP3 does not provide full synchronization of email folders and read status across multiple devices.
- Default port: 110
- Secure SSL/TLS port: 995

## Q13. What is SMTP?
SMTP stands for Simple Mail Transfer Protocol. It is used to send outgoing emails from an email client to a mail server and to transfer emails between mail servers.
- Server-to-server SMTP port: 25
- Authenticated email submission: 587
- Microsoft 365 client SMTP submission commonly uses port 587 with STARTTLS.

## Q14. What is IMAP4?
IMAP4 stands for Internet Message Access Protocol version 4. It is used to access and synchronize emails between the mail server and multiple devices.
Default port: 143
Secure SSL/TLS port: 993

## Q15. If Outlook does not start, how do you troubleshoot?

First, I check whether Outlook is already running in the background using Task Manager. Then I try opening Outlook in Safe Mode to identify whether any add-ins are causing the problem. If Outlook opens in Safe Mode, I disable problematic add-ins. If the issue persists, I reset the navigation pane, check the Outlook profile, repair the Office installation and create a new profile if required.

Windows + R → outlook.exe /safe

## Q16. If there is an incoming mail problem, how do you troubleshoot?

First, I check whether the user has an active internet connection and whether Outlook is connected to the mail server. Then I verify whether the user can receive emails through Outlook Web.

If Outlook Web receives emails but desktop Outlook does not, I investigate the Outlook profile, synchronization, cached mode and connection settings.

If Outlook Web also does not receive emails, I check mailbox storage, inbox rules, junk mail, quarantine, service health and perform a message trace in Exchange Admin Center.

## Q17. What are the port numbers for POP3 and SMTP?
POP3 uses port 110 for traditional connections and port 995 for SSL/TLS encrypted connections.
SMTP uses port 25 for server-to-server mail transfer and port 587 for authenticated email submission with STARTTLS.

## Q18. What is Office 365?

Office 365 is Microsoft's cloud-based subscription service that provides productivity applications and collaboration services such as Word, Excel, PowerPoint, Outlook, Exchange Online, SharePoint, OneDrive and Microsoft Teams, depending on the subscription.

Many Office 365 plans are now branded as Microsoft 365. Microsoft 365 can also include identity management, device management and advanced security features, depending on the license.

### Important Microsoft 365 Services

| Service | Purpose |
| :--- | :--- |
| **Exchange Online** | Email and mailbox management |
| **Microsoft Entra ID** | Identity and access management |
| **SharePoint Online** | Document management and collaboration |
| **OneDrive** | Cloud file storage |
| **Microsoft Teams** | Communication and meetings |
| **Microsoft Intune** | Device and application management |
| **Microsoft Defender** | Security and threat protection |
| **Microsoft Purview** | Compliance and data governance |

Microsoft 365 provides different subscription plans depending on customer requirements. 

For individuals, we have Personal and Family plans. 

For small and medium-sized businesses, we have Business Basic, Business Standard and Business Premium. 

For enterprises, we have E3 and E5, along with F1 and F3 for frontline workers. 

These plans differ in terms of application availability, storage, security, identity management and device management capabilities.

## Q19. What are the new features of Office 365?

- Cloud-based email – Exchange Online.
- Cloud storage – OneDrive and SharePoint.
- Real-time collaboration – Multiple users can edit documents simultaneously.
- Automatic updates – Regular application and security updates.
- Microsoft Teams – Chat, video meetings and collaboration.
- Shared mailboxes – Multiple users can access a common mailbox.
- MFA – Multifactor authentication for enhanced security.
- Centralized administration – Manage users, groups and licenses.
- Device management – Using Microsoft Intune.
- Advanced security – Using Microsoft Defender.
- Compliance management – Using Microsoft Purview.
- AI integration – Microsoft Copilot.

These features depend on the Microsoft 365 subscription and licensing.


