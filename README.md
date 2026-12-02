<p align="center">
  <img src="assets/icon-128.png" alt="Deckhand for Coolify logo" width="96" height="96">
</p>

<h1 align="center">Deckhand for Coolify</h1>

<p align="center">
  A Chrome extension to manage your <a href="https://coolify.io/">Coolify</a> instances directly from your browser.
</p>

<p align="center">
  <sub><b>Unofficial.</b> An independent community project, not affiliated with, endorsed by, or maintained by the Coolify team. Formerly <b>Coolify Manager</b>.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Chrome-Extension-DD5144?logo=googlechrome&logoColor=white" alt="Chrome Extension">
 <img src="https://img.shields.io/badge/v-1.5.1-blue" alt="App Version">
  <img src="https://img.shields.io/badge/License-MIT-61dafb" alt="License">
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="Deckhand for Coolify screenshot" width="600">
</p>

## Download

- **Chrome**: [Chrome Web Store](https://chromewebstore.google.com/detail/dmcclgoafojpjaflnggcnmhbenplnmpi)
- **Android**: the companion app, [Deckhand for Coolify on Google Play](https://play.google.com/store/apps/details?id=com.ontech7.coolifyManager)
- **Website**: [deckhand.losav.cc](https://deckhand.losav.cc)

## Highlights

- Manage multiple instances of Coolify servers.
- A full popup, and an expanded three-column dashboard in a tab, on the same screen with one click.
- Applications, databases and services in one list, with status summary, filters and search.
- One-click controls for start, stop, restart and deploy, with Force Rebuild and pull latest images. Actions finish even if the popup closes.
- Live deployment view with the build log, cancel, and a rollback to a previous image.
- Database details with masked connection URLs, and scheduled backups with "Back up now".
- Service details with per-container start, stop, restart and logs.
- Live logs for applications, databases and service containers.
- Servers with health status and running resources, plus restart proxy and Docker cleanup.
- Works with every Coolify version the app supports: the API version is detected per instance, and features a server lacks are hidden or explained.
- Server URLs and API tokens are kept in `chrome.storage.sync`, so they follow your Chrome account to every browser signed in with sync on. Use a token you are comfortable having there.

## Install From Source

1. Clone this repository:
   ```bash
   git clone https://github.com/ontech7/deckhand-for-coolify-extension.git
   ```
2. Open Chrome and navigate to `chrome://extensions/`
3. Enable **Developer mode** (toggle in the top right corner)
4. Click **Load unpacked** and select the cloned folder

## Configure Your Server

1. Enable API Access in Coolify (Settings → Advanced → API Access).
2. Create an API token with `read`, `read:sensitive`, `write`, and `deploy` permissions. `read:sensitive` gives access to logs and to database connection URLs, which contain passwords. Without it those aren't available, and the rest of the extension works the same.
3. In the extension, open Settings, enter the server URL (https://coolify.example.com), paste the token, test the connection, and save. Testing also detects the Coolify version.

## License & Credits

MIT License. See [LICENSE](LICENSE).

Built by Andrea Losavio • [LinkedIn](https://www.linkedin.com/in/andrea-losavio/) – [Website](https://andrealosavio.com)

## Acknowledgments

- [Coolify](https://coolify.io/) - The amazing self-hostable Heroku/Netlify alternative
- [Lucide](https://lucide.dev/) - Open-source library for icons

## Disclaimer

Deckhand for Coolify is an independent community project. It is not affiliated with, endorsed by, or maintained by the Coolify team or coolLabs. "Coolify" is used only to say which platform the extension works with. The extension was called Coolify Manager until December 2026 and was renamed at the Coolify team's request.

---

Made with ❤️ for the Coolify community
