# Home SOC Lab: Windows Endpoint Monitoring with Sysmon and Wazuh

A virtual Security Operations Center (SOC) lab built in VirtualBox. A Windows 11 endpoint records detailed system activity with **Sysmon**, and a **Wazuh** server on Ubuntu collects, analyzes and displays it.

This write-up covers the build, the problems I ran into, and how I solved them.

## Contents

1. [Objectives](#objectives)
2. [Lab architecture](#lab-architecture)
3. [Build the virtual machines](#1-build-the-virtual-machines)
4. [Fix Windows network connectivity](#2-fix-windows-network-connectivity)
5. [Install and configure Sysmon](#3-install-and-configure-sysmon)
6. [Install the Wazuh server](#4-install-the-wazuh-server)
7. [Fix the Ubuntu IP address](#5-fix-the-ubuntu-ip-address)
8. [Connect Windows to Wazuh](#6-connect-windows-to-wazuh)
9. [Test the pipeline](#7-test-the-pipeline)
10. [Troubleshooting summary](#troubleshooting-summary)
11. [Lessons learned](#lessons-learned)
12. [Next steps](#next-steps)

## Objectives

- Build a lab, kept off the home network,  for practicing detection and alert triage
- Collect detailed Windows telemetry with Sysmon
- Forward that telemetry to a SIEM (Security Information and Event Management) platform
- Generate a test event to check the path from endpoint to dashboard
- Practice troubleshooting networking, storage and service problems

## Lab architecture

```mermaid
flowchart LR
    subgraph NAT["VirtualBox NAT Network (10.0.2.0/24)"]
        W["Windows 11 Enterprise<br/>Sysmon + Wazuh agent<br/>10.0.2.3"]
        U["Ubuntu Server<br/>Wazuh server, indexer, dashboard<br/>10.0.2.4"]
    end
    W -- "events (agent)" --> U
    W -- "HTTPS 443 (browser)" --> U
    NAT --> I((Internet))
```

| Component | Purpose |
|---|---|
| VirtualBox | Hypervisor that runs the virtual machines |
| Windows 11 Enterprise VM | The monitored endpoint |
| Sysmon | Logs process creation, network connections, file changes and more to the Windows event log |
| Ubuntu Server VM | Hosts the Wazuh central components (version 4.14) |
| Wazuh agent | Reads logs on Windows and sends them to the server |
| Wazuh server, indexer, dashboard | Analyze events against rules, store alerts and display them |

The addresses above are private lab addresses that only exist inside the virtual network.

## 1. Build the virtual machines

1. Downloaded and installed VirtualBox.
2. Downloaded a Windows 11 Enterprise ISO.
3. Created a Windows 11 VM and assigned its virtual hardware (CPU, memory and disk).
4. Attached the lab VMs to a **NAT Network** so they can reach each other and the internet.

> **NAT is not the same as NAT Network.** In VirtualBox, plain **NAT** gives each VM internet access but keeps the VMs apart. A **NAT Network** puts them on a shared virtual subnet, which this lab needs.

To create one: **File → Tools → Network Manager → NAT Networks → Create**, leave DHCP enabled, then select it under each VM's **Settings → Network**.

## 2. Fix Windows network connectivity

**Symptom:** GitHub would not load in the Windows VM.

**First theory:** a DNS problem.

**Actual cause:** IPv4 was not reaching the gateway. I had manually set a static address (`10.10.10.20`, gateway `10.10.10.1`) that did not belong to the network the VM was connected to. Traffic was being sent to a gateway that wasn't there.

![Windows Ethernet settings showing the incorrect manual IP configuration](images/01-windows-static-ip.png)

**Fix:** set the adapter back to automatic (DHCP) addressing, so it receives an address, gateway and DNS server that match the virtual network. In Windows: **Settings → Network & internet → Ethernet → IP assignment → Edit → Automatic (DHCP)**, and do the same for DNS.

**How to diagnose this next time**, working from the inside out:

```powershell
ipconfig /all                  # Is the address in the expected range?
ping <gateway-ip>              # Can I reach the gateway?
ping 1.1.1.1                   # Can I reach the internet by IP?
nslookup github.com            # Does name resolution work?
```

If reaching an IP address fails, the problem is below DNS.

## 3. Install and configure Sysmon

**Sysmon (System Monitor)** is a Microsoft Sysinternals tool. It runs as a service and driver and records far more detail than default Windows logging, such as full command lines and parent processes.

1. Downloaded Sysmon and a Sysmon configuration file.
2. Put the configuration file (`sysmonconfig.xml`) in the same folder as Sysmon.
3. Opened **PowerShell as Administrator** and moved to that folder.
4. Installed Sysmon:

```powershell
.\Sysmon64.exe -accepteula -i
```

`-accepteula` accepts the license and `-i` installs the service and driver.

### Problem: the first install did not work

```
service runtime error: StartServiceCtrlDispatcher failed: IO error in winapi call
```

`StartServiceCtrlDispatcher` is the Windows call a service makes to connect to the Service Control Manager. It typically fails when a service program is run directly from a console instead of being started by Windows. Running the install command with its switches worked.

![Successful Sysmon installation, with the earlier error visible at the top](images/02-sysmon-install.png)

I then opened **Services** and searched for Sysmon to confirm it was installed.

### Apply the configuration file

The configuration file controls which events Sysmon records and which it ignores.

```powershell
.\Sysmon64.exe -c .\sysmonconfig.xml
```

My first attempt used `sysmon -c`, which PowerShell did not recognize. PowerShell does not run programs from the current folder unless the path starts with `.\`, and the file is named `Sysmon64.exe`.

![Command not recognized, followed by a successful configuration update](images/03-sysmon-config.png)

## 4. Install the Wazuh server

I created an **Ubuntu Server** VM. The Wazuh central components run on Linux, and the server edition has no desktop, which leaves more memory for Wazuh.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

The `-a` option installs the server, indexer and dashboard on one machine. The installer prints an `admin` password at the end. **Store it in a password manager and never commit it to a repository.** The `wazuh-install-files.tar` file it creates also holds keys and passwords, so keep that out of Git too.

### Problem: the installation failed

The dashboard step failed and the installer removed what it had installed. An early attempt looked like this:

![A failed installation attempt at the dashboard step](images/04-first-install-failure.png)

On a later attempt, the log showed the reason: `No space left on device`.

![Installer log showing the disk ran out of space](images/05-disk-full.png)

**Cause:** the root filesystem was only about 29 GB, even though the virtual disk was set to 80 GB. Ubuntu Server's guided LVM setup can leave part of the disk unallocated.

**Fix:** enlarge the virtual disk if needed, then grow the layers inside Ubuntu:

```bash
lsblk                                                  # find the LVM partition
sudo growpart /dev/sda 3                               # grow the partition
sudo pvresize /dev/sda3                                # grow the LVM physical volume
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv # grow the volume and filesystem
df -h /                                                # confirm the new size
```

`NOCHANGE` from `growpart` means the partition already fills the disk, so continue with the next command.

Then I cleaned up and reinstalled:

```bash
sudo apt clean
sudo bash ./wazuh-install.sh -u   # remove the partial install
sudo bash ./wazuh-install.sh -a   # install again
```

After installing, I checked that the dashboard service was running and listening on port 443:

```bash
sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard
sudo ss -tlnp | grep 443
```

![Wazuh dashboard service active and listening on port 443](images/06-services-running.png)

## 5. Fix the Ubuntu IP address

**Symptom:** the dashboard was running, but Windows could not open it.

![Windows connection test to the old Ubuntu address failing](images/07-connection-test.png)

**Cause:** Windows was on `10.0.2.x`, while Ubuntu had a hard-coded address of `10.10.10.10` in its Netplan file, `/etc/netplan/50-cloud-init.yaml`. This was the same kind of mistake as the Windows problem above.

![Netplan file with the static address](images/08-netplan-static.png)

**Fix:** I replaced the static settings with DHCP.

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

![Netplan file changed to DHCP](images/09-netplan-dhcp.png)

```bash
sudo netplan apply
hostname -I        # confirm the new address
```

I could then log in to the dashboard from the Windows VM at `https://<ubuntu-ip>`. The browser warns about the certificate because Wazuh uses a self-signed one.

## 6. Connect Windows to Wazuh

### Deploy the agent

In the dashboard, I chose **Deploy new agent → Windows**, entered the Ubuntu server's address, and ran the generated command in an administrator PowerShell window. Then I started the service:

```powershell
NET START Wazuh
```

### Forward Sysmon events

The agent needs to be told to read the Sysmon log. I opened its configuration file:

```powershell
notepad "C:\Program Files (x86)\ossec-agent\ossec.conf"
```

I added this block just above the closing `</ossec_config>` tag:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

![The agent configuration file, showing where the block is added](images/10-ossec-conf.png)

- `location` is the name of the Windows event channel to read.
- `eventchannel` is the format Wazuh uses for Windows event channels.

Restart the agent to apply the change:

```powershell
Restart-Service -Name wazuh
```

## 7. Test the pipeline

First, I confirmed that the agent was running and reading the Sysmon channel:

```powershell
Get-Service wazuh
Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.log" -Pattern "Sysmon"
```

Then I created a harmless test event:

```powershell
powershell.exe -EncodedCommand dwBoAG8AYQBtAGkA
```

The string is `whoami` encoded in Base64 (UTF-16LE). Attackers often encode PowerShell commands to hide what they do, so this is a safe way to imitate suspicious behavior.

![Agent running, reading the Sysmon channel, and the encoded test command](images/11-agent-and-test-event.png)

| MITRE ATT&CK technique | Why it relates to the test |
|---|---|
| T1059.001, PowerShell | The command runs through PowerShell |
| T1027, Obfuscated Files or Information | The command is encoded |
| T1033, System Owner/User Discovery | `whoami` identifies the current user |

To find the event, open **Threat Hunting → Events**, set the time range to cover the test, and search:

```
data.win.system.channel: "Microsoft-Windows-Sysmon/Operational"
```

Useful fields to review are `data.win.eventdata.commandLine`, `data.win.eventdata.parentImage`, `rule.id`, `rule.level` and `rule.description`.

The overview below shows the dashboard receiving and classifying alerts:

![Wazuh Threat Hunting overview](images/12-wazuh-dashboard.png)

## Troubleshooting summary

| Problem | Cause | Fix |
|---|---|---|
| GitHub would not load on Windows | Static IP and gateway did not match the network | Switch to DHCP |
| `StartServiceCtrlDispatcher failed` | Sysmon program did not start correctly as a service | `.\Sysmon64.exe -accepteula -i` |
| `sysmon` not recognized | Wrong name and no `.\` prefix | `.\Sysmon64.exe -c .\sysmonconfig.xml` |
| Wazuh install failed | Root volume ran out of space | Extend the LVM volume and reinstall |
| Dashboard unreachable | Ubuntu had a static IP on another subnet | Change Netplan to DHCP |

## Lessons learned

- **Check IP settings before blaming DNS.** Address, subnet and gateway come first.
- **A bigger virtual disk is not automatically usable space.** The partition, LVM volume and filesystem each have to grow.
- **Read the log above the last error.** The disk space message explained the failed install.
- **Test each link separately:** Sysmon, then the agent, then the server, then the dashboard.
- **Verify downloaded tools.** `Get-AuthenticodeSignature .\Sysmon64.exe` should report a valid Microsoft signature.

## Next steps

- Add a Kali Linux VM to simulate attacks such as port scans and failed logins
- Write custom Wazuh rules in `local_rules.xml`
- Reserve a fixed address for the Wazuh server inside the NAT Network's range, so agents don't lose it
- Take VM snapshots before testing changes

---

*This lab is for learning. Run attack simulations only against systems you own or have permission to test. Screenshots have usernames and computer names redacted.*
