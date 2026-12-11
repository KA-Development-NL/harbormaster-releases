# Security

## Reporting a problem

Found something unsafe in HarborMaster? Report it privately via **Security → Report a vulnerability** on this page (GitHub then only sends it to KA Development). Please don't post details publicly until it's fixed. You'll get an answer as soon as possible.

## What you can check yourself

- Every installer has a checksum in `SHA256SUMS.txt` attached to its release.
- In-app updates are only installed when the signature (minisign) matches KA Development's key built into the app. The `.sig` file in each release is that signature.
- Only the latest version is supported.

---

## Nederlands

Gevonden dat HarborMaster iets onveiligs doet? Meld het privé via **Security → Report a vulnerability** op deze pagina (GitHub stuurt het dan alleen naar KA Development). Zet details niet in een openbaar bericht zolang het niet is opgelost.

Elke installer heeft een controlegetal in `SHA256SUMS.txt`; updates in de app worden alleen geïnstalleerd als de handtekening (minisign) klopt met de sleutel van KA Development die in de app zit. Ondersteund wordt alleen de nieuwste versie.
