# Getting Started

Get from an empty Raspberry Pi or Linux server to your first useful GODSEYE view. Allow time for discovery to collect real data; a fresh installation starts with no customers or devices.

## 1. Prepare the host

Use a supported Raspberry Pi OS, Debian, or Ubuntu-style Linux system with systemd. An SSD or NVMe drive is recommended for continuous monitoring. Put the appliance on a trusted LAN or VPN; do not expose it directly to the public Internet. Download the current [server bundle](https://github.com/msapgroup/Godseye/releases/latest) before installing. Check the asset name on the release page; the example below uses v4.31.0.

## 2. Install

Extract the downloaded server ZIP and run its included installer:

```bash
mkdir -p ~/godseye
unzip ~/Downloads/GODSEYE-v4.31.0-with-agent.zip -d ~/godseye
cd ~/godseye
chmod +x install.sh
sudo ./install.sh --fresh
```

If the release ZIP has a different name or extracts into a subfolder, adjust the path and change into the directory containing `install.sh`.

Open `http://YOUR-GODSEYE-IP:8080` from a trusted device. The initial username is **admin**. There is **no default admin password**; create it on the first-run setup page. Configure HTTPS through the included reverse-proxy helper when appropriate.

## 3. Make the first workspace useful

1. Sign in and check **System Health** for service and scanner status.
2. Open **Devices** and let discovery populate the inventory. Give known devices friendly names and classifications.
3. Open **Dashboard** and **Network Map** to compare device totals, status, and relationships.
4. Set up monitoring and investigate a finding before turning it into a ticket.
5. Add a customer in **CRM** and, if useful, link it to a GODSEYE site.
6. Open the **Knowledge Base** to see the included Outlook setup article, then add a repeatable fix of your own.
7. In **System Health → Full Backup & Server Restore**, export a full backup ZIP and store it securely.

![GODSEYE device inventory](https://raw.githubusercontent.com/msapgroup/Godseye/main/docs/screenshots/v431-devices-guide.png)

*This image uses representative sample data; your inventory will reflect your own environment.*

## 4. Add Windows computers or another site

For Windows event findings and consent-based remote support, install the [Windows Agent](https://github.com/msapgroup/Godseye#remote-access) and enroll the computer. To connect another GODSEYE appliance, use [Manage Your Workspace](Manage-Your-Workspace#connect-another-godseye-site); your VPN connectivity is set up outside GODSEYE.

## Updating an existing appliance

Extract the current server package into a temporary directory, then run `chmod +x install.sh` and `sudo ./install.sh --upgrade`. The installer preserves data and configuration and performs migration and backup checks. Keep a verified full backup before a major change.

**Next:** [Explore GODSEYE](Explore-GODSEYE) · [Help and Troubleshooting](Help-and-Troubleshooting) · [Home](Home)