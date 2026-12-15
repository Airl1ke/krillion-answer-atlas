# Krillion Answer Atlas

**[Download for Windows and Mac](https://github.com/Airl1ke/krillion-answer-atlas/archive/refs/heads/main.zip)** · **[Install with Tampermonkey](https://raw.githubusercontent.com/Airl1ke/krillion-answer-atlas/main/Atlas-Cloud.user.js)** · [Keyboard shortcuts](#keyboard-shortcuts)

**v5.33** · Chrome and Firefox · Windows and macOS

Atlas brings ranked suggestions from a shared library of **164,436 entries and counting** to solo rounds and Puffer Party in [Krillion](https://krillion.io/). It looks up the current prompt as you play. You don’t need an export key or a separate answer file.

**Automatic sharing is on while Atlas is enabled.** Atlas sends prompts for suggestions and reports successful answers. Review [Data and controls](#data-and-controls) before enabling it.

## Install

Already use Tampermonkey? [Open the userscript](https://raw.githubusercontent.com/Airl1ke/krillion-answer-atlas/main/Atlas-Cloud.user.js), choose **Install** or **Update**, then refresh [Krillion](https://krillion.io/).

For guided setup, follow these steps.

1. [Download the Windows and Mac ZIP](https://github.com/Airl1ke/krillion-answer-atlas/archive/refs/heads/main.zip).
2. On Windows, right-click the ZIP and choose **Extract All**. On a Mac, double-click the ZIP in Finder.
3. Open **Start-Here.html** in Chrome or Firefox. Follow the guide to add Tampermonkey and install Atlas.
4. Refresh [Krillion](https://krillion.io/). Review the sharing prompt and choose whether to enable Atlas.

## Play a round

<img src="Answers.png" width="370" alt="Example round with the red pixel ON AIR button and nine ranked suggestions">

- **Answers** lists nine suggestions per page. Pick one to fill the game input. **Settings → Submit when I pick an answer** also sends it.
- The quick switch follows the game mode. Solo and Party auto-answer start off on a fresh install. **Party controls** includes queue settings.
- **ON AIR** opens the sharing status in **Memory**. It means sharing is enabled. Check the pending count and use **Retry** to try again.
- **Memory → Export my answers** saves personal successes recorded since version 5.28. **Import JSON** merges a local backup into your suggestions. Imports do not get uploaded as reports or added to your personal export.

<details>
<summary>Manual setup and troubleshooting</summary>

If the guide cannot copy the script, use the included [Atlas-Cloud.user.js](Atlas-Cloud.user.js) file.

1. Add Tampermonkey to [Chrome](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) or [Firefox](https://addons.mozilla.org/en-US/firefox/addon/tampermonkey/). In Chrome, go to **Manage Extension** for Tampermonkey and enable [Allow User Scripts](https://www.tampermonkey.net/faq.php#Q209).
2. Open the userscript as plain text in Notepad on Windows or TextEdit on Mac. Copy the entire file. The script runs through Tampermonkey. Do not launch the JavaScript file as a desktop program.
3. Choose **Create a new script** in the Tampermonkey menu. Replace all template text with the copied script and save it. If Tampermonkey asks for permission to reach the Atlas server, check the hostname below.
4. Refresh Krillion. Choose **Cancel** on the participation prompt to leave Atlas inactive.

| Symptom | What to check |
| --- | --- |
| No panel | Check the extension, website access and script are enabled. Refresh the game and use **Show Krillion Answer Atlas on screen** in Tampermonkey. |
| No cloud suggestions | In Tampermonkey, run **Atlas • Test live cloud**. A key is optional for the public test. Check connectivity and permissions for the exact service hostname above. |
| Keyboard shortcut conflicts | Click the suggestion directly. If two panels appear, disable the older script. |
| Local count is zero | Cloud suggestions load per prompt. The Memory counters describe local data. |
| Sharing is delayed | Open **ON AIR**. If a rate limit was reached, wait before retrying. |

</details>

## Keyboard shortcuts

| Action | Windows | Mac |
| --- | --- | --- |
| Select all, copy | Ctrl+A, Ctrl+C | ⌘A, ⌘C |
| Paste, save in editor | Ctrl+V, Ctrl+S | ⌘V, ⌘S |
| Cycle suggestions in the game input | Tab / Shift+Tab | Tab / Shift+Tab |
| Pick from this page | Alt+1–9 | Option+1–9 |
| Show or hide Atlas | Alt+H | Option+H |

## Data and controls

The script runs on `https://krillion.io/*`. It uses Tampermonkey storage for preferences, local results, pending reports and any export key you explicitly save. The setup page includes a copy of the script and sends no game data.

While enabled, Atlas sends the current prompt to `krillion-atlas-09a323e.shinycrownvanilla.workers.dev`. For successful results matched to a recent submission, including helper submissions, it sends the prompt, answer, rarity tier, game mode, time and a random report ID. The service receives network information and uses a salted hash of a network range to count reports and apply rate limits. Matching reports from three network ranges within seven days can add an answer to the shared library. This reduces false reports but cannot prove gameplay. Pending uploads retry for up to 24 hours while Atlas is active. Use one game tab at a time.

- **Pause** with **Atlas • turn off** in Tampermonkey. Choose **Atlas • enable** to restart. Hiding or collapsing the panel keeps sharing active.
- **Full export** is optional and requires a private key. Use **Atlas • enter export key**, then **Atlas • download full cloud JSON**. Use **Atlas • forget export key** to remove the saved key. Keep keys and personal backups private.
- **Update** by backing up your answers, opening your existing Atlas entry in the Tampermonkey dashboard and replacing its code with the new version. Keep one copy enabled. Updates are manual.
- **Remove** by exporting any personal results you want to keep and deleting the script in the Tampermonkey dashboard. Removing Atlas does not withdraw reports already sent.

Use Atlas only where game and room rules permit it. This is a community userscript.


## Credits

This version builds on [YourAverageCow’s Krillion Helper](https://github.com/YourAverageCow/krillion-helper). The embedded VT323 font includes its license in the userscript. Offline word suggestions use the [ENABLE dictionary](https://github.com/dolph/dictionary) and compound spellings adapted from [Christina Gagné’s dataset](https://doi.org/10.17632/yyvb36r574.1) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
