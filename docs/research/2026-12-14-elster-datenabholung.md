# ELSTER-Postfach automatisch abholen (ElsterDatenabholung)

Stand: 14.12.2026

## Auftrag

Robin wollte wissen, ob Bescheide und Nachrichten des Finanzamts elektronisch und automatisch bei ihm ankommen können, ohne Login im Browser. Er fragte auch, ob die vorhandene ELSTER-Entwicklerregistrierung (Hersteller-ID) dafür reicht.

## Ergebnis

- **Ja, das geht per ERiC und ohne Browser.** Das ELSTER-Verfahren heißt `ElsterDatenabholung`, Schnittstelle v32 (Stand 23.04.2026). Es liegt im installierten ERiC 44.3.6.0 bei.
- **Was sich abholen lässt:** Postfach-Nachrichten, darunter `EPBescheid` (elektronischer Bescheid), `EPMitteilung` (Nachricht vom Finanzamt), `EPKurzmitteilung` und die DIVA-Bescheiddaten. Dazu kommen Rückmeldungen wie `EBilanzRueckmeldung` und VaSt-Belege (Bescheinigungen).
- **Der Ablauf hat drei Schritte:**
  1. `PostfachStatus` zählt die neuen Einträge, ohne sie abzuholen.
  2. `PostfachAnfrage` holt die Metadaten und die Objekt-IDs, die Anhänge kommen über OTTER.
  3. `PostfachBestaetigung` bestätigt die Abholung. Dieser Schritt ist Pflicht.
- **Voraussetzungen:**
  - eine Hersteller-ID: vorhanden, 28446 auf Robin als Person;
  - die Zertifikatsdatei (`.pfx`) des Kontos, an das das Finanzamt zustellt, samt PIN;
  - Vorgang `send-Auth`, also mit Signatur durch das Zertifikat.

  Damit läuft der Abruf unbeaufsichtigt, ohne 2FA und ohne Browser.
- **Wer bekommt Bescheide elektronisch** (§ 122a AO, Neufassung):
  - 2026 nur, wer in Mein ELSTER aktiv in die elektronische Bekanntgabe eingewilligt hat.
  - Ab 01.01.2027 ist das der Regelfall für elektronisch abgegebene Erklärungen. Wer Papier will, muss es beantragen.
  - Ein Bescheid gilt am 4. Tag nach der Bereitstellung als bekannt gegeben. Ab da laufen die Fristen, ein täglicher Abruf ist also sinnvoll.
- **Robins Konten** (Stand 14.12.2026):
  - Privat `robrobro`: Das Konto ist nur „mit E-Mail identifiziert“ und bekommt vermutlich keine Bescheide. Das Vollkonto `robb` wird gerade wiederbelebt, der Brief kommt bis ca. 23.12.2026.
  - UG: Der Aktivierungsbrief steht noch aus.

  Für beide Konten gilt: erst das Zertifikat, dann in die elektronische Bekanntgabe einwilligen, dann ist der Abruf möglich.

## Nicht geprüft

- Ein echter Abruf gegen ELSTER. Dafür fehlt bisher ein Konto, an das zugestellt wird, sowie dessen PIN.
- Ob ein `send-Auth`-Abruf auch im Testsystem mit einem Testzertifikat geht. Das wäre der nächste Schritt für eine Umsetzung in `tools/elster/`.

## Quellen

- ERiC 44.3.6.0, Schnittstellenbeschreibung ElsterDatenabholung v32: `~/.local/share/eric/doku/ERiC-44.3.6.0/Dokumentation/Datenarten/ElsterDatenabholung/Dokumentation/ElsterDatenabholung-v32.pdf` (Kapitel 5–6, 9). Beispiele liegen unter `PostfachAnfrage/Beispiele/`.
- § 122a AO, Neufassung, und das BMF-Schreiben dazu (BStBl 2026 I S. 1058):
  - Haufe/DStV: https://www.haufe.de/steuern/dstv-was-bei-digitalen-steuerbescheiden-ab-2026-gilt_172_663046.html
  - DATEV Magazin: https://www.datev-magazin.de/nachrichten-steuern-recht/steuern/update-zum-digitalen-steuerbescheid-ab-2026-erste-fragen-geklaert-143455
  - PwC: https://blogs.pwc.de/de/steuern-und-recht/article/257710/elektronische-bekanntgabe-von-steuerbescheiden-ab-2027/
