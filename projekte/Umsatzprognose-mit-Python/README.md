# Umsatzprognose mit Python: Levi Strauss & Co.

> Gruppenarbeit (Gruppe 4) im Kolloquium Managerial Accounting & Cost Analysis (MACA) an der Universität Tübingen, auf Basis der Harvard-Business-School-Fallstudie zu Levi Strauss & Co. und der KI-gestützten Umsatzprognose mit Wipro. Wir erstellen in Python eine einfache Regressionsprognose für den monatlichen Bruttoumsatz, testen sie out of sample, prognostizieren das Jahr 2022 und geben Empfehlungen an den CFO.

**Notebook:** [`Group 4_MACA_Colloquium_Jupyter Notebook_V5.ipynb`](Group%204_MACA_Colloquium_Jupyter%20Notebook_V5.ipynb) (auf Englisch)

## Ziel
Lässt sich der monatliche Bruttoumsatz von Levi Strauss (USA und Kanada) aus den internen Stückzahlprognosen vorhersagen, und wie stark sollte der CFO einer algorithmischen Prognose im Vergleich zur manuellen Bottom-up-Prognose vertrauen?

## Vorgehen
1. **Fallanalyse:** Gründe für die Zusammenarbeit mit Wipro statt einer Verbesserung der manuellen Prognose; wichtigste Herausforderungen bei der Einführung (Datenqualität, Vertrauen der Mitarbeitenden, Blackbox-Modell) mit je einer Maßnahme
2. **Datenaufbereitung:** monatliche Stückzahlprognosen und realisierte Bruttoumsätze 2014–2021 sowie Prognosen für 2022 (pandas); die Jahressummen zeigen den Einbruch durch COVID-19 im Jahr 2020 (ca. −25 %)
3. **Regressionsmodell:** OLS-Regression des monatlichen Bruttoumsatzes auf die prognostizierten Stückzahlen (`np.polyfit`), Prognose je Monat, eigene MAPE-Funktion und R²
4. **Out-of-Sample-Test:** Modell mit Daten 2014–2017 geschätzt und für 2018–2021 getestet, mit MAPE und vorzeichenbehaftetem Fehler je Jahr
5. **Prognose 2022:** Abgleich der Stückzahlen mit dem Exhibit der Fallstudie, Jahresprognose und Plausibilitätsprüfung am berichteten Umsatzwachstum
6. **Empfehlungen:** Umgang mit der KI-Prognose, Reaktion auf eine mögliche Abschwächung (Lagerbestand, Preise, Marketing) und Kommunikation der Guidance gegenüber Investoren

## Wichtigste Ergebnisse
- Die prognostizierten Stückzahlen erklären rund **96 %** der Schwankung im monatlichen Bruttoumsatz (R² = 0,963), bei einem durchschnittlichen Fehler von **4,1 %** (MAPE)
- Die Steigung von **23,56 USD je Stück** entspricht dem realisierten Umsatz je prognostiziertem Stück und liegt wegen Rabatten, Großhandelskanal und Produktmix deutlich unter den Listenpreisen
- Out of sample liegt der Fehler bei 3,6–5,3 % (Höchstwert 2020), das Modell **überschätzt den Umsatz aber in jedem Testjahr** um etwa 2–3 %
- Prognose 2022: rund **2,35 Mrd. USD** Bruttoumsatz (+10 % gegenüber 2021), wegen der bekannten Überschätzung angepasst auf rund 2,30 Mrd. USD (+7 %)
- Empfehlung: den Algorithmus als einen von zwei gleichwertigen Inputs ernst nehmen, auf eine Abschwächung zuerst mit schnelleren Lagerprozessen statt mit breiten Preissenkungen reagieren und die Guidance nicht wegen eines durch die ERP-Einführung erhöhten ersten Quartals anheben

## Technologien
- Python 3, Jupyter Notebook
- pandas, NumPy (OLS-Regression mit `polyfit`)
- Prognosekennzahlen: MAPE, R², vorzeichenbehafteter Prozentfehler, Aufteilung in Trainings- und Testdaten

> Die Daten der Fallstudie (HBS-Excel-Dateien 9-224-736 und 9-224-738) sind nicht in diesem Repository enthalten; das Notebook zeigt die gespeicherten Ergebnisse.

## Was ich gelernt habe
- Ein Prognosemodell Schritt für Schritt aufzubauen und zu prüfen, statt einer einzigen Schätzung zu vertrauen
- Warum Out-of-Sample-Tests wichtig sind: Ein Modell, das die Vergangenheit gut abbildet, kann bei veränderten Bedingungen trotzdem verzerrt sein
- Modellergebnisse in konkrete Empfehlungen für Finance, Operations und die Kommunikation mit Investoren zu übersetzen
