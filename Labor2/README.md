# Labor 2 – Biosignalverarbeitung (Gruppe 4) · EKG

| Datei | Inhalt |
|---|---|
| [Aufgabenstellung.md](Aufgabenstellung.md) | Abgabe-Fragen A1–A13 (28 Punkte) + Abgabeformat |
| [Anleitung.md](Anleitung.md) | Laboranleitung von Sakai: Hardware, Elektroden, Experimente, Analyse |

## Kontext: Repo des Kollegen
https://github.com/EasyTeedy/BIO_Signalverarbeitung/tree/main/LABOR/LAB_2

| Datei dort | Wofür |
|---|---|
| `INO/Lab2Code1/Lab2Code1.ino` | Arduino: `analogRead(A0)` ohne Taktung, sendet **binäre 8-Byte-Pakete** (Sync `0xAA` + `micros()` 4 B + ADC-Wert 2 B + XOR-Prüfsumme) mit **1 000 000 Baud** |
| `serialRead.ipynb` | Python: liest die Pakete über USB, prüft die Prüfsumme, schreibt CSV (Dauer über `DURATION`) |
| `serialRead_from_dataset.ipynb` | Variante zum Einlesen aus bestehenden Daten |
| `Lab2Functions.py` | Sakai-Funktionen `decg_peaks`, `d_ecg_peaks`, `Rwave_peaks` |
| `MainCode2.ipynb`, `EKG_Auswertung.ipynb` | Auswertung |
| `data/…10_min_RUHE_EKG.csv` | Ruhe-EKG (A3, A5, A6) |
| `data/…10_sek_mit/ohne_laden_an_Netzt.csv` | Netzversuch (A2) |
| `data/…2min_chill_3min_300_400_watt_1min.csv` + `…5min_chill_nach_Power.csv` | Bewegung, auf **zwei Dateien** aufgeteilt (A8–A12) |
| `LaTeXVorlage/` | Bericht + Abbildungen `A2, A3, A5, A8, A9, A10` |

## Auffälligkeiten / offen
- Sakai fordert **500000 Baud und ≥ 1000 Hz**. Der Kollege nutzt 1 000 000 Baud und ungetaktetes Abtasten. Die tatsächliche Abtastrate aus den `micros()`-Zeitstempeln bestimmen und im Bericht angeben (für `Wn` und A1/A4).
- Bewegungsdaten sind in zwei Dateien. Die Lücke zwischen den Aufnahmen bei A8/A10 beachten (Stopp-Zeitpunkt markieren).
- Für A7 fehlt noch die **HeartRateData**-Tabelle von OneDrive (erst nachdem alle Gruppen eingetragen haben).
- Für A11/A12 fehlen noch: Formel aus dem Hiilloskorpi-Paper wählen, Referenzwerte (Ritter Sport, Bier, Tagesbedarf) **mit Quelle**.
