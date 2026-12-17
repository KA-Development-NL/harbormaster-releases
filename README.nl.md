<p align="center">
  <img src="assets/harbormaster.png" width="112" height="112" alt="HarborMaster lighthouse">
</p>

<h1 align="center">HarborMaster</h1>

<p align="center">
  Je lokale websites in WSL aan en uit vanuit de taakbalk van Windows.<br>
  Een app van <b>KA Development</b>.
</p>

<p align="center">
  <a href="https://github.com/KA-Development-NL/harbormaster-releases/releases/latest"><b>⬇ Download de nieuwste versie voor Windows</b></a>
  &nbsp;·&nbsp;
  <a href="README.md">English</a>
</p>

---

## Wat is HarborMaster?

HarborMaster is een kleine app voor Windows voor iedereen die websites maakt. Je websites draaien in Linux (WSL) op je eigen computer, net als later op een echte server. HarborMaster zet ze met één klik aan of uit, met alles wat ze nodig hebben, en zet weer uit wat niemand gebruikt.

Heb je nog niets? Dan zet HarborMaster alles voor je klaar: WSL, Ubuntu, een webserver met PHP, Composer, Node.js, Git, een database en Mailpit (dat de mail van je sites opvangt), en een map **Mijn websites** op je bureaublad. Elke map daarin is meteen een site op `http://naam.localhost`. Heb je al Ubuntu, maar nog geen webserver? Dan zet HarborMaster er alleen de webserver in.

Wil je aan een bestaand project werken? Klik op **Site toevoegen → Ophalen van GitHub** en plak de link: HarborMaster haalt het op en maakt het klaar (Composer, npm, `.env`, sleutel, database). Met **Nieuwe site maken** begin je een lege HTML- of PHP-site, een Laravel-project of een Astro-site. HarborMaster herkent Laravel-, Astro-, Next.js-, Nuxt-, Vite- en gewone PHP- of HTML-sites, ook als de site in een submap van een groter project staat (een monorepo, zoals `apps/web`). Start een site niet, dan zegt HarborMaster precies waarom en wat je kunt doen: PHP of Node.js ontbreekt, de PHP mist een uitbreiding voor de database, de onderdelen of de `.env` zijn er nog niet, of de database draait niet op de poort uit `.env`. Kan HarborMaster het zelf oplossen, dan staat er een knop **Oplossen**. **Webserver bijwerken** kijkt voor en na of je sites het nog doen, en kan terugzetten als er een stukgaat.

De mail van je sites lees je in het **Postvak**, met plaatjes van je eigen sites meteen erbij (plaatjes van internet pas als je op **Toch laden** klikt). Met **Databases** kijk je in de database van je sites (SQLite, MySQL, MariaDB, PostgreSQL): tabellen, rijen, zoeken, de structuur en exporteren naar Excel. HarborMaster kijkt alleen, en alleen in databases op je eigen computer.

Werkt er een AI-agent voor je (Claude Code, Codex, Gemini CLI en meer)? **Autopiloot (AI)** houdt je laptop wakker zolang een agent werkt (of een tijd die jij kiest, zonder je energie-instellingen aan te passen, met een koffiemok in de taakbalk in de stijl die jij kiest, of alleen een stipje op het vuurtorentje, zolang het aanstaat), laat zien welke chats bezig zijn of op je wachten en wat ze laten draaien, brengt je met één klik naar het juiste terminaltabblad, laat je zoeken in eerdere chats en ermee verdergaan, en stopt veilig dev-servers die bleven draaien nadat hun terminal weg was.

## Wat heb je nodig

- Windows 11, of Windows 10 vanaf versie 21H2, met een Intel- of AMD-processor (64-bit)
- Ongeveer 15 GB vrije ruimte
- Een beheerdersaccount, één keer, als WSL nog niet op je computer staat
- Internet tijdens de installatie

## Installeren

1. Open de [nieuwste versie](https://github.com/KA-Development-NL/harbormaster-releases/releases/latest) en download **`HarborMaster_<versie>_x64-setup.exe`** onder *Assets*.
2. Start het bestand. Kies je taal en lees de voorwaarden.
3. Ziet Windows SmartScreen het als onbekend programma? Dat klopt: HarborMaster heeft nog geen betaalde digitale handtekening. Klik op **Meer informatie** en daarna op **Toch uitvoeren**.
   Staat op Windows 11 **Slim app-beheer** (Smart App Control) aan (Windows-beveiliging > App- en browserbeheer), dan blokkeert Windows apps zonder die betaalde handtekening, en daar is geen omweg voor. Op de meeste computers staat het uit of in de evaluatiemodus; dan werkt HarborMaster gewoon.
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
- Alleen voor updates haalt de app één klein bestand op van deze pagina (uit te zetten in Instellingen). Bij de begeleide installatie komt software rechtstreeks van Microsoft, Ubuntu, nodejs.org, getcomposer.org en (Mailpit) GitHub, steeds gecontroleerd met de officiële handtekening of controlesom.
- Maak je een site of haal je er een op van GitHub, dan komen de downloads van de bron die jij kiest (de git-link, Composer en npm). HarborMaster toont of bewaart nooit wat er in je `.env` staat.
- Beheerdersrechten alleen na jouw klik en via de gewone vraag van Windows. HarborMaster zet je virusscanner nooit uit en maakt er geen uitzonderingen in.
- **Autopiloot (AI)** leest alleen wat de agents zelf bijhouden (chatnaam en status), nooit sleutels of inloggegevens, en stopt een proces alleen na jouw bevestiging en alleen als het van jou is en nergens meer bij hoort.
- Een veiligheidsprobleem gevonden? Zie [SECURITY.md](SECURITY.md).

## Website

De website van HarborMaster, met het updatelogboek en de community, komt binnenkort online. Tot die tijd vind je alles hier.

## Over deze pagina

Deze pagina bevat alleen de installers en de updatebestanden van HarborMaster. De app is gemaakt en wordt onderhouden door **KA Development**.

© 2026 KA Development. Alle rechten voorbehouden. Gratis te gebruiken volgens de voorwaarden die je bij de installatie leest.
