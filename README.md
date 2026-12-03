# Virtual Heart — Linux Startup / Plymouth Splash Screen

Modernised neon-cyber splash theme replacing the legacy
47-frame line-art animation with a single high-resolution
"Virtual Heart" avatar logo, smooth float + heartbeat pulse
animation, and a dark neon background.

## Files in this folder
- `smk/` — Plymouth theme sources (installed to `/usr/share/plymouth/themes/smk/`)
  - `smk.plymouth` — theme metadata
  - `smk.script`   — splash animation script (float + pulse)
  - `preview.script` — plymouthd preview mode script
  - `command.txt`  — install / test commands
  - `bg.png`       — full-screen dark background (from your new logo)
  - `logo.png`     — neon avatar emblem (without text)
  - `preview-logo.png` — avatar with "VIRTUAL HEART" text (for previews)
- `smk_legacy/` — original 47-frame animation (kept for reference)

## Install
```bash
cd myLinuxSplashScreen
sudo cp -r smk /usr/share/plymouth/themes/
sudo plymouth-set-default-theme smk -R
sudo update-initramfs -u
```

## Test without rebooting
```bash
sudo plymouthd && sudo plymouth show-splash && sleep 5 && sudo plymouth --quit
```

Preview the new logo:
- `ORGINAL Virtual Heart_ Neon Cyber Avatar.png` — full 1254×1254 artwork
- `virtual-heart-avatar-emblem-512.png` — emblem only
- `virtual-heart-avatar-with-text-512.png` — emblem + "VIRTUAL HEART" text
