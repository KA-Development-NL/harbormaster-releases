# Veiligheid / Security

## Een probleem melden

Gevonden dat HarborMaster iets onveiligs doet? Meld het privé via **Security → Report a vulnerability** op deze pagina (GitHub stuurt het dan alleen naar KA Development). Zet details niet in een openbaar bericht zolang het niet is opgelost. Je krijgt zo snel mogelijk antwoord.

## Wat je zelf kunt controleren

- Elke installer heeft een controlegetal in `SHA256SUMS.txt` bij de release.
- Updates in de app worden alleen geïnstalleerd als de handtekening (minisign) klopt met de sleutel van KA Development die in de app zit. Het bestand `.sig` bij een release is die handtekening.
- Ondersteund wordt alleen de nieuwste versie.

---

## Reporting a problem

Found something unsafe in HarborMaster? Report it privately via **Security → Report a vulnerability** on this page (GitHub then only sends it to KA Development). Please don't post details publicly until it's fixed.

Each installer has a checksum in `SHA256SUMS.txt`; in-app updates are only installed when the minisign signature matches KA Development's key built into the app. Only the latest version is supported.
