# Faviconda

Choose the icon Safari shows for any website.

Faviconda is a Mac app that puts your own icons on sites in Safari's Favorites bar, bookmarks and tabs. Safari has no setting for this.

![Faviconda's window: each site with its icon on light and dark bars, and a badge showing it's active in Safari](screenshot.png)

**[Download the latest version](https://github.com/SixDemonBag/faviconda/releases/latest/download/Faviconda.dmg)** · [All releases](https://github.com/SixDemonBag/faviconda/releases)

## Install

1. Open `Faviconda.dmg` and drag Faviconda into Applications.
2. Open Faviconda from Applications.
3. Give it **Full Disk Access** in System Settings > Privacy & Security > Full Disk Access. Safari keeps its icons in a folder macOS protects, and Faviconda needs this to read and write there.
4. In Safari, go to Settings > Extensions, turn on **Faviconda**, and allow it on all websites. Do this in every Safari profile you use. The app reminds you if it's off.

Requires macOS 27.

## Use

1. Add a site from your bookmarks, or type its address.
2. Choose an image, or drop one onto the site's row.
3. Click **Apply to Safari**. Safari quits, your icons are written, and Safari reopens.

Each site shows a badge saying whether Safari is showing your icon. Faviconda stays in the menu bar and puts your icons back whenever Safari replaces them. Your icons can also be shown in grayscale.

## Privacy

Faviconda works with files on your Mac. It has no accounts, analytics or crash reporting. Its only network request is a daily check here for a newer version, which sends nothing about you or your sites and can be turned off in Settings. It reads Safari's icon cache and bookmarks, and changes only the icon cache.

[Everything Faviconda does on your Mac, and why](PRIVACY.md)

## Updates

When a new version is out, Faviconda offers it with its release notes. Choose **Install Update** and it downloads, replaces your copy and reopens. Your sites and icons are kept.

## Removing Faviconda

In Faviconda, open **Settings > Advanced** and choose **Uninstall Faviconda…**. It gives each site its original icon back, removes the Safari extension, and moves Faviconda and its settings, backups and logs to the Trash, showing each step as it goes. Afterwards, remove Faviconda from **System Settings > Privacy & Security > Full Disk Access**. Apps can't remove themselves from that list.

The original icons come from the Install State Backup, the copy of Safari's icon cache made just before Faviconda first changed it. Without that backup, or without Full Disk Access, each site gets its own icon back from the web the next time Safari shows it.

### By hand

1. If Faviconda has Full Disk Access, remove all your sites and click **Apply to Safari**, so Safari gets every site's own icon back. Otherwise, your custom icons stay until Safari next refreshes each site's icon.
2. Quit Faviconda from its menu bar icon, and move it from Applications to the Trash.
3. Move `~/Library/Application Support/Favicons` and `~/Library/Containers/fyi.cole.safari-favicons.SafariExtension` to the Trash.
4. Remove Faviconda from Full Disk Access in System Settings.

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/SixDemonBag/faviconda/issues).
