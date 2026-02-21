# GSP Diagnostyka - Specyfikacja Aplikacji

## Opis projektu

Aplikacja webowa dla diagnostów ruchowych pracujących w koncepcji Global System Patterns (GSP). Narzędzie prowadzi krok po kroku przez proces diagnostyki funkcjonalnej, zbiera dane, generuje raporty i wykorzystuje AI do analizy wzorców kompensacyjnych.

---

## Użytkownik docelowy

**Diagnosta ruchowy GSP** - osoba prowadząca diagnostyki w studio/gabinecie, która:
- Rozumie koncepcję GSP
- Prowadzi sesje diagnostyczne z klientami
- Potrzebuje systematycznego narzędzia do zbierania danych
- Chce AI jako asystenta w analizie wzorców
- Nie programuje (interfejs musi być intuicyjny)

---

## Struktura diagnostyki - 8 kroków

### Krok 1: Wywiad
**Cel:** Zebrać informacje o dolegliwościach klienta

**Pola:**
- **Lokalizacje bólu** (wielokrotne):
  - Lokalizacja (textarea: "lewy ból pleców, bark P")
  - Skala bólu 0-10 (number)
  - Charakter bólu (textarea: "ostry, promieniuje, nasila się przy...")
  - Przycisk "＋ Dodaj lokalizację"
  - Przycisk "✕ Usuń" dla każdej lokalizacji
- **Historia** (textarea):
  - Kiedy zaczęło
  - Co pomogło/zaszkodzało
  - Operacje, urazy

**Rationale:** Klient może mieć wiele dolegliwości (plecy + bark + kolano). Na kolejnej wizycie można usunąć wyleczone lokalizacje.

---

### Krok 2: Ocena postawy

**Stopy:**
- Pronacja stopy (L/P/Ob.)
- Supinacja stopy (L/P/Ob.)
- Stopa zrotowana zewnętrznie (L/P/Ob.)
- Płaskostopie (L/P/Ob.)
- Normalna stopa (L/P/Ob.)

**Kolana:**
- Kolano w przeproście (L/P/Ob.)
- Koślawość kolan / valgus (L/P/Ob.)
- Szpotawość kolan / varus (L/P/Ob.)
- Normalne kolano (L/P/Ob.)

**Miednica - widok od przodu:**
- Biodro cofnięte (L/P)
- Przeniesienie środka ciężkości do strony (L/P)

**Miednica - widok od boku:**
- Przodopochylenie miednicy (checkbox)
- Tyłopochylenie miednicy (checkbox)

**Łopatki i ręce:**
- Łopatka odkleja się od klatki (L/P)
- Łopatka wyżej (L/P)
- Łopatka niżej (L/P)
- Łopatka w protrakcji (L/P)
- Ręka rotuje wewnętrznie (L/P/N/D)
- Ręka rotuje zewnętrznie (L/P/N/D)

**Kręgosłup i ogólna oś ciała:**
- Skolioza (L/P)
- Przeprost w odcinku lędźwiowym
- Wypłaszczenie odcinka lędźwiowego
- Garb w odcinku piersiowym
- Wypłaszczenie odcinka piersiowego
- Przeprost w odcinku szyjnym
- Wypłaszczenie lordozy szyjnej
- Głowa pochylona w prawo
- Głowa pochylona w lewo
- Środek ciężkości na pięcie
- Środek ciężkości na palcach
- Textarea: dodatkowe notatki

---

### Krok 3: Zakresy ruchu

**Cel:** Sprawdzić co jest zablokowane STRUKTURALNIE (nie da się zmienić)

**Format:** Checkboxy (nie inputy numeryczne)

**Rotacja wewnętrzna biodra:**
- Prawa noga: Jest / Ograniczona / Nie ma
- Lewa noga: Jest / Ograniczona / Nie ma

