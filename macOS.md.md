# Troubleshooting macOS Installation
Because Colr Pak is an open-source tool and is not currently code-signed or notarized by Apple, macOS Gatekeeper may prevent it from running. This is especially common on Apple Silicon (M1/M2/M3) Macs and versions of macOS released in 2025–2026.

Follow these steps to resolve common security and launch issues.

## 1. "App is damaged and can’t be opened"
This error is almost always caused by the macOS Quarantine Flag, which is automatically applied to files downloaded from the internet.

The Fix: Manual De-quarantine

Open the Terminal app.

Copy and paste the following command (keep the quotes):
```
Bash
xattr -dr com.apple.quarantine "/Applications/Colr Pak.app"
```
If you receive a "Permission denied" error, run it with sudo:
```
Bash
sudo xattr -dr com.apple.quarantine "/Applications/Colr Pak.app"
```
## 2. "Developer cannot be verified"
If macOS shows a dialog with only "Move to Trash" and "Cancel," you must manually approve the app in your system settings.

The Fix: Manual Approval

Try to open Colr Pak from your Applications folder.

When the error appears, click Cancel.

Open System Settings > Privacy & Security.

Scroll down to the Security section.

Look for the message: "Colr Pak was blocked from use because it is not from an identified developer."

Click Open Anyway.

Enter your Mac password and click Modify Settings.

Note: The "Open Anyway" button only appears for about an hour after the initial attempt. If it’s missing, try launching the app again.

## 3. App Crashes Immediately (Ad-hoc Signing)

On newer versions of macOS, the OS may kill the process (SIGKILL) if the binary lacks an internal signature, even if it is unsigned.

The Fix: Force Local Signing

Run this command to "sign" the app locally for your specific machine:
```
Bash
codesign --force --deep --sign - "/Applications/Colr Pak.app"
```
## 4. Fontra Server Connectivity

Colr Pak starts a local server to run the Fontra editor. If the app opens but you see a blank screen or a "Connection Refused" error:

Port Conflict: Ensure no other application is using port 8000.

Browser Fallback: If the internal window doesn't load, open Chrome or Firefox and manually navigate to: http://localhost:8000

Firewall: Ensure your macOS Firewall (System Settings > Network > Firewall) isn't blocking local loopback connections.

## 5. The "Golden" Workaround: Build from Source

If Apple’s security policies prevent the binary from running despite the steps above, building from source is the most reliable method. Because the app is compiled on your own machine, macOS treats it as a trusted local binary.

Ensure you have the latest version of Python and Node.js installed.

Clone the repo and follow the instructions in the [README](https://github.com/mitradranirban/colr-pak?tab=readme-ov-file#building-from-source).

## Still having trouble?

If you're still stuck, please [Open an Issue](https://github.com/mitradranirban/colr-pak/issues) and include:

Your macOS Version (e.g., macOS 16 Tahoe).

Your Hardware (e.g., M2 Mac Mini).

The specific error message or a screenshot of the Terminal output.