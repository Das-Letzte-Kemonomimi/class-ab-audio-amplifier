<div align="center">
  <p>
    <a href="README.md">🇬🇧 English</a> &nbsp;|&nbsp; <strong>🇵🇱 Polski</strong>
  </p>

  <img src="assets/renders/hero-pcb-render.png" alt="Dyskretny wzmacniacz audio klasy AB — koncepcyjny render PCB" width="900" />
  <br />
  <sub><em>Koncepcyjny render dwuwarstwowej płytki PCB oparty na projekcie z Autodesk Eagle</em></sub>

  <h1>Dyskretny wzmacniacz audio klasy AB</h1>
  <p>
    <strong>Kompaktowy, pojedynczo zasilany dyskretny stopień wyjściowy wzmacniacza audio klasy AB z polaryzacją diodową, weryfikacją czasową i AC w LTspice oraz projektem dwuwarstwowej płytki PCB w Autodesk Eagle.</strong>
  </p>

  <p>
    <a href="#architektura-układu-i-wykaz-elementów"><img src="https://img.shields.io/badge/Topologia-Klasa_AB_Push--Pull-3b82f6.svg?style=for-the-badge" alt="Klasa AB Push-Pull" /></a>
    <a href="#wyniki-symulacji-w-ltspice"><img src="https://img.shields.io/badge/Symulacja-LTspice-10b981.svg?style=for-the-badge" alt="LTspice" /></a>
    <a href="#schemat-i-płytka-pcb-w-eagle"><img src="https://img.shields.io/badge/PCB-Autodesk_Eagle-f59e0b.svg?style=for-the-badge" alt="Eagle PCB" /></a>
    <a href="docs/technical-overview.pl.md"><img src="https://img.shields.io/badge/Dokumentacja-Opis_Techniczny-6366f1.svg?style=for-the-badge" alt="Opis techniczny" /></a>
  </p>
</div>

---

## Spis treści

