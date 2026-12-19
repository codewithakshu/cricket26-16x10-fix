# Cricket 26 — Universal 16:10 Fullscreen & UI Fix

**Author:** `johnmoss09` &nbsp;·&nbsp; **Official Download:** https://gamebanana.com/mods/757976 &nbsp;·&nbsp; **License:** `CC BY-NC-ND 4.0` *(© 2026 johnmoss09 — do not reupload or mirror without permission)*

True edge-to-edge **16:10 fullscreen** with **no black bars**, properly scaled menus/HUD/overlays, accurate mouse clicks, and seamless full-screen scene transitions.

## Supported Resolutions (16:10 Displays ONLY)
Because every patch modifies the engine's aspect-ratio gate and its virtual `1920×1200` UI layout space (never a hardcoded pixel resolution), this fix works **universally for all 16:10 resolutions**:

- `1280×800` (Steam Deck / Legion Go / handhelds)
- `1440×900`
- `1680×1050`
- `1920×1200`
- `2560×1600` (the supplied Steam build passed a read-only patch-signature dry-run; see Compatibility note below)
- `2880×1800`
- `3072×1920`
- `3840×2400`

> **Do NOT use on 16:9 monitors** (`1920×1080`, `2560×1440`, `3840×2160`).

## Requirements
- **Python:** Python 3.14+ (built-in `compression.zstd`) or Python 3.8-3.13 with `zstandard`.
- Windows has one entry point: **`Cricket26_16x10_Launcher.bat`**. It opens a redesigned cricket broadcast-style interface with numbered navigation, a more readable text scale, restrained animated transitions and button feedback, cover artwork, a large local before/after preview that plays at the GIF's original frame timing, a visual gallery, readable patch/config status, and separate operation details. The BAT launches the UI directly in a hidden PowerShell process, avoiding a second console window. The fixed home layout has no page scrollbar. Install, Status, Play, and Restore are all inside that window.
- Startup errors are shown in a dialog and written to `%LOCALAPPDATA%\Cricket26_16x10_Fix\launcher.log`.

## Quick Start (Windows)
1. **Close Cricket 26 completely.**
2. Extract this zip anywhere (you can also drop the folder into your Cricket 26 folder for instant auto-detection).
3. Double-click **`Cricket26_16x10_Launcher.bat`**.
   - The launcher opens on Install and shows the detected game folder. Use **Choose folder** if needed, then select **Install fix**. A progress indicator appears during patching; the full log stays under **Operation details**.
   - Creates reversible `.16x9_backup` backups of every touched file before making any changes.
   - Verifies exact byte signatures and round-trip checks every rebuilt archive before writing.
   - Also sets `"fullscreen": 1` and `"autoletterboxing": 0` in `%USERPROFILE%\Saved Games\Cricket 26\config.json` (with backup).
4. Make sure `"width"` and `"height"` in `%USERPROFILE%\Saved Games\Cricket 26\config.json` match your monitor's native `16:10` resolution (e.g. `1920` / `1200`, `2560` / `1600`, or `1280` / `800`).
5. Open **`Cricket26_16x10_Launcher.bat`** again and select **Play Cricket 26** in the navigation. It checks the files, reapplies the fix when signatures match, and launches the game.

