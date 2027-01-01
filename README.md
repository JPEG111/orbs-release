![Orbs for Windows 10 and 11. Your queue, at a glance.](media/orbs.svg)

<a id="orbs"></a>
<a id="get-started"></a>

# Get started with Orbs

Orbs is a Windows app for organizing a queue of games and simulating game activity in Discord. You can review entries, change their order and see how much time remains. The interface is available in **English** and **العربية**.

> [!WARNING]
> Simulated activity may violate Discord's rules and put your account at risk. Review the rules that apply to you before using Orbs. Game support and quest credit are never guaranteed. The live Discord scan and quest credit were **not verified** for [version 1.21.22](RELEASE_NOTES_1.21.22.md).

**[Get the latest Windows installer ↓](https://github.com/JPEG111/orbs-release/releases/latest)** &nbsp; · &nbsp; [Check your download](#check-your-download) &nbsp; · &nbsp; [Paused queues](#paused-queues) &nbsp; · &nbsp; [Help](#need-help)

## Check your download

1. Open the **[latest release](https://github.com/JPEG111/orbs-release/releases/latest)**. Under **Assets**, choose the file that starts with `Orbs_Setup_` and ends with `.exe`. You can skip the source archives. No separate Python installation is needed.
2. Check the version and fingerprint for the installer you downloaded. The steps below show where to find them.
3. The installer is **unsigned** and requires administrator approval. If Windows blocks it or you see an unexpected warning, stop and keep Windows protections on.

<details>
<summary><b>How to compare the file with the release</b></summary>

In File Explorer, open the download folder. Right-click a blank area and choose **Open in Terminal**. In PowerShell, run the following command using the exact name of the file you downloaded.

```powershell
Get-FileHash -Algorithm SHA256 .\Orbs_Setup_1.21.22.exe
```

Compare all 64 characters of the result with the SHA-256 digest beside that file on its [release page](https://github.com/JPEG111/orbs-release/releases/latest). Capitalization can differ.

For **Orbs_Setup_1.21.22.exe only**, the expected result is

```text
56a6f1f1fd957387e6b306b0416d7c8f4ef1312487385617f1115d1aa4f95d76
```

Each version has a different fingerprint. If you cannot match the file to its release, do not open it. A match checks the contents against the published file. It does not verify the publisher.

</details>

<a id="make-it-yours"></a>

## First launch

Open Orbs and choose your language and Discord client. You can change both later in **Settings**.

**For review only**, switch off **One-click scan & start** and leave automatic startup off. In **Library → Discover**, review the games Orbs recognizes. In **Queue**, check the order and remaining times.

| Control | What it does |
|---|---|
| **Library** | Shows discovered games. Ambiguous or unsupported entries stay available for review. |
| **Queue** | Lets you edit times and order. Interrupted entries retain their remaining time. |
| **Scan & start** | Can accept supported desktop play quests, select Desktop and start a new queue. This can replace an existing paused queue. |
| **Automatic mode** | Can launch Orbs, scan and start a queue at Windows sign-in. This setting is optional and includes a delay and cancellation control. |

The scanner expects an **English Discord interface**, even when Orbs is in Arabic. Save unfinished Discord edits first. A scan can navigate away from settings. Keep the Discord window open and avoid scrolling or navigating while it reads the page.

## Paused queues

Version **1.21.22** changed how Orbs handles a scan when a queue is already paused.

| What happened | What happens to your paused queue |
|---|---|
| You run a review scan with **One-click scan & start** off | The existing queue stays paused. |
| The scan fails or returns incomplete results | Orbs keeps the paused session and queue. |
| **Scan & start** verifies eligible results | Orbs backs up the paused session, replaces the queue and starts the new one. |

If you want to keep the current order, use review mode. [Read the 1.21.22 change notes](RELEASE_NOTES_1.21.22.md) for what was tested.

## Updates & saved data

- **Updates.** Orbs checks when it opens and every six hours. You can also use **Settings → Check for updates**. Installation waits for active queues and scans to finish.
- **Your data.** Updates and reinstalls are designed to retain your saved queue and preferences. Orbs estimates rewards and time saved locally. Check actual progress in Discord.
- **Closing Orbs.** Closing the window leaves the app in the system tray. To exit completely, choose **Quit Orbs** from the tray menu or Settings.

## Before you use it

Orbs does not automate videos, in-Discord activities or reward claims. It does not use your account token or patch the Discord client. It is independent of Discord and provided without warranty.

<a id="scanner-resilience--12111"></a>

## Need help?

**A scan did not finish.** Check the selected client, interface language and whether the Quests page has finished loading. Leave the existing queue intact while reviewing the issue.

**The queue or settings look wrong.** Open **Settings → Open logs** and make a note of your version and the last action you took. Remove account details, personal paths and other private information before sharing diagnostics.

[Release history](https://github.com/JPEG111/orbs-release/releases) &nbsp; · &nbsp; [Latest notes](https://github.com/JPEG111/orbs-release/releases/latest) &nbsp; · &nbsp; Built by [Skandar](https://github.com/JPEG111)

<sub>This repository contains downloads and documentation. The application source is private.</sub>
