
# Troubleshooting Windows Installation

Because Colr Pak is an open-source tool and is not currently code-signed by Microsoft, Windows SmartScreen and Defender may prevent it from running. This is especially common on Windows 10/11 systems with updated security policies.

Follow these steps to resolve common security and launch issues.

## 1. "Windows protected your PC" SmartScreen Error

This is the most common issue when running the unsigned `.exe` file. Windows SmartScreen blocks potentially unknown apps by default.

The Fix: Allow App Through SmartScreen

When the blue "Windows protected your PC" dialog appears:

1. Click **More info** (the link in the dialog)

2. Click **Run anyway** at the bottom of the expanded information

3. The app should now launch

If the dialog doesn't appear again, Windows has cached your approval. The app will launch normally next time.

**Note:** SmartScreen checks vary by Windows build and security settings. If you don't see the "More info" button, proceed to Section 2.

## 2. Windows Defender or Antivirus Blocking the App

Some antivirus software (Windows Defender, Norton, McAfee, etc.) may quarantine the `.exe` file due to its unsigned status.

The Fix: Unblock the Downloaded File

1. Open File Explorer and navigate to your Downloads folder (or wherever you saved `colrpak-windows.zip`)

2. Right-click the **`.zip` file** → select **Properties**

3. On the **General** tab, look for a checkbox labeled **"Unblock"** at the bottom

4. If present, check **Unblock**, then click **Apply** → **OK**

5. Extract the `.zip` file by right-clicking and selecting **Extract All**

6. Now right-click the extracted **`.exe`** file → select **Properties**

7. Again look for the **Unblock** checkbox and check it

8. Click **Apply** → **OK**

9. Double-click the `.exe` to run the app

**If no Unblock checkbox appears:** Your antivirus may be in aggressive mode. You may need to temporarily disable real-time scanning or add the file to your antivirus whitelist.

## 3. "Access Denied" or "Permission Denied" When Launching

This error occurs when the app doesn't have sufficient permissions to create necessary folders or access local resources.

The Fix: Run as Administrator

1. Right-click the **`colrpak.exe`** file

2. Select **Run as administrator**

3. When the User Account Control (UAC) dialog appears, click **Yes**

4. The app should now launch with elevated privileges

**Permanent Fix:** If you prefer not to run as admin each time:

1. Right-click the **`.exe`** → **Properties**

2. Click the **Advanced** button at the bottom

3. Check the box: **"Run this program as an administrator"**

4. Click **OK** → **OK**

Now the app will always run with admin privileges.

## 4. Developer Mode Not Enabled

During installation setup, if you skipped enabling Developer Mode, Windows may block execution of the app.

The Fix: Enable Developer Mode

**For Windows 11:**

1. Open **Settings** → **Privacy & Security** → **For developers**

2. Toggle **Developer Mode** to **On**

3. Click **Yes** when prompted to install Developer Mode features

4. **Restart your PC** to apply changes

**For Windows 10:**

1. Open **Settings** → **Update & Security** → **For developers**

2. Toggle **Developer Mode** to **On**

3. Click **Yes** when prompted

4. **Restart your PC**

After restart, try launching the app again.

## 5. App Crashes Immediately or Port Conflict

Colr Pak starts a local server on port 8000 to run the Fontra editor. If another application is using this port, the app may crash or fail to launch.

The Fix: Check Port Availability

Open PowerShell as Administrator and run:

netstat -ano | findstr :8000

If any process is listed (other than Colr Pak):

**Option A – Kill the Conflicting Process:**

If the PID (Process ID) is, for example, `4521`, run:

taskkill /PID 4521 /F

Then relaunch Colr Pak.

**Option B – Restart Your Computer:**

A full restart will free port 8000 and clear most resource conflicts.

## 6. Blank Screen or "Connection Refused" Error

The app opens but shows a blank or white screen, or displays a browser error message like "Connection refused."

The Fix: Server Connectivity Check

1. **Wait 3–5 seconds** after the app launches. The Fontra server needs time to start.

2. **Manually navigate to the server:** Open your default browser (Chrome, Edge, Firefox) and go to:

   http://localhost:8000

   If this URL loads the editor, the server is working—the issue is with the app's embedded window.

3. **Check your Firewall:** Windows Firewall may be blocking local connections. To check:

   - Open **Settings** → **Privacy & Security** → **Windows Defender Firewall** → **Allow an app through firewall**

   - Look for Colr Pak in the list. If it's present, ensure both **Private** and **Public** are checked

   - If Colr Pak isn't listed, click **Allow another app** and browse to select the `.exe`

4. **Disable Firewall temporarily** (advanced): If the above doesn't work, you can temporarily disable Windows Firewall:

   - Open **Settings** → **Privacy & Security** → **Windows Defender Firewall**

   - Click **Turn Windows Defender Firewall on or off**

   - Select **Off** for both Private and Public networks

   - Click **OK**

   - Relaunch Colr Pak

   **⚠️ Important:** Re-enable your firewall after testing. Only disable temporarily to diagnose.

## 7. App Won't Launch on Older Windows 10 Builds

Older builds of Windows 10 (pre-2021) may lack required runtime libraries, causing launch failures.

The Fix: Install Visual C++ Runtime

1. Download the **Visual C++ Redistributable** (latest version) from Microsoft:

   https://support.microsoft.com/en-us/help/2977003/

2. Choose the appropriate version:

   - **64-bit Windows** → Download the x64 version

   - **32-bit Windows** → Download the x86 version

3. Run the installer and follow the prompts

4. **Restart your PC**

5. Try launching Colr Pak again

## 8. The "Golden" Workaround: Build from Source

If Windows security policies or system conflicts prevent the binary from running despite all the steps above, building from source is the most reliable method. Because the app is compiled on your own machine, Windows treats it as a trusted local binary.

Ensure you have:

- Python 3.8 or later
- Node.js 16 or later
- Git installed on your system

Clone the repo and follow the instructions in the [README](https://github.com/mitradranirban/colr-pak?tab=readme-ov-file#building-from-source).

## Still having trouble?

If you're still stuck, please [Open an Issue](https://github.com/mitradranirban/colr-pak/issues) and include:

- Your Windows version (e.g., Windows 11 Build 22H2)
- Your system architecture (64-bit or 32-bit)
- The specific error message or a screenshot of the error
- Output from PowerShell showing any relevant processes or error logs