**Rotacja zewnętrzna biodra:**
- Prawa noga: Jest / Ograniczona / Nie ma
- Lewa noga: Jest / Ograniczona / Nie ma

**Zgięcie biodra na prostej nodze:**
- Prawa noga: Jest / Ograniczone / Nie ma
- Lewa noga: Jest / Ograniczone / Nie ma

**Wyprost biodra:**
- Prawa noga: Duży / Ograniczony / Nie ma
- Lewa noga: Duży / Ograniczony / Nie ma

**Zgięcie boczne tułowia:**
- Lewa strona: Jest / Ograniczone / Nie ma
- Prawa strona: Jest / Ograniczone / Nie ma

**Hipermobilność:**
- Tak / Może / Nie

**Notatki do zakresów** (textarea)

---

### Krok 4: Testy FTM (Funkcjonalne Testy Mięśniowe)

**Cel:** Sprawdzić co jest nieaktywne OBRONNIE (zmieni się po korekcji)

**Format:** Przyciski "✓ Jest" / "✗ Nie ma" (L/P dla bilateral)

#### **FTM wstęp:**
- Prosty brzucha (Jest/Nie ma)
- Poprzeczny brzucha (Jest/Nie ma)
- Skośne brzucha (L/P)
- Czworoboczny lędźwi (L/P)
- Prostowniki grzbietu (L/P)
- Biodrowo-lędźwiowy (L/P)
- Prosty uda (L/P)
- Pośladkowy średni (L/P)
- Pośladkowy wielki (L/P)
- Gr. kulszowo-goleniowa (L/P)

#### **FTM dalsza diagnostyka:**
- Półbłoniasty i półścięgnisty (L/P)
- Dwugłowy uda (L/P)
- Strzałkowe odwiedzenie stopy (L/P)
- Strzałkowe okr. palucha (L/P)
- Piszczelowy tylny (L/P)
- Piszczelowy przedni (L/P)
- Pośladkowy mały (L/P)
- Gruszkowaty (L/P)

#### **Góra ciała:**
- Zębaty przedni (L/P)
- Pogrzebieniowy (L/P)
- Podłopatkowy (L/P)
- Górny czworoboczny grzbietu (L/P)
- Dolny czworoboczny grzbietu (L/P)
- Środkowy czworoboczny grzbietu (L/P)
- Biceps głowa długa (L/P)
- Biceps głowa krótka (L/P)
- Najszerszy grzbietu (L/P)
- Równoległoboczny (L/P)
- Obły większy (L/P)
- Obły mniejszy (L/P)
- Triceps głowa długa (L/P)

#### **Własne testy:**
- Możliwość dodania własnego testu do dowolnej sekcji
- Wybór: L/P lub bez podziału
- Testy zapisywane w localStorage i pozostają na stałe
- Przycisk "✕" usuwa test natychmiast (bez potwierdzenia)

**AI Analiza FTM:**
- Przycisk "🤖 Przeanalizuj z AI"
- AI analizuje wzorzce nieaktywnych mięśni
- Sugeruje gdzie szukać kompensacji

---

### Krok 5: Diagnostyka stopy

**Cel:** Rozróżnić strukturę od funkcji

**Lewa stopa:**
- Typ strukturalny (select):
  - Norma
  - Stopa Mortona
  - Stopa Rothbarta
  - Przodostopie supinujące
  - Przodostopie pronujące
  - Kompensacja funkcjonalna
- Wkładka: Tak / Nie / Planowana

**Prawa stopa:**
- Typ strukturalny (select)
- Wkładka: Tak / Nie / Planowana

**Retest po wkładce / obserwacje** (textarea)
**Notatki dot. stopy** (textarea)

---

### Krok 6: Chód

**Cel:** Ujawnić gdzie kompensacja NAPRAWDĘ się zaczyna

**Format:** Chipy (klik = zaznaczenie)

