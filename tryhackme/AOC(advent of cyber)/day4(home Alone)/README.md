# Advent of Cyber 2026 – Day 4: /home Alone

**Platform:** TryHackMe  
**Topic:** Linux Command Line and System Enumeration  
**Status:** Completed (100%)

## Room Overview

This challenge focuses on Linux command-line fundamentals, filesystem navigation, system health monitoring and service enumeration.

McSkidy discovers a forgotten Linux machine during an asset inventory at the Wareville Data Centre. The objective is to investigate the machine, identify running services and discover a secret stored inside a script.

## Learning Objectives

- Navigate the Linux filesystem.
- Read files using the terminal.
- Gather basic system information.
- Monitor memory and disk usage.
- Investigate running services.
- Understand the risks of hardcoded secrets and forgotten systems.

## Investigation Walkthrough

### 1. Exploring the Filesystem

```bash
pwd
ls
```

The current directory was `/home/mcskidy`, which contained a file named `notes.txt`.

### 2. Identifying the User and Machine

```bash
whoami
hostname
uptime -p
```

The current user was `mcskidy`, and the hostname was `ECTO1-WEB`.

The machine had been running for 397 days, 16 hours and 51 minutes.

### 3. Reading Development Notes

```bash
cat notes.txt
```

The notes revealed information about an old project named ECTO1 that had been left running.

### 4. Checking System Information and Health

```bash
lsb_release -a
free -h
df -h
```

| System Information | Finding |
|---|---|
| Operating System | Ubuntu 24.04.4 LTS |
| Total RAM | 435 MiB |
| Available RAM | 153 MiB |
| Total Disk Space | 20 GB |
| Disk Usage | 88% |

The high disk usage highlighted the importance of monitoring storage and managing log files through log rotation.

### 5. Investigating Running Services

```bash
systemctl status
systemctl status apache2
```

The system status was degraded, with one failed unit. Apache2 was identified as an active web server.

### 6. Exploring the Web Server Directory

```bash
cd /var/www/
ls
cd ecto1
ls
```

The application directory contained the following files:

```text
/var/www/
├── ecto1/
│   ├── call-ecto1.sh
│   ├── index.html
│   └── quotes.txt
└── html/
```

### 7. Examining the Bash Script

```bash
cat call-ecto1.sh | less
```

The pipe (`|`) passes the output of `cat` to `less`, allowing the script to be examined page by page.

The script contained a hardcoded secret, which was the required flag for completing the challenge.

The flag is intentionally omitted from this write-up.

## Commands Used

| Command | Purpose |
|---|---|
| `pwd` | Display current working directory |
| `ls` | List directory contents |
| `ls -l` | Display detailed file information |
| `ls -a` | Include hidden files |
| `cd` | Change directory |
| `whoami` | Identify current user |
| `hostname` | Display machine name |
| `uptime -p` | Display system uptime in readable format |
| `cat` | Read file contents |
| `lsb_release -a` | Display Linux distribution information |
| `free -h` | Display memory usage |
| `df -h` | Display filesystem disk usage |
| `systemctl status` | Check system or service status |
| `less` | Read long text interactively |
| `\|` | Pass command output to another command |

## Security Concepts Learned

- **Asset Inventory:** Identifying and documenting systems within an organization.

- **System Enumeration:** Gathering information about users, operating systems, files and services.

- **Service Enumeration:** Identifying active services on a machine.

- **Log Rotation:** Managing old logs to prevent excessive storage consumption.

- **Hardcoded Secrets:** Sensitive information stored directly in source code or scripts.

- **Attack Surface Management:** Identifying and reducing risks associated with forgotten systems and unnecessary services.

## Key Takeaways

- Forgotten machines can introduce security risks when they remain unmanaged.
- Linux commands are essential for system investigation and security assessments.
- Running services should be regularly reviewed and maintained.
- Sensitive information should not be hardcoded in application scripts.
- Regular monitoring and asset inventories help reduce security risks.

## Conclusion

This challenge reinforced my Linux command-line skills and demonstrated how basic system enumeration can help identify security weaknesses, investigate running services and understand the security posture of a machine.

## Disclaimer

This write-up is based on an authorized TryHackMe training environment and is intended for educational purposes only. Challenge flags and lab credentials have been intentionally excluded.
