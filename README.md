
# MementoMori BOI – Obtainium Update Tracker

An automated update tracker for the official MementoMori BOI Android APK.

This project uses GitHub Actions to monitor the official MementoMori website, detect new versions, and publish an HTML page compatible with Obtainium.

It also maintains a persistent version history.

**The APK is never downloaded, stored, mirrored, or redistributed by this repository.**

## Features

- Checks the official website every hour.
- Automatically detects new APK versions.
- Publishes the latest version and official download link.
- Maintains a persistent version history in `history.json`.
- Preserves previously recorded versions.
- Provides an HTML page compatible with Obtainium.
- Uses GitHub Actions and GitHub Pages.
- No external server or database required.

## How It Works

GitHub Actions automatically:

1. Retrieves the official `vars.js` file.
2. Extracts the APK version, download URL, and publication date.
3. Checks whether the version already exists in the history.
4. Adds a new entry to `history.json` when a new version is detected.
5. Generates an updated `index.html`.
6. Commits the updated files to the repository.

GitHub Pages publishes the HTML page, which Obtainium uses to detect updates.

The workflow runs every hour and can also be triggered manually.

## Official Source

All version information and APK download links are retrieved from the official website:

https://mememori-game.com/boi_official/

Version information:

https://mememori-game.com/apps/vars.js

## Repository Structure

```text
mementomori-obtainium-bridge/
├── .github/
│   └── workflows/
│       └── update-version.yml
├── index.html
├── history.json
└── README.md
```

- `update-version.yml`: Automated update checker.
- `index.html`: Public update page for Obtainium.
- `history.json`: Persistent record of detected versions.
- `README.md`: Project documentation.

## Setup

### 1. Create a GitHub repository

Create a public repository and upload the project files.

### 2. Configure GitHub Actions permissions

1. Open **Settings → Actions → General**.
2. Find **Workflow permissions**.
3. Select **Read and write permissions**.
4. Save your changes.

### 3. Enable GitHub Pages

1. Open **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose the `main` branch.
4. Select the `/ (root)` folder.
5. Save.

Your page will be available at:

```text
https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/
```

### 4. Run the workflow

Open the **Actions** tab, select **Update MementoMori version**, and click **Run workflow**.

The workflow will subsequently run automatically every hour.

## Obtainium Configuration

Add a new application in Obtainium using your GitHub Pages URL.

Example:

```text
https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/
```

Recommended settings:

- Source: HTML
- App name: MementoMori BOI
- Version extraction: `Version:\s*([0-9]+\.[0-9]+\.[0-9]+)`
- Match group: `1`

The HTML page contains a direct download link to the official APK.

Obtainium configuration options may vary depending on the installed version.

## Version History

All detected versions are stored in `history.json`.

Example:

```json
[
  {
    "version": "5.3.0",
    "date": "2026/11/30 15:31",
    "url": "https://mememori-game.com/apps/mementomori_5.3.0.apk"
  }
]
```

New versions are added to the beginning of the history.

Previously recorded versions are preserved.

The history is stored in the GitHub repository and can be viewed directly through GitHub.

## Limitations

- The history only includes versions detected after the history tracking feature was introduced.
- Previously released versions are not automatically recovered.
- Updates depend on the availability and structure of the official website.
- GitHub Actions scheduled executions may occasionally be delayed.

## Privacy and Copyright

This project does not host, mirror, modify, or redistribute the MementoMori APK.

All APK downloads are performed directly from the official MementoMori website.

This is an independent community project and is not affiliated with, endorsed by, or sponsored by Bank of Innovation or the MementoMori development team.

All game content, trademarks, and intellectual property belong to their respective owners.

Users are responsible for complying with the official website's terms and applicable laws.

## Troubleshooting

### The workflow cannot retrieve version information

Check whether the official `vars.js` file is accessible:

https://mememori-game.com/apps/vars.js

### GitHub Pages does not show the latest version

Check that:

- The GitHub Actions workflow completed successfully.
- GitHub Pages is enabled.
- The latest `index.html` was committed to the `main` branch.

### The history file is missing

Check that:

- The workflow successfully generated `history.json`.
- The commit step includes both `index.html` and `history.json`.
- GitHub Actions has write permissions.

### Obtainium cannot detect the APK

Make sure the HTML page contains a direct `.apk` link and that the version extraction expression matches the published page.

## License

The automation scripts and documentation in this repository may be used and modified under the MIT License.

This license does not apply to MementoMori, its APK, trademarks, or other third-party content.
```
