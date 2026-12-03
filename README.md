># 🤖 Disclaimer: Entirely vibe coded; use at your own risk and may the vibes be ever in your favor.

# Auto Skip

Clicks the **Skip** button of YouTube ads on a Windows PC for you, while you
are away from the mouse and keyboard.

> Formerly "Tap to skip": earlier versions also reacted to a double tap on
> Pixel Buds. That was removed: Windows hands those taps straight to the
> media player, so the program never saw them as key presses.

## Setup

1. Download `auto_skip.exe` from the latest build: **Actions** tab → newest
   run → `auto_skip-windows` (a zip with the .exe inside).
2. Put the .exe in a folder it can stay in (for example `C:\Users\<you>\AutoSkip`)
   and copy `skip.png` next to it. `skip.png` is a tight crop of the Skip
   button's text and icon.
3. Start `auto_skip.exe`. It appears as a blue icon in the system tray
   (click the `^` arrow if Windows hides it). There is no window.

## How it works

Every 1.5 seconds the program looks at the lower-right part of the screen the
YouTube window is on and clicks the Skip button if it is there. To stay out of
your way it only does this when **both** of these are true:

- the mouse and keyboard have not been touched for 30 seconds (the program's
  own clicks do not count), and
- the active window's title contains "YouTube" (a browser tab with YouTube in
  front, also in fullscreen).

So while you are working, nothing happens on its own. If a "button" does not
disappear after 3 clicks, it is left alone until it goes away.

## Tray menu

The first line shows what the program is doing right now.

| Item | What it does |
|------|--------------|
| Paused | Stop clicking. The icon turns gray. Not remembered: the program always starts active. |
| Start with Windows | Start automatically when you sign in. Turn it on only after the .exe is in its final folder. |
| Test skip.png (in 5 s) | Switch to the browser with an ad on screen; after 5 seconds a message shows the match score, the active window's title and the idle time. |
| Reload skip.png | Pick up a changed `skip.png` without restarting. |
| Quit | Stop the program. |

## Several screens

Only the screen with the YouTube window is searched (the test searches all of
them). Screens with different scaling (for example a 4K screen at 125% and a
second one at 100%) are fine: `skip.png` is assumed to come from one of the
current screens, and for the others it is resized by the ratio of their
scaling settings. The test message lists the screens, their scaling and which
screen the match was found on.

## Notes

- Without `skip.png` nothing is clicked; the first line of the tray menu says
  so.
- `auto_skip.exe --test` runs only the test and exits.
- Files: `auto_skip.log` next to the .exe (or in `%LOCALAPPDATA%\AutoSkip`
  if the .exe's folder is read-only). `tap_to_skip.ini` and
  `tap_to_skip.log` left by the earlier "Tap to skip" version are no longer
  used and can be deleted.
- Settings are at the top of `auto_skip.py`: match threshold, search area,
  the idle time (`AUTO_IDLE_SECONDS`), the check interval and the window
  keyword. Changing them needs a rebuild (just commit the change).
- Starting the program twice shows a message instead of a second copy.
