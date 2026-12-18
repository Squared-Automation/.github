# Squared Automation on GitHub

This repository holds the public profile page of the Squared Automation organisation. GitHub shows [profile/README.md](profile/README.md) on [github.com/Squared-Automation](https://github.com/Squared-Automation) to everyone. Partners see a members-only page instead, from the private `.github-private` repository.

Everything here is public. Keep it to what is already on [squaredautomation.com](https://squaredautomation.com).

## Copy

The copy is the website's own, from the `design-guidelines` branch of [Squared-Automation/squaredautomation](https://github.com/Squared-Automation/squaredautomation): Home's description, the About story, the Services' names and summaries, the Partners and the company facts. When the website's copy changes, change it here too.

## Images

`profile/images` holds generated images. Don't edit them by hand. They are made from the website's `design-guidelines` branch, checked out next to this repository as `squaredautomation`.

- **Banner**: `banner.png`, 2560 × 800, set like the website's Home hero: the flat `surface` ground with the hero's window light, the lockup, Automation² with its orange 2, and the UVP. Like the website, it is light only. To rebuild it, run from this folder:

  ```powershell
  & "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --hide-scrollbars --allow-file-access-from-files --force-device-scale-factor=2 --window-size=1280,400 --virtual-time-budget=3000 --screenshot="$PWD\profile\images\banner.png" "file:///$PWD/tools/banner.html"
  ```

- **Service sketches**: one PNG per Service, 640 × 448 and transparent, rendered at rest from the website's generated sketches in `src/lib/components/illustrations/sketch`. Paste a sketch into [tools/sketch.html](tools/sketch.html) as it describes, then screenshot it at `--window-size=320,224 --force-device-scale-factor=2 --default-background-color=00000000`.

- **Avatar**: the organisation's avatar is the website's favicon, `src/lib/assets/favicon.svg`, rendered at 500 × 500. GitHub keeps it in the organisation's settings, not here.
