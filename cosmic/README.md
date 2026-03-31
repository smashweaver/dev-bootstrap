# COSMIC Cursor Troubleshooting

## System Configuration
- **OS:** Pop!_OS 24.04 LTS
- **Kernel:** 6.18.7-76061807-generic
- **GPU:** NVIDIA GeForce GTX 1050 Ti
- **Driver:** NVIDIA 580.126.18

## Issue & Resolution
**Problem:** A large white square/cursor appearing on unstyled surfaces (greeter, new terminal windows, desktop background) due to NVIDIA hardware cursor rendering bugs in the COSMIC compositor.

**Status:** ✅ RESOLVED (2026-04-01)

**Successful Fix:**
1. **Disable Hardware Cursors:** Added `WLR_NO_HARDWARE_CURSORS=1` to `/etc/environment`.
2. **User-Level Theme Override:** Created `~/.icons/default/index.theme` with `Inherits=Pop`.
3. **System-Wide Defaults:** Maintained `XCURSOR_THEME=Pop` and `XCURSOR_SIZE=24` in `/etc/environment`.

**Failed Approaches:**
- **Systemd greeter drop-in** (`cosmic-greeter.service.d`) — Set cursor env vars for the greeter service, but didn't work because the greeter background is an unstyled surface that doesn't inherit cursor theming.
- **Explicit `XCURSOR_PATH` overrides** — Made the issue worse by breaking cursor lookup paths.

**Note:** The brief white cursor on the unstyled greeter background is a known limitation of the COSMIC compositor. Cursor theming only applies once hovering over styled UI components. This is expected to be resolved by the Pop!_OS COSMIC desktop team in a future update.

## Scripts

### `cosmic-cursor`
Applies or verifies the fix for the NVIDIA hardware cursor bug.

**Usage:**
```bash
sudo ./cosmic-cursor apply   # Apply the fix (default if no command given)
./cosmic-cursor check        # Verify current configuration (no sudo needed)
./cosmic-cursor help         # Show usage information
```

**`apply` command:**
1. Creates a backup of `/etc/environment` at `/etc/environment.bak` (if one doesn't exist)
2. Sets the following variables in `/etc/environment`:
   - `XCURSOR_THEME="Pop"`
   - `XCURSOR_SIZE="24"`
   - `WLR_NO_HARDWARE_CURSORS="1"`
3. Creates a user-level cursor theme override at `~/.icons/default/index.theme` (respects `SUDO_USER` when run via `sudo`)
4. Verifies the Pop cursor theme is installed at `/usr/share/icons/Pop/cursors/`

**`check` command:**
Verifies that all cursor configuration is correct:
- Checks `/etc/environment` for the three required variables
- Checks that `~/.icons/default/index.theme` exists and inherits `Pop`
- Checks that the Pop cursor theme is installed
- Reports pass/fail for each check and whether the fix needs to be applied

**Expected `/etc/environment` after fix:**
```bash
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin"
XCURSOR_THEME="Pop"
XCURSOR_SIZE="24"
WLR_NO_HARDWARE_CURSORS="1"
```

**Next steps after `apply`:** Log out and back in, or reboot for changes to take full effect.



## How to Revert to Default
To undo all changes and return to stock Pop!_OS 24.04:

```bash
# 1. Remove greeter drop-in (if it exists)
sudo rm -rf /etc/systemd/system/cosmic-greeter.service.d/
sudo systemctl daemon-reload

# 2. Restore default system theme
sudo rm -f /usr/share/icons/default/index.theme
echo -e "[Icon Theme]\nInherits=Pop" | sudo tee /usr/share/icons/default/index.theme

# 3. Remove x-cursor-theme alternative
sudo update-alternatives --remove x-cursor-theme /usr/share/icons/Pop/cursor.theme 2>/dev/null || true

# 4. Reset /etc/environment to default PATH only
echo 'PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin"' | sudo tee /etc/environment

# 5. Remove user-level override
rm -rf ~/.icons/default

# 6. Reboot
sudo reboot
```
