# Task 3: Basic Vulnerability Scan on Local PC

## Objective

The objective of this task was to perform a basic vulnerability assessment on a local machine using a free vulnerability scanner and identify potential security issues.

## Tool Used

* Nessus Essentials
* Scanner Type: Basic Network Scan

## Target

* Local Machine IP Address: 10.45.183.7

## Procedure

### Step 1: Install Nessus Essentials

Download and install Nessus Essentials from the official Tenable website. After installation, the vulnerability plugins were downloaded and initialized.
download from here
https://www.tenable.com/products/nessus/nessus-essentials

### Step 2: Configure Scan Target

The local machine IP address was identified and configured as the scan target.

Target:
10.45.183.7

### Step 3: Create a Basic Network Scan

A new Basic Network Scan was created in Nessus and configured to scan the local machine.

### Step 4: Run Vulnerability Scan

The scan was launched and allowed to complete successfully.

### Step 5: Review Scan Results

After completion, the vulnerability report was reviewed to analyze detected issues and their severity levels.

## Scan Results

| Severity      | Count |
| ------------- | ----- |
| Critical      | 0     |
| High          | 0     |
| Medium        | 0     |
| Low           | 0     |
| Informational | 86    |

### Identified Findings

The scan primarily identified informational findings including:

* SMB Service Information
* HTTP Service Detection
* SSL/TLS Service Detection
* Operating System Fingerprinting
* DNS Information
* Network Port Enumeration
* MySQL Service Detection
* VMware Service Detection
* Netstat Port Scanner Results

No critical, high, medium, or low severity vulnerabilities were detected.

## Mitigation Recommendations

Although no serious vulnerabilities were identified, the following security practices are recommended:

1. Keep Windows operating system updated with the latest security patches.
2. Disable unnecessary services and applications.
3. Restrict unused network ports.
4. Maintain Windows Firewall protection.
5. Use strong passwords and multi-factor authentication where possible.
6. Perform regular vulnerability assessments.

## Conclusion

A vulnerability assessment was successfully performed using Nessus Essentials. The scan completed successfully and identified 86 informational findings. No critical, high, medium, or low severity vulnerabilities were detected. The results indicate that the system currently has no significant vulnerabilities identified by the scanner. Regular updates, system hardening, and periodic vulnerability scans are recommended to maintain system security.
