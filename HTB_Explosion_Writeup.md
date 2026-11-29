# HTB Explosion - Machine Writeup



![Hack The Box](https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen?style=for-the-badge)
![OS](https://img.shields.io/badge/OS-Windows-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Remote%20Access-orange?style=for-the-badge)

**Machine:** Explosion  
**Platform:** Hack The Box  
**Difficulty:** Very Easy  
**Target OS:** Windows  
**Attack Vector:** Remote Desktop Protocol (RDP)  


</div>

---

## 1. Introduction

Explosion is a Very Easy Windows machine on Hack The Box that introduces the fundamentals of remote access and Windows system interaction.

The primary objective is to identify exposed network services, understand remote access protocols, and establish a Remote Desktop Protocol (RDP) connection using FreeRDP.

During the assessment, we discover that the target exposes several Windows-related services, including RDP on TCP port 3389. By identifying the appropriate username and testing the authentication configuration, we successfully establish a remote desktop session and retrieve the Root Flag from the Administrator's desktop.

### Learning Objectives

- Understand the fundamentals of RDP.
- Differentiate between CLI and GUI interfaces.
- Identify Windows network services using Nmap.
- Understand the purpose of TCP port 3389.
- Establish remote desktop connections using FreeRDP.
- Identify authentication weaknesses.

## 2. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Port scanning and service detection |
| xfreerdp | Establishing remote desktop connections |
| Kali Linux | Attacking environment |
| Remote Desktop | Interacting with the Windows target |

## 3. Methodology

### Step 1: Network Reconnaissance and Port Scanning

The first step is to identify the open ports and services running on the target machine.

We use Nmap with service version detection to enumerate the target.

**Command:**

```bash
nmap -sV -p- TARGET_IP
```

**Explanation:**

- `-sV` identifies service names and versions.
- `-p-` scans all 65,535 TCP ports.
- `TARGET_IP` represents the assigned Hack The Box machine IP.

For a more detailed initial assessment, we can also use:

```bash
nmap -sC -sV -p- TARGET_IP
```

**Observed Results:**

The scan identifies the following open ports:

| Port | State | Service | Description |
|---|---|---|---|
| 135/tcp | Open | msrpc | Microsoft RPC |
| 139/tcp | Open | netbios-ssn | NetBIOS Session Service |
| 445/tcp | Open | microsoft-ds | SMB / Microsoft-DS |
| 3389/tcp | Open | ms-wbt-server | Remote Desktop Protocol |

The identified services indicate that the target is a Windows-based system.

The most important discovery is TCP port 3389, which indicates that an RDP service is accessible.

**Answer to Task 5:**

```text
ms-wbt-server
```

### Step 2: Understanding Remote Access Protocols

Before connecting to the target, we need to understand the remote access technologies introduced in this machine.

**RDP (Remote Desktop Protocol)**

RDP is a Microsoft protocol that allows users to remotely interact with another computer through a graphical desktop environment.

**CLI (Command-Line Interface)**

CLI allows users to interact with an operating system by entering text-based commands.

**GUI (Graphical User Interface)**

GUI provides a visual environment where users interact through windows, icons, menus, and other graphical elements.

**Telnet**

Telnet is an older remote access protocol that provides command-line communication over a network. It does not encrypt communication by default.

### Step 3: Connecting to the Target Using FreeRDP

Since the target exposes RDP on TCP port 3389, we can use FreeRDP to establish a remote desktop connection.

**Basic Command:**

```bash
xfreerdp /v:TARGET_IP
```

**Explanation:**

- `xfreerdp` launches the FreeRDP client.
- `/v:` specifies the target server or IP address.
- `TARGET_IP` is the assigned machine IP.

The client initiates an RDP connection and requests the required authentication details.

### Step 4: Identifying the Valid Username

During the initial connection attempt, we need to identify an appropriate username.

The walkthrough tested common account names, including:

```text
user
admin
Administrator
```

When `Administrator` was entered, the target proceeded to request a password.

This indicated that the username was recognized by the authentication process, although username recognition alone does not independently prove that authentication will succeed.

We can specify the username directly using the `/u:` switch.

**Command:**

```bash
xfreerdp /v:TARGET_IP /u:Administrator
```

**Explanation:**

- `/v:` specifies the target IP address.
- `/u:` specifies the username.

### Step 5: Authentication Testing

With the username identified, the next step is to test the authentication configuration.

During the practical assessment, several common password guesses were considered.

The successful approach was to submit the password field without entering any password.

**Authentication Details:**

| Parameter | Value |
|---|---|
| Username | Administrator |
| Password | Blank |
| Protocol | RDP |
| Port | 3389/tcp |

When prompted for the password, simply press Enter without entering a value.

The connection successfully establishes a remote desktop session.

**Security Finding:**

The target permits remote access to the Administrator account without a password.

This represents a critical authentication weakness because an attacker with network access to the RDP service may gain administrative access without knowing a valid password.

### Step 6: Exploring the Windows Desktop

After successful authentication, a Windows desktop environment becomes accessible.

The Administrator's desktop contains a document named:

```text
flag
```

Double-click the document to open it.

The document contains the Root Flag in plain text.

Copy the flag for submission to the Hack The Box machine page.

### Step 7: Root Flag Submission

**Root Flag:**

```text
951fa96d7830c451b536be5a6be008a0
```

Submit the extracted flag in the Root Flag submission field.

**Result:** Root Flag obtained successfully.

---

## 4. Answers to All Tasks

| Task | Question | Answer |
|---|---|---|
| 1 | What does RDP stand for? | `Remote Desktop Protocol` |
| 2 | What is the command-line interface acronym? | `CLI` |
| 3 | What is the graphical user interface acronym? | `GUI` |
| 4 | What old remote access tool uses TCP port 23 without encryption by default? | `telnet` |
| 5 | What service runs on TCP port 3389? | `ms-wbt-server` |
| 6 | Which xfreerdp switch specifies the target IP address? | `/v:` |
| 7 | Which username successfully accesses the desktop with a blank password? | `Administrator` |

### Root Flag

```text
951fa96d7830c451b536be5a6be008a0
```

---

## 5. Key Findings

The following findings were identified during the assessment:

1. The target exposes multiple Windows-related network services.
2. TCP port 135 provides Microsoft RPC functionality.
3. TCP port 139 exposes the NetBIOS Session Service.
4. TCP port 445 exposes SMB-related functionality.
5. TCP port 3389 exposes the Remote Desktop Protocol service.
6. The Administrator account successfully authenticates with a blank password.
7. An interactive remote desktop session provides access to the Administrator's desktop.
8. The Root Flag is stored in a desktop document.

## 6. Security Recommendations

The machine demonstrates several security weaknesses that should be addressed in real Windows environments.

| Finding | Recommended Mitigation |
|---|---|
| Blank Administrator password | Enforce strong password policies |
| Exposed RDP service | Restrict RDP access through firewall rules and VPN |
| Administrative remote access | Apply least-privilege principles |
| Exposed SMB services | Restrict unnecessary network access |
| Legacy remote access protocols | Disable Telnet and use encrypted alternatives |

Additional recommendations:

- Enable Network Level Authentication (NLA) for RDP.
- Implement account lockout and authentication monitoring.
- Use Multi-Factor Authentication where supported.
- Monitor Windows Security Event Logs for suspicious login attempts.
- Avoid exposing administrative remote access directly to untrusted networks.

## 7. Conclusion

The Explosion machine provides a practical introduction to Windows remote access and basic network enumeration.

Through Nmap, we identified the exposed services and discovered that RDP was accessible on TCP port 3389. Using FreeRDP, we established a remote desktop connection with the Administrator account by submitting a blank password.

The exercise demonstrates how weak authentication configurations can expose administrative access and highlights the importance of securing remote access services.

The machine was successfully completed, and the Root Flag was retrieved.

---

## Disclaimer

This writeup is intended for educational purposes and authorized cybersecurity training.

All activities described were performed within the Hack The Box environment. These techniques should only be used against systems for which explicit authorization has been obtained.

**Platform:** Hack The Box  
**Machine:** Explosion  
**Operating System:** Windows  
**Difficulty:** Very Easy  
**Completion Status:** Root Flag Obtained

---

<div align="center">

**Documented by Tousif Ahmed**

*Learn the protocol. Understand the weakness. Secure the system.*

</div>
