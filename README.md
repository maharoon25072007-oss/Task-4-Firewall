# Task 4: Setup and Use a Firewall on Windows

## 1. Objective
To configure and test basic firewall rules to allow or block network traffic using Windows Defender Firewall.

## 2. Tools Used
- Windows 11
- Windows Defender Firewall
- Windows PowerShell 5.1

## 3. Introduction
A firewall is a network security system that monitors incoming and outgoing network traffic.

It allows or blocks traffic based on predefined security rules.

## 4. Implementation

### Step 1: Open Firewall
Opened Windows Defender Firewall with Advanced Security using `wf.msc`.

### Step 2: Check Existing Rules
Viewed existing inbound and outbound firewall rules.

### Step 3: Create Blocking Rule
Created a new inbound firewall rule with these settings:

- Rule Name: Block Telnet Port 23
- Protocol: TCP
- Local Port: 23
- Action: Block
- Profiles: Domain, Private, Public

### Step 4: Verify Rule
Used PowerShell commands:

powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23"


powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23" | Get-NetFirewallPortFilter


The output confirmed that the rule was enabled and configured to block inbound TCP traffic on port 23.

### Step 5: Test
Checked whether a service was listening on port 23.

No listening service was found. Therefore, a live connection-blocking test was not performed.

### Step 6: Remove Rule
Removed the test rule using:

powershell
Remove-NetFirewallRule -DisplayName "Block Telnet Port 23"

Verified that the rule was successfully removed.

## 5. Inbound and Outbound Rules

- Inbound rules control incoming network traffic.
- Outbound rules control outgoing network traffic.

## 6. Conclusion

Successfully created, verified, and removed an inbound firewall rule using Windows Defender Firewall.

This task provided practical knowledge of firewall configuration, port filtering, and network security.
