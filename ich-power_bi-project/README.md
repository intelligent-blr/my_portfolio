# Sales & Logistics Dashboard (Power BI)

Das Dashboard analysiert einen E-Commerce-Datensatz (Olist, Brasilien, ca. 99.000 Bestellungen) in vier Bereichen: Umsatz, Logistik, Zahlungen und Bewertungen.

![Dashboard Vertrieb](./Bildschirm_1.jpg)
![Dashboard Logistik](./Bildschirm_2.jpg)
![Dashboard Zahlungen](./Bildschirm_3.jpg)
![Dashboard Bewertungen](./Bildschirm_4.jpg)

## Was ich umgesetzt habe
- **Datenaufbereitung:** Power Query, Denormalisierung der Bestelltabelle für den Sales Funnel
- **Datenmodell:** Tabellenbeziehungen, berechnete Spalte für Produktkategorien
- **DAX:** Kennzahlen u. a. Umsatz, Ø Bestellwert, Conversion Rate, aktive Kunden, Vorjahresvergleich
- **Dashboard:** 4 Tabs (Vertrieb, Logistik, Zahlungen, Bewertungen), einheitliches Design
- **Interaktivität:** dynamischer Datumsfilter, Cross-Filtering, Tooltips, Bookmarks, Navigation, Kartenvisualisierung

## Technologien
Power BI, Power Query, DAX
## Wichtigste Ergebnisse

**Umsatz**
- Der Umsatz (nur gelieferte Bestellungen, inklusive Versandkosten) beträgt 15,4 Mio. €, der durchschnittliche Bestellwert 160,58 €. 97 % aller Bestellungen wurden geliefert.
- Rund zwei Drittel des Umsatzes (ca. 10 Mio. €) entfallen auf Verkäufer aus São Paulo, danach folgen Paraná (1,4 Mio. €) und Minas Gerais (1,2 Mio. €).
- Die Kurve der abgeschlossenen Geschäfte fällt ab September stark ab. Das liegt vermutlich daran, dass für 2018 nach August keine Daten vorliegen, und nicht an einem echten Rückgang.

**Logistik**
- 91,9 % der Bestellungen kommen pünktlich an. Die Lieferzeit beträgt im Schnitt 9,3 Tage, die gesamte Durchlaufzeit 12,5 Tage.
- In den nördlichen Bundesstaaten (Roraima, Amapá, Amazonas) dauert die Lieferung 23–26 Tage und damit mehr als doppelt so lang wie im Durchschnitt.

**Zahlungen**
- Etwa 74 % der Zahlungen erfolgen per Kreditkarte, rund 19 % per Boleto.
- 72 % der Zahlungen laufen mit bis zu 3 Raten.

**Bewertungen**
- Der NPS liegt bei 62.
- Bei 1-Sterne-Bewertungen sind etwa 31 % der Bestellungen verspätet geliefert, bei 5 Sternen nur etwa 3 %.

## Empfehlungen
1. Lieferzeiten im Norden verbessern.
2. Pünktlichkeit steigern, da sie die Kundenzufriedenheit am stärksten beeinflusst.
3. Datenbasis verbessern (z. B. echte Kunden-ID verwenden).

## Hinweise und Einschränkungen
- Der Umsatz zählt nur gelieferte Bestellungen, die Zahlungen alle Bestellungen. Beide Werte sind deshalb nicht direkt vergleichbar.
- „Aktive Kunden“ basiert auf der Bestell-Kunden-ID und entspricht ungefähr der Zahl gelieferter Bestellungen, nicht echten Einzelkunden.
- Der NPS ist an die 5-Punkte-Skala angepasst (Promotoren: 4–5 Sterne, Kritiker: 1–2 Sterne).
- Die Kommentare in den Wortwolken sind auf Russisch (übersetzt).
- Das Wachstum 2018 ist mit Vorsicht zu lesen, da die Daten für 2018 unvollständig sind.
- Die Datenquellen in Power Query verweisen auf lokale Pfade (`D:\...`). Die Datei `.pbix` enthält die Daten bereits.

## Dateien
- `Yuniou_project - Deutsch.pbix`: Power BI Projekt
- `Bildschirm_1–4.jpg`: Screenshots der Dashboard-Seiten
