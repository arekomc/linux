# 🎮 OneClient in GitHub Codespaces

> My personal guide to running **OneClient** (Minecraft launcher) in a free Linux cloud desktop.
> Free. No card. Not infinite. Not fast. But it works. 😎

---

## ⚠️ Read this first

| Thing | Reality |
|---|---|
| 💸 Cost | Free (monthly hours limit, check GitHub → Settings → Billing) |
| 🖥️ GPU | **None.** Minecraft will be slow (about 10-30 FPS at best) |
| 🔑 Minecraft account | Needed to log in (Java Edition) |
| ♾️ Infinite | No. When free hours end, wait for next month |

**Save hours:** use the **2-core** machine and **Stop** the Codespace when done.

---

## 🧰 One-time setup

### 1. Make the config file

In your repo, create the file `.devcontainer/devcontainer.json` and paste this:

```json
{
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {
    "ghcr.io/devcontainers/features/desktop-lite:1": {},
    "ghcr.io/devcontainers/features/java:1": { "version": "21" }
  },
  "forwardPorts": [6080],
  "containerEnv": { "VNC_RESOLUTION": "1920x1080x24" },
  "postCreateCommand": "sudo apt-get update && sudo apt-get install -y libxkbcommon-x11-0 libxcb-cursor0 libgl1 libegl1 libvulkan1 mesa-vulkan-drivers libfontconfig1 libxi6 libxrandr2 dbus-daemon dbus-user-session"
}
```

> 💡 JSON rule: every line needs a `,` at the end **except the last one**.

### 2. Make the start script

Create a file called `start.sh` in the main folder and paste this:

```bash
#!/bin/bash
chmod +x oneclient.AppImage
DISPLAY=:1 dbus-run-session -- ./oneclient.AppImage --appimage-extract-and-run
```

### 3. Upload OneClient

Drag `oneclient.AppImage` into the file list on the left side of Codespaces.
(The name must be exactly `oneclient.AppImage`. Linux cares about capital letters!)

### 4. Create the Codespace

**Code** (green button) → **Codespaces** → **Create codespace**
Pick the **2-core** machine.

Wait until it finishes setting up. The packages install by themselves. ✅

---

## ▶️ Every time I want to play

**1.** Open my Codespace (GitHub → Codespaces → click it).

**2.** In the terminal, run:

```bash
bash start.sh
```

**3.** Open the **Ports** tab → find port **6080** → click the 🌐 globe icon.

**4.** noVNC opens in a new tab. Click **Connect**. Password: `vscode`

**5.** In noVNC, click the ⚙️ **gear** → **Scaling Mode** → **Local Scaling**
(so the window fits the screen).

**6.** In OneClient: pick **This PC** → log in with Microsoft → install a Minecraft version → Play.

---

## 🛑 When I'm done

Close OneClient, then go to **github.com/codespaces** → click `...` → **Stop codespace**.
(If I forget, it keeps using my free hours!)

---

## 🔧 If something breaks

| Problem | Fix |
|---|---|
| `Library libxkbcommon-x11.so could not be loaded` | `sudo apt-get install -y libxkbcommon-x11-0` |
| `failed to create the tray icon` / `Ksni` / `/run/user/1000/bus` | Run with `dbus-run-session` (the `start.sh` already does this) |
| `No such file or directory` | Wrong file name or folder. Run `ls` and check the name is `oneclient.AppImage` |
| Window cut off or white edges | noVNC ⚙️ → **Local Scaling**, or zoom out with `Ctrl` and `-` |
| White screen | Make sure `bash start.sh` is running. Then try: `LIBGL_ALWAYS_SOFTWARE=1 bash start.sh` |
| Packages missing after a rebuild | `sudo apt-get update` then run the big `apt-get install` command from the JSON above |
| Any other error | Copy the **whole** error text and ask Claude |

---

## 🚀 Get a bit more FPS

- Render distance: **4-6 chunks**
- Graphics: **Fast**, particles: **Minimal**, clouds: **Off**
- Use a **small game window**
- Install **Sodium** (performance mod) if the version supports it
- Close other apps in the Codespace

---

## 📝 Notes

- Rebuilding the container (`F1` → *Rebuild Container*) keeps my uploaded files but removes installed packages. The `postCreateCommand` reinstalls them.
- OneClient is open source (GPL-3.0): https://github.com/Polyfrost/OneLauncher
- Want better FPS? Run OneClient on a real PC. Even a basic laptop with Sodium beats a cloud VM with no GPU.

---

Made for me, by me (and Claude). Let's go. 🟩
