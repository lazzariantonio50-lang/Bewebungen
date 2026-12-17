# DCF-Unternehmensbewertung: Heidelberg Materials AG

> Bewertung der Heidelberg Materials AG (Ticker HEI, ISIN DE0006047004) mit der Discounted-Cash-Flow-Methode zum Bewertungsstichtag 31.12.2024, inklusive Financial Due Diligence, Forecast und Kapitalkostenherleitung.

📎 **Modell:** [`DCF.xlsx`](DCF.xlsx)

## 🎯 Ziel
Ermittlung des fundamentalen Unternehmenswerts und Werts je Aktie von Heidelberg Materials und Vergleich mit dem Börsenkurs zum 30.12.2024.

## ⚙️ Vorgehen
1. **Financial Due Diligence:** Vertikal- und Horizontalanalyse von GuV und Bilanz (2021–2024) sowie Analyse des Net Working Capital und des Cash Conversion Cycle
2. **Forecast in drei Phasen:**
   - kurzfristig (2025–2027): Umsatzwachstum je Segment über einen gewichteten Mittelwert der historischen Entwicklung, mit konservativem, realistischem und aggressivem Szenario
   - mittelfristig (2028–2032): BIP-Prognosen der relevanten Märkte als Proxy, gewichtet nach Umsatzanteilen der Regionen
   - Terminal Value: Wachstumsrate aus der Umsatz-CAGR 2021–2032 (ca. 2,8 %)
3. **Kapitalkosten:**
   - risikoloser Zins über die Svensson-Zinsstrukturkurve (Daten der Deutschen Bundesbank)
   - Beta per Regression gegen den DAX (CAPM) und alternativ über eine Peer Group (Holcim, CRH, Saint-Gobain)
   - Fremdkapitalkosten aus Marktwerten der Anleihen
4. **Bewertung:** DCF nach WACC-Ansatz sowie APV-Ansatz als Vergleich

## 📊 Ergebnisse (Basisfall)

| Kennzahl | Wert |
|---|---|
| WACC | ca. 12,0 % |
| Enterprise Value | ca. 15,3 Mrd. € |
| Equity Value | ca. 10,2 Mrd. € |
| Wert je Aktie (WACC) | ca. 56 € |
| Wert je Aktie (APV) | ca. 53 € |
| Börsenkurs 30.12.2024 | 117,92 € |

Das Modell kommt damit auf einen deutlich niedrigeren Wert als der Markt zum Stichtag. Ein wesentlicher Treiber ist die vergleichsweise hohe Kapitalkostenannahme (Beta ca. 1,4, Marktrisikoprämie ca. 9 %).

## 🛠️ Methoden & Tools
- Excel (Finanzmodell mit Szenarien)
- DCF (WACC und APV), CAPM, Peer-Group-Beta (Unlevering/Relevering)
- Nelson-Siegel-Svensson-Modell für den risikolosen Zins
- Datenquellen: Geschäftsbericht 2024, S&P Capital IQ, Deutsche Bundesbank, Yahoo Finance

## 📚 Was ich gelernt habe
- Ein vollständiges Bewertungsmodell von der Due Diligence bis zum Wert je Aktie aufbauen
- Annahmen (Wachstum, Beta, Kapitalstruktur) begründen und ihre Wirkung auf das Ergebnis einschätzen
- Unterschiede zwischen WACC- und APV-Ansatz in der Praxis
