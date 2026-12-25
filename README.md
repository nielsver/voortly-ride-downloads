# Voortly Ride

Ride through a 3D world, take on up to 23 computer riders or follow a structured workout. Voortly Ride is free on Windows and Linux x64, with a universal preview for Mac. To ride with your own power, link a free Voortly account and connect a compatible Bluetooth FTMS or Tacx smart trainer.

[Windows installer and courses](https://voortly.com/ride) · [Linux downloads and instructions](https://github.com/nielsver/voortly-ride-downloads/releases/tag/linux-v0.14.0) · [Mac preview](https://github.com/nielsver/voortly-ride-downloads/releases/tag/macos-v0.14.0)

## Try a ride

Choose **Start demo** to sprint on Vela Dash, climb Pine Rise, explore Lagoon's glass Oceanarium or ride up Volcano's Lava Tube. Use the up and down arrow keys to change power and press **C** to switch cameras. These four demos work offline without an account or trainer. When **Finished** appears, press **N** to keep riding. Your finish time stays on screen. Demo rides stay out of your history and the standings.

## Choose a route

Open [the Tourmalet](https://voortly.com/ride?route=tourmalet#routes) or choose any of the 20 courses on the website. Copy the route link and paste it into the search field in **Choose ride → Browse routes**. Ride finds the course offline. Use **Preview descent** on a built-in climb to check the road back down.

## Keep riding

Press **N** to choose what happens at the line. A circuit starts the next lap. After a full built-in climb, you ride back down and continue on the flat. **Finish → Finish & review** ends the recording. The Dashboard icon leaves the route and keeps the recording open.

- **Explore Valdora** gives you a choice at junctions. Use **←** and **→** for the outside roads, **↑** for the middle of three, or click a destination. Already on a Valdora circuit? Choose **N → Explore from here**. [Practise the turns at Linden Cross](https://voortly.com/ride/help#turns) from your browser.
- **GPX · Data only** opens your full route. Choose **Save route map** before you start if you want GPS in FIT and TCX. If the start and end meet at the same position and elevation without a U-turn, **N → Another lap** adds one forward lap to the same recording. Switching to a flat cooldown or unrelated route ends the GPS track for that ride.
- **Valdora Cup** ends at the line. After a stage, **Ride on · Separate ride** starts a free ride with its own recording.

## Mountain scenery

On the Stelvio, Alpe d’Huez and Tourmalet, the mountain skyline now shows ridges and snowfields based on Copernicus DEM GLO-30 elevation data. The road follows the same profile on the climb and the descent.

## Linux x64

On Garuda or Arch, download the [AppImage and its checksums](https://github.com/nielsver/voortly-ride-downloads/releases/tag/linux-v0.14.0), allow the AppImage to run as a program and open it. On Ubuntu 24.04 you can also use the **.deb** package. The [Linux release](https://github.com/nielsver/voortly-ride-downloads/releases/tag/linux-v0.14.0) includes SHA-256 checksums, a tar archive and a standalone **Flatpak**.

For software catalogs, the [stable AppImage URL](https://voortly.com/ride/download/Voortly_Ride-x86_64.AppImage) redirects to the current verified Linux build in this repository. Individual release files keep their versioned URLs.

The Flatpak stores ride data separately and asks you to sign in each session. For saved logins or direct Strava uploads, choose the AppImage with `secret-tool` and an unlocked keyring. On Flatpak, you can export FIT and upload the file yourself. Install updates manually using the same format to keep your history together.

## Mac preview

Download the [Mac preview](https://github.com/nielsver/voortly-ride-downloads/releases/tag/macos-v0.14.0) for **macOS 13 or later**. The same ZIP runs on Apple Silicon and Intel. It has an ad-hoc signature. Apple has not notarized the app, so macOS may block it. Keep security protections enabled.

Save the ZIP and its matching `.sha256` file together. In Terminal, open the download folder and run

```sh
shasum -a 256 -c VoortlyRide-0.14.0-macos-universal.zip.sha256
```

Look for **OK** before you open the ZIP. Move **Voortly Ride** to Applications. Try a simulated ride first. Allow Bluetooth access when you want to connect a trainer. When you export FIT, TCX or a ride folder, choose the destination in the Mac file picker. Real trainer testing on a rider's Mac is pending.

## Windows x64

For a first installation, we recommend the [Microsoft Store](https://apps.microsoft.com/detail/9NMMPKPD4XGK). When updating, keep using the edition you installed to retain your local history.

The standalone EXE is an **unsigned preview**. Windows may show “Unknown publisher”. Check the filename and SHA-256 against the version on the Ride page before opening the installer. To calculate the hash in PowerShell, open your Downloads folder in Terminal and run

```powershell
Get-FileHash -Algorithm SHA256 .\VoortlyRide-Setup-0.14.0.exe
```

If the values differ, stop and download a fresh copy from the Ride page. Keep Windows security protections enabled.

## Ride with a trainer

1. Open Voortly Ride and choose **Sign in** or **Create free account**. Use **Send email code** and enter the six digits in Ride. If the account needs a rider profile, choose your rider name and confirm in the app. Check your name and choose **Continue to trainer**. Leave **Remember me** off on a shared computer. If you choose **Continue in browser**, enter the ten characters shown in your own app at [voortly.com/ride/connect](https://voortly.com/ride/connect) and approve the connection.
2. Check your rider profile. Wake your trainer, close other apps using it and select **Scan for trainers**. Choose your trainer, review what Ride will record and choose **Agree and connect**. Trainer heart rate is off by default.
3. Check power and cadence, then pick a course, race, workout or **Data only**. For a route on your computer, use **GPX · Data only** to check the profile before you start. Enable **Save route map** before the ride to keep the ridden track in compatible exports. Ride retains your distance and climbing totals even if you leave the map off.
4. Pass the blue arch to start a timed lap. Orange arches mark climbs and mint arches mark sprints. Each section has its own timer, so you can target a single effort or race the whole circuit.
5. Press **B** in a regular 3D ride to compare your personal times, today's results (UTC) and all-time leaders. Public sharing is optional. [Choose a nickname](https://voortly.com/ride/me?tab=standings) and decide which times to publish.

Explore the [six efforts on Volcano Ride](https://voortly.com/ride/standings?segment=lap-vesper-v1) or [five on Lagoon 15](https://voortly.com/ride/standings?segment=lap-lagoon-v1).

For an optional heart rate source or compatible Click, open **Optional devices** below the trainer. The Cog is a sprocket. Pair the Click under **Shifter**, test its buttons and select **Enable Click** on a free ride with simulated gradient. Button support depends on firmware. Without a Click, enable **Virtual gears** on a compatible trainer. In Focus and Data only, use **J** for an easier gear and **K** for a harder one. The on-screen buttons work too. Tap the gear number to switch virtual shifting off.

## If the connection drops

- **Trainer**. Pedal to wake it and close other trainer apps. Wait for automatic reconnect. If **Reconnect · R** appears during a ride, select it or press **R**. If the dashboard asks you to check your previous setting, reopen **Trainer** and reapply it.
- **Click**. If you lose just the Click while shifting, Ride returns to gear 6. Keep riding with **J** and **K** or the on-screen controls.
- **Saved rides**. A long disconnection during a free ride may result in separate recordings. Check the start times in **My rides** and save each part you want. If automatic saving fails, use **Save FIT** or **Save TCX** before closing Ride.

## Update a direct Windows download

From version 0.4.0, choose **Check for updates** at sign-in or in your Ride account. Download the installer from the Ride page and choose **Verify installer** to check the file locally. Save your ride, close the app and run the verified installer over your current installation. Local ride history stays on your computer. Each person on a shared device should sign in with their own account.

## Help

Send feedback privately from [My Ride](https://voortly.com/ride/me?tab=feedback) or see [Ride support](https://voortly.com/ride/help). Leave out medical data, passwords, account codes and private routes.

Choose the file for your operating system under **Assets**. GitHub’s automatic source archives only contain the distribution repository.
