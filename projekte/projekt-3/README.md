# Data-Driven Denim: Textanalyse von 10-K-Berichten

> Gruppenarbeit (Assignment 2, Gruppe 4) an der Universität Tübingen: Textanalyse der Lageberichte (MD&A) und Risikofaktoren aus zehn Jahren 10-K-Berichten (GJ 2016-2025) von Levi Strauss, Columbia Sportswear und Oxford Industries, verknüpft mit XBRL-Finanzdaten und verglichen mit dem Geschäftsbericht 2025 der Zalando SE. Abschluss mit einem Memo an den CFO von Levi Strauss aus Sicht des Controllings.
**Notebook:** [`Assignment_2_Group4_final.ipynb`](Assignment_2_Group4_final.ipynb)

## 🎯 Ziel
Was verraten die Geschäftsberichte der Wettbewerber über Stimmung, Unsicherheit, strategische Positionierung und Risiken, und wie kann das Controlling diese Informationen in Planung und Budgetierung nutzen?

## ⚙️ Vorgehen
1. **Daten sammeln:** CIKs und SIC-Codes über die SEC-API, automatischer Download der letzten zehn 10-K-Berichte je Unternehmen von EDGAR (mit Caching und Rate-Limit nach SEC-Fair-Access-Policy)
2. **Extrahieren:** MD&A (Item 7) und Risk Factors (Item 1A) aus dem HTML, 60 Abschnitte inkl. Plausibilitätsprüfung
3. **Messen:** Tonalität und Unsicherheitsanteil mit dem Loughran-McDonald-Wörterbuch (inkl. Negationsfenster); Benchmark aus dem Kurs exakt reproduziert (Levi GJ 2025: 13.161 Wörter, Tonalität −0,737)
4. **Interpretieren:** Vergleich der Unternehmen, Umsatzwachstum aus der XBRL-API (bereinigt um Konzeptwechsel nach ASC 606 und Restatements), Top-Negativwörter
5. **Internationaler Vergleich:** Zalando-Geschäftsbericht (PDF, PyMuPDF), Zuordnung des HGB-Lageberichts zu den 10-K-Abschnitten und kritische Prüfung, ob die US-Wörterbücher auf einen deutschen Bericht passen
6. **Controlling-Perspektive:** Positionierung (Kostenführerschaft vs. Differenzierung) im Abgleich mit Bruttomarge, SG&A-Quote und Lagerbestand; Frühwarnsignale in den Risikofaktoren (Zölle, Pandemie, Lieferketten, Geopolitik, KI); Tonalität zukunftsgerichteter Aussagen vs. Folgejahreswachstum

## 📊 Wichtigste Ergebnisse
- Levi Strauss formuliert in beiden Abschnitten am negativsten, was aber vor allem an Abschreibungs- und Restrukturierungssprache liegt und nicht an schwächerem Geschäft
- Die Tonalität zukunftsgerichteter Aussagen hat keine Vorhersagekraft für das Umsatzwachstum des Folgejahres
- Die Risikofaktoren funktionieren als Frühwarnsystem: Zölle, Pandemie, Lieferkettenprobleme und Geopolitik tauchen dort teils vor den Auswirkungen in den Zahlen auf
- Zalando ist als einziges Unternehmen positiv formuliert, was zum Teil am anderen Berichtsregime (Risiko- *und* Chancenbericht) liegt; die US-Wörterbücher passen nur eingeschränkt
- Abschluss: Skizze eines quartalsweisen Wettbewerbsberichts für den Budgetprozess

## 🛠️ Technologien
- Python 3, Jupyter Notebook
- pandas, requests, lxml, regex, matplotlib, PyMuPDF, pysentiment2
- SEC EDGAR, XBRL Company Facts API, Loughran-McDonald-Wörterbuch

## 🚀 Starten
```bash
git clone https://github.com/lazzariantonio50-lang/Bewebungen.git
cd Bewebungen/projekte/projekt-3
pip install pandas requests lxml pysentiment2 pymupdf matplotlib jupyter
jupyter notebook Assignment_2_Group4_final.ipynb   # Kernel → Restart & Run All
```

## 📚 Was ich gelernt habe
- Unstrukturierte Daten (Berichte) automatisiert sammeln, bereinigen und messbar machen
- Textkennzahlen kritisch prüfen: Was misst das Wörterbuch wirklich, und wo täuscht es?
- Text- und Finanzkennzahlen verbinden und daraus konkrete Empfehlungen für das Controlling ableiten
