# ERiC-Lizenz: Weitergabe von ERiC und Hersteller-ID

- **Datum:** 26.11.2026 (Lizenztext aus ERiC 44.3.6.0, `lizenz.pdf` im Linux-Paket). Bei neuer ERiC-Version erneut lesen.
- **Frage:** Darf das öffentliche Repo ERiC mitliefern, und dürfen fremde Nutzer mit der Hersteller-ID des Maintainers senden?

## Ergebnis
- **ERiC mitliefern ist erlaubt, aber nur für den Hersteller selbst** (§ 4 Abs. 1): Er darf ERiC „in eigene
  Softwareprodukte integrieren und zusammen mit der eigenen Software als einheitliches Produkt … verbreiten …
  und öffentlich zugänglich machen“. Weitergabe des Nutzungsrechts und Unterlizenzen sind verboten (§ 4 Abs. 3):
  Ein Fork, der ERiC selbst weiterverteilt, braucht eine eigene Lizenz.
- **Hersteller-ID:** Der Vertrag regelt sie nicht ausdrücklich. Üblich ist: Ein Produkt, eine ID, alle Endnutzer
  senden mit der ID des Herstellers. Wer ERiC mit seiner ID an andere ausliefert, übernimmt aber Pflichten:
  - vor der Nutzung DSGVO-Informationsschreiben (Anhang 2) zeigen und **Kenntnisnahme bestätigen lassen** (§ 5 Abs. 1),
    Datenschutzhinweis anzeigen (§ 5 Abs. 2), auf Datensicherung hinweisen (§ 5 Abs. 8), auf lokale
    ERiC-Protokolldateien hinweisen (§ 15);
  - Mindestversion von ERiC einhalten und auf Updates prüfen (§ 5 Abs. 4–6);
  - Support leistet allein der Hersteller (§ 7);
  - bei Verstößen kann das LfSt **die Hersteller-ID sperren** (§ 9) – das träfe alle Nutzer.
  - Produktname darf „ELSTER“ nicht enthalten (§ 12).
- **Folge für ug-abschluss:** Weil jeder den Code ändern kann, kann der Maintainer nicht kontrollieren, was mit
  seiner ID gesendet wird. Darum bleibt es beim jetzigen Weg: ERiC nicht im Repo, jeder Nutzer registriert sich
  als Entwickler und trägt **seine eigene** Hersteller-ID in `.env` ein. Wenn später ein ausgeliefertes Produkt
  mit eigener ID kommen soll (z. B. fertiges Docker-Image), müssen vorher die § 5-/§ 15-Hinweise mit
  Bestätigung in den Ablauf und ein Hersteller (z. B. Tochter-UG) feststehen.
- Nicht geklärt: ob ELSTER einem reinen Eigennutzer ohne eigenes „Produkt“ dauerhaft eine ID gibt. In der Praxis
  hat es 2026 mit dem Produktnamen „ug-abschluss“ geklappt (ID nach drei Tagen).

## Quellen
- ERiC-Softwarehersteller-Lizenzvertrag, Bayerisches Landesamt für Steuern (`lizenz.pdf` im ERiC-Download)
- ELSTER Entwicklerseite: https://www.elster.de/eportal/infoseite/entwickler
- Open-Source-Beispiele mit ERiC: https://github.com/digitalservicebund/erica, https://www.github.com/tech4germany/steuerlotse
