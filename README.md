# Hollowbound for Windows · 0.11.6

[Download the latest Windows x64 ZIP](https://github.com/tilly121212/Hollowbound-downloads-/releases/latest/download/Hollowbound-Windows-x64.zip) · [Release notes](https://github.com/tilly121212/Hollowbound-downloads-/releases/latest)

Use **Extract All** on the Windows x64 ZIP, then run **Hollowbound.exe**. Keep the PCK and Browser folder beside it. For a desktop icon, right-click the original EXE and choose **Show more options → Send to → Desktop (create shortcut)**. Keep using this shortcut after updates. This build is unsigned. Windows may warn about the publisher.

## Maps and discoveries

Press **N** to bring up the map while moving. Drag **Opacity** at the bottom right from 10% to 100%. Your choice stays on this device. With a controller, use **View**, point with the right stick and drag with RT. The small map stays bright.

A map piece reveals terrain and red seal locations to everyone. The finder and their party also get gold merchants, blue challenges and wells. A teal check confirms a seal your group cleared. Discoveries stay with you after a split. Live teammate dots only show for current party members. Fallen heroes remain visible to everyone.

A memory plays a quiet phrase and shows a line of lore. A marked destination makes the minimap follow a pulse, then return to your hero. Open the full map to see it in context. Follow both violet clues to open a secret mini-boss door.

## The Tithe Engine

Look for the brass three-reel machine in roughly 15% of ordinary rooms after combat. Walk up to see your odds. Press **E** to spend your one spin on that machine. Every hero gets their own spin.

Three matching symbols give +1 to two different random attributes. A miss takes 1 maximum HP. Both effects last for the rest of this run, including the next floor. Luck improves the 40% base chance with diminishing returns. At 32 Luck the chance is 55%, with an absolute cap of 69%. No gold or items are required.

## Inventory and lanterns

Drag a packed item outside the character window to drop it. Drag it into **Storage** at an open chest to leave it there. Anyone nearby can pick up ground items with **E** (controller **A**). The closest action gets the key prompt. **J** opens Nearby to choose an item. Right-click a packed item for actions, including **Sell** at a merchant. Right-click worn gear to unequip. Drops and sales happen immediately. Forgetting a skill still requires a second click.

Merchants display four random lanterns above their other goods. Everyone sees the same four. Each can be sold once, and each hero can buy one per merchant for 12 gold. Select a lantern to buy it. Bonuses last through both floors and cannot stack with a copy you own. Purchases add one light tier up to tier 4. Every third hostile room clear still raises light for free.

Scroll or use the arrows for other goods. Select an item to inspect it, then choose **Buy** or double-click its icon to purchase immediately.

If you fall, **Test revive** returns you at full HP. This testing shortcut also appears on the wipe report.

## Controller

Use a standard gamepad. Button names follow the Xbox layout. In a run, press **Menu → Options** and open **Controller** under hotkeys. Select an action, then press a new button twice to swap it with the old assignment. B cancels. Controller defaults, dead zone and pointer speed are independent of keyboard bindings and saved on this device.

| Action | Default |
| --- | --- |
| Move • Point | Left stick • Right stick |
| Interact • Back • Menu | A • B • Menu |
| Sprint • Sneak | Hold RB • Hold LB |
| Inventory • Skills | X • Y |
| Party • Battle record | Click left stick • Click right stick |
| Map • Supplies 1–4 | View • D-pad up, right, down, left |
| Select or drag • Item actions | A or RT • LT |
| Scroll shop | LB / RB |

In panels, use either stick to point. Hold RT to move a hero on the formation board or drag items. Point at Start to begin a fight. A selects in panels even if you remap its field action. B, Menu, both triggers and the sticks' directions are fixed. Use a keyboard to type names or invite addresses.

On the Windows setup screen point at the hero picker and use A or RT to go forward and LT to go back.

## Starting a run

- **Play → Solo** starts immediately without opening a listener.
- **Play → Host a Group** creates a lobby for up to four players. Everyone chooses a hero, enters an optional name and clicks **Ready**. The host clicks **Start descent**. Heroes start scattered.
- Windows-only groups can leave browser guests unchecked and share the host’s private network address. Guests use **Play → Join a Group** and enter that address. Allow UDP 7777 on the trusted network.
- For a mixed group, check **Allow browser guests on my LAN / VPN** before creating the lobby. Choose the private network address your friends can reach. Click **Copy private invite**. Allow TCP 7777 and 7778 on that network. Browser guests open the complete link in Chrome or Edge, choose a hero, click **Join lobby** and then **Ready**. Windows guests paste the same link into **Join a Group**. All guests in this mode need the link. Allow time to download the game from the host, about 100 MB per browser.

Use a trusted LAN or private VPN. The link contains the host’s network address and an invitation token. Keep it private. The game does not encrypt this traffic. Do not expose these ports to the internet. 127.0.0.1 reaches only your own computer. The live browser site's four-digit rooms are separate.

### Returning to a run

The host and solo player have one local autosave, updated roughly every two seconds during play. Starting another expedition replaces it. Closing the host disconnects guests. There is no automatic host migration on Windows.

Choose **Play → Resume** on the original host computer. Solo play continues immediately. A group returns to the lobby with the host’s saved hero selected and reserved. Windows guests reconnect to the host’s address, or use a **new** private invite for a mixed group. Select your saved hero by name, class and level, then choose **Ready** to claim them. The host chooses **Continue run** once everyone present is ready. The clock stays frozen until then. Use the same version on all Windows machines. Browser invites load the host’s own game pack.

### In the dungeon

Your pointing hand matches your class. Aim with the fingertip. The same hand follows the controller pointer. In the Glass Wastes watch for Ash Kites that punish healthy targets and Kiln Guards that hit harder at half health or below.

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

Starting with 0.11.5, the Windows build checks GitHub at startup. A newer stable release downloads in the background, then the game checks its size and SHA-256 and installs it alongside the current version. Keep the original folder in a writable location. Always start the same **Hollowbound.exe**. Select **Restart now** on the title screen or just launch normally next time. Updates never force you out of a run.

**Options → Updates** lets you switch off automatic updates, check manually or roll back to the previous build. Rollback disables automatic updates. If an update fails, the current build remains available. To bypass an installed update for troubleshooting, launch the original executable with `--skip-update`. Older players must extract this first self-updating build once.

## Music credit

The menu track *Under the Arch* adapts [Teller of the Tales](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1400020) by Kevin MacLeod (incompetech.com), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The extended arrangement uses two speeds, EQ, stereo reverb and dungeon ambience.
