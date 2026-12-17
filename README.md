<p align="center">
  <img src="assets/harbormaster.png" width="112" height="112" alt="HarborMaster lighthouse">
</p>

<h1 align="center">HarborMaster</h1>

<p align="center">
  Switch your local WSL websites on and off from the Windows taskbar.<br>
  An app by <b>KA Development</b>.
</p>

<p align="center">
  <a href="https://github.com/KA-Development-NL/harbormaster-releases/releases/latest"><b>⬇ Download the latest version for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="README.nl.md">Nederlands</a>
</p>

---

## What is HarborMaster?

HarborMaster is a small Windows app for anyone who builds websites. Your sites run in Linux (WSL) on your own computer, just like they will on a real server later. HarborMaster switches them on or off with one click, together with everything they need, and switches off what nobody is using.

Starting from scratch? HarborMaster sets everything up for you: WSL, Ubuntu, a web server with PHP, Composer, Node.js, Git, a database and Mailpit (which catches the mail your sites send), and a **My websites** folder on your desktop. Every folder in it is instantly a site at `http://name.localhost`. Already have Ubuntu but no web server? Then HarborMaster adds just the web server.

Want to work on an existing project? Click **Add a site → Get from GitHub** and paste its link: HarborMaster downloads it and gets it ready (Composer, npm, `.env`, key, database). **Make a new site** starts an empty HTML or PHP site, a Laravel project or an Astro site. HarborMaster recognises Laravel, Astro, Next.js, Nuxt, Vite and plain PHP or HTML sites, also when the site lives in a subfolder of a bigger project (a monorepo, such as `apps/web`). If a site won't start, HarborMaster says exactly why and what to do: PHP or Node.js missing, a PHP extension the database needs, packages or `.env` not there yet, or the database not running on the port from `.env`. Where it can fix it itself, there's a **Fix it** button. **Update web server** checks before and after whether your sites still work, and can roll back if one breaks.

Read the mail your sites send in the **Inbox**, with images from your own sites shown right away (images from the internet only when you click **Load anyway**). **Databases** lets you look inside your sites' databases (SQLite, MySQL, MariaDB, PostgreSQL): tables, rows, search, structure and export to Excel. It only reads, and only databases on your own computer.

Is an AI agent working for you (Claude Code, Codex, Gemini CLI and more)? **Autopilot (AI)** keeps your laptop awake while an agent works (or for a time you choose, without touching your power settings, with a coffee mug in the taskbar in the style you choose, or just a dot on the lighthouse, while it's on), shows which chats are busy or waiting for you and what they're running, takes you to the right terminal tab in one click, lets you search and pick up earlier chats, and safely stops dev servers that kept running after their terminal was gone.

## What you need

- Windows 11, or Windows 10 version 21H2 or newer, on an Intel or AMD (64-bit) processor
- About 15 GB of free space
- An administrator account, once, if WSL isn't on your computer yet
- An internet connection during setup

## Installing

1. Open the [latest version](https://github.com/KA-Development-NL/harbormaster-releases/releases/latest) and download **`HarborMaster_<version>_x64-setup.exe`** under *Assets*.
2. Run it. Choose your language and read the terms.
3. Does Windows SmartScreen call it an unrecognised app? That's expected: HarborMaster doesn't have a paid digital signature yet. Click **More info**, then **Run anyway**.
   Windows 11 with **Smart App Control** switched on (Windows Security > App & browser control) blocks apps without that paid signature, with no way around it. On most computers it's off or in evaluation mode, and then HarborMaster runs normally.
4. HarborMaster installs for your user only; this needs no administrator rights.
5. Open HarborMaster. No WSL yet? Choose **Yes, set everything up for me**. HarborMaster first explains what will happen and asks for your permission. Then Windows asks once for administrator rights, showing HarborMaster as the program name. Click **Yes** there. Windows may need to restart; HarborMaster then carries on by itself.

The whole setup takes about 10 to 20 minutes, depending on your internet speed.

## Updating

HarborMaster checks for a new version at startup and once a day after that. When one is ready, you'll see **Update now** in the app. An update is only installed when KA Development's digital signature checks out, and your settings, sites and Ubuntu stay exactly where they are.

Prefer doing it by hand? Download the new installer above and install it over the old one. Everything stays in place then too.

## Is the file genuine?

Every release includes a `SHA256SUMS.txt` file. Compare the checksum in PowerShell:

```powershell
Get-FileHash .\HarborMaster_<version>_x64-setup.exe -Algorithm SHA256
```

## Privacy and security

- No account, no telemetry, no ads. HarborMaster sends nothing about you or your sites to KA Development or anyone else.
- The only thing the app fetches by itself is one small update file from this page (you can turn this off in Settings). During guided setup, software comes straight from Microsoft, Ubuntu, nodejs.org, getcomposer.org and (Mailpit) GitHub, each checked against its official signature or checksum.
- When you make a site or get one from GitHub, the downloads come from the source you choose (the git link, Composer and npm). HarborMaster never shows or stores what's in your `.env`.
- Administrator rights only after your click, through the normal Windows prompt. HarborMaster never turns off your antivirus and never adds exclusions to it.
- **Autopilot (AI)** only reads what the agents keep themselves (chat name and status), never keys or logins, and stops a process only after you confirm and only if it's yours and belongs to nothing anymore.
- Found a security problem? See [SECURITY.md](SECURITY.md).

## Website

The HarborMaster website, with the update log and the community, is coming online soon. Until then, everything is right here.

## About this page

This page only holds the HarborMaster installers and update files. The app is made and maintained by **KA Development**.

© 2026 KA Development. All rights reserved. Free to use under the terms shown during installation.
