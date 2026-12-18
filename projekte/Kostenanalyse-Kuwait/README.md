# Personalkosten- und Rentabilitätsanalyse: Wartungs- und Betriebspersonal (Al-Zour-Raffinerie, Kuwait)

> Excel-Modell zur Kalkulation der vollständigen monatlichen und jährlichen Kosten je Position im Vergleich zur Vergütung durch den Auftraggeber (KIPIC), inklusive Gewinn, ROI und Break-even-Zeitpunkt. Entstanden im Rahmen meines Praktikums als Project Cost Controller.
**Modell:** [`Cost_Analysis.xlsx`](Cost_Analysis.xlsx)

*Hinweis: Alle Zahlen wurden aus Datenschutzgründen verändert.*

## 🎯 Ziel
Im Rahmen der Personaloptimierung (Manpower Summary, August 2024) sollte geprüft werden, welche Positionen in den Bereichen Sulphur, Tankage und Marine wirtschaftlich besetzt werden können. Das Modell zeigt je Position, ob die monatliche Zahlung des Auftraggebers die tatsächlichen Gesamtkosten eines Mitarbeiters deckt und nach welcher Zeit sich eine Besetzung amortisiert.

## ⚙️ Funktionen
- **Vollkostenrechnung je Mitarbeiter:** Nettogehalt plus Urlaubsrückstellung, End-of-Service-Benefit (ESB), Krankheitstage, Wohn- und Verpflegungszulage, Überstunden, Transport, Visum, Flugticket, medizinische Untersuchung, PSA und Verbrauchsmaterial
- **Zentrale Annahmen als Parameter:** z. B. Zulagen- und Überstundensätze sowie Visa-, Ticket- und Untersuchungskosten werden einmal hinterlegt und wirken auf alle Positionen
- **Transportkostenvergleich:** Kosten je Mitarbeiter für Coaster, Bus und Pkw (Miete + Kraftstoff / Anzahl Passagiere)
- **Rentabilität:** monatlicher und jährlicher Gewinn, ROI und Break-even-Punkt (in Jahren, Monaten und Tagen) je Position
- **Verknüpfung mit der Personalübersicht:** Gehälter und Vergütungssätze werden aus dem Blatt `Salaries` (Ist-Besetzung, Kuwaiti Replacement, Vorschlag August 2024) gezogen

## 📊 Ergebnisse (Gesamt, 14 Positionskategorien / 19 Mitarbeiter)

| Kennzahl | Wert |
|---|---|
| Jährliche Kosten | ca. 265.000 |
| Jährliche Vergütung durch den Auftraggeber | ca. 376.000 |
| ROI | ca. 42 % |
| Break-even | ca. 8,5 Monate |

Die meisten Positionen sind profitabel. Einzelne Positionen (z. B. Operation Supervisor Sulphur) liegen jedoch unter der Kostendeckung und wurden so als Ansatzpunkte für Nachverhandlung oder Umbesetzung sichtbar.

## 🛠️ Technologien
- Excel (verknüpfte Tabellenblätter, absolute/relative Bezüge, zentrale Parameter)
- Kostenrechnung, Vollkostenkalkulation, ROI- und Break-even-Analyse

## 🚀 Öffnen
```bash
git clone https://github.com/lazzariantonio50-lang/Bewebungen.git
cd Bewebungen/projekte/projekt-2
# Cost_Analysis.xlsx mit Excel oder LibreOffice Calc öffnen
```

## 📚 Was ich gelernt habe
- Alle versteckten Kostenbestandteile einer Stelle (Rückstellungen, Zulagen, Nebenkosten) systematisch erfassen
- Ein Modell so aufbauen, dass Annahmen zentral geändert werden können
- Rentabilität je Position verständlich für die Projektleitung aufbereiten

## 🔮 Nächste Schritte
- Szenarioanalyse (z. B. Gehalts- oder Vergütungsänderungen) ergänzen
- Dashboard mit Diagrammen für die Projektleitung
