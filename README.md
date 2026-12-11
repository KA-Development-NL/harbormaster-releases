<p align="center">
  <img src="assets/harbormaster.png" width="112" height="112" alt="Het vuurtorentje van HarborMaster">
</p>

<h1 align="center">HarborMaster</h1>

<p align="center">
  Je lokale websites in WSL aan en uit vanuit de taakbalk van Windows.<br>
  Een app van <b>KA Development</b>.
</p>

<p align="center">
  <a href="https://github.com/KelvinAarssen36/harbormaster-releases/releases/latest"><b>⬇ Download de nieuwste versie voor Windows</b></a>
  &nbsp;·&nbsp;
  <a href="#english">English</a>
</p>

---

## Wat is HarborMaster?

HarborMaster is een kleine app voor Windows voor iedereen die websites maakt. Je websites draaien in Linux (WSL) op je eigen computer, net als later op een echte server. HarborMaster zet ze met één klik aan of uit, met alles wat ze nodig hebben, en zet weer uit wat niemand gebruikt.

Heb je nog niets? Dan zet HarborMaster alles voor je klaar: WSL, Ubuntu, een webserver met PHP, Composer, Node.js, Git en een database, en een map **Mijn websites** op je bureaublad. Elke map daarin is meteen een site op `http://naam.localhost`.

## Wat heb je nodig

- Windows 11, of Windows 10 vanaf versie 21H2, met een Intel- of AMD-processor (64-bit)
- Ongeveer 15 GB vrije ruimte
- Een beheerdersaccount, één keer, als WSL nog niet op je computer staat
- Internet tijdens de installatie

## Installeren

1. Open de [nieuwste versie](https://github.com/KelvinAarssen36/harbormaster-releases/releases/latest) en download **`HarborMaster_<versie>_x64-setup.exe`** onder *Assets*.
2. Start het bestand. Kies je taal en lees de voorwaarden.
3. Ziet Windows SmartScreen het als onbekend programma? Dat klopt: HarborMaster heeft nog geen betaalde digitale handtekening. Klik op **Meer informatie** en daarna op **Toch uitvoeren**.
4. HarborMaster installeert alleen voor jouw gebruiker; daarvoor zijn geen beheerdersrechten nodig.
5. Open HarborMaster. Heb je nog geen WSL, kies dan **Ja, zet alles voor me klaar**. HarborMaster legt eerst uit wat er gebeurt en vraagt jouw toestemming. Daarna vraagt Windows één keer om beheerdersrechten, met HarborMaster als programmanaam. Klik daar op **Ja**. Misschien moet Windows daarna opnieuw opstarten; HarborMaster gaat dan vanzelf verder.

De hele installatie duurt ongeveer 10 tot 20 minuten, afhankelijk van je internet.

## Bijwerken

HarborMaster kijkt bij het opstarten en daarna één keer per dag of er een nieuwe versie is. Staat er een klaar, dan zie je in de app **Nu bijwerken**. De app installeert een update alleen als de digitale handtekening van KA Development klopt, en je instellingen, sites en Ubuntu blijven gewoon staan.

Liever met de hand? Download de nieuwe installer hierboven en installeer hem over de oude heen. Ook dan blijft alles staan.

## Is het bestand echt?

Bij elke versie staat een bestand `SHA256SUMS.txt`. Vergelijk het controlegetal in PowerShell:

```powershell
Get-FileHash .\HarborMaster_<versie>_x64-setup.exe -Algorithm SHA256
```

## Privacy en veiligheid

- Geen account, geen telemetrie, geen advertenties. HarborMaster stuurt niets over jou of je sites naar KA Development of anderen.
- Alleen voor updates haalt de app één klein bestand op van deze pagina (uit te zetten in Instellingen). Bij de begeleide installatie komt software rechtstreeks van Microsoft, Ubuntu, nodejs.org en getcomposer.org.
- Beheerdersrechten alleen na jouw klik en via de gewone vraag van Windows. HarborMaster zet je virusscanner nooit uit en maakt er geen uitzonderingen in.
- Een veiligheidsprobleem gevonden? Zie [SECURITY.md](SECURITY.md).

## Website

De website van HarborMaster, met het updatelogboek en de community, komt binnenkort online. Tot die tijd vind je alles hier.

## Over deze pagina

Deze pagina bevat alleen de installers en de updatebestanden van HarborMaster. De app is gemaakt en wordt onderhouden door **KA Development**.

© 2026 KA Development. Alle rechten voorbehouden. Gratis te gebruiken volgens de voorwaarden die je bij de installatie leest.

---

<a id="english"></a>

## English

HarborMaster is a small Windows app for people who build websites. Your sites run in Linux (WSL) on your own computer, just like on a real server later. HarborMaster switches them on or off with one click, with everything they need, and switches off what nobody uses. Don't have WSL yet? HarborMaster sets everything up for you: WSL, Ubuntu, a web server with PHP, Composer, Node.js, Git and a database, and a **My websites** folder on your desktop. A product of **KA Development**.

**Requirements:** Windows 11 or Windows 10 21H2 or newer on an Intel or AMD (64-bit) processor, about 15 GB of free space, an administrator account once if WSL isn't installed yet, and internet during setup.

**Installing:** open the [latest version](https://github.com/KelvinAarssen36/harbormaster-releases/releases/latest), download **`HarborMaster_<version>_x64-setup.exe`** under *Assets* and run it. If SmartScreen calls it an unrecognised app, that's right: HarborMaster doesn't have a paid digital signature yet. Click **More info**, then **Run anyway**. It installs for your user only. When HarborMaster sets up WSL, it first explains what happens and asks for your permission; then Windows asks once for administrator rights, with HarborMaster as the program name.

**Updating:** HarborMaster checks at startup and once a day for a new version and shows **Update now** when one is ready. Updates are only installed when KA Development's digital signature checks out, and your settings, sites and Ubuntu stay in place. You can also install a newer installer over the old one by hand.

**Verify:** each release has a `SHA256SUMS.txt`; compare with `Get-FileHash .\HarborMaster_<version>_x64-setup.exe -Algorithm SHA256`.

**Privacy:** no account, no telemetry, no ads. The only connection the app makes by itself is the update check (one small file from this page; you can turn it off). Found a security problem? See [SECURITY.md](SECURITY.md).

© 2026 KA Development. All rights reserved. Free to use under the terms shown during installation.
