---
title: "🖱️ Mouse & Keyboard Issues"
description: "Known issues that can cause unexpected mouse or keyboard behavior in Star Citizen on Linux + troubleshooting steps to resolve them"
parent: "Troubleshooting"
nav_order: 3
md_message: "You are viewing raw source files... Go to https://wiki.starcitizen-lug.org/ to use the wiki!"
---

# 🖱️ Mouse & Keyboard Issues

## News
{% include news_section.html category="mouse-keyboard-issues" %}

## Mouse/Cursor warp issues and view snapping in interaction mode
*This issue can also manifest as some main menu buttons not working due to the cursor actually being offset*

Workarounds to try:
- LUG [Wine Wayland](/Tips-and-Tricks#wine-wayland) helps mitigate this for some
- In the RSI Launcher > Settings > Notifications turn off the overlay
- Display scaling beyond 100% may exacerbate the issue
- Enable the software cursor in a [USER.cfg](/Tips-and-Tricks#usercfg) file with `pl_pit.forceSoftwareCursor = 1`. Confirmed working on Ubuntu 26.04 / Gnome Wayland (game running through XWayland), NVIDIA RTX 4070 Ti with driver 595 and the LUG wine runner 11.21, where interaction mode, kiosks and inventory screens were unusable without it
  - Side effect: faint "ghost" copies of the cursor may appear in some UI screens. Clicks still work normally
- Switching to an alternate desktop environment may help; most Gnome users don't seem to experience this issue as severely
- You may try building xwayland with [this patch](https://github.com/Nobara-Project/rpm-sources/blob/main/baseos/xorg-x11-server-Xwayland/xwayland-pointer-warp-fix.patch) applied. If using KDE and patching xwayland, you will also need to install [Gamescope](/Tips-and-Tricks#gamescope) and use the `--force-grab-cursor` option


## Mouse/Cursor restricted to a region smaller than the display, or clicks offset from cursor
- Create [USER.cfg](/Tips-and-Tricks#usercfg) in the LIVE, PTU, EPTU, TECH-PREVIEW directory
 ```
 #set to your display resolution) tech support
 r_width = 3440
 r_height = 1440
 ```
- Hyprland users: Try using the in-game fullscreen option instead of the Hyprland equivalent.


## Multiple cursors in game UI
Contribute to [STARC-197300](https://issue-council.robertsspaceindustries.com/projects/STAR-CITIZEN/issues/STARC-197300) and [STARC-196095](https://issue-council.robertsspaceindustries.com/projects/STAR-CITIZEN/issues/STARC-196095)
- Edit [USER.cfg](/Tips-and-Tricks#usercfg) to remove software cursor override
- Note: If you enabled the software cursor to work around [cursor warp issues in interaction mode](#mousecursor-warp-issues-and-view-snapping-in-interaction-mode), removing it may bring those issues back


## Mouse cursor escaping the game window
- Setting the game to Borderless usually helps minimize the issue
- Using workspaces or virtual desktops instead of alt-tabbing can help avoid the issue
- Tapping the escape key whenever alt-tabbing out and back to the game usually recaptures the mouse
- You may also try adding a registry key to your Wine prefix:
   - Use the `sc-launch.sh` launch script to open a [Wine maintenance shell](/Tips-and-Tricks#how-to-get-a-wine-maintenance-shell-using-the-launch-script) then run:
     ```
     wine reg add 'HKEY_CURRENT_USER\Software\Wine\X11 Driver' /t REG_SZ /v UseTakeFocus /d N /f
     ```
     Note: If using a third party launcher instead of the native Wine install, you'll need to prepend `WINEPREFIX=/path/to/prefix` before the above command.
- Experimental [Wine Wayland](/Tips-and-Tricks#wine-wayland) helps mitigate this for some


## Mouse acceleration issues
- Symptoms: Mouse acting like it has extra acceleration enabled but it's inconsistent/glitchy. Your OS mouse acceleration settings don't fit it
- In the RSI Launcher, go to Settings->Notifications and disable the on-screen Overlay


## Mouse scroll wheel issues
- Symptoms: Attempting to scroll up may only scroll down
- Try disabling High Resolution Scrolling. On Logitech devices, this can be done using the [Solaar](https://github.com/pwr-Solaar/Solaar#installation-packages) utility, available in many distros' repos.


## Some keyboard keys not working
- Turn off any virtual keyboard in system settings while the game is running


## Non-US keyboard keys not working
- Use the LUG Helper to [switch to a wine](/Tips-and-Tricks#how-to-add-a-wine-runner) 11.18 or **newer**
- If latest wine does not work, try using **older** staging wine
  1. [Switch to a wine](/Tips-and-Tricks#how-to-add-a-wine-runner) 11.7 or **older** with **staging** in the name
  2. Use the LUG Helper Maintenance menu `Open Wine prefix configuration` button to run winecfg
  3. In the Input tab->Keyboard Settings, select your language from the list
  4. Keyboard scancode auto-detection may have to be enabled or disabled depending on your hardware. Try both.
   ![staging_input_menu](/assets/images/Troubleshooting/mouse-keyboard-issues/keyboard-language.webp)
  5. If the above doesn't work, use the Lug Helper to [edit your launch script](/Tips-and-Tricks#how-to-edit-the-launch-script) to set the `export LANG=` environment variable. You may need to switch to a staging runner besides LUG-Wine.
    ```
    ################################################################
    # Configure the environment
    # Add additional environment variables here as needed
    ################################################################
    export LANG=de_DE
    ```
  6. Use the Lug Helper to [edit your launch script](/Tips-and-Tricks#how-to-edit-the-launch-script) to set input method to XIM instead of IBUS
   ```
   ################################################################
    # Configure the environment
    # Add additional environment variables here as needed
    ################################################################
   export XMODIFIERS="@im=none"
   export GTK_IM_MODULE="xim"
   export QT_IM_MODULE="xim"
   ```
  7. Use game keybinds menu to rebind the actions you want to the keys you want
  8. If nothing else works and you have an older Wine prefix, some Penguins have had success re-creating a new Prefix. You can back up your data.p4k file to avoid re-downloading the entire game.
