# XRechnung-Fehlercodes auf Deutsch

307 Prüfregeln der E-Rechnung (EN 16931, XRechnung 3.0.2, Peppol) mit deutscher Erklärung: was die Regel verlangt, woran es meist liegt und wie man den Fehler behebt.

Der KoSIT-Validator meldet Fehler als Kennung wie `BR-DE-15` oder `BR-CO-10` mit einem knappen, oft englischen Satz. Diese Sammlung übersetzt jede Kennung in eine Antwort, mit der man die Rechnung korrigieren kann.

- Nachschlagen im Browser: https://xrechnung-pro.de/fehler
- Datei prüfen und die Erklärungen direkt an den Meldungen sehen: https://xrechnung-pro.de/e-rechnung-pruefen
- Für Programme und KI-Agenten: [MCP-Server und HTTP-API](https://github.com/xrechnung-pro/xrechnung-mcp)

## Dateien

| Datei | Inhalt |
|---|---|
| `fehlercodes.json` | alle Regeln mit Geltungsbereich (XRechnung, EN 16931, UBL, CII), Originaltext und deutscher Erklärung |
| `fehlercodes.csv` | dieselben Texte als Tabelle |

## Beispiel

```json
{
 "code": "BR-DE-15",
 "severity": "error",
 "group": "Deutsche Regeln der XRechnung",
 "applies_to": {
  "xrechnung": true,
  "en16931": false,
  "ubl": true,
  "cii": true
 },
 "rule_text": "Das Element \"Buyer reference\" (BT-10) muss übermittelt werden.",
 "title_de": "Käuferreferenz (Leitweg-ID) fehlt",
 "meaning_de": "Eine XRechnung muss die Käuferreferenz (BT-10) enthalten. Bei Rechnungen an Behörden ist das die Leitweg-ID.",
 "cause_de": "Du hast die Leitweg-ID nicht eingetragen, oder sie steht in einem anderen Feld, etwa bei der Bestellnummer.",
 "fix_de": "Trag in BT-10 die Leitweg-ID ein, die dir die Behörde genannt hat. Bei anderen Kunden nimmst du die Referenz, die der Kunde vorgibt, zum Beispiel seine Kundennummer.",
 "url": "https://xrechnung-pro.de/fehler/br-de-15"
}
```

## Herkunft und Grenzen

Die Kennungen und Originaltexte stammen aus den Schematron-Regeln, die der Validator der KoSIT für XRechnung 3.0.2 anwendet (Geschäftsregeln `BR-*` und `PEPPOL-EN16931-*`). Die deutschen Texte hat XRechnung Pro geschrieben. Sie erklären die formalen Regeln und sind keine Steuerberatung. Fehler gefunden? Bitte ein Issue anlegen.

## English summary

German explanations (meaning, common cause, fix) for 307 business rules of EN 16931, XRechnung 3.0.2 and Peppol BIS Billing as reported by the KoSIT validator. Machine-readable in `fehlercodes.json` and `fehlercodes.csv`.

## Lizenz

Die deutschen Texte stehen unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Bei Verwendung bitte "XRechnung Pro" nennen und auf https://xrechnung-pro.de/fehler verlinken.