**Wzorce:**
- Brak tylnego wahadła
- Wydłużony krok
- Środek ciężkości cofnięty
- Rotacja miednicy zewnętrzna L
- Rotacja miednicy zewnętrzna P
- Brak rotacji tułowia do L
- Brak rotacji tułowia do P
- Zgięcie boczne zamiast rotacji L
- Zgięcie boczne zamiast rotacji P
- Objaw Trendelenburga L
- Objaw Trendelenburga P
- Shift biodra L
- Shift biodra P
- Rotacja wewnętrzna kończyny L
- Rotacja wewnętrzna kończyny P
- Rotacja zewnętrzna kończyny L
- Rotacja zewnętrzna kończyny P
- Zapadanie się stopy L
- Zapadanie się stopy P
- Brak supinacji w fazie wybicia L
- Brak supinacji w fazie wybicia P
- Przetoczenie przez duży paluch L
- Przetoczenie przez duży paluch P
- Przetoczenie przez odwiedzoną stopę L
- Przetoczenie przez odwiedzoną stopę P
- Brak ślizgu łopatki po klatce L
- Brak ślizgu łopatki po klatce P
- Ograniczona praca ramion
- Nadmierna praca kończyny górnej

**AI Analiza chodu:**
- Przycisk "🤖 Analizuj wzorzec chodu"
- AI sugeruje źródła obserwowanych wzorców
- Łączy z danymi z FTM i zakresu

---

### Krok 7: Interwencje

**Cel:** Zapisać co zrobiono i czy zaszła zmiana (retest)

**Formularz:**
- Co zrobiłem (textarea)
- Ból przed (0-10)
- Ból po (0-10)
- Co się zmieniło / retest (textarea)

**Lista zapisanych interwencji:**
- Możliwość usunięcia
- Widok chronologiczny

---

### Krok 8: Zalecenia

**Główne wnioski z diagnostyki** (textarea)
**Ćwiczenia - zestaw 1** (textarea)
**Ćwiczenia - zestaw 2 opcjonalnie** (textarea)
**Czas na wykonanie zaleceń** (input text: "4-6 tygodni")
**Następna wizyta - fokus** (textarea)
**Email klienta** (input email)
**Data następnej wizyty** (input date)

**AI Panel:**
- Sugestia planu progresji na podstawie zebranych danych

**Akcje:**
- Zakończ i generuj raport
- Wyślij raport (placeholder)
- Kopiuj raport do schowka

---

## Funkcje cross-step

### Dashboard
- Lista klientów (imię, wiek, meta)
- Przycisk "Rozpocznij sesję" dla każdego klienta
- Przycisk "＋ Nowy klient"

### Kartoteka klientów
- Lista wszystkich klientów
- Wyszukiwanie
- Dodawanie nowego klienta (modal)

### Historia wizyt
- Lista wszystkich diagnostyk
- Filtrowanie po kliencie
- Podgląd raportów

---

## Logika AI

### Analiza FTM:
**Wzorce:**
- Core vs czworoboczny lędźwi → kompensacja boczna, sprawdź zgięcie boczne w chodzie
- Core + pośladkowy średni nieaktywne → niestabilna miednica, sprawdź shift i Trendelenburga
- Pośladkowy wielki + kulszowo-goleniowe → POS nie przenosi siły, sprawdź tylne wahadło
- Biodrowo-lędźwiowy nieaktywny → biodro blokuje się kompensacyjnie

### Analiza chodu:
**Wzorce:**
- Rotacja miednicy + zapadanie stopy → łańcuch stopa→kończyna→miednica, sprawdź Morton/przodostopie supinujące
- Trendelenburg + rotacja miednicy → pośladkowy mały nie centralizuje głowy k.u.
- Brak rotacji tułowia → sprawdź skośne brzucha, możliwa blokada T-spine
- Brak tylnego wahadła → POS może nie pracować
- Przetoczenie przez duży paluch → brak blokady poprzecznej łuku lub Morton
- Przetoczenie przez odwiedzoną stopę → sprawdź rotację zewnętrzną biodra i TFL
- Brak ślizgu łopatki → praca ramienia kompensowana ruchem tułowia

