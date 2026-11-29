# HTB Preignition - Machine Writeup

![Hack The Box](https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen?style=for-the-badge)
![OS](https://img.shields.io/badge/OS-Linux-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Web%20Enumeration-orange?style=for-the-badge)

**Machine:** Preignition  
**Platform:** Hack The Box  
**Target OS:** Linux  
**Difficulty:** Very Easy  
**Target IP:** `10.129.5.188`  
**Attack Type:** Web Enumeration and Weak Authentication

---

## 1. Introduction

Preignition is a Very Easy Linux machine on Hack The Box that introduces fundamental web enumeration techniques.

The objective is to identify the services running on the target, discover hidden web directories and files, locate an administrative login page, and retrieve the Root Flag.

The machine demonstrates the practical use of:

- Nmap for service and version detection.
- Gobuster for directory and file enumeration.
- DIRB as an alternative directory brute-forcing tool.
- Web browser inspection for application discovery.
- Basic authentication testing.

## 2. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Port scanning and service detection |
| Gobuster | Directory and file enumeration |
| DIRB | Alternative directory brute-forcing |
| Firefox | Web application inspection |
| Kali Linux | Attacking environment |

## 3. Methodology

### Step 1: Target Discovery and Port Scanning

First, we identify the services running on the target machine.

**Command:**

```bash
nmap -sV -p- 10.129.5.188
```

**Explanation:**

- `-sV` detects service versions.
- `-p-` scans all TCP ports (1-65535).

For a quicker initial scan, we can use:

```bash
nmap -sV 10.129.5.188
```

**Observed Results:**

The scan identifies:

- Host is up.
- Port `80/tcp` is open.
- HTTP service is running.
- Web server: `nginx 1.14.2`.

**Answer to Question 2:**

```text
-sV
```

**Answer to Question 3:**

```text
http
```

**Answer to Question 4:**

```text
nginx 1.14.2
```

### Step 2: Web Directory Enumeration

After identifying the HTTP service, the next step is to discover hidden directories and files.

The challenge specifically introduces directory brute-forcing, also known as directory busting.

We can use Gobuster for this task.

**Command:**

```bash
gobuster dir -u http://10.129.5.188 -w /usr/share/wordlists/dirb/common.txt
```

**Explanation:**

- `dir` selects directory enumeration mode.
- `-u` specifies the target URL.
- `-w` specifies the wordlist used for enumeration.

Alternatively, DIRB can be used:

```bash
dirb http://10.129.5.188
```

Both tools can discover hidden web paths by testing a list of commonly used directory and file names.

**Discovered Resource:**

```text
http://10.129.5.188/admin.php
```

The discovered page returns:

```text
Status Code: 200 OK
```

This indicates that the resource is accessible.

**Answer to Question 1:**

```text
dir busting
```

**Answer to Question 5:**

```text
dir
```

### Step 3: PHP File Enumeration

The next question specifically asks which Gobuster switch is used to discover PHP pages.

We can extend the previous command using the `-x` option.

**Command:**

```bash
gobuster dir -u http://10.129.5.188 -w /usr/share/wordlists/dirb/common.txt -x php
```

**Explanation:**

- `-x` specifies file extensions to search for.
- `php` tells Gobuster to include PHP files in its enumeration.

For example, Gobuster will test paths such as:

```text
/index.php
/admin.php
/login.php
/config.php
```

**Answer to Question 6:**

```text
-x php
```

### Step 4: Accessing the Administrative Login Page

After discovering `admin.php`, open the following URL in a browser:

```text
http://10.129.5.188/admin.php
```

The page displays an administrative login form requesting a username and password.

During the practical walkthrough, the following credentials were tested:

**Username:**

```text
admin
```

**Password:**

```text
admin
```

After submitting the form, the application displays a webpage containing the Root Flag.

**Security Observation:**

The result demonstrates the importance of testing default or weak credentials during an authorized security assessment.

However, the walkthrough alone does not establish whether authentication was properly enforced or whether the login form accepted arbitrary input. That would require additional controlled testing.

### Step 5: Root Flag Collection

After reaching the webpage containing the flag, copy the displayed flag.

**Root Flag:**

```text
6483bee07c1c1d57f14e5b0717503c73
```

Submit it in the Root Flag field on the Hack The Box machine page.

**Result:** Root Flag successfully obtained.

---

## 4. Answers to All Questions

| Question | Answer |
|---|---|
| Question 1 | `dir busting` |
| Question 2 | `-sV` |
| Question 3 | `http` |
| Question 4 | `nginx 1.14.2` |
| Question 5 | `dir` |
| Question 6 | `-x php` |
| Question 7 | `admin.php` |
| Question 8 | `200` |
| Root Flag | `6483bee07c1c1d57f14e5b0717503c73` |

## 5. Key Findings

During the assessment, the following information was identified:

1. The target machine was accessible over the network.
2. TCP port 80 exposed an HTTP service.
3. Nginx version 1.14.2 was identified.
4. Directory enumeration discovered an administrative PHP page.
5. The discovered administrative page returned HTTP 200.
6. The login form was tested with the credentials `admin:admin`.
7. The application displayed the Root Flag.

## 6. Security Lessons Learned

This machine demonstrates several important web security concepts:

**1. Service Enumeration**

Identifying open ports and service versions helps determine which services are exposed and what should be investigated further.

**2. Directory Brute-Forcing**

Hidden directories and files may expose administrative interfaces and other sensitive application resources.

**3. File Extension Enumeration**

Using Gobuster's `-x` option helps discover files with specific extensions, including PHP.

**4. Weak Authentication**

Default credentials and insufficient authentication controls can expose administrative functionality.

**5. Information Disclosure**

Exposed administrative pages can provide useful information about an application's structure and attack surface.

## 7. Conclusion

The Preignition machine provided practical experience with basic web application enumeration and authentication testing.

By combining Nmap, Gobuster, and browser-based inspection, the assessment successfully identified the HTTP service, discovered the administrative login page, and retrieved the Root Flag.

The machine reinforces the importance of proper authentication, restricting administrative interfaces, and avoiding unnecessary exposure of sensitive web resources.

---

## Disclaimer

This writeup is intended for educational purposes and authorized cybersecurity training within Hack The Box or other explicitly permitted environments.

All techniques should only be performed against systems for which proper authorization has been obtained.

**Platform:** Hack The Box  
**Machine:** Preignition  
**Status:** Root Flag Obtained