## Launcher Showcase
The launcher bundles the cover banner, real gameplay and menu comparisons, the features/resolutions card, and a local copy of the [GIPHY animation by johnmoss](https://giphy.com/gifs/fullscreen-widescreen-1610-GfyYJGrD7gmhqqJlfN) ([direct GIF source](https://media.giphy.com/media/GfyYJGrD7gmhqqJlfN/giphy.gif)). The preview composites the GIF's partial frames and follows its original 60–70 ms frame delays, so it plays from the extracted files without an internet connection. Use **Visual showcase** or **Explore showcase** to browse the media. These are presentation assets; the patcher still checks game files independently.

## After Game Updates (Zero Manual Restore Needed!)
Steam updates replace `cricket26.exe` and game archives back to `16:9`. With **`v3.0`**, you no longer have to restore first:
- Open **`Cricket26_16x10_Launcher.bat`** and select **Play Cricket 26**. The window checks the files, refreshes backups after an update, reapplies the fix when signatures match, and launches the game.

- If signatures changed, the patcher stops safely and shows the diagnostic log under **Operation details**. To retry after a game update, open the same launcher and select **Install fix**.

## Check Status / Uninstall (Restore 16:9)
The single launcher opens the same graphical interface for every action. Choose **Patch status** to see game-file state separately from `config.json`, or choose **Restore 16:9** to restore saved originals.

- **`Cricket26_16x10_Launcher.bat`** — opens the launcher. Its navigation provides Install, Patch status, Play, Restore 16:9, and Visual showcase.
- The Status page shows `Overall: PATCHED` or `Overall: NOT PATCHED`; display config is reported separately.

## Command-Line Usage (including Linux / Steam Deck)
```bash
python3 patch_cricket26_16x10.py launch  --game-dir "/path/to/Cricket 26"
python3 patch_cricket26_16x10.py dry-run --game-dir "/path/to/Cricket 26"
python3 patch_cricket26_16x10.py apply   --game-dir "/path/to/Cricket 26"
python3 patch_cricket26_16x10.py status  --game-dir "/path/to/Cricket 26"
python3 patch_cricket26_16x10.py restore --game-dir "/path/to/Cricket 26"
```

## What Gets Patched Locally (Zero Game Files Included)
1. **`cricket26.exe` (21 unique AOB/signature patches)**
   - Removes the `< 1.7` aspect-ratio clamp (`2560×1600` etc. stay native instead of squashing/boxing).
   - Disables the `< 1.7` auto-letterbox flag (removes top/bottom black bars).
   - Sets `RenderContext::scaleY = scaleX` (`width / 1920`), giving uniform `1920×1200 -> W×H` UI scaling across every `16:10` resolution.
   - Updates `UI_LAYOUT_HEIGHT` / `uiLayoutHeight` (`1080.0 -> 1200.0`), `UIWidgetArea` root height checks/stores, 4 embedded `1920×1080` UI/HUD widget default rects (including radial HUD & timing/spin ring widgets), UI safe area height, `CUIBatchRender` Y clamps, clip-height fallbacks, and `UIWidgetWipeTransition` virtual width height multiplier (`1080.0f → 1200.0f` so legacy CPL/Hundred/generic wipes span the full `1920` width on `16:10`).
   - Bypasses `CUIBatchRender`'s D3D11 scissor attachment to prevent bottom-edge cutoff in Settings and Bowling Tactics dropdowns. *(Note: this disables UI scissor globally; check scrolling lists if you want to confirm no rows spill outside their boxes.)*
2. **`data/f7/7a1b66f42029d8` (35 same-length LuaJIT patches)**
   - Pause menu bottom tooltip fade, Career cutscene fade, Match Simulation overlay (+ bottom-right anchor `1000 → 1120`), SportRadar logo area, Side Select (`area` height, logos `setY` `275 → 335`, and removes the `1.133333×` horizontal logo stretch), Controller Select (`setY` `385 → 445`, height `747-y → 807-y` across Side Select, Career, and Online), MenuTabUI, WidgetAnimationArea, Centurion HUD, in-game notifications (`gameplaynotification_hud`, `ingame_tooltip_mixin` `977 → 1097`), `connectivity_hud` (`WaitingForPlayers` `950 → 1070`), WeatherCondition infobox (`754 → 874`), Dynasty match summary bg quad.
   - `game/picking/picking.lua` 3D picking virtual Y divisor (`1080 → 1200`).
   - 6× `camera:make2d(pos, 1920, 1080 -> 1200)` world-to-screen projections (`fieldposition_hud`, `playerindicators_hud`, `playermarkers`, `playeroffscreen_hud`, `throw_hud`, `pitchmap_rulestate`), plus `fieldposition_hud` `clamp2` maxY (`1080 → 1200`).
   - 4× bowling HUD bottom anchors (`bowlingarcade_hud`, `bowlingclassic_hud`, `bowlinggyro_hud`, `bowlingstandardlegacy_hud`), `snicko_hud` vertical center (`540 → 600`), `interactivereplay_layout` bottom controls bar (`1080 → 1200`), `rollermenu_state` container height (`1080-yPos → 1200-yPos`), and `pip_hud` Y scale divisor (`1080 → 1200`).
3. **`data/51/013f9ed38263f4` (49 / 312 NoesisGUI XAML files)**
   - 35 full-screen containers expanded from `Height="1080"` to `Height="1200"` plus `background.xaml`, `rewardbackground.xaml` (`Canvas.Top` `160 → 220` vertical center), `gameeventscontrol.xaml` (`Wicket`/`Six`/`Four` viewboxes + all 6 sibling filled/shadow `TextBlock`s `+60px`), duck-wipe fixes, `wipecontrol.xaml` `TopBG`/`BottomBG` `+60px` (closes center transition seam), 13 competition wipe themes (`bbl`, `wbbl`, `cpl`, `wcpl`, `genericashes`, `odi`, `test`, `thehundred`, `indt20`, `indt20w`, `psl`, `supersmash`, `proteam`), and a subtle `"16:10 by johnmoss09"` corner credit on `homescreen.xaml` only (never during matches).
4. **`data/data-0.blobset.pc`**
   - Updates **only** the two hash records (`0x51013F9ED38263F4` and `0xF77A1B66F42029D8`).

## Verify Authentic Download (SHA-256)
Only download this patcher from the official page: **https://gamebanana.com/mods/757976** (author: `johnmoss09`).
Every release includes `SHA256SUMS.txt` so you can verify none of the files were altered:

- **Windows (Command Prompt / PowerShell):**
  ```cmd
  certutil -hashfile Cricket26_16x10_Universal_Fix.zip SHA256
  ```
- **Linux / Steam Deck:**
  ```bash
  sha256sum -c SHA256SUMS.txt
  ```

Compare the ZIP hash against the official SHA-256 posted on the GameBanana page. If any file fails verification, delete it and re-download from the official link.

## Notes & Disclaimer
- This archive contains **no copyrighted game files** — it patches your own legally installed copy locally.
- If a future Cricket 26 update replaces files back to `16:9`, open **`Cricket26_16x10_Launcher.bat`** and choose Play or Install — `v3.0` refreshes `.16x9_backup` automatically and safely skips patching if a major update changes signatures.
- Stick to **single-player / local modes** when running with modified game files.

## Compatibility note
A read-only dry-run completed against Cricket 26 Steam build 1.0.3718. This confirms the patcher can match and build its patch set for the supplied game files. In-game behavior on 1.0.3718 has not been tested.
