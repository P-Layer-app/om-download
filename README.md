<p align="center">
  <img src="omlayer-overview.png" alt="OmLayer menu-bar panel: broadcast problems over the last 24 hours" width="480" />
</p>

# OmLayer: radio stream monitoring for Mac

OmLayer is a macOS menu-bar app that listens to your internet radio stream the way your listeners hear it. It records what happened to the broadcast and answers the first question anyone asks after a night or a weekend: did the broadcast have problems? When, for how long, and why?

OmLayer connects to your public stream address. No access to your Icecast server or broadcast computer is required.

From the makers of [P-Layer](https://p-layer.app/), radio automation and playout software for Mac.

## Download

- [Download for Apple Silicon](https://github.com/P-Layer-app/Om-download/releases/latest/download/OmLayer-mac-arm64.dmg)
- [Download for Intel Macs](https://github.com/P-Layer-app/Om-download/releases/latest/download/OmLayer-mac-x64.dmg)

Every feature works for 14 days. After that, [buy a license](https://p-layer.app/buy/#omlayer) to keep monitoring.

More about OmLayer: [p-layer.app/omlayer](https://p-layer.app/omlayer/)

## What OmLayer Detects

- **Stream offline**, with the server's answer explained in plain words: for example, 404 usually means the encoder is not connected to the server, and 401 means a wrong login.
- **Connection lost while this Mac's internet was working**, so the problem is on the stream side.
- **Sound no longer arriving** while the connection stays open.
- **Silence on air**: digital silence held for about 5 seconds. Quiet passages and fades do not count.
- **Track titles missing**, or the same title for more than 10 minutes while audio plays.
- **The stream coming back**, and how long the problem lasted.

## One Look: Was Everything Fine?

Click the on-air lamp in the menu bar: green while the stream is on air, red when there is a problem. The OmLayer panel opens under it.

The **Overview** tab covers a period you choose: **Last 24 h**, **Today**, **Yesterday** or **7 days**.

- A verdict line: **No broadcast problems**, or for example **4 broadcast problems · 14 min off air**, with the share of monitored time the stream was on air.
- A period ribbon that shows when things happened. Hover over a problem in the list to see its span on the ribbon.
- Each problem with its time, duration and cause. A problem that is still going on is marked **Now**.

<p align="center">
  <img src="omlayer-offline-now.png" alt="OmLayer showing the stream offline right now: the server answered 404, mount not found" width="480" />
</p>

## Honest About Monitoring Gaps

A monitor can only report what it heard. When the Mac was asleep, had no internet, or OmLayer was quit or crashed, nobody knows what the stream did. OmLayer shows this time in a separate block, with the reason and duration, and counts it neither as on air nor as off air.

Brief reconnects that recover on their own within 10 seconds are not counted as problems. OmLayer only shows how many there were.

<p align="center">
  <img src="omlayer-monitoring-gaps.png" alt="OmLayer monitoring gaps: Mac asleep and this Mac had no internet, not counted as off-air time" width="480" />
</p>

## Notifications

OmLayer sends macOS notifications for broadcast problems that last longer than a few seconds. Silence and server errors are reported at once. A lost connection or lost sound is reported if the stream is not back within 10 seconds, and when it comes back, you are told that too. Track-title problems appear in the window and the log without a notification.

## Getting Started

1. Open the downloaded DMG and drag OmLayer to `Applications`.
2. Launch OmLayer. Its icon appears in the menu bar; OmLayer has no Dock icon.
3. Click the icon, open the **Stream** tab, paste your stream address and click **Save**.
   For a password-protected stream, put the login in the address: `http://login:password@host:8000/mount`.
4. Leave **Notifications** and **Start at login** on.

Monitoring starts right away. While it runs, OmLayer keeps the Mac from going to sleep on its own, and **Start at login** keeps it running after a restart. A spare MacBook can serve as a dedicated monitoring station.

One OmLayer watches one stream.

<p align="center">
  <img src="omlayer-stream-settings.png" alt="OmLayer Stream tab: stream URL, notifications and start at login" width="480" />
</p>

## Readable Event Log

Besides the window, OmLayer writes a plain-text log, one file per day, in `Documents/OmLayer/Logs`. The last 7 days are kept.

- Every line starts with `Broadcast:` (what listeners got) or `Monitoring:` (whether OmLayer could watch the stream).
- A line that closes a problem says when it began and how long it lasted:

```text
Broadcast: stream back after 6m 28s (since 09:33:02).
```

Only real events are written, not technical noise every second.

## License and Activation

OmLayer is commercial software with a free 14-day trial. A license is a one-time purchase for one computer and includes free updates within the current major version. Licenses issued for OmLayer 0.x keep working in 1.x.

After you buy a [license](https://p-layer.app/buy/#omlayer), activation instructions arrive by email. In OmLayer, open the **Activation** tab, copy the **Request code**, and paste the activation token you receive. Monitoring starts right away; no restart is needed.

## macOS

OmLayer runs on Apple Silicon and Intel Macs with macOS 11 Big Sur or later.

## Website

OmLayer: [p-layer.app/omlayer](https://p-layer.app/omlayer/)
Broadcast tools for macOS: [p-layer.app](https://p-layer.app/)
