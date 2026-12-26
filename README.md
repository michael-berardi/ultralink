# UltraLink

When your call freezes, see what happened. Starlink speed, outages and obstructions live in your Mac menu bar.

**A sky view shows the patches of sky that block your dish.**

[Website](https://paretocybernetics.com/projects/ultralink/) · [Guide](docs/guide.md) · [Releases](https://github.com/michael-berardi/ultralink/releases) · [Changelog](CHANGELOG.md)

<p align="center">
  <img src="docs/popover.png" width="320" alt="The UltraLink window with speed charts and outages">
  &nbsp;
  <img src="docs/sky-view.png" width="440" alt="The sky view, showing where the dish is blocked">
</p>

## Why UltraLink

- **Always in view.** Download and upload speed, or latency, sit in the menu bar.
- **Evidence, not guesses.** Outages, dropped data, obstruction and power are charted from 15 minutes to a week.
- **Read-only.** It asks your dish for readings over your own network and never changes its settings.
- **Local history.** About a week of detail, a year of daily totals and the last 200 outages stay on your Mac.
- **Try it without a dish.** Demo mode shows sample data and writes no history.

## Install

You need macOS 13 or newer. [Download the latest release](https://github.com/michael-berardi/ultralink/releases/latest), open it and drag UltraLink to Applications. The app is signed and notarized by Apple.

## First use

Connect to your Starlink network, open UltraLink and click its menu bar icon. Speed and charts appear once it reaches the dish. If your dish uses another address, enter it in **Settings › Dish** and press Return. With your own router, make sure your network can reach the dish. No dish? Turn on **Settings › Data › Demo mode**.

## What you can do

- Check today's and this month's estimated data use.
- Inspect the obstruction map, pointing direction, tilt, GPS and firmware.
- Get a notification when the connection drops and returns, if you allow it.
- Run a speed test with the tool built into macOS.

The [guide](docs/guide.md) lists every reading.

## Compatibility and limitations

UltraLink is a Mac app and needs network access to your dish. Data use is an estimate: it can recover about 15 minutes from before launch, so do not use it to check your bill.

## Privacy

- No telemetry and no account. Readings from your dish stay on this Mac.
- The only automatic internet request is one anonymous update check a day, which you can turn off in Settings.
- The speed test contacts Apple, only when you start it.
- **Settings › Data › Erase History…** removes stored readings.
- [PRIVACY.md](PRIVACY.md) has the details.

## More

[Build from source](docs/guide.md#build-from-source) · [Updates](docs/updates.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## License

[MIT](LICENSE). UltraLink is independent and has no connection to the maker of the dish. It is part of [Pareto Cybernetics](https://paretocybernetics.com/projects/ultralink/).
