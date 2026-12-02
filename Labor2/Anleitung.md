# Labor 2 – Elektrokardiografie (EKG) · Laboranleitung

Quelle: Sakai. Die Abgabe-Fragen stehen in [Aufgabenstellung.md](Aufgabenstellung.md).

> **Achtung:** Wer schon einmal Hautreizungen durch EKG-Elektroden hatte, macht in diesem Labor keine Messungen mit Elektroden. Gegebenenfalls mit der Laborleitung absprechen.

**Ziele**
- Hardware und Software für EKG-Messungen aufbauen und testen
- Herzfrequenz und Herzfrequenzvariabilität berechnen
- Energieverbrauch bei Aktivität über die Herzfrequenz schätzen

---

## Teil 1 – Hardware-Setup

**Komponenten:** Mikrocontroller mit USB-Kabel, EMG/EKG-Sensor mit Elektroden, 3 Jumper-Kabel
**Software:** Python (Jupyter Notebook / VS Code), Arduino IDE

1. Das 4er-Kabel (schwarz/rot/weiß/gelb) an den blauen EMG/EKG-Sensor stecken.
2. Drei Jumper-Kabel in die andere Seite des 4er-Kabels stecken.
3. Mit dem Arduino verbinden (Abb. 1.1 auf Sakai):

| Kabel | Funktion | Arduino-Pin |
|---|---|---|
| rot | VCC, Versorgung | **3.3 V** |
| gelb | VOUT, analoges Signal | **A0** |
| schwarz | GND, Referenz | **GND** |

Alle Verbindungen prüfen, bevor es mit Teil 2 weitergeht.

---

## Teil 2 – EKG-Rohdaten aufnehmen

### Elektroden anbringen
Haarfreie, saubere Stellen wählen, mit Wasser oder Seife reinigen und vollständig trocknen lassen.

| Elektrode | Farbe | Position |
|---|---|---|
| 1 | weiß | **Manubrium** (oberer Teil des Brustbeins) |
| 2 | rot | linker **V6**-Ableitpunkt |
| 3 | schwarz | **Referenz**, auf der Halswirbelsäule (**C7**), möglichst wenig bewegen |

Kabel auf die Druckknöpfe stecken (**Farben beachten!**) und 2–3 cm neben der Elektrode mit hautfreundlichem Klebeband fixieren. Das reduziert Artefakte durch Kabelbewegung.

### Rohdaten im seriellen Plotter
1. Arduino IDE: Datei → Beispiele → 01.Basics → **AnalogReadSerial**, Pin **A0** prüfen, hochladen.
2. Seriellen Plotter öffnen, Baudrate anpassen. Nach kurzer Zeit sollte ein EKG erscheinen (Abb. 1.2). Wenn nicht: Hardware und Elektroden prüfen.
3. **Netzversuch (→ A2):**
   - Laptop vom Ladegerät trennen und die Daten beobachten. Dann wieder anstecken und vergleichen. Welche Unterschiede gibt es und woher kommen sie?
   - Ladegerät eingesteckt lassen und mit beiden Händen das Laptopgehäuse anfassen. Was ändert sich und warum?

### Experiment in Ruhe (10 min)
Der serielle Monitor bzw. Plotter der Arduino IDE schafft **≥ 1000 Hz** nicht zuverlässig, weil das Rendern langsamer ist als das Empfangen. Es gehen Daten verloren. Deshalb **`serialRead.ipynb`** verwenden: Das Skript liest direkt über USB und schreibt eine CSV-Datei.

- Code von Sakai: **`Lab2Code1`** (Arduino) + **`serialRead.ipynb`**, **≥ 1000 Hz**, Baudrate **500000**
1. Hardware aufbauen, Code auf den Mikrocontroller laden.
2. Einen Ort suchen, an dem die Testperson 10 min **liegen** kann. Kein Druck auf die Referenzelektrode: Polster links und rechts der Elektrode unter den Nacken legen.
3. Laptop dort aufstellen, alle Sensoren anschließen.
4. Sicherstellen, dass der Laptop in den 10 min nicht in den Ruhemodus geht.
5. `serialRead.ipynb` so einstellen, dass es **nach 10 min automatisch stoppt**.
6. `serialRead.ipynb` starten.

