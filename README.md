# Firefox – Classic Tabs (prefacelift_ui look)

`userChrome.css` restores the pre-Nova look in Firefox 157+: 36 px tabs, 8 px corner radius, no violet-to-orange gradient.

## Installation

1. Open `about:config` and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Open `about:support` → **Profile Folder** → **Open Folder**.
3. Create a folder named `chrome` there and put `userChrome.css` into it.
4. Quit Firefox completely and start it again.

## Customization

You can change these variables at the top of the file:

- `--uc-tab-radius` – tab corner radius (`0` square, `4px`, `8px` default)
- `--uc-tab-height` – tab height (`36px` pre-Nova, `32px` like Nova)
- `--uc-tab-margin-block` – space above and below the tabs
- `--uc-corner-radius` – radius of toolbar buttons and the URL bar

At the bottom of the file there is a commented-out block that brings back the old blue accent color instead of violet.

## Uninstall

Delete or rename `chrome/userChrome.css` and restart Firefox.

## Note

This is an unofficial customization and a future Firefox update may break it. Keep a backup of the file.

Based on [MeecM/firefox-classic-tabs](https://github.com/MeecM/firefox-classic-tabs) (MIT).
