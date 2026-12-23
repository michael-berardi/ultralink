# UltraLink

<img src="docs/icon.png" width="96" height="96" alt="UltraLink icon">

UltraLink shows your Starlink speed, outages and blocked sky in the Mac menu bar.

[Website](https://paretocybernetics.com/projects/ultralink/) · [Download](https://github.com/michael-berardi/ultralink/releases/latest) · [Guide](docs/guide.md) · [Changelog](CHANGELOG.md)

<p align="center">
  <img src="docs/popover.png" width="320" alt="The UltraLink window with speed charts and outages">
  &nbsp;
  <img src="docs/sky-view.png" width="440" alt="The sky view, showing where the dish is blocked">
</p>

The video call freezes. Is it the dish, a tree in the way or something else? UltraLink helps you find out at a glance.

It reads your dish over your own network and never changes its settings.

## Install

On a Mac with macOS 13 or newer, [download the latest published UltraLink release](https://github.com/michael-berardi/ultralink/releases/latest), open it and drag UltraLink to Applications. The app is signed and checked by Apple.

## First use

Connect to your Starlink network, open UltraLink and click its icon in the menu bar. If your dish has a different address, enter it in **Settings › Dish** and press Return. With your own router, make sure your network can still reach the dish. To look around without a dish, turn on **Settings › Data › Demo mode**.

## What it shows

- Download and upload speed, or delay, right in the menu bar.
- Outages, dropped data, blocked sky, power use and how long the dish has been on.
- Charts for the last 15 minutes, hour, day and week.
- How much data you used today and this month.
- A map of the sky with the parts that are blocked.
- Notifications when the connection drops and comes back, if you allow them.
- A speed test, using the one built into macOS.

Data use is an estimate. UltraLink can fill in about 15 minutes from before it was opened, so do not use it to check your bill.

## Privacy

- No telemetry and no account. Readings from your dish stay on this Mac.
- The only automatic internet request is one anonymous update check a day. Turn it off in **Settings › Updates**, or let updates install by themselves there.
- The speed test contacts Apple, only when you start it.
- UltraLink keeps a week of detailed readings, about a year of daily totals and the last 200 outages. **Settings › Data › Erase History…** removes them.
- [PRIVACY.md](PRIVACY.md) has the details.

## More

[Build from source](docs/guide.md#build-from-source) · [Updates](docs/updates.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## License

[MIT](LICENSE). UltraLink is independent and has no connection to the maker of the dish. It is part of [Pareto Cybernetics](https://paretocybernetics.com/projects/ultralink/).
