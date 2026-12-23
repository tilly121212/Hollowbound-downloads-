# Hollowbound for Windows · 0.11.4

[Download the latest Windows x64 ZIP](https://github.com/tilly121212/Hollowbound-downloads-/releases/latest/download/Hollowbound-Windows-x64.zip) · [Release notes](https://github.com/tilly121212/Hollowbound-downloads-/releases/latest)

Use **Extract All** on the Windows x64 ZIP, then run **Hollowbound.exe**. Keep the PCK and Browser folder beside it. This build is unsigned. Windows may warn about the publisher.

## Inventory and lanterns

Drag a packed item outside the character window to drop it. Drag it into **Storage** at an open chest to leave it there. Anyone nearby can pick up ground items with **F** or **J**. Right-click a packed item for actions, including **Sell** at a merchant. Right-click worn gear to unequip. Drops and sales happen immediately. Forgetting a skill still requires a second click.

At a merchant, choose **Lantern** to buy one bonus per hero for 12 gold. Each merchant offers up to three different bonuses you do not already have. A purchase also raises light one tier until tier 4. Every third hostile room clear still raises light for free. Bonuses last through both floors.

If you fall, **Test revive** returns you at full HP. This testing shortcut also appears on the wipe report.

## Starting a run

- **Play → Solo** starts immediately without opening a listener.
- **Play → Host a Group** creates a lobby for up to four players. Everyone chooses a hero, enters an optional name and clicks **Ready**. The host clicks **Start descent**. Heroes start scattered.
- Windows-only groups can leave browser guests unchecked and share the host’s private network address. Guests use **Play → Join a Group** and enter that address. Allow UDP 7777 on the trusted network.
- For a mixed group, check **Allow browser guests on my LAN / VPN** before creating the lobby. Choose the private network address your friends can reach. Click **Copy private invite**. Allow TCP 7777 and 7778 on that network. Browser guests open the complete link in Chrome or Edge, choose a hero, click **Join lobby** and then **Ready**. Windows guests paste the same link into **Join a Group**. All guests in this mode need the link. Allow time to download the game from the host, about 100 MB per browser.

Use a trusted LAN or private VPN. The link contains the host’s network address and an invitation token. Keep it private. The game does not encrypt this traffic. Do not expose these ports to the internet. 127.0.0.1 reaches only your own computer. The live browser site's four-digit rooms are separate.

**Closing the host ends the run.** These sessions have no autosave or host migration. Use the same version on all Windows machines. Browser invites load the host’s own game pack.

## Game menu

Press **Esc** to open the game menu. The first press closes an open character sheet, map, party panel or report. **Back to game** dismisses the menu. The dungeon keeps running while you browse settings. To freeze combat and the dungeon clock, choose **Pause game** or **Pause for everyone**. Anyone can resume the party. Opening Options during a pause keeps it paused until someone chooses Resume.

## Options

**Options → Hotkeys** works on the title screen and during a run. Choose Actions, Interface, Shortcuts or System. Click a key and press its replacement. If the key is taken, press it a second time to swap. Esc cancels. Restore all defaults resets the whole layout. Changes save on this device. Browser guests have volume and the first three hotkey categories in their game menu.

**Display** sets window size, borderless fullscreen, frame limit, vertical sync and the performance overlay. Fullscreen uses the desktop resolution. A frame limit is a ceiling, and V-Sync may further limit it. F11 toggles fullscreen. F3 shows performance, ENet round-trip time when available and voice counters.

**Sound & Voice** sets master and music volume, output device, microphone and incoming voice level. Plug in your headset and click **Refresh devices**. Select Default to follow Windows. Settings are saved locally. The microphone always starts disabled.

Wear headphones. Enable the mic and hold **V** under Sound & Voice to hear yourself locally. Look for the level bar to move. If it stays flat, check Windows microphone permissions for desktop apps and try another input. The game does not record audio. Click out of text fields before testing.

In the lobby, hold **V** to speak to the entire group. After descent, only nearby living players can hear you. Walls muffle voices. **F6** toggles your mic and **F7** mutes incoming voices. Guests on HTTP browser invites can listen only.

## Default controls

- **WASD** move, **Shift** sprint, **Ctrl** sneak on Windows or **Space** in a browser, **E** interact, **Enter** confirm formation and start a fight.
- **H** character, **I** inventory, **K** skills, **J** nearby items, **1–4** quick supplies, **N** map.
- **G** join a nearby party, **P** party menu, **Tab** combat report. The live meter shows damage, effective healing and damage blocked per second over about three seconds. Look for the sword, cross and shield beside each party member.
- **Esc** closes a panel or opens the game menu.

## Updates

**Options → Updates → Check for updates** requests the latest release from GitHub. Download verifies the ZIP size and SHA-256 against GitHub before offering to show it in Downloads. Close the game, extract to a new folder and retain the previous folder for rollback. No automatic installation.

## Music credit

The menu track *Under the Arch* adapts [Teller of the Tales](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1400020) by Kevin MacLeod (incompetech.com), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The extended arrangement uses two speeds, EQ, stereo reverb and dungeon ambience.
