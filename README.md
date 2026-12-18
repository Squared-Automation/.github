# Squared Automation on GitHub

This repository holds the public profile page of the Squared Automation organisation. GitHub shows [profile/README.md](profile/README.md) on [github.com/Squared-Automation](https://github.com/Squared-Automation) to everyone. Partners see a members-only page instead, from the private `.github-private` repository.

Everything here is public. Keep it to what is already on [squaredautomation.com](https://squaredautomation.com).

## Copy

The copy follows the website: the UVP, the four Services and their summaries, the method, the proof line and the sign-off. When the website's copy changes, change it here too. The brand guide in the private [Squared-Automation/brand](https://github.com/Squared-Automation/brand) repository sets the tone of voice and the rules for the name, Automation² and the orange.

## Images

`profile/images` holds generated images. Don't edit them by hand.

- **Banners**: `banner-light.png` (Paper) and `banner-dark.png` (Ink), 2560 × 800. GitHub shows the one that matches the reader's theme. They are set like the website's Home hero on design-guidelines: a flat `surface` ground with no grain, the lockup, Automation² with the Tag as its 2, and the UVP. The fonts, lockups and tokens come from the brand repository. To rebuild them, check out `brand` next to this repository and run from this folder:

  ```powershell
  & "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --hide-scrollbars --allow-file-access-from-files --force-device-scale-factor=2 --window-size=1280,400 --virtual-time-budget=3000 --screenshot="$PWD\profile\images\banner-light.png" "file:///$PWD/tools/banner.html"
  ```

  For the Ink banner, add `?theme=dark` to the URL and save it as `banner-dark.png`.

- **Service sketches**: one PNG per Service, 640 × 448 and transparent, rendered at rest from the website's generated sketches in `src/lib/components/illustrations/sketch`. Paste a sketch into [tools/sketch.html](tools/sketch.html) as it describes, then screenshot it at `--window-size=320,224 --force-device-scale-factor=2 --default-background-color=00000000`.
