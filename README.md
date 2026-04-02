# 🛸 Projekt: Autorski System Napędu i Sterowania Drona
**Autor:** Damian4578  
**Status:** Faza Planowania / R&D

---

## 📝 Opis Projektu
Ambitny projekt inżynierski zakładający stworzenie od podstaw pełnego ekosystemu drona:
1.  **Projektowanie silników bezszczotkowych** (optymalizacja liczby uzwojeń i strumienia magnetycznego).
2.  **Konstrukcja ramy** zoptymalizowana pod konkretny napęd.
3.  **Implementacja sterowania** (własny firmware/regulator lotu).

Celem końcowym jest budowa dużego drona zdolnego do uniesienia zaprojektowanego napędu przy zachowaniu stabilności i wydajności lotu.

---

## 🛠️ Narzędziownik (Toolchain)

Do realizacji projektu wykorzystywane są wyłącznie darmowe narzędzia Open Source:

| Etap Projektu | Oprogramowanie | Zastosowanie |
| :--- | :--- | :--- |
| **Silnik** | **FEMM** | Symulacja pola magnetycznego, obliczanie uzwojeń. |
| **Konstrukcja** | **FreeCAD** | Modelowanie 3D ramy i elementów mechanicznych. |
| **Elektronika** | **KiCad** | Projektowanie schematów i obwodów drukowanych (PCB). |
| **Kodowanie** | **VS Code + PlatformIO** | Pisanie firmware'u w C++ dla mikrokontrolerów. |
| **Symulacja** | **Gazebo / ArduPilot** | Wirtualne testy fizyki lotu i algorytmów sterowania. |

---

## 🗺️ Mapa Drogowa (Roadmap)

### 🟦 Faza 1: Elektromagnetyka (Silnik)
- [ ] Analiza teoretyczna zależności momentu od liczby zwojów.
- [ ] Modelowanie stojana i wirnika w środowisku **FEMM**.
- [ ] Określenie docelowego parametru KV dla silnika.

### 🟨 Faza 2: Mechanika i Aerodynamika
- [ ] Projekt ramy drona w **FreeCAD**.
- [ ] Symulacja obciążeń konstrukcji (wytrzymałość materiałowa).
- [ ] Dobór odpowiednich śmigieł do charakterystyki silnika.

### 🟩 Faza 3: Elektronika i Software
- [ ] Projekt sterownika ESC/FC w programie **KiCad**.
- [ ] Implementacja pętli PID dla stabilizacji lotu.
- [ ] Testy algorytmów w symulatorze **Gazebo**.

### 🟥 Faza 4: Prototypowanie i Budowa
- [ ] Ręczne nawinięcie uzwojeń prototypowego silnika.
- [ ] Druk 3D / Wycinanie ramy CNC.
- [ ] Montaż końcowy i oblot testowy (na uwięzi).

---

## 📂 Struktura Katalogów
* `/docs` - Dokumentacja techniczna i obliczenia.
* `/cad` - Modele 3D i projekty ramy.
* `/electronics` - Projekty płytek PCB (pliki KiCad).
* `/firmware` - Kod źródłowy sterowania.
* `/sim` - Scenariusze symulacji.

---

> **Notatka inżynierska:** "Tworzymy program do tworzenia projektów! Od małego silniczka po dużego drona." – Trzymaj się planu, testuj w symulacji, buduj w rzeczywistości.