### Experiment in Bewegung – „Ramp and Rest" (10 min)
Verkabelung gut am Körper fixieren (gegen Bewegungsartefakte). Fahrradergometer bzw. das auf dem **Tacx** montierte Mountainbike verwenden. Der Tacx hängt über ein Netzteil am Stromnetz und kann deshalb Störrauschen einkoppeln.

| Phase | Dauer | Was |
|---|---|---|
| 1 | 2 min | auf dem Ergometer sitzen, **nicht treten**, Puls ruht |
| 2 | 3 min | **konstante Leistung**, mittlere bis schwere Anstrengung, danach erschöpft |
| 3 | 5 min | aufhören zu treten, **ruhen**, Puls erholen lassen |

> Wer sich nicht wohlfühlt, bricht ab. Genug trinken (Dehydration verfälscht die Werte).

---

## Teil 3 – Analyse der Rohdaten

### 1. Filtern (50-Hz-Rauschen)
Erst die Rohdaten ansehen: Ist **~50 Hz Netzbrummen** drin? Dann mit einem Butterworth-Tiefpass glätten:

```python
import scipy.signal
b, a = scipy.signal.butter(4, Wn, 'low', analog=False)
ecg_filtered = scipy.signal.filtfilt(b, a, ecg)
```

- `Wn` ist normiert auf die Nyquist-Frequenz: `Wn = f_cutoff / (fs/2)`.
- Bei fs = 1000 Hz ist Nyquist 500 Hz. Für einen Cutoff von ca. 40–50 Hz gilt **`Wn ≈ 0.08–0.1`**.
- Verschiedene `Wn` ausprobieren: möglichst viel Rauschen weg, möglichst viel EKG-Form erhalten. **Wahl dokumentieren** und **original gegen gefiltert** in einem Plot zeigen.

### 2. R-Zacken finden (`Lab2Functions.py`, Sakai)
`find_peaks` mit Threshold allein reicht bei echten (verrauschten) Daten nicht. Deshalb drei Schritte:

```python
import Lab2Functions as ekg

# Schritt 1: Ableitung + alle Hochpunkte der Ableitung (steilster Anstieg zur R-Zacke)
d_ECG, peaks_d_ecg = ekg.decg_peaks(ECG, time)

# Schritt 2: falsche Hochpunkte entfernen (Höhe = 0.4, Abstand = 0.5, anhand der Plots nachjustieren)
Rwave_peaks_d_ecg = ekg.d_ecg_peaks(d_ECG, peaks_d_ecg, time, 0.4, 0.5)

# Schritt 3: echtes Signalmaximum zwischen zwei Ableitungs-Peaks (in den ersten 20 %)
Rwave_t = ekg.Rwave_peaks(ECG, d_ECG, Rwave_peaks_d_ecg, time)
```

> Hinweis: In der Version des Kollegen gibt `d_ecg_peaks` ein **Tupel** `(Rwave_peaks_d_ecg, threshold)` zurück, also entpacken.

### 3. Herzfrequenz und HRV
- HF aus den Abständen aufeinanderfolgender R-Zacken: `HR = 60 / RR` [bpm]
- Ausreißer (Messfehler, Algorithmus) mit einem zweiten Butterworth-Tiefpass glätten:

```python
b2, a2 = sp.signal.butter(4, Wn, btype='lowpass')  # passendes Wn finden
exercise_hr_filt = sp.signal.filtfilt(b2, a2, exercise_hr)
```

- **HRV** = `np.std()` der **ungefilterten** Werte

### 4. Energieverbrauch schätzen
Hiilloskorpi et al. [1] geben Gleichungen für den Energieverbrauch aus der Herzfrequenz an (leichte bis schwere Aktivität). Paper auf Sakai lesen, **mindestens eine Formel** anwenden und den vorhergesagten Energieverbrauch über die Zeit plotten. Dann die Gesamtkalorien der Aktivität berechnen (in kcal).

---

## Literatur
[1] H. Hiilloskorpi, M. Pasanen, M. Fogelholm, R. M. Laukkanen, A. Mänttäri, „Use of heart rate to predict energy expenditure from low to high activity levels," *International Journal of Sports Medicine*, vol. 24, no. 05, pp. 332–336, 2003.
