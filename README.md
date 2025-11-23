# Blockvia HOST

Blockvia HOST is a desktop launcher for managing **Minecraft Java** and **Minecraft Bedrock** servers on your own PC or private hosting. It makes it easy to create servers, start and stop them, manage worlds, create backups, and (optionally) open your server to the internet through a VPS.

---

## Quick overview

- Create **Java** and **Bedrock** servers for multiple versions with just a few clicks.
- Download official server files directly from Mojang / Bedrock sources.
- Manage more than one server for the same version (for example multiple 1.21 servers).
- Built‑in console to see server logs and send commands.
- World management: reset world, create compressed backups, upload your own worlds.
- Upload texture packs and automatically link them to Java servers.
---

## Requirements

For normal users (using `setup-blockvia-X.Y.Z.exe`):

- **Windows 10 or Windows 11 (64‑bit)**.
- Stable internet connection when:
  - Installing a Java / Bedrock server for the first time (downloads server files).
  - Auto‑installing Java Runtime (if you don’t already have Java installed).
- Enough free disk space:
  - At least **1–2 GB** recommended for Minecraft worlds and backups.

> Note: Blockvia HOST can download and install a local Java Runtime inside its own data folder, or you can use an existing Java installation on your PC.

---

## How to use

### 1. Install Blockvia HOST

1. Run the installer file `setup-blockvia-*.exe`.
2. Read and accept the terms (EULA).
3. Choose the installation folder.
4. Finish the wizard and keep **Run Blockvia HOST** enabled to start the app immediately.

### 2. Create a new Java server

1. Open the **Java** tab from the left sidebar.
2. In **Create a new Java server**, choose the Minecraft version you want (for example `1.21.1`).
3. Click **Install server** and wait until the progress bar reaches 100%.
4. When the download finishes, the new server will appear under **Installed Java servers**.

### 3. Create a new Bedrock server

1. Open the **Bedrock** tab.
2. Choose the Bedrock version you want.
3. Click **Install server** and wait for the download to complete.

### 4. Start and stop a server

1. In the Java or Bedrock tab, select a server from the installed list.
2. Click **Open server** to open the management view.
3. Use **Start server** and **Stop server** to control the server.
4. The **Console** tab shows live output. You can type commands such as:

   ```
   op YourPlayerName
   stop
   whitelist add YourPlayerName
   ```

### 5. Manage your world

In the **Server actions** section you can:

- **Reset world** – delete the current world and generate a new one with the same settings.
- **Create a world backup** – save a compressed backup of the current world.
- **Upload world** – select an existing world folder from your PC and replace the current world.

### 6. Playing with friends (LAN / online)

Blockvia HOST helps you run a Minecraft server on **your own machine**. How you share access to that server (local network, port forwarding, external tools, etc.) is up to you.

> Important: sharing your server IP or domain is **your own responsibility**. Blockvia HOST and its developers are not responsible for attacks, data loss, or any issues caused by exposing your server to the internet.

---

## Support & community

If you need help, want to suggest new features, or just chat with other users, join the official Discord server:

👉 **Discord:** https://discord.gg/UsmMByY6tT

---

> Blockvia HOST is a tool for managing **your own** servers only. You are responsible for protecting your server, following Mojang/Microsoft terms, obeying local laws, and respecting your hosting or network provider rules. Always keep backups of your important worlds and configuration files.