---

## Stan techniczny (current)

### Frontend:
- **Single HTML file** (self-contained)
- **Vanilla JavaScript** (no frameworks)
- **localStorage** dla danych
- **Dark theme** z akcentami neonowymi (zielony/cyjan)

### Funkcjonalności działające:
✅ Dashboard z listą klientów
✅ Prowadzenie diagnostyki przez 8 kroków
✅ System wielokrotnych lokalizacji bólu
✅ Ocena posturalna (checkboxy dla każdej obserwacji)
✅ Zakresy ruchu (checkboxy zamiast inputów)
✅ Testy FTM (3 sekcje + własne testy)
✅ Własne testy zapisywane w localStorage
✅ Diagnostyka stopy
✅ Analiza chodu (chipy)
✅ Interwencje z zapisem
✅ Zalecenia
✅ AI analiza (symulowana - brak prawdziwego API)
✅ Responsywny design (desktop + mobile)

### Do zrobienia:
❌ Prawdziwa integracja Claude API
❌ Baza danych (obecnie localStorage)
❌ System logowania użytkowników
❌ Generowanie PDF raportów
❌ Export/import danych
❌ Multi-user (wielu diagnostów)
❌ Synchronizacja między urządzeniami

---

## Plan migracji na Flask (future)

### Backend (Python + Flask):
- System autoryzacji (Flask-Login)
- API endpointy dla diagnostyk
- Integracja Claude API (Anthropic SDK)
- Generowanie PDF (ReportLab)
- PostgreSQL database

### Frontend:
- Zachować obecny HTML/CSS/JS
- Jinja2 templates
- AJAX calls do API

### Hosting:
- Railway.app lub Heroku (~$10/msc)
- PostgreSQL database
- Claude API (~$5-20/msc)

---

## Struktura danych (localStorage)

```javascript
{
  "clients": {
    "anna": {
      "name": "Anna Kowalska",
      "age": 34,
      "email": "anna@email.pl",
      "initials": "AK",
      "meta": "Ból pleców L, bark P · 3 wizyty"
    }
  },
  "diagnostics": {
    "diag_001": {
      "client": "anna",
      "date": "2026-02-20",
      "pain_locations": [...],
      "posture": {...},
      "ranges": {...},
      "ftm": {...},
      "foot": {...},
      "gait": [...],
      "interventions": [...],
      "recommendations": {...}
    }
  },
  "custom_tests": {
    "wstep": [...],
    "dalsza": [...],
    "gora": [...]
  }
}
```

---

## UX Principles

1. **Krok po kroku** - nie przytłaczaj, prowadź systematycznie
2. **Minimal input** - checkboxy > text inputs
3. **Visual feedback** - zielony = ok, żółty = ograniczone, czerwony = nie ma
4. **AI jako asystent** - nie zastępuje diagnosty, pomaga
5. **Retest mentality** - zawsze pokazuj co się zmieniło
6. **Mobile-first** - diagnosta może używać tabletu przy kliencie

---

## Design system

**Kolory:**
- Background: `#0e0f11` (prawie czarny)
- Surface: `#161719` (ciemny szary)
- Border: `#2a2d32` (grafit)
- Accent: `#c8f55a` (neonowy zielony)
- Accent2: `#4af0c4` (neonowy cyjan)
- Danger: `#ff5f5f` (czerwony)
- Warning: `#ffb347` (pomarańczowy)

**Typography:**
- Headings: 'DM Serif Display'
- Body: 'DM Sans'

**Spacing:**
- Base: 8px grid
- Border radius: 8px (sm), 12px (default)

---

*Dokument aktualizowany na bieżąco. Ostatnia aktualizacja: 2026-02-20*
