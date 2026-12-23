# Windows Server interview notes

**14 questions** · [Active Directory & server basics](#active-directory-and-server-basics) · [DNS & DHCP](#dns-and-dhcp) · [Group Policy](#group-policy)

For interview practice, answer each question aloud before reading the first paragraph. Use the examples and tables to check your reasoning.

## Active Directory and server basics

### 1. What is Active Directory (ADS)?

**Active Directory (AD)** is Microsoft's directory service for centrally managing users, computers, groups, permissions and other network resources. Its core domain service is **Active Directory Domain Services (AD DS)**.

**Example:** Imagine managing 1,000 employees and 1,000 computers. With local accounts, administrators may need to update passwords and permissions on individual machines. With AD DS, they can manage domain accounts and group memberships centrally.

### 2. Which protocols does Active Directory use?

Three key protocols are **DNS** for locating a domain controller, **Kerberos** for authentication and **LDAP** for accessing directory information.

| Protocol                                     | Port        | What does it do?                                                      |
|----------------------------------------------|-------------|-----------------------------------------------------------------------|
| DNS (Domain Name System)                     | 53 TCP/UDP  | Resolves names and helps computers locate domain controllers.         |
| Kerberos                                     | 88 TCP/UDP  | Uses tickets to authenticate users and computers.                     |
| LDAP (Lightweight Directory Access Protocol) | 389 TCP/UDP | Lets applications look up directory objects such as users and groups. |

**Recall cue:** DNS answers *Where is the service?* Kerberos answers *Who are you?* LDAP answers *What does the directory contain?*

### 3. What are the minimum hardware requirements for Windows Server 2012?

The core figures to remember are a **1.4 GHz x64 processor, 512 MB of RAM and 32 GB of disk space**. These are minimums for this server version, not sizing recommendations for a workload.

| Component     | Minimum or installation detail   |
|---------------|----------------------------------|
| Processor     | 1.4 GHz, 64-bit (x64)            |
| Memory        | 512 MB                           |
| Disk space    | 32 GB                            |
| Display       | 800 × 600 pixels (Super VGA)     |
| Input devices | Keyboard and mouse               |
| Optical drive | DVD drive if installing from DVD |

### 4. What is a domain controller?

A **domain controller (DC)** is a server that runs AD DS and authenticates users and computers in a Windows domain.

| Function              | What the domain controller does                                              |
|-----------------------|------------------------------------------------------------------------------|
| Authentication        | Verifies the identity of a user or computer.                                 |
| Authorization support | Supplies identity and group information that resources use to decide access. |
| Central management    | Stores directory information about users, groups and computers.              |
| Group Policy          | Distributes security and configuration settings.                             |
| Replication           | Synchronizes directory changes with other domain controllers.                |

> **AD DS vs. DC:** AD DS is the directory service. A DC is a server that runs it.

### 5. What is an Organizational Unit (OU)?

An **OU** is a logical container within an AD domain. It can hold users, computers, groups and other OUs. Administrators use OUs to organize objects, apply Group Policy and delegate specific tasks.

**Example:** An IT department can have separate nested OUs for users and computers. An administrator can link a computer policy to the Computers OU and delegate user management separately.

```text
Domain
├── HR (OU)
└── IT (OU)
    ├── Users (OU)
    └── Computers (OU)
```

## DNS and DHCP

### 6. What is DNS?

The **Domain Name System (DNS)** translates names into IP addresses. This lets you use a server's name instead of memorizing its numeric address. In Active Directory, computers also use DNS to locate domain controllers.

### 7. How do forward and reverse lookup zones differ?

A **forward lookup** starts with a name and finds an IP address. A **reverse lookup** starts with an IP address and finds a name.

| Zone    | Record        | Example IPv4 lookup                    |
|---------|---------------|----------------------------------------|
| Forward | A (Address)   | `server01.example.com` → `192.168.1.2` |
| Reverse | PTR (Pointer) | `192.168.1.2` → `server01.example.com` |

**How to choose:** If you know the hostname, start with a forward lookup. If a log shows only an IP address, try a reverse lookup. The example assumes both records exist.

### 8. What is a DHCP server?

A **DHCP server** uses the **Dynamic Host Configuration Protocol** to assign IP addresses and other network settings automatically. This saves administrators from entering the settings on every client.

**Example client configuration**

| Setting         | Example         | Purpose                                               |
|-----------------|-----------------|-------------------------------------------------------|
| IP address      | `192.168.1.10`  | Identifies the client on the network.                 |
| Subnet mask     | `255.255.255.0` | Helps the client determine which addresses are local. |
| Default gateway | `192.168.1.1`   | Routes traffic to other networks.                     |
| DNS server      | `192.168.1.2`   | Answers name lookups.                                 |

> **DHCP vs. DNS:** DHCP can tell a client which DNS server to use. DNS then answers the client's name queries.

### 9. How do you configure DHCP on Windows Server 2012?

Give the server a **static IP address**, install the **DHCP Server** role, authorize it in Active Directory if applicable, then create and activate a scope. Verify that a client receives the intended settings.

1.  **Set a static address.** Configure the server's IP address, subnet mask, default gateway and DNS server.
2.  **Install the role.** Open **Server Manager → Add Roles and Features**, select **DHCP Server** and choose **Install**.
3.  **Complete configuration.** Open **Notifications → Complete DHCP Configuration**. In an AD domain, authorize the server with appropriate credentials and select **Commit**.
4.  **Create a scope.** Open **Server Manager → Tools → DHCP**, expand the server, right-click **IPv4** and select **New Scope**. Enter the name, address range, subnet mask, exclusions and lease duration.
5.  **Set scope options.** Configure `003` Router (default gateway), `006` DNS Servers and `015` DNS Domain Name as needed.
6.  **Activate the scope.** Select the activation option and finish the wizard.
7.  **Configure the client.** In IPv4 properties, select automatic IP address and DNS server assignment.
8.  **Verify the lease.** Run `ipconfig /all` on the client. Compare the IP address, mask, gateway and DNS server with the scope settings.

**Lab practice:** To test a fresh lease on a local client, run the commands below. Releasing the address temporarily interrupts connectivity, so avoid doing this over a remote session.

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

### 10. What is the DORA process?

**DORA** stands for **Discover, Offer, Request, Acknowledgement**. It describes how a DHCPv4 client initially obtains an address lease.

```mermaid
sequenceDiagram
    participant C as DHCP client
    participant S as DHCP server
    C->>S: Discover — Is a server available?
    S-->>C: Offer — I can offer 192.168.1.10
    C->>S: Request — I would like that address
    S-->>C: Acknowledgement — Lease confirmed
```

| Step | Message        | What happens?                                        |
|------|----------------|------------------------------------------------------|
| D    | `DHCPDISCOVER` | The client broadcasts a search for DHCP servers.     |
| O    | `DHCPOFFER`    | A server proposes an available address and settings. |
| R    | `DHCPREQUEST`  | The client broadcasts which offer it selected.       |
| A    | `DHCPACK`      | The server confirms the address and lease duration.  |

**Key distinction:** The offer proposes an address. The acknowledgement confirms the lease.

### 11. Which port does DNS use?

DNS uses **port 53 over both UDP and TCP**. Remember both transports when answering this question.

### 12. Which ports do the DHCP server and client use?

For **DHCPv4**, the server listens on **UDP 67** and the client listens on **UDP 68**.

```text
Client :68  ── Discover / Request ──►  Server :67
Client :68  ◄── Offer / ACK ─────────  Server :67
```

## Group Policy

### 13. What is Group Policy?

**Group Policy** lets administrators manage Windows user and computer settings centrally. A **Group Policy Object (GPO)** is a collection of those settings. Administrators can link an AD GPO to a site, domain or OU.

| Configuration category | What determines where it applies?         | Example                                           |
|------------------------|-------------------------------------------|---------------------------------------------------|
| Computer Configuration | The computer, regardless of who signs in  | Disable USB storage on department computers.      |
| User Configuration     | The user account, subject to policy scope | Restrict Control Panel access for selected users. |

**Practice scenario:** If a restriction must apply to everyone who signs in to a particular computer, start with Computer Configuration.

### 14. What are the different types of Group Policy Objects?

A **local GPO** manages one computer. A **non-local GPO** manages settings through Active Directory. A **Starter GPO** is a template for creating new GPOs.

| Type                | How it works                                                                                             |
|---------------------|----------------------------------------------------------------------------------------------------------|
| Local GPO           | Use `gpedit.msc` on one computer. Active Directory is not required.                                      |
| Non-local or AD GPO | Use `gpmc.msc` to manage GPOs centrally and link them to sites, domains or OUs.                          |
| Starter GPO         | Reuse Administrative Template settings when creating GPOs. The starter itself cannot be linked directly. |

**Where can an AD GPO be linked?** A site link targets a site, a domain link covers a domain, and an OU link targets a particular branch of the directory. Actual application depends on policy scope.

> **Remember LSDOU:** The usual processing order is **Local → Site → Domain → Organizational Unit**. This is the processing order, not a list of GPO types.

[Back to top](#windows-server-interview-notes)
