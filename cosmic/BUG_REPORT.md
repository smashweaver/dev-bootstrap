# Bug Report: Big White Cursor on Greeter Background and Unstyled Surfaces

## Title
Big white cursor on greeter background and unstyled surfaces (cold boot + resume)

## Description
A large white default cursor appears on unstyled surfaces in COSMIC, specifically:
- Greeter/login screen background (cold boot)
- Greeter background after resume from suspend
- Desktop background on empty workspaces

The cursor only switches to the themed cursor (Pop, size 24) once hovering over styled UI components like the password field, panel, or application windows.

## Steps to Reproduce

### Cold Boot
1. Boot Pop!_OS 24.04 with COSMIC desktop
2. Observe the login screen (greeter) background
3. Cursor appears as a large white square on the background
4. Move cursor over the password field or user icon → themed cursor appears correctly

### After Resume
1. Suspend the system
2. Resume → greeter appears
3. White cursor on background until hovering over UI elements

## Expected Behavior
The themed cursor should appear on all surfaces, including the greeter background.

## Actual Behavior
Unstyled surfaces (greeter background, desktop background) show the default white cursor. Only styled surfaces show the themed cursor.

## System Information
- **OS:** Pop!_OS 24.04 LTS
- **Kernel:** 6.18.7-76061807-generic
- **GPU:** NVIDIA GeForce GTX 1050 Ti
- **Driver:** NVIDIA 580.126.18
- **Compositor:** cosmic-comp
- **Display Server:** Wayland

## Workarounds Attempted
- `WLR_NO_HARDWARE_CURSORS=1` in `/etc/environment`
- `XCURSOR_THEME="Pop"` and `XCURSOR_SIZE="24"` in `/etc/environment`
- User-level cursor theme override at `~/.icons/default/index.theme` with `Inherits=Pop`

These work correctly for styled surfaces but do not affect unstyled surfaces like the greeter background.

## Additional Notes
- This is not GPU-specific — it's a compositor-level issue where unstyled layer-shell surfaces don't inherit cursor theming
- The white cursor disappears immediately upon hovering over any styled UI component
- This behavior is consistent on both cold boot and after resume from suspend