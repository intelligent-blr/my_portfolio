# CRM & Product Analytics – Online-Programmierschule X

Abschlussprojekt der Weiterbildung (ITCareerHub). Analyse von CRM-Daten einer Online-Programmierschule: Vertrieb, Marketing und Produktperformance.

## Vorgehen
1. **Bereinigung:** Duplikate, irrelevante Spalten, fehlende Werte, Datentypen
2. **Deskriptive Statistik:** Lead-Qualität, Vertriebsphase, Quelle, Produkt
3. **Zeitreihen:** Deals über die Zeit, Dauer bis Abschluss, Zusammenhang mit Anrufen
4. **Kampagnen und Vertrieb:** Conversion Rate, Umsatz, Sales-Owner im Vergleich
5. **Zahlungen, Produkte, Regionen:** Erfolgsquote nach Zahlungsart, Produkt, Stadt, Deutschniveau
6. **Product Analytics:** Unit Economics je Produkt, Metriken-Baum, Hypothesen (Tests max. 2 Wochen)

## Ergebnisse
- [Präsentation: Online Programming School Analytics](./Online%20Programming%20School%20Analytics.pdf)

**Zeitreihe und Vertriebstrichter**
- Von Juni 2023 bis April 2024 steigen Anrufe und abgeschlossene Deals parallel an. Im April 2024 liegt der Höhepunkt mit mehr als 12.700 Anrufen und knapp 3.100 Deals. Danach sinken die Anrufe um 30–40 %, die Deals halbieren sich nahezu.
- Die durchschnittliche Dauer der Deals liegt deutlich über dem Median, deshalb ist der Median die aussagekräftigere Kennzahl. Die meisten Deals werden innerhalb eines Monats abgeschlossen.
- 44 % der verlorenen Deals gehen bereits am ersten Tag verloren, weitere 27 % innerhalb der ersten Woche.
- In den Phasen „Call Delayed“, „Registered on Webinar“ und „Waiting for Payment“ haben weniger als 1 % der Deals ein Abschlussdatum. Hier fehlt eine systematische Erfassung des Deal-Ausgangs.

**Marketing**
- Wenige Kampagnen erzeugen den Großteil der Leads. Spitzenreiter ist performance_max_digitalmarkt_ru_DE mit 2.650 Leads.
- Youtube_shorts_DE und 12.07.23wide_DE erreichen viele Leads, aber eine niedrige Conversion-Rate.
- Facebook Ads und Google Ads liefern die meisten Leads, haben aber eine niedrigere Conversion-Rate als Organic und SMM. Brand Search erreicht 8,9 %, Performance Max 4,2 %.
- Bei gleichem Budget erzielt discovery_DE nur halb so viele Klicks wie 12.07.23wide_DE.

**Vertrieb**
- Verkaufsvolumen und Conversion-Rate hängen nicht zusammen: Charlie Davis hat mit 2.952 abgeschlossenen Deals das größte Volumen, Oliver Taylor mit 31 % die beste Conversion-Rate (163 Deals), Diana Evans erreicht bei 1.009 Deals nur 0,1 %.
- Sara Iverson erzielt mit weniger Deals den höchsten Umsatz, Charlie Davis dagegen bei vielen Deals einen niedrigen Umsatz pro Deal.
- 9 Mitarbeiter haben nach 5 bis 11 Monaten noch keinen erfolgreichen Abschluss.

**Zahlungen, Produkte, Kunden**
- Der Hauptumsatz entsteht durch Einmalzahlungen. Die meisten Kunden wählen wiederkehrende Zahlungen, diese bringen aber nur etwa halb so viel Umsatz. Reservierungen tragen kaum zum Umsatz bei.
- Digital Marketing ist das umsatzstärkste Produkt. Die Abschlussquote ist bei allen drei Produkten ähnlich (ca. 23 %).
- Vormittagskurse verkaufen sich etwa 4,5-mal besser als Abendkurse. Web Development wird ausschließlich vormittags verkauft.
- Die meisten Kunden haben Deutschkenntnisse auf dem Niveau B1–B2. Die Abschlüsse konzentrieren sich auf wirtschaftsstarke Bundesländer wie Nordrhein-Westfalen, Bayern und Berlin.

**Unit Economics**
- Die Steigerung der Conversion-Rate bietet laut Analyse das größte Potenzial. Eine Erhöhung des durchschnittlichen Bestellwerts könnte dagegen Kunden kosten, und die Anzahl der Abschlüsse pro Kunde lässt sich wegen der Kurslaufzeiten (6 bzw. 11 Monate) nur langsam verbessern.

## Empfehlungen
1. Erfolgreiche Kampagnen sollten skaliert und die Conversion-Rate reichweitenstarker Kampagnen verbessert werden.
2. Es empfiehlt sich, Neukunden in den ersten Tagen schneller und gezielter anzusprechen, da hier die meisten Deals verloren gehen.
3. Leads und Aufgaben im Vertrieb lassen sich besser verteilen. Die Arbeitsweise erfolgreicher Mitarbeiter kann als Vorbild dienen (Mentoring).
4. Die Strategie für Reservierungen und Abendkurse sollte überarbeitet werden. Web Development und UX/UI Design haben Potenzial für mehr Marketing.
5. Der Deal-Ausgang inklusive Verlustgründen sollte in allen Phasen systematisch erfasst werden.

## Technologien
Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Jupyter Notebook, Power BI
