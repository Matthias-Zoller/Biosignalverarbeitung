# Labor 2 – Elektrokardiografie (EKG) · Abgabe-Fragen

Quelle: Sakai. Die Nummerierung (A1–A13) ist von uns vergeben, sie passt zu den Bildnamen im Repo des Kollegen (`A2_…`, `A3_…`, `A5_…`, `A8_…`, `A9_…`, `A10_…`).

**Pflicht:** Laborbericht in LaTeX (Vorlage auf Sakai), **max. 10 Seiten**. Längere Berichte werden nicht korrigiert und mit 0 Punkten bewertet.

**Gesamt: 28 Punkte**

| Nr. | Thema | Liefern | Punkte |
|---|---|---|---|
| A1 | Messsystem-Diagramm | Diagramm + 1–2 Sätze je Komponente | 2 |
| A2 | Netzeinfluss im seriellen Plotter | kurze Erklärung | 1 |
| A3 | Ruhe-EKG, P/QRS/T markieren, Physiologie | 1 Plot + 1 Absatz | 3 |
| A4 | Aufnahmecode (Arduino + Python) beschreiben | kurze Erklärung | 1 |
| A5 | R-Zacken im gefilterten Ruhe-EKG markieren | 1 Plot | 1 |
| A6 | Mittlere HF + HRV (Std) in `MainCode2` | 1 Tabelle + wenige Sätze | 2 |
| A7 | Klassenvergleich (HeartRateData) | 2 Histogramme + Text | 3 + 1 + 2 |
| A8 | HF über das ganze Bewegungsexperiment | 1 Plot | 1 |
| A9 | Start der Belastung (erste 3 min) | 1 Plot + Text | 1 + 1 + 1 |
| A10 | Erholung (4 min ab Stopp) | 1 Plot + Text | 1 + 1 + 1 |
| A11 | Energieverbrauch über die Zeit (Hiilloskorpi) | 1 Plot + wenige Sätze | 2 |
| A12 | Gesamter Energieverbrauch in Einheiten | Python + Ergebnisse | 2 |
| A13 | Code läuft und erzeugt alle Plots | – | 1 |

---

## A1 – Messsystem (2 P)
Diagramme des Messsystems erstellen. **Jede Komponente, jeden Bus (mit Bustyp und Geschwindigkeit) und jeden Signalpfad beschriften** und kurz beschreiben (1–2 Sätze pro Komponente).

## A2 – Netzeinfluss (1 P)
Was ist im seriellen Plotter zu sehen, wenn der Laptop **nicht** am Stromnetz hängt? Was passiert, wenn man den Laptop **am Netz** mit beiden Händen am Gehäuse anfasst? (kurze Erklärung)

## A3 – Ruhe-EKG und Wellen (3 P)
Experiment in Ruhe mit einem Gruppenmitglied durchführen, ca. **5 s der gefilterten Daten** plotten. Für einen Teilnehmer **P-Welle, QRS-Komplex und T-Welle** im Plot markieren. Das physiologische Phänomen hinter jeder Welle beschreiben.
→ 1 Darstellung mit allen Teilnehmern + Markierung der Wellen für eine Person, 1 Absatz

## A4 – Aufnahmecode (1 P)
Den Code (Arduino **und** Python) beschreiben, der die EKG-Rohdaten aufnimmt. (kurze Erklärung)

## A5 – R-Zacken (1 P)
Ca. 5 s des gefilterten Ruhe-EKGs plotten und die **R-Zacken** mit den Ergebnissen der Peak-Suche markieren.

## A6 – Herzfrequenz und HRV (2 P)
Mit Python die **mittlere Herzfrequenz** und die **HRV (Standardabweichung)** bestimmen. Die Berechnung muss in **MainCode2** stattfinden. → 1 Tabelle, wenige Sätze

## A7 – Klassenvergleich (6 P)
Mittlere HF und HRV in das OneDrive-Dokument **HeartRateData** eintragen. Wenn alle Gruppen fertig sind, meldet sich die Laborleitung.

- **(a) 3 P:** Tabelle herunterladen, mit Python **zwei Histogramme** erstellen (mittlere HF der Klasse, HRV der Klasse). **Gruppenname** in die Beschriftung, Daten **nach Geschlecht einfärben**. Was fällt auf? Falls keine Unterschiede: woran könnte das liegen? (2 Darstellungen, 3–5 Sätze)
- **(b) 1 P:** Die eigenen Daten im Vergleich zur Klassenverteilung interpretieren.
- **(c) 2 P:** Klassenverteilung der mittleren HF mit der Literatur vergleichen. Sind das wirklich **Ruhe**herzfrequenzen? Warum (nicht)?

## A8 – Bewegung: HF gesamt (1 P)
Ein Gruppenmitglied macht das Experiment in Bewegung. **Gefilterte Herzfrequenz über die gesamte Zeit** plotten.

## A9 – Belastungsbeginn (3 P)
Fokus auf Teil 1 (Ruhen auf dem Ergometer).
- **(a) 1 P:** Gefilterte HF in den **ersten 3 Minuten** plotten, **Beginn des Tretens markieren**.
- **(b) 1 P:** Dynamik des HF-Anstiegs beschreiben. Wann fallen Start der Übung und Anstieg der HF **nicht** zusammen?
- **(c) 1 P:** Was ist **Cardiac Output** (2–4 Sätze)? Warum ändert eine plötzliche Aktivierung der Muskulatur den Cardiac Output nicht sofort?

## A10 – Erholung (3 P)
Zeitraum ab dem Stopp der Aktivität plus die folgenden drei Minuten.
- **(a) 1 P:** Gefilterte HF über **4 Minuten** plotten, **Ende der Aktivität markieren**.
- **(b) 1 P:** Kommt die HF auf den ursprünglichen Ruhepuls zurück? Wenn ja, wie lange dauert das und warum so lange?
- **(c) 1 P:** Ist die Erholungszeit bei Athleten kürzer als bei Untrainierten? Warum?

## A11 – Energieverbrauch über die Zeit (2 P)
Metabolischen Energieverbrauch über die Zeit mit der gewählten Gleichung aus **Hiilloskorpi et al. (2003)** berechnen (Paper in Sakai unter „Unterlagen Labor"). Ergibt die **relative Änderung** Sinn für das Experiment? Begründen. (1 Darstellung, wenige Sätze)

## A12 – Gesamtenergie (2 P)
Gesamten Energieverbrauch des Experiments berechnen und angeben in:
- Joule
- Kalorien (kcal)
- Ritter-Sport-Tafeln
- Bier
- Anteil am eigenen täglichen Kalorienbedarf

**Referenzwerte mit Wert und Quelle angeben** (Ritter Sport, Bier, eigene Person). Formel für den Tagesbedarf aus dem Internet. Berechnung in Python, Ergebnisse im Bericht.

## A13 – Code (1 P)
Der abgegebene Code läuft und erzeugt alle geforderten Plots.

---

## Abgabe auf Sakai
Gruppeneinreichung als **`Lab2_Gruppe_4.zip`** mit:

- Bericht als PDF: **`Bericht_2_Gruppe_4.pdf`** (max. 10 Seiten!)
- Haupt-Skript: **`MainCode2.ipynb`**
- Alle Datensätze, die `MainCode2` braucht
- Selbst geschriebene Python-Bibliotheken, die `MainCode2` braucht (z. B. `Lab2Functions.py`)

**Alles in eine .zip-Datei!**