- [Przegląd i założenia projektowe](#przegląd-i-założenia-projektowe)
- [Dlaczego klasa AB?](#dlaczego-klasa-ab)
- [Architektura układu i wykaz elementów](#architektura-układu-i-wykaz-elementów)
- [Wyniki symulacji w LTspice](#wyniki-symulacji-w-ltspice)
- [Schemat i płytka PCB w Eagle](#schemat-i-płytka-pcb-w-eagle)
- [Uwagi konstrukcyjne i zalecenia](#uwagi-konstrukcyjne-i-zalecenia)
- [Struktura repozytorium](#struktura-repozytorium)
- [Materiały dodatkowe i źródła](#materiały-dodatkowe-i-źródła)

---

## Przegląd i założenia projektowe

Projekt przedstawia **dyskretny, komplementarny stopień wyjściowy wzmacniacza audio klasy AB** zbudowany na parze tranzystorów BJT (`2N3904` / `2N3906`) oraz układzie polaryzacji opartym na dwóch diodach (`1N4148`). Zamiast scalonej końcówki mocy wykorzystano minimalistyczną topologię przeciwsobną, która łączy wysoką liniowość klasy A z dużą sprawnością energetyczną klasy B.

### Założenia projektowe

- **Eliminacja zniekształceń skrośnych:** usunięcie strefy martwej przy przejściu sygnału przez zero, charakterystycznej dla niespolaryzowanej klasy B.
- **Wysoka sprawność energetyczna:** ograniczenie strat mocy spoczynkowej względem klasy A podczas pracy z obciążeniem `100 Ω`.
- **Pełne pasmo akustyczne:** zapewnienie płaskiego przenoszenia w zakresie słyszalnym dla człowieka (`20 Hz – 20 kHz`) i powyżej.
- **Zasilanie pojedynczym napięciem:** praca z pojedynczej szyny `10 V` DC przy użyciu punktu odniesienia `5 V` (`zasilanie2`).

---

## Dlaczego klasa AB?

![Porównanie klas pracy stopnia wyjściowego](assets/diagrams/amplifier-classes-comparison.pl.png)

| Klasa | Kąt przewodzenia | Prąd spoczynkowy | Liniowość / przejście przez zero | Kompromis sprawności |
| --- | --- | --- | --- | --- |
| **Klasa A** | `360°` (cały okres) | Wysoki (ciągła polaryzacja) | Bardzo wysoka liniowość, brak zniekształceń skrośnych | Niska sprawność przez ciągłe straty mocy DC |
| **Klasa B** | `180°` (połówka na tranzystor) | Zerowy | Wyraźna strefa martwa (ok. `±0.7 V` `V_BE`) | Wysoka sprawność, słaba jakość dla cichych sygnałów |
| **Klasa AB** | `>180°` (lekkie nachodzenie) | Niewielki (`I_biased`) | Płynne przejmowanie sygnału w pobliżu zera | Wysoka sprawność (teoretycznie ok. `78%`, w symulacji `82.37%`) |

Włączenie dwóch spolaryzowanych w kierunku przewodzenia diod krzemowych `1N4148` (`D1`, `D2`) między bazy tranzystorów `Q2` i `Q1` wprowadza spadek napięcia ok. `1.4 V`, wstępnie podpolaryzowując oba złącza baza–emiter na próg przewodzenia. Małe sygnały wokół punktu pracy (~`5.1 V`) wzmacniane są przez oba tranzystory jednocześnie, a większe amplitudy płynnie przejmuje tranzystor NPN (`Q2`) lub PNP (`Q1`).

---

## Architektura układu i wykaz elementów

<p align="center">
  <img src="assets/diagrams/circuit-schematic.png" alt="Schemat komplementarnego stopnia wyjściowego klasy AB" width="880" />
</p>

Plik schematu LTspice: [`simulation/WzmacniaczABprojekt.asc`](simulation/WzmacniaczABprojekt.asc)

### Wykaz elementów i węzłów

| Oznaczenie | Element / wartość | Połączenie | Funkcja w układzie |
| --- | --- | --- | --- |
| `V1` | `10 V` DC | `zasilanie` → `GND` | Główne napięcie zasilania |
| `V3` | `5 V` DC | `zasilanie2` → `GND` | Sztuczny środek zasilania dla obciążenia |
| `V2` | `SINE(0 0.5 100 1m)` / `AC 1` | `sygnal` → `GND` | Sygnał testowy (`0.5 V` amplitudy, `100 Hz`, opóźnienie `1 ms`) |
| `C1` | `10 µF` | `sygnal` → `Ubias` | Kondensator sprzęgający AC i blokujący składową stałą |
| `R1`, `R2` | `1 kΩ` | `zasilanie` → `Ut2`, `Ut1` → `GND` | Rezystory obwodu polaryzacji diodowej |
| `D1`, `D2` | `1N4148` | `Ut2` → `Ubias` → `Ut1` | Diody przesuwające napięcia baz o ok. `±0.7 V` |
| `Q2` | `2N3904` (NPN) | C: `zasilanie`, B: `Ut2`, E: `Uout` | Górny tranzystor stopnia wyjściowego |
| `Q1` | `2N3906` (PNP) | Wyjście / `GND` (baza `Ut1`) | Dolny komplementarny tranzystor stopnia wyjściowego |
| `R3` | `100 Ω` | `Uout` → `zasilanie2` | Rezystor obciążenia |

---

## Wyniki symulacji w LTspice

### 1. Punkt pracy i nachodzenie napięć (`.tran 25m`)

Napięcie bazy górnego tranzystora (`Ut2`) utrzymuje się ok. `+0.7 V` powyżej punktu `Ubias` (~`5.1 V`), a bazy dolnego tranzystora (`Ut1`) ok. `-0.7 V` poniżej. Przebiegi prądów `Ib(Q1)` i `Ib(Q2)` pokazują naprzemienne sterowanie połówkami sygnału oraz obecność niewielkiego prądu spoczynkowego przy braku pobudzenia — znacznie mniejszego niż w klasie A, ale wystarczającego do usunięcia zniekształceń skrośnych.

| Napięcia polaryzacji i sygnału | Prądy baz i prąd obciążenia |
| :---: | :---: |
| ![LTspice nachodzenie napięć](assets/images/ltspice-bias-overlap.png) | ![LTspice prądy baz](assets/images/ltspice-base-currents.png) |

### 2. Liniowość wyjścia przy przejściu przez zero

Przebieg `V(uout)` na rezystorze `100 Ω` odtwarza gładką sinusoidę wokół poziomu `~5.08 V`, bez widocznych zniekształceń ani nieciągłości:

<p align="center">
  <img src="assets/images/ltspice-output-waveform.png" alt="Przebieg napięcia wyjściowego w LTspice" width="840" />
</p>

### 3. Charakterystyka częstotliwościowa (`.ac oct 300 1Hz 10000000meg`)

Analiza AC potwierdza pełne pokrycie pasma akustycznego (`20 Hz – 20 kHz`) oraz szeroki zapas w górnym paśmie dla wyidealizowanego modelu:

| Parametr | Wynik symulacji | Odczyt kursorów / uwagi |
| --- | --- | --- |
| **Dolna częstotliwość graniczna (`f_d`)** | `18.45 Hz` | Kursor 1: `18.458 Hz`, `-8.86 dB`, faza `65.53°` (filtr z `C1 = 10 µF` i rezystancją wejściową) |
| **Górna częstotliwość graniczna (`f_g`)** | `5.15 GHz` | Kursor 2: `5.155 GHz`, `-8.82 dB`, faza `-65.41°` (bez pasożytów rzeczywistej płytki) |
| **Przesunięcie fazy (`-3 dB`)** | `131°` | Różnica kursorów: `-130.93°` |

<p align="center">
  <img src="assets/images/ltspice-frequency-response.png" alt="Charakterystyka częstotliwościowa AC w LTspice" width="840" />
</p>

### 4. Moc i sprawność układu (`.tran 50m`)

Zestawienie przebiegów mocy `V(zasilanie,N001)*I(R1)` oraz `V(zasilanie2)*I(V3)` daje wynik:

$$\eta = \frac{P_{\text{wyj}}}{P_{\text{wej}}} = \frac{22.9\text{ mW}}{27.8\text{ mW}} = 82.37\%$$

<p align="center">
  <img src="assets/images/ltspice-efficiency-power.png" alt="Przebiegi mocy i sprawności w LTspice" width="840" />
</p>

---

## Schemat i płytka PCB w Eagle

Układ przeniesiono do **Autodesk Eagle** jako schemat ideowy oraz dwuwarstwową płytkę PCB łączącą elementy przewlekane (`TO-92`, diody `DO35-7`, osiowy rezystor obciążenia `R3`) z elementami SMD (`R1`, `R2`, `C1`).

| Schemat ideowy (Eagle) | Dwuwarstwowa płytka PCB (Eagle) |
| :---: | :---: |
| ![Schemat Eagle](assets/images/eagle-schematic.png) | ![PCB Eagle](assets/images/eagle-pcb.png) |

---

## Uwagi konstrukcyjne i zalecenia

Przed zleceniem produkcji płytki PCB na podstawie zrzutów z Eagle warto uwzględnić następujące kwestie:

1. **Podmiana symbolu `Q2` w Eagle:** na zrzutach z Eagle (`eagle-schematic.png` i `eagle-pcb.png`) dla `Q2` użyto elementu `2N3906`. Przed wygenerowaniem plików Gerber należy zmienić `Q2` na tranzystor NPN `2N3904` i zweryfikować kolejność wyprowadzeń `TO-92` (`E-B-C`).
2. **Wtórnik emiterowy i wzmocnienie napięciowe:** sam stopień wyjściowy klasy AB pracuje jako wtórnik emiterowy o wzmocnieniu bliskim jedności (`≤ 0 dB`, co widać w paśmie przenoszenia na wykresie AC). Aby uzyskać większe wzmocnienie napięciowe, przed kondensatorem `C1` należy dodać stopień wstępny (np. wzmacniacz wejściowy w układzie wspólnego emitera lub wzmacniacz operacyjny).
3. **Referencyjny schemat LTspice:** pełny widok schematu roboczego w LTspice znajduje się w [`assets/images/ltspice-schematic.png`](assets/images/ltspice-schematic.png).

---

## Struktura repozytorium

```text
.
├── assets/
│   ├── diagrams/
│   │   ├── amplifier-classes-comparison.png
│   │   ├── amplifier-classes-comparison.pl.png
│   │   ├── circuit-schematic.png
│   │   └── circuit-schematic.svg
│   ├── images/
│   │   ├── eagle-pcb.png
│   │   ├── eagle-schematic.png
│   │   ├── ltspice-base-currents.png
│   │   ├── ltspice-bias-overlap.png
│   │   ├── ltspice-efficiency-power.png
│   │   ├── ltspice-frequency-response.png
│   │   ├── ltspice-output-waveform.png
│   │   └── ltspice-schematic.png
│   └── renders/
│       ├── hero-pcb-render.png
│       └── hero-pcb-render.svg
├── docs/
│   ├── technical-overview.md                  # Rozszerzony opis techniczny (EN)
│   └── technical-overview.pl.md               # Rozszerzony opis techniczny (PL)
├── simulation/
│   └── WzmacniaczABprojekt.asc                # Schemat symulacyjny LTspice
├── README.md                                  # Dokumentacja domyślna (angielski)
└── README.pl.md                               # Dokumentacja polska
```

---

## Materiały dodatkowe i źródła

- 🇬🇧 [`docs/technical-overview.md`](docs/technical-overview.md) — Extended Circuit & Simulation Notes *(English)*
- 🇵🇱 [`docs/technical-overview.pl.md`](docs/technical-overview.pl.md) — Rozszerzony opis techniczny układu *(Polski)*
- Electronics Tutorials — *Class AB Amplifier*: https://www.electronics-tutorials.ws/amplifier/class-ab-amplifier.html
