# Krillion Answer Atlas

**Version 5.37 · Windows and macOS · Chrome and Firefox**

Get ranked suggestions for the current [Krillion](https://krillion.io/) prompt. Atlas works in solo rounds and Puffer Party. Each lookup retrieves suggestions for one prompt. No export key or separate answer download is needed to play.

**New in v5.37** · Scroll the answer list, then use the numbered shortcuts beside the current rows. Startup sync checks personal successes saved by Atlas, including missed uploads from v5.33. Update the existing Tampermonkey entry in the same browser profile to retain those records.

**Sharing is part of Atlas.** When you enable it, Atlas sends prompts and automatically reports successful answers. Read [Data and controls](#data-and-controls) before enabling it.

## Install

1. Download this repository with **Code → Download ZIP** or use the shared Windows and Mac ZIP.
2. Extract the ZIP. On Windows, right-click and choose **Extract All**. On a Mac, double-click it in Finder.
3. Open **Start-Here.html** from the extracted folder in Chrome or Firefox. The setup page contains the full userscript and guides you through installation.
4. Open or refresh **[krillion.io](https://krillion.io/)**. Read the participation prompt and choose whether to enable Atlas.

### Manual setup

If the guide cannot copy the script, use the included [Atlas-Cloud.user.js](Atlas-Cloud.user.js) file.

1. Add Tampermonkey to [Chrome](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) or [Firefox](https://addons.mozilla.org/en-US/firefox/addon/tampermonkey/). In Chrome, go to **Manage Extension** for Tampermonkey and enable [Allow User Scripts](https://www.tampermonkey.net/faq.php#Q209).
2. Open the userscript as plain text in Notepad on Windows or TextEdit on Mac. Copy the entire file. The script runs through Tampermonkey. Do not launch the JavaScript file as a desktop program.
3. Choose **Create a new script** in the Tampermonkey menu. Replace all template text with the copied script and save it. If Tampermonkey asks for permission to reach the Atlas server, check the hostname below.
4. Refresh Krillion. Choose **Cancel** on the participation prompt to leave Atlas inactive.

| Action | Windows | Mac |
| --- | --- | --- |
| Select all, copy | Ctrl+A, Ctrl+C | ⌘A, ⌘C |
| Paste, save in editor | Ctrl+V, Ctrl+S | ⌘V, ⌘S |
| Cycle suggestions in the game input | Tab / Shift+Tab | Tab / Shift+Tab |
| Pick a numbered suggestion | Alt+1–9 | Option+1–9 |
| Show or hide Atlas | Alt+H | Option+H |

## Play a round

<img src="Answers.png" width="370" alt="Example round with the red pixel ON AIR button and nine ranked suggestions">

- **Answers** lists all suggestions in one scrolling list. Pick one to fill the game input. **Settings → Submit when I pick an answer** also sends it.
- The auto-answer checkbox follows the game mode. Solo and Party auto-answer start off on a fresh install. **Party controls** includes queue settings.
- **KRILLION READY** highlights an unused, confirmed Krillion answer in gold. Estimates do not trigger it. **No library answers** means the lookup completed without a usable saved answer. **Cloud unavailable** means Atlas could not check the library.
- **ON AIR** lights up after a successful cloud lookup. **OFF AIR** indicates a failed connection or upload. Click the badge to see pending results and choose **Retry**.
- **Memory → Export my answers** saves personal successes recorded since version 5.28. **Import JSON** merges a local backup into your suggestions. Imports do not get uploaded as reports or added to your personal export.

## Data and controls

The script runs on `https://krillion.io/*`. It uses Tampermonkey storage for preferences, local results, pending reports and any export key you explicitly save. The setup page includes a copy of the script and sends no game data.

While enabled, Atlas sends the current prompt to `krillion-atlas-09a323e.shinycrownvanilla.workers.dev`. For successful results matched to a recent submission, including helper submissions, it sends the prompt, answer, rarity tier, game mode, time and a random report ID. The service receives network information and uses a salted hash of a network range to count reports and apply rate limits. Matching reports from three network ranges within seven days can add an answer to the shared library. This reduces false reports but cannot prove gameplay. When Atlas opens it checks its own saved personal successes against the cloud, skips known answers and retries pending reports. Older local results without a receipt may be reported once again. The time and mode for older records describe the reporting session. Imports and files on disk are excluded. Use one game tab at a time.

- **Pause** with **Atlas • turn off** in Tampermonkey. Choose **Atlas • enable** to restart. Hiding or collapsing the panel keeps sharing active.
- **Full export** is optional and requires a private key. Use **Atlas • enter export key**, then **Atlas • download full cloud JSON**. Use **Atlas • forget export key** to remove the saved key. Keep keys and personal backups private.
- **Update** by backing up your answers, opening your existing Atlas entry in the Tampermonkey dashboard and replacing its code with the new version. Keep one copy enabled. Updates are manual.
- **Remove** by exporting any personal results you want to keep and deleting the script in the Tampermonkey dashboard. Removing Atlas does not withdraw reports already sent.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No panel | Check the extension, website access and script are enabled. Refresh the game and use **Show Krillion Answer Atlas on screen** in Tampermonkey. |
| No cloud suggestions | In Tampermonkey, run **Atlas • Test live cloud**. A key is optional for the public test. Check connectivity and permissions for the exact service hostname above. |
| Keyboard shortcut conflicts | Click the suggestion directly. If two panels appear, disable the older script. |
| Local count is zero | Cloud suggestions load per prompt. The Memory counters describe local data. |
| Sharing is delayed | Open **ON AIR**. If a rate limit was reached, wait before retrying. |

Use Atlas only where game and room rules permit it. This is a community userscript.


## Credits

This version builds on [YourAverageCow’s Krillion Helper](https://github.com/YourAverageCow/krillion-helper). The embedded VT323 font includes its license in the userscript. Offline word suggestions use the [ENABLE dictionary](https://github.com/dolph/dictionary) and compound spellings adapted from [Christina Gagné’s dataset](https://doi.org/10.17632/yyvb36r574.1) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
