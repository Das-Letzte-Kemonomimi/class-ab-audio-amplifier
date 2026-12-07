<div align="center">
  <p>
    <a href="technical-overview.md">🇬🇧 English</a> &nbsp;|&nbsp; <strong>🇵🇱 Polski</strong> &nbsp;|&nbsp; <a href="../README.pl.md">← Powrót do README</a>
  </p>
</div>

# Opis techniczny — Dyskretny wzmacniacz audio klasy AB

Ten dokument rozwija teorię działania układu, sposób polaryzacji diodowej, metodykę symulacji w LTspice oraz wskazówki dotyczące projektu płytki PCB.

---

## 1. Zasada działania i polaryzacja diodowa

W klasycznym układzie przeciwsobnym klasy B tranzystory NPN i PNP zaczynają przewodzić dopiero wtedy, gdy napięcie wejściowe przekroczy próg przewodzenia złącza baza–emiter ($V_{BE} \approx 0.65\text{–}0.7\text{ V}$). Sygnały o mniejszej amplitudzie wpadają w strefę martwą, powodując słyszalne **zniekształcenia skrośne** — szczególnie wyraźne przy cichszym odsłuchu.

Aby wyeliminować tę nieciągłość bez ponoszenia dużych strat spoczynkowych charakterystycznych dla klasy A, pomiędzy bazy tranzystorów `Q2` i `Q1` włączono dwie szeregowe diody krzemowe (`D1`, `D2` — `1N4148`), zasilane przez symetryczne rezystory `1 kΩ` (`R1`, `R2`):

- **Punkt pracy (`Ubias`):** dzięki symetrycznemu dzielnikowi `R1`/`R2` i parze diod napięcie w węźle `Ubias` ustala się w okolicach `~5.1 V`.
- **Napięcie bazy górnej (`Ut2`):** spadek napięcia na diodzie `D1` podnosi `Ut2` o ok. `+0.7 V` względem `Ubias`.
- **Napięcie bazy dolnej (`Ut1`):** spadek napięcia na diodzie `D2` obniża `Ut1` o ok. `-0.7 V` względem `Ubias`.
- **Lekkie nachodzenie przewodzenia (`I_biased`):** oba tranzystory pozostają wstępnie podpolaryzowane tuż na progu przewodzenia, dzięki czemu małe sygnały przechodzą przez zero płynnie, bez skoku w charakterystyce przejściowej.

---

## 2. Zasilanie pojedyncze i sprzężenie AC

Zamiast symetrycznego zasilania `±5 V`, układ korzysta z pojedynczego źródła `10 V` DC (`V1`) oraz punktu odniesienia `5 V` (`V3`, `zasilanie2`) po stronie obciążenia:

- **Separacja składowej stałej:** kondensator wejściowy `C1` (`10 µF`) blokuje składową stałą między źródłem sygnału (`V2`) a punktem polaryzacji `Ubias` (~`5.1 V`).
- **Dolna częstotliwość graniczna:** wraz z rezystancją zastępczą drabinki polaryzującej i wejść bazowych, pojemność `C1` wyznacza dolną granicę pasma na poziomie `f_d = 18.45 Hz`, obejmując całe pasmo akustyczne (`≥ 20 Hz`).
- **Podłączenie obciążenia:** włączenie rezystora `R3` (`100 Ω`) między wyjście `Uout` a potencjał środkowy `5 V` pozwala zasymulować pracę z pojedynczego zasilania bez dużego kondensatora wyjściowego.

---

## 3. Podsumowanie symulacji (LTspice)

| Typ analizy | Dyrektywa | Główne wnioski |
| --- | --- | --- |
| **Czasowa (polaryzacja i liniowość)** | `.tran 25m` | `Ut2 ≈ Ubias + 0.7 V`, `Ut1 ≈ Ubias − 0.7 V`; gładki sinus `V(uout)` na `R3` bez zniekształceń skrośnych; naprzemienne przewodzenie `Ib(Q1)` / `Ib(Q2)` z małym prądem spoczynkowym |
| **Częstotliwościowa (AC)** | `.ac oct 300 1Hz 10000000meg` | Dolna częstotliwość graniczna `f_d = 18.45 Hz` (faza `65.53°`); górna `f_g = 5.15 GHz` (faza `-65.41°`); całkowite przesunięcie fazy `131°` między punktami `-3 dB` |
| **Moc i sprawność** | `.tran 50m` | Porównanie `V(zasilanie,N001)*I(R1)` i `V(zasilanie2)*I(V3)` daje sprawność `η = 22.9 mW / 27.8 mW = 82.37%` |

---

## 4. Wskazówki sprzętowe i PCB

Przy przenoszeniu projektu na fizyczną płytkę PCB warto zadbać o trzy elementy:

1. **Właściwa para komplementarna:** `Q2` powinien być tranzystorem NPN (`2N3904`), a `Q1` tranzystorem PNP (`2N3906`), włączonym jako wtórnik emiterowy (kolektor `Q2` do `+10 V`, oba emitery do `Uout`, kolektor `Q1` do `GND`).
2. **Sprzężenie termiczne:** diody `D1` i `D2` warto umieścić na PCB blisko tranzystorów `Q1` i `Q2`, aby spadek napięcia na diodach kompensował temperaturowy dryft $V_{BE}$ tranzystorów.
3. **Stopień wstępny:** ponieważ komplementarny wtórnik emiterowy zapewnia wzmocnienie prądowe przy wzmocnieniu napięciowym bliskim jedności (`≤ 0 dB`), przy słabszych źródłach sygnału należy poprzedzić go stopniem napięciowym przed kondensatorem `C1`.
