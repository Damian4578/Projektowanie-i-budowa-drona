# 🚀 AMBITNY PLAN: OD WŁASNEGO SILNIKA DO DRONA

Ten dokument to mapa drogowa Twojego projektu. Realizuj punkty po kolei, aby uniknąć kosztownych błędów w sprzęcie.

## 🏗️ FAZA 1: Fundamenty i Projektowanie Silnika (Teoria i Symulacja)
*Zanim kupisz drut, musisz wiedzieć, ile go nawinąć.*

- [ ] **Nauka podstaw magnetyzmu:** Zrozumienie zależności: prąd -> pole magnetyczne -> siła (Moment obrotowy).
- [ ] **Opanowanie FEMM (Darmowy):**
    - Zaprojektowanie prostego stojana (rdzenia) silnika.
    - Symulacja różnych grubości drutu i ilości uzwojeń.
    - Sprawdzenie, przy jakiej ilości zwojów silnik uzyska największą sprawność.
- [ ] **Wybór parametrów KV:** Zdecydowanie, czy silnik ma mieć "dużo siły" (mało KV, duże śmigło), czy "dużą prędkość" (dużo KV, małe śmigło).



## 📐 FAZA 2: Projektowanie Konstrukcji (CAD)
*Tworzenie "ciała" dla Twojego silnika.*

- [ ] **Kurs podstaw FreeCAD:** Nauka rysowania części 2D i wyciągania ich do 3D.
- [ ] **Projekt ramy:**
    - Zaprojektowanie ramion drona.
    - Wykonanie testu wytrzymałości (Moduł FEM w FreeCAD) – czy rama nie pęknie przy lądowaniu?
- [ ] **Aerodynamika:** Sprawdzenie w *OpenFOAM* lub prostych kalkulatorach, czy ramiona drona nie blokują zbyt mocno powietrza ze śmigieł.

## 💻 FAZA 3: Sterowanie i Elektronika (Firmware)
*Pisanie "mózgu" operacji.*

- [ ] **Wybór platformy:** (Rekomendacja: STM32 lub gotowy projekt VESC dla silnika).
- [ ] **Projektowanie schematu w KiCad:** Połączenie procesora z regulatorami obrotów (ESC).
- [ ] **Algorytm PID:** Zrozumienie, jak dron "wie", że jest krzywo i jak szybko musi skontrować to silnikami.
- [ ] **Symulacja w Gazebo:** Wgranie swojego kodu sterującego do wirtualnego drona i sprawdzenie, czy potrafi zawisnąć w miejscu (bez rozbijania realnego sprzętu).



## 🛠️ FAZA 4: Prototypowanie i Produkcja (Realny Świat)
*Zamiana plików na fizyczne przedmioty.*

- [ ] **Budowa prototypu silnika:**
    - Zamówienie magnesów neodymowych i rdzeni.
    - Ręczne nawinięcie uzwojeń (zgodnie z projektem z Fazy 1).
    - Test "na stole" – czy silnik kręci się stabilnie?
- [ ] **Zamówienie części ramy:**
    - Eksport plików .STL do druku 3D (prototyp) lub .DXF do wycinania w węglu (wersja finalna).
- [ ] **Zamówienie PCB:** Wysłanie plików z KiCada do fabryki (np. JLCPCB).

## ✈️ FAZA 5: Integracja i Oblot
- [ ] **Montaż końcowy:** Lutowanie, izolowanie przewodów, skręcanie ramy.
- [ ] **Konfiguracja aparatury:** Połączenie pilota (nadajnika) z Twoim sterownikiem.
- [ ] **Tethered Flight (Lot na uwięzi):** Pierwszy start z dronem przypiętym sznurkami do ziemi (bezpieczeństwo!).
- [ ] **Pierwszy wolny lot.**

---

### 🛠️ NARZĘDZIOWNIK (Wszystko darmowe):
1. **Silnik:** FEMM (2D Magnetics)
2. **Konstrukcja:** FreeCAD (CAD 3D)
3. **Elektronika:** KiCad (PCB Design)
4. **Kodowanie:** VS Code + PlatformIO
5. **Symulacja:** Gazebo / ArduPilot SITL
