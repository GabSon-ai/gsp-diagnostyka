# Changelog - GSP Diagnostyka

Wszystkie znaczące zmiany w projekcie będą dokumentowane w tym pliku.

---

## [Unreleased]

### W planach
- Integracja prawdziwego Claude API
- Baza danych PostgreSQL
- System logowania użytkowników
- Generowanie PDF raportów
- Export/import danych JSON
- Multi-user support

---

## [v2.0] - 2026-02-20

### Dodano
- **System wielokrotnych lokalizacji bólu** - możliwość dodania wielu lokalizacji z osobnymi skalami i charakterystykami
- **Rozszerzona ocena posturalna:**
  - Sekcja "Łopatki i ręce" zamiast tylko "Łopatki"
  - Łopatka wyżej i niżej jako oddzielne pozycje
  - Rotacja rąk (wewnętrzna/zewnętrzna) z opcją L/P/N/D
  - Skolioza w sekcji kręgosłupa
  - Normalna stopa z opcją Ob.
  - Normalne kolano z opcją Ob.
- **Zakresy ruchu jako osobny krok** (krok 3, przed FTM)
- **Checkboxy zamiast inputów numerycznych** dla zakresów ruchu
- **Diagnostyka stopy** jako osobny krok (krok 5)
- **Rozszerzone wzorce chodu:**
  - Brak rotacji tułowia (oddzielnie L i P)
  - Rotacja zewnętrzna kończyny (L/P)
  - Przetoczenie przez duży paluch (L/P)
  - Przetoczenie przez odwiedzoną stopę (L/P)
  - Brak ślizgu łopatki po klatce (L/P)
- **Testy FTM - nowa struktura:**
  - FTM wstęp (core + główne mięśnie)
  - FTM dalsza diagnostyka (8 nowych mięśni)
  - Góra ciała (13 mięśni)
  - System własnych testów z zapisem w localStorage
- **Funkcja usuwania własnych testów** - przycisk ✕ przy każdym własnym teście

### Zmieniono
- Usunięto pole "Co boli? Co dolega?" z wywiadu - zostały tylko lokalizacje bólu
- "Shift biodra" przemianowane na "Przeniesienie środka ciężkości do strony"
- "Łopatka wyżej/niżej" rozdzielone na dwie osobne pozycje
- "Szacowany czas terapii" → "Czas na wykonanie zaleceń"
- Usunięto podpisy sekcji w FTM ("Bez podziału L/P", "Obustronnie L/P")
- Kolejność kroków: Zakresy (3) → FTM (4) → Diagnostyka stopy (5)

### Poprawiono
- Problem z usuwaniem własnych testów (rozwiązano przez usunięcie confirm dialog)
- Layout przycisku "Shift biodra" (teraz kompaktowy)
- Styling przycisków usuwania testów

---

## [v1.0] - 2026-02-19

### Dodano
- **Podstawowa struktura aplikacji** (7 kroków diagnostyki)
- **Dashboard** z listą przykładowych klientów
- **Kartoteka klientów** z wyszukiwaniem
- **Prowadzenie diagnostyki:**
  1. Wywiad (dolegliwości, historia)
  2. Ocena postawy (stopy, kolana, miednica, łopatki, kręgosłup)
  3. Testy FTM (8 głównych mięśni bilateral + prosty/poprzeczny brzucha)
  4. Zakresy ruchu (rotacje biodra, zgięcie, wyprost, hipermobilność)
  5. Chód (wzorce kompensacyjne jako chipy)
  6. Interwencje (zapis działań + retest)
  7. Zalecenia (wnioski, ćwiczenia, plan)
- **AI analiza FTM i chodu** (symulowana)
- **Responsywny design** (desktop + mobile)
- **Dark theme** z akcentami neonowymi
- **localStorage** do przechowywania danych
- **Historia wizyt** (placeholder)
- **Generowanie raportów** (placeholder)

### Funkcjonalności
- Krokowy wizard diagnostyki
- Toggle dla mięśni (L/P: ok/nok)
- Chipy dla wzorców chodu
- Zapisywanie interwencji z retestem
- Panel AI z analizą
- Export raportu do schowka

---

## Konwencje changelog

- **Dodano** - nowe funkcje
- **Zmieniono** - zmiany w istniejących funkcjach
- **Poprawiono** - bugfixy
- **Usunięto** - usunięte funkcje
- **Bezpieczeństwo** - łatki bezpieczeństwa

---

*Format oparty na [Keep a Changelog](https://keepachangelog.com/)*
