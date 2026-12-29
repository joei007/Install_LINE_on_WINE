# patch_line_wine

<img width="2488" height="1806" alt="image" src="https://github.com/user-attachments/assets/86c43e55-275b-4527-8b14-727624b3355b" />
A patch tool to successfully install and run LINE Desktop for Windows under WINE.

## Before and After

| Before Patch | After Patch |
| :---: | :---: |
| <img width="1068" height="804" alt="Screenshot from 2026-09-25 10-42-12" src="https://github.com/user-attachments/assets/fed30c1d-dcfc-4147-9bcf-c84dfe517ad4" /> | <img width="1448" height="1056" alt="Screenshot from 2026-09-25 10-42-31" src="https://github.com/user-attachments/assets/440fc606-2d4d-4c1c-8276-407b1c6fb084" /> |
| <img width="1936" height="1506" alt="Screenshot from 2026-09-25 10-44-00" src="https://github.com/user-attachments/assets/82ed1a4c-1941-4faa-9c95-89ce6ac51db9" /> | <img width="1904" height="1464" alt="Screenshot from 2026-09-25 10-44-42" src="https://github.com/user-attachments/assets/fd5472be-a3f3-4819-84c1-296b1ae4dbe2" /> |

A single self-contained Python script that patches an existing [Bottles](https://usebottles.com/) (Flatpak) bottle so [LINE](https://line.me/) for Windows runs correctly under Wine.

## What it fixes

Three separate problems currently affect LINE on Wine:

1. **Floating shadow windows.** LINE draws its window shadow with 8 separate windows of its own (`shadow_side_*` and `shadow_corner_*`). Under Wine they float above other applications' windows, even when LINE itself is behind them.

2. **The `NO_SIGNATURE` error.** LINE 26.1.x and newer check whether Windows system DLLs are digitally signed before running. Wine's DLLs aren't signed by Microsoft, so LINE refuses to start with an error like:

   ```
   File: C:\windows\system32\CRYPT32.dll
   Reason: NO_SIGNATURE
   ```

3. **LINE Media, LINE Call and LINE Updater fail to load** ("LINE Media failed to load"). Opening images or videos in a chat does nothing, because LINE rejects its own plugins under Wine.

## Installation

### Requirements

Everything runs on the **host**, not inside the bottle:

- [Bottles](https://usebottles.com/) installed via Flatpak (`com.usebottles.bottles`)
- Python 3.8+
- `openssl` and `osslsigncode` — if either is missing, the script installs it with `sudo apt install` (Debian/Ubuntu-based distros). On other distros, install them yourself first.

Developed and tested on Linux Mint (Cinnamon, X11) with Bottles (Flatpak) and the soda-11.0-10, GE-Proton 11-11 and kron4ek-wine-11.21-amd64 runners. **The kron4ek-wine-11.21-amd64 runner is recommended** over soda and GE-Proton. The shadow fix targets Wine's X11 driver; it has not been tested on a Wayland session.

### Usage

```bash
python3 patch_line_wine.py
```

Run it **before** installing LINE — LINE's installer performs the same signature check, so the `NO_SIGNATURE` fix has to be in place first.

1. The script lists your bottles and asks you to pick one.
2. It patches that bottle (see [How it works](#how-it-works)).
3. Download and run the LINE installer inside that bottle as usual.

### Notes

- Safe to re-run: it detects an existing `dwmapi_real.dll` backup and won't overwrite it with an already-patched `dwmapi.dll`, and re-signing an already-signed DLL is harmless.
- The DLL signing step **overwrites every `.dll` in `system32` and `syswow64`** in place. If you want to keep an unmodified copy of the bottle, back it up first.
- If you recreate the bottle, you'll need to run the script again — a new bottle starts with unsigned, unpatched DLLs.
- **Changing the runner on an existing bottle also requires re-running this script.** A runner switch replaces the bottle's system DLLs with the new runner's (unsigned) copies, so `NO_SIGNATURE` will come back until you patch it again.
- **Wayland:** the `dwmapi.dll` proxy is needed whenever Wine uses its X11 driver, which includes XWayland on a Wayland desktop (Bottles' default there). The script skips it only when the bottle runs on Wine's native Wayland driver, meaning the session is Wayland *and* the bottle's Wayland switch is on (`wayland: true` in `bottle.yml`). In that case it does not install the proxy, and if one is already installed it removes it and restores the original `dwmapi.dll`. Signing and the `.fonts_stamp` step always run. The `dwmapi=native,builtin` DllOverride is left in place; with the original DLL back it is harmless.
- **Log file:** the `dwmapi.dll` proxy writes a small log to `C:\hooks\line_shadow_hook.log` inside the bottle. On the host that is `~/.var/app/com.usebottles.bottles/data/bottles/bottles/<bottle name>/drive_c/hooks/line_shadow_hook.log`. It contains one `[load]` line per process that loads the proxy (time, PID, exe path, full command line), a `ProcessImageFileMapping emulated` line the first time the plugin check is fixed in a process, and `[error]` lines if a hook cannot be installed. The file is only appended to and never rotated, so delete it whenever you like.
- This only fixes running LINE under Wine; it has no effect on real Windows.
- LINE's own shadow is hidden, so the shadow you see around the window comes from your desktop's compositor. If your desktop doesn't draw window shadows, the LINE window will have none.

## How it works

Running the script against a chosen bottle:

1. **Locates the bottle's own Wine binary.** It reads the runner configured for the bottle, handles the different folder layouts of Wine and Proton runners, and checks that the binary actually runs.

2. **Installs a `dwmapi.dll` proxy** into the bottle's `system32`. LINE loads `dwmapi.dll`, so a replacement DLL gets loaded into LINE and into every plugin it starts (LineMediaPlayer, LineCall, LineUpdater) and can hook API calls inside those processes to work around Wine's shortcomings. The real file is renamed to `dwmapi_real.dll` and every export is forwarded to it, so DWM functionality is unaffected. The proxy uses [MinHook](https://github.com/TsudaKageyu/minhook) and does two jobs:

   1. **Fixes the floating shadow windows.** LINE's 8 shadow windows are owned by its main window and are also what you grab to resize it (in our testing the main window has no resize border of its own). The proxy hooks `CreateWindowExW`, `SetWindowPos`, `UpdateLayeredWindow` and `UpdateLayeredWindowIndirect` and makes four changes, only to windows whose class name starts with `shadow_side_` or `shadow_corner_`:

      - **`WS_SYSMENU` is added when they are created.** Wine's X11 driver leaves a window *unmanaged* (an always-on-top override-redirect window) unless it matches one of a few rules. "Popup with a system menu" is one of them, so the window manager now handles these windows and stacks them normally together with their owner.
      - **`WS_EX_NOACTIVATE` is added when they are created**, so clicking a strip no longer pulls the keyboard focus away from the main window. Wine refuses to give focus to such a window and hands it back to the active window; the click itself is still delivered.
      - **A leftover topmost flag is released.** LINE raises its main window by setting it topmost and then non-topmost again. The shadows follow it to topmost but can stay there, and the X11 driver turns that into `_NET_WM_STATE_ABOVE` (always on top). After any `SetWindowPos(HWND_NOTOPMOST)` the proxy clears the flag on the shadows of that window that still have it.
      - **They are drawn fully transparent.** The desktop's compositor already draws its own shadow around the window, so LINE's shadows are not needed. The real `UpdateLayeredWindow` call still happens, so the windows keep working as click targets for resizing, but the blend alpha is forced to 0. The three changes above are still needed: an invisible window floating above other programs would still swallow their clicks.

   2. **Fixes LINE Media (images and videos can't be opened).** LINE starts its plugins as separate processes that connect back to it over a named pipe (`\\.\pipe\<connectionId>`), and it accepts a plugin only after checking the connecting process: it asks for the client's PID (`FSCTL_PIPE_GET_CLIENT_PROCESS_ID`), opens the process, reads its image name, walks every folder of the plugin's path and then opens the plugin's executable itself and asks Windows whether that file handle is the plugin's real image with `NtQueryInformationProcess(ProcessImageFileMapping)` (class 44, available since Windows 8.1; the handle is passed in the buffer, and Windows answers success if it matches and `STATUS_UNSUCCESSFUL` if not). Wine does not implement class 44 and answers `STATUS_INVALID_INFO_CLASS`, so LINE closes every plugin connection within a few milliseconds, retries about once a second, and shows "LINE Media failed to load". The proxy hooks `NtQueryInformationProcess` in `ntdll`. Every call is passed to Wine unchanged, and only when Wine rejects class 44 does the proxy ask for the process's `ProcessImageFileNameWin32` (class 43), open that file and compare it with LINE's handle by volume serial number and file index. It answers success if they match and `STATUS_UNSUCCESSFUL` if not, like Windows, and never modifies LINE's buffer, so LINE closes its own handle. It compares the file currently at the image path, so an executable replaced after the process started would be accepted (Windows compares the mapped image). Nothing else is altered. It was found by tracing LINE's pipe-check thread from inside the process and comparing it with a Process Monitor capture from Windows.

3. **Sets `HKCU\Software\Wine\DllOverrides\dwmapi` to `native,builtin`**, which is required for Wine to actually load the file from disk instead of its own built-in `dwmapi.dll`. The `,builtin` fallback matters: the proxy is only ever placed in `system32` (64-bit), never in `syswow64` (32-bit), so any 32-bit process gracefully falls back to Wine's builtin instead of crashing with a missing-DLL error.

4. **Signs the DLLs.** It generates a self-signed certificate (`O=Microsoft Corporation`, `CN=Microsoft Windows`) with `openssl`, then signs every `.dll` in both `system32` and `syswow64` with `osslsigncode`. LINE's check only verifies that *a* signature is present, not that it's valid, so this satisfies it. The proxy is installed before this step, so it gets signed too.

5. **Pins `<bottle>/.fonts_stamp`** by writing `9999999999` to it. Before every launch Bottles compares the mtime of the bottle's `Fonts` folder with this file and, if the folder is newer, runs a forced `wineboot -u`. With Proton runners the folder is touched on every launch, so that update ran every time and overwrote the signed DLLs, bringing `NO_SIGNATURE` back. Pinning the stamp stops Bottles from doing that. This is applied to every runner. The side effect is that Bottles' automatic handling of manually added fonts is off for that bottle; delete `<bottle>/.fonts_stamp` to turn it back on.

The `dwmapi.dll` proxy is embedded in the script as base64, so the script is the only file you need.

### Known limitations

#### 1. Resize

Dragging a shadow strip to resize the window occasionally still fails. It works most of the time; the cause of the remaining failures isn't fully understood.

#### 2. LineCall

After LINE has been running for a long while, clicking **Call** may do nothing. The `LineCall.exe` process is still alive, but LINE can no longer connect to it. The cause is not known.

Workaround:

1. Kill the `LineCall.exe` process (for example `pkill -f LineCall.exe` on the host).
2. Click **Call** again. LINE starts a fresh `LineCall.exe` and the call works.

There is no need to restart LINE itself.

## History

| Date | Change |
| :--- | :--- |
| 2026-12-29 | LINE Media / Call / Updater check made closer to how Windows answers it; LINE's file handles no longer leak. |
| 2026-12-24 | Tested with the `kron4ek-wine-11.21-amd64` runner and now recommend it. README gets a Before / After section. |
| 2026-12-19 | Fixed LINE Media, LINE Call and LINE Updater failing to load (images and videos could not be opened). The proxy now writes a log file. LINE Call workaround documented. |
| 2026-12-18 | Shadow fix now applies on X11 and XWayland; it is skipped only when Wine uses its native Wayland driver. |
| 2026-12-06 | First skip of the shadow fix on Wayland sessions. Proxy source published as a zip. |
| 2026-11-09 | New shadow fix: LINE's shadows are drawn normally and handled by the window manager instead of being hidden, so resizing works. |
| 2026-10-30 | Stops Bottles from rewriting the system DLLs on every launch, which removed the signatures and brought `NO_SIGNATURE` back (Proton runners). |
| 2026-10-29 | Finds the bottle's own Wine more reliably for different kinds of runners. |
| 2026-09-20 | First release: fixes the floating shadow windows and the `NO_SIGNATURE` error. Proxy source added on 2026-09-21. |

## Credits

The `NO_SIGNATURE` fix (self-signing DLLs with a fake certificate) is based on a guide originally posted by **YUKI.N (sonyandy123)** on the Bahamut forum:
https://forum.gamer.com.tw/Co.php?bsn=60030&sn=2550747

## License

Adul Tanthuvanit - Contact https://t.me/joei007
