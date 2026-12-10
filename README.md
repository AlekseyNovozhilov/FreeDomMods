**English** | [Русский](README.ru.md)

<p align="center">
  <img src="docs/logo.png" alt="FreeDomMods" width="180">
</p>

# FreeDomMods

**A free home for mods.**

FreeDomMods is a free application for installing game modlists with peer-to-peer archive downloads. If an archive is published on the tracker and available from other users, the app can download it from them. Archives unavailable through P2P are downloaded from their original sources, automatically or manually depending on the source and your account.

The application is based on the open-source [Wabbajack](https://github.com/wabbajack-tools/wabbajack) project and supports `.wabbajack` modlist packages.

## Download

**[Download FreeDomMods 1.3.9 for Windows x64](https://github.com/AlekseyNovozhilov/FreeDomMods/releases/download/v1.3.9/FreeDomMods-1.3.9-windows-x64.zip)**

[All releases](https://github.com/AlekseyNovozhilov/FreeDomMods/releases)

To run the application, download **FreeDomMods-1.3.9-windows-x64.zip**. GitHub automatically adds **Source code (zip / tar.gz)** links: those are snapshots of this documentation repository, not the application package.

Downloading and using the app is free. No paid subscription is required. Supporting the project is optional.

## Features

- Install modlists from the catalog or a local `.wabbajack` file.
- Use **Install** to check the game and required files, reuse downloaded archives, download missing files, and install the modlist into your chosen folder.
- Use **Download only** to fetch mod archives without an installed game, then install the modlist later.
- Download available archives through BitTorrent with integrity verification.
- Share identical archives between users of different modlists. Files are matched by their contents, not just their names.
- Optionally seed downloaded archives.
- Manage shared files grouped by modlist: enable or disable individual archives, use bulk actions, or remove entries from sharing.
- Automatically submit selected archives for approval and publish approved files when sharing is enabled.
- Resize the checks and current-step/downloads panels by dragging the horizontal divider. Each panel scrolls independently.
- View missing archives in a manual download list with **Open page** and P2P retry buttons. Archives are sorted by size, largest first. Downloaded and verified files disappear from the list.
- Set an upload limit and automatically map ports through UPnP/NAT-PMP on compatible routers.
- View lifetime BitTorrent download and upload totals, along with current transfer speeds.
- Keep the application running in the system tray. Closing the window minimizes it to the tray by default.
- Choose between English and Russian. English is selected on first launch.

## Quick start

1. Download the ZIP linked above.
2. Extract the entire archive into a dedicated folder, such as `C:\FreeDomMods`. Keep the `Extractors` and `Tools` folders alongside the executable.
3. Run `FreeDomMods.exe` as a regular user. The app is portable; you do not need to install it or install .NET separately.
4. English is the default language. To switch to Russian, open **Settings → Language → Русский**, save your choice, and restart the app.
5. Open **P2P**, expand **P2P settings**, enable **Download through BitTorrent and share pieces during downloads**, and click **Save**.
6. Choose a modlist from the catalog, or click **Install from disk** and select a `.wabbajack` file.
7. Read the modlist author's instructions. Select your installation and download folders, complete any required account sign-ins, and follow the pre-installation checks.

Each modlist author specifies the required game, DLC, free disk space, and additional components. Meet those requirements before installing. An installed game is not required for **Download only**.

## Install a modlist

1. Choose a modlist and select an **installation folder** and a **downloads folder**.
2. Click **Install** to begin preparation. The app checks the game, required files, and existing archives, then helps you download anything missing.
3. Complete any required sign-ins and manual downloads. Once preparation is complete, click **Install** on the ready screen.
4. The app extracts the archives and prepares the modlist in your installation folder. After installation, follow any remaining steps in the modlist author's instructions.

If you already used **Download only** or kept archives from an earlier installation, select the same downloads folder to reuse matching files.

## Download now, install later

Use **Download only** beside **Install** to download archives without installing the modlist.

1. Choose your modlist and select a downloads folder. An installation folder is not required for this mode.
2. Click **Download only**. The app skips game detection and game-file verification and downloads the mod archives through P2P and regular sources. Any required sign-ins and manual downloads still apply.
3. When all archives are downloaded and verified, the page displays **Download complete**. Choose **Done** to return to the folder selection page. Installation does not start automatically.
4. To install later, open the same `.wabbajack` package, select your installation folder and the same downloads folder, then choose **Install**. Normal game checks apply; matching downloaded archives are reused.

This mode does not download the game's own files or extract and install the modlist. Keep the modlist package and the downloaded archives until you are ready to install.

You can use one downloads folder for several modlists. Files with matching hashes are reused; missing archives and different versions are downloaded as needed.

## How downloads work

The app checks your existing files and looks for missing archives on the tracker. If peers are available, it downloads the archives through P2P. Transfer speed depends on your network, disk, and other participants' upload speeds.

If some files cannot be downloaded, the installation continues with other sources. Files requiring manual downloads appear in a list.

1. Click **Open page** beside the archive you need.
2. Download the file and save it to the folder shown above the manual download list.
3. The app detects and verifies the file, then removes it from the list.

The square circular-arrow button to the left of **Open page** retries the P2P download for that archive.

Nexus Mods may require you to sign in and confirm downloads manually. Automatic Nexus Mods downloads depend on the service's conditions and your account type.

## How to enable seeding

1. Open **P2P → P2P settings**.
2. Enable **Keep sharing completed archives while FreeDomMods is open**.
3. Click **Save** and leave the app running. It can stay in the system tray.

The two switches control different actions. The first enables P2P downloads and sharing pieces while downloading. The second keeps completed archives seeding. Enable both to download through P2P and continue sharing afterward.

Archives downloaded and verified during modlist downloading or installation are automatically added to your local sharing list with their checkboxes enabled. The global seeding switch determines whether the app shares them. Individual checkboxes let you choose which files to share.

Archives selected for sharing are automatically submitted for approval. Once approved, the app publishes and seeds them when sharing is enabled. Requests show the version from the modlist package used for the download. If an older archive has no saved version information, its version is marked as unknown.

Use **Check archives** to check publication and approval requests for your selected files.

The × button removes an entry from your local sharing list; it leaves the archive on disk. If all local copies of a file are disabled, or you exit the application completely, your computer stops sharing that file.

### Upload limit

P2P settings include a slider from 0 to 100%. **100% means no application-imposed speed limit.** For lower values, enter your connection's upload speed in Mbps: the app calculates the limit from that value. It does not measure your connection speed automatically.

Automatic port mapping requires a router that supports UPnP or NAT-PMP. Network and ISP restrictions can affect connectivity.

### Closing the app

By default, the window's close button minimizes FreeDomMods to the system tray. To exit completely, right-click the tray icon and choose **Exit**. You can change this behavior with **Minimize to the system tray when closing** in P2P settings.

## Reinstallation and updates

Keep your `downloads` folder: matching archives can be reused when reinstalling or updating a modlist. Old and new versions of a file are separate archives. The app selects the version required by the modlist package.

Completed, verified archives do not need to be downloaded again. Resuming an unfinished individual P2P archive after stopping is not currently guaranteed; that archive may restart from the beginning.

Extract each new application version into its own version-named folder. Before switching versions, exit the previous version completely through its tray menu.

## Feedback

The project is under active development and needs testing. Use [GitHub Issues](https://github.com/AlekseyNovozhilov/FreeDomMods/issues) to report a problem or suggest an improvement.

When reporting a problem, include your FreeDomMods version, modlist name and version, installation step, and the `logs\FreeDomMods.current.log` file from the application folder. Check the log for personal information before posting it.

