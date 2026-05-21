# Sentinel Node Manager — Setup Guide

**Version:** v0.1.2
**Platform:** Windows 10 / 11 (64-bit)

---

## Table of Contents

1. [Requirements](#requirements)
2. [Step 1 — Download the installer](#step-1--download-the-installer)
3. [Step 2 — Install Docker Desktop](#step-2--install-docker-desktop)
4. [Step 3 — Open Sentinel Node Manager](#step-3--open-sentinel-node-manager)
5. [Step 4 — Set up your wallet](#step-4--set-up-your-wallet)
6. [Step 5 — Fund your wallet](#step-5--fund-your-wallet)
7. [Step 6 — Forward UDP port 7777](#step-6--forward-udp-port-7777)
8. [Step 7 — Deploy your node](#step-7--deploy-your-node)
9. [Step 8 — Keep it running](#step-8--keep-it-running)
10. [Troubleshooting](#troubleshooting)

---

## Requirements

Before you start, make sure you have the following:

- **Windows 10 or 11 (64-bit)** — Home or Pro editions both work
- **Docker Desktop for Windows** — free to download, must be running every time you deploy or run a node
- **Router access** — you need to log in and forward UDP port 7777
- **DVPN ($P2P) tokens** — needed to register your node on-chain (around 0.01 DVPN covers the gas fee)
- **At least 2 GB free RAM**

---

## Step 1 — Download the installer

1. Go to the [v0.1.2 release page](https://github.com/sentinel-official/node-deployer-experimental/releases/tag/v0.1.2) on GitHub.
2. Under Assets, download **Sentinel-Node-Manager-Setup-0.1.2.exe**.
3. Double-click the downloaded file and follow the installer prompts.

> ⚠️ **SmartScreen warning:** Windows may block the installer. The app is unsigned in experimental builds. Click **"More info"** then **"Run anyway"** to proceed.

> 📸 Screenshot: Windows SmartScreen dialog showing "More info" link and "Run anyway" button

> 📸 Screenshot: Installer wizard first screen showing the Sentinel Node Manager setup window

---

## Step 2 — Install Docker Desktop

1. Go to [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) and download the Windows installer.
2. Run the installer and accept the default settings.
3. Restart Windows when prompted.
4. After restart, open Docker Desktop from the Start Menu.
5. Wait for Docker to fully start. The icon in your system tray turns **green** when it is ready.

> ⚠️ **Keep Docker running:** Docker Desktop must be open every time you want to deploy or run a node. If it is not running, the Node Manager shows an "Engine not running" error.

> 📸 Screenshot: System tray area showing the Docker Desktop icon with green status

> 📸 Screenshot: Docker Desktop main window showing the engine running state

---

## Step 3 — Open Sentinel Node Manager

1. Find **Sentinel Node Manager** in your Start Menu, or use the desktop shortcut created during install.
2. Open the app. On first launch it asks whether you want to create a new wallet or restore an existing one.

> 📸 Screenshot: Node Manager first-launch screen showing "Create new wallet" and "Restore wallet" options

---

## Step 4 — Set up your wallet

**If you are new to Sentinel:**

1. Click **"Create new wallet"**.
2. The app shows you a 24-word recovery phrase.

> ⚠️ **Back up your recovery phrase now.** Write down all 24 words in order and store them somewhere safe offline. This is the only way to recover your wallet if you ever lose access to this device. Never share these words with anyone.

**If you already have a Sentinel wallet with DVPN tokens:**

1. Click **"Restore wallet"**.
2. Enter your 24-word recovery phrase to restore access.

> 📸 Screenshot: 24-word recovery phrase screen (blur or redact the actual words, show the layout and the backup warning UI)

> 📸 Screenshot: Wallet section showing the sent1... address and balance after wallet creation

---

## Step 5 — Fund your wallet

1. Open the **Wallet** section in the app. Your wallet address starts with `sent1...`.
2. Copy that address.
3. Send DVPN tokens to it from an exchange or any wallet that supports the Sentinel chain. Around **0.01 DVPN** is enough to cover the gas fee for on-chain registration.
4. The app shows your balance. Wait 1-2 minutes after the transaction confirms and check again.

> ⚠️ Make sure you send to the exact `sent1...` address shown in the app. Tokens sent to the wrong address cannot be recovered.

> 📸 Screenshot: Wallet section showing a funded DVPN balance with the full sent1... address visible

---

## Step 6 — Forward UDP port 7777

Your node needs to be reachable from the internet. You do this by creating a port forwarding rule on your router.

**First, find your PC's local IP address:**

Open Command Prompt (search "cmd" in the Start Menu) and run:

```
ipconfig
```

Look for **IPv4 Address** under your active network adapter. It will look something like `192.168.1.x`.

**Then set up port forwarding on your router:**

1. Open a browser and go to `192.168.1.1` or `192.168.0.1`. Check the label on your router if you are unsure of the address.
2. Log in with your router credentials.
3. Find the **Port Forwarding** section. On some routers this is called Virtual Server or NAT.
4. Create a new rule with these settings:
   - Protocol: **UDP**
   - External Port: **7777**
   - Internal Port: **7777**
   - Internal IP: **your PC's IPv4 address**
5. Save the rule.

> ⚠️ **CGNAT:** If you are on a 4G, 5G, or some cable ISP connection, your provider may use CGNAT (Carrier-Grade NAT). CGNAT blocks inbound port forwarding. Contact your ISP to confirm. If you are behind CGNAT, you will not be able to run a publicly reachable node without a dedicated IP.

> 📸 Screenshot: Command Prompt showing ipconfig output with the IPv4 Address line highlighted

> 📸 Screenshot: Router admin panel showing a completed port forwarding rule for UDP port 7777 (use a generic router UI, redact login credentials)

---

## Step 7 — Deploy your node

1. In the Node Manager, click **Deploy Local**.
2. Set your **moniker** — this is the name your node shows on the Sentinel Network. Choose anything you like.
3. Set your **pricing**. The default values are fine to start. You can adjust them later.
4. Click **Deploy**.
5. The app downloads and builds the node Docker image. This takes **5-15 minutes** on first deploy. Progress is shown on screen.
6. Do not close the app during this process.
7. Once complete, your node appears in the **Nodes** list with status **Online**.

> ℹ️ The Docker image only needs to download once. Subsequent deploys and restarts are much faster.

> 📸 Screenshot: Deploy Local screen showing the moniker and pricing fields before clicking Deploy

> 📸 Screenshot: Deploy progress screen showing the Docker image download and build in progress

> 📸 Screenshot: Nodes list showing the newly deployed node with a green "Online" status badge

---

## Step 8 — Keep it running

- Leave **Docker Desktop** running in the background.
- Leave the **Node Manager** running or minimised to the system tray.
- Your node earns **$P2P tokens** whenever someone connects through it.
- Check the **Nodes screen** for session stats and earnings.

> 📸 Screenshot: Nodes screen showing session stats, active connections, and earnings balance

---

## Troubleshooting

### "Engine not running" error when deploying

Docker Desktop is not running. Open Docker Desktop from the Start Menu and wait for the icon in the system tray to turn green before trying again.

---

### Node shows as unreachable after deploy

UDP port 7777 is not reachable from the internet. Check your port forwarding rule — confirm the protocol is set to UDP and the internal IP matches your PC's current local IP address. Use an online UDP port checker to verify port 7777 is open from the outside.

Some ISPs use CGNAT, which blocks port forwarding entirely. Contact your ISP if you suspect this is the case.

---

### Wallet balance shows 0 after sending DVPN

The app polls the chain on a schedule. Wait 1-2 minutes after the transaction confirms on-chain and check again. Make sure you sent to the correct `sent1...` address shown in the Wallet section.

---

### SmartScreen blocks the installer

The app is not code-signed in experimental builds. When the SmartScreen dialog appears, click **"More info"** and then **"Run anyway"** to proceed.

---

### Node stuck on "Syncing" after deploy

Restart Docker Desktop, then click the **Restart** button on your node inside the app. If the issue persists, fully close Docker Desktop, reopen it, wait for the green icon in the system tray, and restart the node again.

---

### "Deployment failed: validating rpc config" error

This is a known issue in v0.1.2. The RPC addresses stored in the app settings are missing explicit port numbers, which the node binary requires.

**Fix:**

1. Close the Node Manager app completely.
2. Open File Explorer and type `%APPDATA%\sentinel-node-manager` in the address bar, then press Enter.
3. Open `settings.json` with Notepad.
4. Find the `rpcUrls` section. Each URL looks like `"https://rpc-sentinel.busurnode.com"`.
5. Add `:443` to the end of every URL so they look like `"https://rpc-sentinel.busurnode.com:443"`.
6. Save the file and reopen the Node Manager.
7. Try deploying again.

> ⚠️ Make sure every URL in the list has `:443` added. Missing even one will cause the error to repeat.

---

### "Unable to open database file" error during deploy

This usually appears after a previous failed deploy left stale data behind. The app will clean up the failed node entry automatically. Simply click **Deploy Local** again to start a fresh deploy.

If the error repeats, close the app, open `%APPDATA%\sentinel-node-manager\nodes\` in File Explorer, and delete any folders that do not correspond to a node currently showing in the app. Reopen the app and deploy again.

---

### Deploy appears to fail but node shows Online

The first deploy can take 5-15 minutes while Docker downloads and builds the node image. If the app shows an error but the Nodes screen then shows your node as Online, the deploy succeeded. The error was from an earlier attempt in the same session.

---

*Sentinel Node Manager v0.1.2 — Experimental build*
*Sentinel Network — open decentralized infrastructure*
*[sentinel.co](https://sentinel.co) | [GitHub Release](https://github.com/sentinel-official/node-deployer-experimental/releases/tag/v0.1.2)*
