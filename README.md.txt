# Windows Log Analysis — Failed Login Detection

## Project Objective

This project demonstrates how to investigate failed authentication attempts using Windows Event Viewer and Windows Security Logs.

## Tools Used

* Windows 11
* Event Viewer

## Event ID Investigated

* 4625 — Failed Login Attempt

## Investigation Workflow

1. Opened Windows Security Logs
2. Filtered Event ID 4625
3. Investigated failed login event
4. Analyzed:

   * Logon Type
   * Failure Reason
   * Source IP Address
5. Documented investigation findings

## Key Findings

* Event ID 4625 indicates failed authentication.
* Logon Type 2 represents interactive local login.
* Source IP 127.0.0.1 indicates activity originated from the same machine.

## Screenshots Included

* All Security Logs
* Event ID Filter
* Failed Login Event

## Skills Learned

* Windows Event Viewer
* Security Log Analysis
* Event Filtering
* Authentication Investigation
* SOC Investigation Workflow

## Project Structure

Windows-Log-Analysis/
├── screenshots/
├── reports/
├── notes/
└── README.md

## Conclusion

This project helped build foundational SOC analyst skills by analyzing failed login events and understanding how authentication activity is recorded in Windows Security Logs.
