# Power-BI-Dashboard: Heidelberg Materials AG (GJ 2021-2025)

> Interaktiver Finanzbericht zur Heidelberg Materials AG auf Basis der Geschäftsberichte 2021-2025: GuV, Bilanz, Vorräte, Investitionen und Szenarien, aufgebaut als Power-BI-Projekt (PBIP) mit eigenem Datenmodell und rund 100 DAX-Kennzahlen. Ergänzt die [DCF-Bewertung](../dcf-heidelberg-materials/).
**Projekt:** [`PowerBI_HeidelbergMaterials_GJ2025_DE.zip`](PowerBI_HeidelbergMaterials_GJ2025_DE.zip)

![Überblicksseite des Dashboards (GJ 2025)](dashboard_ueberblick_DE.png)
*Überblicksseite: KPI-Karten, Fünfjahrestrends und Konzerngebiete für das GJ 2025*

## Ziel
Die Entwicklung von Heidelberg Materials über fünf Jahre so aufbereiten, wie es ein Controlling-Reporting für das Management tun würde: Kennzahlen auf einen Blick, Abweichungen zum Vorjahr erklären und die Wirkung von Preis-, Mengen- und Kostenänderungen auf das Ergebnis simulieren.

## Funktionen
Fünf Berichtsseiten:
- **Überblick:** KPI-Karten (Umsatz, RCOBD, RCO und Marge, Jahresüberschuss, EPS, Dividende, Free Cashflow, ROIC) mit Vorjahresvergleich und Fünfjahrestrend
- **GuV:** Ergebnisbrücke vom Umsatz zum Jahresüberschuss, Vorjahresvergleich je Position, Auswertung nach Konzerngebieten (Europa, Nordamerika, Asien-Pazifik, Afrika-Mittelmeerraum-Westasien)
- **Bilanz & Vorräte:** Eigenkapitalquote, Nettofinanzschulden, Verschuldungsgrad, Vorratsreichweite und Trade Working Capital
- **Investitionsanalyse:** Sach- und Finanzinvestitionen (inkl. M&A), Investitionen/Abschreibungen, Cash Conversion, Rendite auf das Segmentvermögen je Konzerngebiet
- **Sensitivitätsanalyse:** What-if-Parameter für Preis, Menge, Material-, Personal- und sonstigen Aufwand; Szenario-RCO im Vergleich zum Basisfall und zur Prognose 2026

## Technologien
- Power BI Desktop (PBIP-Format: Bericht und semantisches Modell als Textdateien, versionierbar mit Git)
- Datenmodell mit Faktentabelle, Positionen, Konzerngebieten und Jahrestabellen
- DAX (Vorjahreswerte, Abweichungen, Kennzahlen, What-if-Parameter, Brückenschritte)
- Eigenes Farbschema (Theme-JSON)
- Datenquelle: Geschäftsberichte der Heidelberg Materials AG 2021-2025 (aufbereitet als CSV und im Modell eingebettet)

## Öffnen
1. `PowerBI_HeidelbergMaterials_GJ2025_DE.zip` herunterladen und entpacken
2. `HeidelbergMaterials_GJ2025_DE.pbip` in Power BI Desktop öffnen
3. Auf **Aktualisieren** klicken (oder auf „Jetzt aktualisieren“ in der gelben Leiste). Die Daten sind im Modell selbst gespeichert, daher müssen Sie keinen Dateipfad anpassen

Der Ordner `Data/` enthält dieselben Zahlen zusätzlich als CSV-Dateien.

## Was ich gelernt habe
- Ein sauberes Datenmodell für Finanzdaten aufbauen (Positionen, Segmente, Jahre)
- Controlling-Kennzahlen und Vorjahresvergleiche in DAX umsetzen
- Ergebnisbrücken und Szenarioanalysen verständlich visualisieren
