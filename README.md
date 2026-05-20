# IT-HelpDesk-Scripts
A collection of PowerShell scripts used for IT troubleshooting and automated health checks
# IT Help Desk Scripts

## Project Overview
This repository contains automated tools designed to streamline daily IT help desk operations, reduce ticket resolution times, and automate repetitive technician tasks.

### 1. IT Health Check Tool (`IT-HealthCheck.ps1`)
This PowerShell script is designed for Tier 1 technicians to run on a user's machine during a troubleshooting call. 

**What it diagnoses:**
* **Storage Space:** Instantly calculates free storage space on the primary `C:` drive to check for disk congestion.
* **Network Connectivity:** Pings core external servers (`google.com`) to confirm active internet routing.
* **System Identifiers:** Grabs the host computer name and active user profile name for asset tracking.

**How to run it:**
1. Open PowerShell as an Administrator.
2. Run the script: `.\IT-HealthCheck.ps1`
