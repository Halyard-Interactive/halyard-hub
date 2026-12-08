<img src="images/banner.jpg" alt="The name Halyard Hub over a harbor at dusk: the H is two wooden spars lashed together with rope, the other letters are gold" width="100%">

Halyard Hub is an app for the Nintendo 3DS and 2DS. It installs Halyard Interactive's games and apps, keeps them up to date and opens them. If you make an account, it also saves your games and achievements in the cloud.

<p align="center">
  <a href="https://github.com/Halyard-Interactive/halyard-hub/releases/latest/download/HalyardHub.cia">Download</a> &nbsp;·&nbsp;
  <a href="#install">Install</a> &nbsp;·&nbsp;
  <a href="https://github.com/Halyard-Interactive/halyard-hub/releases">What's new</a>
</p>

<p align="center">
  <img src="images/games.webp" alt="The three apps as cards. Sizzle & Fizz is chosen, version 0.9.1 is ready, and the big button says Update" width="32%">
  <img src="images/stats.webp" alt="All games in the last 7 days: 12 hours 36 minutes, 26 times, and a bar for each day in the colors of the three apps" width="32%">
  <img src="images/trophies.webp" alt="A silver chef's hat on a wooden shelf: Lunch rush, serve 100 customers. Below it, Sizzle & Fizz's trophies in a case" width="32%">
</p>

## Install

<img src="images/install-qr.png" alt="QR code that installs the newest version" width="220" align="right">

You need a 3DS or 2DS with [custom firmware](https://3ds.hacks.guide) and [FBI](https://github.com/nh-server/FBI-NH).

1. On the console, open FBI and choose Remote Install, then Scan QR Code.
2. Point the camera at the code on this page.
3. Press A when FBI asks. The hub appears on the HOME Menu.

The code always installs the newest version. Without a camera, copy [HalyardHub.cia](https://github.com/Halyard-Interactive/halyard-hub/releases/latest/download/HalyardHub.cia) to the SD card and install it from FBI's SD menu.

The hub is new. So far it has been tested in an emulator, and tests on real consoles are just starting.

## The games and apps

| | What it is | Runs on |
|---|---|---|
| [Deeds & Dice](https://github.com/Halyard-Interactive/deeds-and-dice) | A property board game for up to four people | Every 3DS and 2DS |
| [Sizzle & Fizz](https://github.com/Halyard-Interactive/sizzle-and-fizz) | A cooking game | Every 3DS and 2DS |
| [Popcorn & Play](https://github.com/Halyard-Interactive/popcorn-and-play) | YouTube, with a small program on your Windows PC | New 3DS and New 2DS |

You can also install each of them from its own page. They update themselves too, so the hub is optional.

## Updates

<img src="images/updating.webp" alt="An update on its way, with the four steps listed below it" width="32%" align="right">

When the hub starts, it looks for new versions and tells you what changed. It only installs one when you press Update.

An update first downloads the whole new version and checks it. Then it deletes the old version and installs the new one, so that the HOME Menu shows the new icon. The app may end up in a different spot on the HOME Menu. Your saved games are in a separate folder on the SD card, and the hub leaves them alone.

If the Wi-Fi drops, the download carries on from where it stopped. If the battery dies halfway through an install, open the hub again and it finishes the job.

## Playtime, records and achievements

<p align="center">
  <img src="images/longest.webp" alt="An hourglass on the shelf. The longest session of Sizzle & Fizz: 1 hour 8 minutes, on October 28" width="32%">
  <img src="images/app-page.webp" alt="The page of Sizzle & Fizz: time played in the last 7 days, people served, stars, and five trophies on a shelf" width="32%">
  <img src="images/pieces.webp" alt="The pieces from Deeds & Dice. The owl is chosen, and the ones still locked are only shapes" width="32%">
</p>

Stats shows how long and how often you played in the last 7 days, the last 30 days and in all, for each app or all of them together. It also has your longest session, your days in a row, and your records and totals from each app. The 3DS keeps its own log of when apps are opened and closed, and the hub reads the times from there. That means it can show days from before you installed it.

What you win in an app looks the same in the hub: the trophies from Sizzle & Fizz, the pieces, dice and boards from Deeds & Dice, and the film reels from Popcorn & Play. You don't need an account for any of this.

There are no leaderboards yet. When they open, they will only take scores that our own software has checked.

## Accounts

<img src="images/you.webp" alt="Somebody's page: 57 of 108 achievements, a shelf with some of them, and the buttons Save now and Account" width="32%" align="right">

With an account, the hub copies your statistics, achievements and saved games to our server, so you can carry on if the console breaks or you get another one. If you've played on two consoles, the hub asks which saved game to keep. The cloud keeps the last six saved games of each app, and you can go back to any of them under Account.

An account is a username and a password. We don't ask for an email address, so we can't send you a new password. The hub shows you a recovery code once, when you sign up. Write it down, because it's the only way back in if you forget your password.

## Buttons

Everything works with the buttons or the touch screen. A chooses, B goes back, and L and R switch between Games, Stats, You and Settings. On the Stats page, left and right on the D-pad switch between the apps.

## Which consoles

3DS, 3DS XL, 2DS, New 3DS, New 3DS XL and New 2DS XL. The 3D slider works on the models that have one.

The hub takes up about 7 MB. To install an app, you need about twice its size free on the SD card, plus 16 MB. The hub tells you if there isn't enough room.

## What it uses the internet for

New versions and their notes come from GitHub, which sees your console's internet address, as any website does.

Our server is only used if you make an account. It stores your username, your password in a form nobody can read, your statistics, achievements and time played, the last six saved games of each app, which version of each app you have, and a made-up name for each console. Nobody else can see your saved games. Leaderboards will show the usernames of the people who take part.

The hub never sends your real name, your location, what you watch in Popcorn & Play, your photos, or the names of people you've met in the games. The console's log also lists other games. The hub skips those entries and doesn't keep or send them. You can delete your account, and everything stored with it, in Settings under Account.

## If something doesn't work

**FBI says the download failed.** Check the date and time in System Settings, then try again. If the code still won't work, use the .cia link above.

**The hub says there is no safe connection.** The console's date is probably wrong. Set it in System Settings.

**An app didn't install.** Press Try again. If it fails a second time, write down the number the hub shows and open an issue.

**The HOME Menu still shows the old icon.** Please tell us, along with your console model. This is the part we most want to hear about.

**Something else.** [Open an issue](https://github.com/Halyard-Interactive/halyard-hub/issues) and say which console you have, what you were doing, and the version shown in Settings.

## Credits

The sounds in the opening are recordings of a rope pulley by mikewest, a canvas cloth by zembacraftworks and a flag by RichieMcMullen. Fonts, libraries and licenses are listed in [CREDITS.md](CREDITS.md).

---

Made by Halyard Interactive, who also make [Deeds & Dice](https://github.com/Halyard-Interactive/deeds-and-dice), [Sizzle & Fizz](https://github.com/Halyard-Interactive/sizzle-and-fizz) and [Popcorn & Play](https://github.com/Halyard-Interactive/popcorn-and-play).

This is homebrew. Nintendo didn't make it and has nothing to do with it.
