# GSP Diagnostyka

Aplikacja webowa dla diagnostów ruchowych pracujących w koncepcji **Global System Patterns (GSP)**.

🌐 **Live demo:** https://gabson-ai.github.io/gsp-diagnostyka/

---

## 🎯 O projekcie

Narzędzie prowadzi krok po kroku przez proces diagnostyki funkcjonalnej:
1. **Wywiad** - lokalizacje bólu, historia
2. **Ocena postawy** - stopy, kolana, miednica, łopatki, kręgosłup
3. **Zakresy ruchu** - sprawdzenie ograniczeń
4. **Testy FTM** - funkcjonalne testy mięśniowe
5. **Diagnostyka stopy** - struktura vs funkcja
6. **Chód** - wzorce kompensacyjne
7. **Interwencje** - retest po działaniach
8. **Zalecenia** - plan progresji

### Funkcje:
✅ Systematyczny proces diagnostyki  
✅ Dashboard z kartoteką klientów  
✅ AI asystent do analizy wzorców (symulowany)  
✅ System własnych testów FTM (zapisywany lokalnie)  
✅ Generowanie raportów  
✅ Responsywny design (desktop + mobile)  
✅ Dark theme z neonowymi akcentami  
✅ Działa offline (localStorage)  

---

## 📚 Dokumentacja

- **[GSP_CONCEPTS.md](docs/GSP_CONCEPTS.md)** - Koncepcja Global System Patterns
- **[APP_SPEC.md](docs/APP_SPEC.md)** - Specyfikacja techniczna aplikacji
- **[CHANGELOG.md](docs/CHANGELOG.md)** - Historia zmian

---

## 🚀 Jak używać

### Opcja 1: Online (najprostsza)

Po prostu otwórz: **https://gabson-ai.github.io/gsp-diagnostyka/**

### Opcja 2: Lokalna kopia

1. Pobierz plik `index.html`
2. Otwórz w przeglądarce (Chrome, Firefox, Safari)
3. Gotowe! Działa offline.

### Opcja 3: Development

```bash
# Sklonuj repo
git clone https://github.com/GabSon-ai/gsp-diagnostyka.git
cd gsp-diagnostyka

# Uruchom lokalny serwer (opcjonalnie)
python -m http.server 8000

# Otwórz w przeglądarce
open http://localhost:8000
```

---

## 💾 Przechowywanie danych

**Obecnie:** localStorage (dane przechowywane w przeglądarce)

**Ważne:**
- Dane są zapisywane lokalnie na Twoim urządzeniu
- Nie synchronizują się między urządzeniami
- Backup: użyj funkcji Export danych (w planach)

**W przyszłości:** PostgreSQL + Cloud backup

---

## 🧠 AI Asystent

**Status:** Symulowany (mockup)

Aplikacja pokazuje przykładowe analizy AI, ale nie łączy się z prawdziwym API Claude.

**Planowane:** Integracja Anthropic Claude API dla:
- Analizy wzorców FTM
- Analizy chodu
- Sugestii interwencji
- Generowania planów progresji

---

## 🛠️ Stack techniczny

**Current (v2.0):**
- HTML5 + CSS3 + Vanilla JavaScript
- localStorage dla danych
- Single file application (self-contained)
- Google Fonts (DM Sans, DM Serif Display)

**Planned (v3.0):**
- Backend: Python + Flask
- Database: PostgreSQL
- AI: Anthropic Claude API
- PDF: ReportLab
- Hosting: Railway/Heroku

---

## 📖 Koncepcja GSP

Global System Patterns to podejście do diagnostyki funkcjonalnej które:

- Rozróżnia **strukturę** od **funkcji**
- Szuka **źródła** kompensacji, nie objawu
- Analizuje **wzorce globalne**, nie lokalne problemy
- Wykorzystuje **chód** jako test prawdy
- Toruje ruch w **brakującym kierunku**

> "Biodro nie jest początkiem historii. Jest ostatnim rozdziałem błędu, który zaczął się wcześniej."

**Więcej:** [docs/GSP_CONCEPTS.md](docs/GSP_CONCEPTS.md)

---

## 🔄 Changelog

### v2.0 (2026-02-20)
- ✨ System wielokrotnych lokalizacji bólu
- ✨ Rozszerzona ocena posturalna (skolioza, rotacja rąk)
- ✨ Zakresy ruchu jako osobny krok
- ✨ Testy FTM: 3 sekcje + własne testy
- ✨ Diagnostyka stopy jako osobny krok
- ✨ Rozszerzone wzorce chodu (10 nowych)
- 🐛 Poprawiono usuwanie własnych testów

### v1.0 (2026-02-19)
- 🎉 Pierwsza wersja aplikacji
- ✨ 7 kroków diagnostyki
- ✨ Dashboard + kartoteka
- ✨ AI analiza (mockup)

**Pełna historia:** [CHANGELOG.md](docs/CHANGELOG.md)

---

## 🗺️ Roadmap

### v2.1 (następna wersja)
- [ ] Export/import danych (JSON)
- [ ] Backup do GitHub
- [ ] Więcej przykładowych klientów
- [ ] Tutorial przy pierwszym uruchomieniu

### v3.0 (docelowa)
- [ ] Backend (Python + Flask)
- [ ] PostgreSQL database
- [ ] Prawdziwa integracja Claude API
- [ ] System logowania użytkowników
- [ ] Generowanie PDF raportów
- [ ] Multi-user support
- [ ] Synchronizacja między urządzeniami

---

## 📝 Licencja

Prywatny projekt - wszystkie prawa zastrzeżone.

---

## 👤 Autor

**GabSon-ai**  
GitHub: [@GabSon-ai](https://github.com/GabSon-ai)

---

## 🙏 Podziękowania

- Koncepcja GSP: [globalsystempatterns.pl](https://www.globalsystempatterns.pl)
- AI assistance: Anthropic Claude

---

## 📧 Kontakt

Pytania? Issues? Pull requests?  
Otwórz issue na GitHubie: https://github.com/GabSon-ai/gsp-diagnostyka/issues

---

**Made with ❤️ for GSP diagnosticians**
