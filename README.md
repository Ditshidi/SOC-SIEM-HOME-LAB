# SOC SIEM Home Lab (Microsoft Azure + Microsoft Sentinel)

A cloud-based Security Operations Center (SOC) home lab built in Microsoft Azure. I deliberately exposed a Windows virtual machine to the internet to attract real attackers, then sent its security logs to Microsoft Sentinel, where I query and visualize the brute-force login attempts from around the world.

## Overview

The goal of this lab was to get hands-on experience with a SIEM: collecting logs, querying them with KQL, and visualizing attacker activity.

**What I built**

* A Windows virtual machine with a public IP address, protected by a network security group
* A Log Analytics workspace to store the VM's security logs
* A Data Collection Rule (`DCR-Windows`) to forward Windows security events to the workspace
* Microsoft Sentinel connected to the workspace (2 active data connectors, 0 unhealthy)
* A custom workbook (**Windows VM Attack Map**) that plots failed login attempts on a world map

## Architecture

|Component|Azure resource|
|-|-|
|Virtual machine|`CORP-NET-EAST-1`|
|Public IP|`CORP-NET-EAST-1-ip`|
|Network security group|`CORP-NET-EAST-1-nsg`|
|Virtual network|`Vnet-soc-Lab`|
|Log Analytics workspace|`LAW-soc-Lab-0000`|
|Data collection rule|`DCR-Windows`|
|SIEM|Microsoft Sentinel (SecurityInsights solution)|
|Visualization|Windows VM Attack Map workbook|

All resources are in the resource group `RG-SOC-Lab` (East US 2).

!\[Resource visualizer](screenshots/02-network-diagram.png)

## Findings

### Brute-force attempts against the VM

Because I deliberately left the VM open to the internet, it attracted attackers quickly and received a large volume of failed logins (Windows Event ID 4625). In one 24-hour window, the query below returned **69 different usernames** targeted. The most-attacked accounts were common default names:

|Account|Failed logins|
|-|-|
|ADMINISTRATOR|22,045|
|EAST|15,302|
|Administrator|4,698|
|administrator|2,697|
|ADMIN|2,485|
|USER|2,484|
|BACKUP|2,024|

This is a typical brute-force / password-guessing pattern: attackers automatically try common usernames such as `administrator`, `admin` and `user`.

!\[Failed logins query](screenshots/05-kql-failed-logins.png)

### Attack map

The workbook geolocates the source of the failed logins. Attempts came from many countries, with the highest volumes from Taiwan, the United States and the Netherlands.

!\[Attack map](screenshots/04-attack-map.png)

### Sentinel overview

Sentinel was receiving tens of thousands of events per day, with healthy connectors and an analytics rule enabled.

!\[Sentinel overview](screenshots/03-sentinel-overview.png)

## KQL query used

Saved in [`queries.kql`](queries.kql):

```kql
SecurityEvent
| where EventID == 4625
| summarize FailedLogins = count() by Account
| order by FailedLogins desc
```

## Files in this repository

|File|Description|
|-|-|
|`RG-SOC-Lab-template.json`|ARM template exported from the resource group (subscription details removed)|
|`queries.kql`|KQL query used to analyse failed logins|
|`screenshots/`|Screenshots of the lab in Azure|

## Skills demonstrated

* Deploying and networking virtual machines in Azure
* Collecting Windows security logs with Data Collection Rules
* Using Log Analytics and Microsoft Sentinel as a SIEM
* Writing KQL queries to analyse security events
* Building and reading workbooks to visualize attacker activity
* Exporting infrastructure as an ARM template
* Documenting a project and removing sensitive data before publishing

## What I learned

\## What I learned



\- \*\*Exposed systems get attacked fast and constantly.\*\* Within hours of opening the VM to the internet, it was receiving thousands of failed logins from around the world. The attacks were automated, not targeted at me specifically.

\- \*\*Attackers rely on common usernames.\*\* The most-targeted accounts were defaults like `administrator`, `admin`, `user` and `backup`. This showed me why disabling or renaming default accounts, using strong passwords and limiting remote access (for example, restricting RDP) matter.

\- \*\*How logs flow through a SIEM.\*\* I learned how a Data Collection Rule sends Windows security events to a Log Analytics workspace, and how Microsoft Sentinel sits on top of that data to search and visualize it.

\- \*\*KQL basics.\*\* I wrote queries to filter for failed logins (Event ID 4625) and used `summarize` and `order by` to find the most-targeted accounts. Turning thousands of raw events into a short, readable table was the most useful skill I practiced.

\- \*\*Visualizing data helps spot patterns.\*\* The attack map workbook made the geographic spread of the attempts clear in a way raw logs could not.

\- \*\*Detection needs rules, not just data.\*\* Sentinel collected a lot of data, but no incidents appeared because I only had one analytics rule enabled. That showed me that collecting logs is only the first step, and that useful alerts have to be designed.

\- \*\*Protecting sensitive information.\*\* Before publishing, I removed my subscription ID, email and attacker IP addresses from the template and screenshots. This is an important habit for any public project.



\*\*Next steps:\*\* write custom analytics rules (for example, alert when one IP has many failed logins in a short time), and add a firewall rule or just-in-time access to compare how the attack volume changes.


## Notes

No incidents were triggered during this lab, so none are shown. A possible next step is to write custom analytics rules in Sentinel (for example, alerting on many failed logins from one IP) to generate incidents.

The lab VM was intentionally exposed to the internet for learning purposes. Do not copy this setup for a production system.

