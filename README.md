# Voortly Ride

Ride through a 3D world, take on up to 23 computer riders or follow a structured workout. Voortly Ride is free on Windows x64. Choose **Try a ride** to test a sprint or climb offline with simulated power. To ride with your own power, link a free Voortly account and connect a compatible Bluetooth FTMS or Tacx smart trainer.

[See the courses and get the Windows installer](https://voortly.com/ride)

## Before you install

This is an **unsigned preview**. Windows may show “Unknown publisher”. Check the filename and SHA-256 against the version on the Ride page before opening the installer. To calculate the hash in PowerShell, open your Downloads folder in Terminal and run

```powershell
Get-FileHash -Algorithm SHA256 .\VoortlyRide-Setup-0.5.0.exe
```

If the values differ, stop and download a fresh copy from the Ride page. Keep Windows security protections enabled.

## First ride

1. Open Voortly Ride and choose **Link this computer**. Sign in on [voortly.com/ride/connect](https://voortly.com/ride/connect) and enter the code shown in your own app.
2. Check your rider profile. Wake your trainer, close other apps using it and select **Scan**. Choose your trainer, review what Ride will record and choose **Agree and connect**. Trainer heart rate is off by default.
3. Pick a course, race or workout. Check power and cadence before setting off.
4. Look for orange climb arches or mint sprint arches. Press **B** in a regular 3D ride to compare your personal times and public results. Joining the [standings](https://voortly.com/ride/standings) is optional.

From version 0.4.0, choose **Check for updates** at sign-in or in your Ride account. Download the installer from the Ride page and choose **Verify installer** to check the file locally. Save your ride, close the app and run the verified installer over your current installation. Local ride history stays on your computer. Each person on a shared device should sign in with their own account.

## Help

Send feedback privately from [My Ride](https://voortly.com/ride/me?tab=feedback) or see [Ride support](https://voortly.com/ride/help). Leave out medical data, passwords, account codes and private routes.

This repository contains the Windows distribution and installer checks. Only the versioned Setup executable installs Ride. GitHub’s automatically generated source archives contain the distribution files.
