# Instrukcja wdrożenia na GitHub Pages

## ✅ Co już zrobiłeś:

1. ✅ Stworzyłeś repo: https://github.com/GabSon-ai/gsp-diagnostyka
2. ✅ Włączyłeś GitHub Pages (Settings → Pages)

---

## 📦 Co masz do wrzucenia:

Masz teraz gotową strukturę plików:

```
gsp-diagnostyka/
├── README.md              # Opis projektu (główna strona repo)
├── index.html             # Aplikacja (działa jako strona)
├── docs/
│   ├── GSP_CONCEPTS.md   # Koncepcja GSP
│   ├── APP_SPEC.md       # Specyfikacja techniczna
│   ├── CHANGELOG.md      # Historia zmian
│   └── articles/
│       └── README.md     # Placeholder na artykuły
└── data/
    └── custom-tests.json # Template dla własnych testów
```

---

## 🚀 Jak wrzucić pliki (KROK PO KROKU):

### OPCJA A: Przez przeglądarkę (NAJŁATWIEJSZA)

#### Krok 1: Wrzuć README.md

1. Idź do https://github.com/GabSon-ai/gsp-diagnostyka
2. Kliknij plik `README.md` który już tam jest
3. Kliknij ikonę **ołówka** (Edit this file)
4. **Usuń całą zawartość**
5. Skopiuj zawartość z pliku `README.md` który Ci dam
6. Wklej
7. Na dole kliknij **"Commit changes"**
8. Kliknij ponownie **"Commit changes"** w okienku

#### Krok 2: Wrzuć index.html (aplikacja)

1. W repo kliknij **"Add file" → "Upload files"**
2. Przeciągnij plik `index.html`
3. W pole "Commit message" wpisz: `Add main application`
4. Kliknij **"Commit changes"**

#### Krok 3: Wrzuć dokumentację

Powtórz dla każdego pliku:

**GSP_CONCEPTS.md:**
1. "Add file" → "Create new file"
2. Name: `docs/GSP_CONCEPTS.md`
3. Skopiuj zawartość
4. "Commit new file"

**APP_SPEC.md:**
1. "Add file" → "Create new file"
2. Name: `docs/APP_SPEC.md`
3. Skopiuj zawartość
4. "Commit new file"

**CHANGELOG.md:**
1. "Add file" → "Create new file"
2. Name: `docs/CHANGELOG.md`
3. Skopiuj zawartość
4. "Commit new file"

**articles/README.md:**
1. "Add file" → "Create new file"
2. Name: `docs/articles/README.md`
3. Skopiuj zawartość
4. "Commit new file"

#### Krok 4: Wrzuć dane

**custom-tests.json:**
1. "Add file" → "Create new file"
2. Name: `data/custom-tests.json`
3. Skopiuj zawartość
4. "Commit new file"

---

### OPCJA B: Przez GitHub Desktop (jeśli znasz)

1. Sklonuj repo
2. Wrzuć wszystkie pliki do folderu
3. Commit
4. Push

---

## ⏱️ Ile to zajmie:

- **Opcja A (przeglądarka):** ~15-20 minut
- **Opcja B (GitHub Desktop):** ~5 minut

---

## 🌐 Kiedy będzie działać?

Po wrzuceniu `index.html`, poczekaj **1-2 minuty**.

Potem idź na: **https://gabson-ai.github.io/gsp-diagnostyka/**

Powinieneś zobaczyć działającą aplikację!

---

## ✅ Checklist

Po wrzuceniu wszystkiego, sprawdź:

- [ ] https://gabson-ai.github.io/gsp-diagnostyka/ - aplikacja działa
- [ ] https://github.com/GabSon-ai/gsp-diagnostyka/blob/main/docs/GSP_CONCEPTS.md - dokumentacja widoczna
- [ ] https://github.com/GabSon-ai/gsp-diagnostyka/blob/main/docs/APP_SPEC.md - specyfikacja widoczna
- [ ] README.md wygląda ładnie na głównej stronie repo

---

## 🐛 Co jeśli coś nie działa?

### Problem: "404 Not Found" po wejściu na link

**Rozwiązanie:**
1. Idź do Settings → Pages
2. Sprawdź czy Source = `main` i folder = `/ (root)`
3. Kliknij Save ponownie
4. Poczekaj 2-3 minuty

### Problem: Aplikacja nie wczytuje się

**Rozwiązanie:**
1. Sprawdź czy plik nazywa się DOKŁADNIE `index.html` (nie `gsp-diagnostyka.html`)
2. Sprawdź w repo czy plik jest w głównym folderze (nie w podfolderze)
3. Otwórz plik w repo i zobacz czy ma content

### Problem: Dokumentacja nie wyświetla się

**Rozwiązanie:**
- Upewnij się że pliki są w folderze `docs/`
- Sprawdź czy mają rozszerzenie `.md`

---

## 🎉 Gotowe!

Po wrzuceniu wszystkich plików będziesz mieć:

✅ Działającą aplikację online (https://gabson-ai.github.io/gsp-diagnostyka/)  
✅ Pełną dokumentację na GitHubie  
✅ Backup kodu  
✅ Historia zmian (Git commits)  
✅ Możliwość współpracy (issues, pull requests)  

---

## 📧 Potrzebujesz pomocy?

Napisz issue: https://github.com/GabSon-ai/gsp-diagnostyka/issues/new

---

**Powodzenia! 🚀**
