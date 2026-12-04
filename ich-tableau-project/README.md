<div align="center">

# ✈️ Analyse von Flugbewegungen

### Interaktives Tableau-Dashboard zum US-Flugverkehr 2015

[![Tableau Public](https://img.shields.io/badge/Tableau_Public-Dashboard_öffnen-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/aleksandr.yuniou/viz/Project_Yuniov/Main)

![Tableau](https://img.shields.io/badge/Tool-Tableau-1F77B4?style=flat-square)
![Zeitraum](https://img.shields.io/badge/Zeitraum-2015-lightgrey?style=flat-square)
![Region](https://img.shields.io/badge/Region-USA-blue?style=flat-square)

</div>

---

## 📌 Über das Projekt

Das Dashboard analysiert den US-amerikanischen Flugverkehr im Jahr 2015. Der Fokus liegt auf dem **Vergleich von Flughäfen und Fluggesellschaften** sowie auf der Untersuchung von **Flugverspätungen, Annullierungen und saisonalen Entwicklungen**.

## 🖼️ Vorschau

![Dashboard – Übersicht](./Bildschirm_1.jpg)
![Dashboard – Analyse](./Bildschirm_2.jpg)
![Dashboard – Details](./Bildschirm_3.jpg)

---

## 🛠️ Umsetzung

- 🔗 Datenmodellierung durch physische Joins
- 📊 Erstellung zentraler KPIs
- ⏱️ Berechnung des Anteils verspäteter und annullierter Flüge
- 📈 Zeitreihenanalyse und Dual-Axis-Diagramme
- 🎛️ Dynamische Parameter und Filter (Datum, Kennzahl, Dimension)
- 🖱️ Interaktive Dashboard-Actions und Tooltips
- 🎨 Dashboard-Design nach grundlegenden Gestaltungsprinzipien

## 💻 Technologien

| Tool | Einsatz |
|------|---------|
| **Tableau** | Datenmodell, Berechnungen, Visualisierung, Dashboard |

---

## 📈 Wesentliche Erkenntnisse

### 1. Gründe für Flugausfälle

| Ursache | Anteil |
|---------|:------:|
| 🌧️ Wetter | **54 %** |
| ✈️ Fluggesellschaft (Carrier) | ~29 % |
| 🗼 Nationales Luftverkehrssystem (NAS) | ~17 % |
| 🔒 Sicherheit (Security) | gering |

- Im **Februar** erreicht der Anteil wetterbedingter Ausfälle mit **78 %** seinen Höchstwert.

> 💡 **Erkenntnis:** Wetterbedingungen haben insbesondere in den Wintermonaten einen erheblichen Einfluss auf die Zuverlässigkeit des Flugverkehrs.

### 2. Saisonale Entwicklung des Flugverkehrs

- 📉 Geringste Anzahl an Flügen: **Februar**
- 📈 Höchste Flugaktivität: **Juli**
- Mögliche Erklärung: saisonale Nachfrageschwankungen, im Sommer steigt das Aufkommen durch Urlaubs- und Reisezeit.

> 💡 **Erkenntnis:** Der Juli ist der Monat mit der höchsten betrieblichen Auslastung im untersuchten Zeitraum.

### 3. Flugausfälle aus betrieblichen Gründen

- Die meisten Ausfälle durch **Carrier** und **National Air System** treten in den **Sommermonaten** auf.
- Mögliche Erklärung: höhere Verkehrsintensität in der Urlaubszeit, die Fluggesellschaften, Flughäfen und Infrastruktur stärker belastet.

> 💡 **Erkenntnis:** Die hohe Auslastung im Sommer kann mit einem erhöhten Risiko betriebsbedingter Ausfälle verbunden sein.

### 4. Saisonale Entwicklung der Flugverspätungen

- Die höchsten Verspätungswerte treten ebenfalls im **Sommer** auf und fallen mit der höchsten Flugaktivität zusammen.
- Hohe Flughafenauslastung und begrenzte Ressourcen können Verspätungen begünstigen und verstärken.

> 💡 **Erkenntnis:** Die Sommermonate sind durch hohes Flugaufkommen und stärkere Belastung der betrieblichen Infrastruktur gekennzeichnet.

### 5. Vergleich der Fluggesellschaften

- **Southwest Airlines** weist die höchste Gesamtabweichung vom Flugplan auf.
- **Delta Air Lines** und **American Airlines** verzeichnen ebenfalls relativ hohe Gesamtwerte.
- Die durchschnittliche Verspätungsdauer ist bei den meisten Airlines vergleichbar.

> 💡 **Erkenntnis:** Die Gesamtverspätungszeit allein ist kein ausreichender Pünktlichkeitsindikator, da sie stark von der Zahl der Flüge abhängt. Aussagekräftiger sind zusätzlich die **durchschnittliche Verspätung pro Flug** und der **Anteil verspäteter Flüge**.

---

## 🔎 Zusammenfassendes Fazit

Die Analyse zeigt zwei saisonale Muster im US-Flugverkehr:

| Saison | Haupteinfluss | Auffälligkeit |
|--------|---------------|---------------|
| ❄️ **Winter** | Wetterbedingungen | Februar: 78 % wetterbedingte Annullierungen |
| ☀️ **Sommer** | Hohe betriebliche Auslastung | Mehr betriebsbedingte Ausfälle und höhere Verspätungen |

Die Zuverlässigkeit des Flugverkehrs hängt stark von saisonalen Faktoren ab: Im Winter dominiert das Wetter, im Sommer ist die hohe Auslastung die größte Herausforderung für Fluggesellschaften und Infrastruktur.

---

<div align="center">

👉 **[Zum interaktiven Dashboard auf Tableau Public](https://public.tableau.com/app/profile/aleksandr.yuniou/viz/Project_Yuniov/Main)**

</div>
