# INSTRUKCJA WDROŻENIA — uruchomienie rodziny agentów krok po kroku

> **Zakres:** wdrożenie i uruchomienie infrastruktury 7 agentów (pliki + OpenCode + modele).
> Konfiguracja FL Studio z MCP **pominięta** — masz już zrobioną i działającą.
> Styl: każdy krok = co zrobić → komenda do skopiowania → co zobaczysz, gdy się uda →
> co zrobić, gdy nie działa. Czas całej operacji: **30–45 minut**.

---

## 🧠 Zanim zaczniesz — 60 sekund teorii (żebyś wiedział, CO i DLACZEGO robisz)

Wyobraź sobie studio nagrań:

| Element | Analogia | Co to w praktyce |
|---|---|---|
| **Ty** | Reżyser | Zlecasz, akceptujesz, słuchasz |
| **OpenCode** | Konsola w studio | Program, w którym piszesz do agentów (terminal) |
| **MAESTRO** | Kierownik produkcji | Główny agent — **z nim rozmawiasz**, on dowodzi |
| **6 specjalistów** | Podwładni Maestro | Rytm, Melodia, Układ, Inżynier, Kontroler, Analityk — wywoływani przez Maestro |
| **Modele AI** (DeepSeek itp.) | Mózgi | Każdy agent ma „mózg" zapisany w swoim pliku — jeden plik = jeden model |
| **flstudio-mcp** | Pilot do FL Studio | Już masz skonfigurowany (pomijamy) |

**Co my robimy w tej instrukcji:** kładziemy do folderu „spis zespołu" (9 plików),
mówimy OpenCode, gdzie on jest, sprawdzamy, czy każdy agent ma działający „mózg"
(model), i uruchamiamy całą szóstkę pod wodzą Maestro.

### Lista plików, które wdrożysz

| Plik | Po co jest |
|---|---|
| `opencode.json` | Ustawienia: „uruchamiaj Maestro jako szefa" + podpięcie pilota do FL |
| `.opencode/agents/maestro.md` | Opis roli Maestro + jego model (DeepSeek) |
| `.opencode/agents/rytm.md` | Specjalista od perkusji + jego model (Flint) |
| `.opencode/agents/melodia.md` | Wirtuoz melodii + jego model (Big Pickle) |
| `.opencode/agents/uklad.md` | Architekt aranżacji + jego model (Muse Ember) |
| `.opencode/agents/inzynier.md` | Inżynier miksu + jego model (Hy4 flash) |
| `.opencode/agents/kontroler.md` | Kontrola jakości (wizualna) + jego model (Nemotron Super VL) |
| `.opencode/agents/analityk.md` | Analityk audio + jego model (MiMo) |
| `RODZINA-AGENTOW.md` | Pełna dokumentacja projektu (czytaj, gdy chcesz zrozumieć „dlaczego") |
| `ANALIZA-*.md` (2 pliki) | Analizy techniczne — niepotrzebne do uruchomienia, do doczytania |

### Słowniczek (żeby terminy nie przerażały)

- **Terminal** — okienko, w które wpisujesz komendy (Windows: wpisz w Start „PowerShell";
  macOS: Cmd+Spacja → „Terminal").
- **Katalog/folder** — miejsce na dysku, np. `C:\FL-AI-AGENTS`.
- **Model AI** — „mózg" agenta; darmowe modele z listy OpenCode.
- **Sesja** — jedna rozmowa z agentem; po zamknięciu OpenCode sesja się kończy.
- **MCP** — mostek między OpenCode a FL Studio (już masz).
- **ID modelu** — dokładna nazwa typu `opencode/deepseek-v4.1-flash-free` — musi pasować 1:1.

---

# ✅ ETAP 1 — Sprawdź i zainstaluj OpenCode (5 minut)

**Po co:** cała rodzina „jeździ" na silniku OpenCode. Darmowe modele działają **wyłącznie**
w OpenCode i wymagają wersji **1.18+ lub 2.x**.

**Krok 1.1 — Otwórz terminal** (patrz słowniczek wyżej).

**Krok 1.2 — Wpisz komendę (skopiuj-ją-wklej):**

```
opencode --version
```

**Jeśli widzisz coś takiego → JEST OK, przeskocz do ETAPU 2: ✅**
- `opencode v2.5.1` (albo jakakolwiek wersja `2.x`) — najlepiej,
- `1.19.6`, `1.18.x` — też zadziała (darmowe modele od 1.18).

**Jeśli widzisz `1.17` lub starsze → aktualizuj:**

```
opencode upgrade --major
```
(potem zamknij terminal, otwórz nowy, sprawdź `opencode --version` jeszcze raz).

**Jeśli widzisz „nie rozpoznano polecenia" → instalacja od zera:**

- **Windows (masz Node.js/npm):**
  ```
  npm install -g @opencode/cli
  ```
  ⚠️ Uwaga: stara komenda `npm install -g opencode-ai` daje STARĄ wersję 1.x —
  nie używaj jej. Nowa wersja 2 to pakiet `@opencode/cli`.
- **macOS / Linux / WSL:**
  ```
  curl -fsSL https://opencode.ai/v2/install | bash
  ```
- Po instalacji: **zamknij terminal, otwórz nowy** (żeby się odświeżyła ścieżka PATH)
  i sprawdź `opencode --version` → musi być `2.x`.

**Jeśli nie masz Node.js na Windows:** zainstaluj najpierw Node.js ze strony
https://nodejs.org (klik „LTS", dalej-dalej-zatwierdz), zamknij terminal, otwórz nowy,
i powtórz komendę npm powyżej.

**Checkpoint ETAP 1:** ☐ `opencode --version` pokazuje `2.x` (albo `1.18+`).

---

# ✅ ETAP 2 — Pobierz pliki rodziny agentów (10 minut)

**Po co:** te 9 plików to „spis zespołu" — bez nich OpenCode nie wie o istnieniu agentów.

Masz **dwie drogi** — wybierz jedną:

### Wariant A — przez git (szybszy, jeśli masz zainstalowany git)

W terminalu wpisz:

**Windows:**
```
git clone -b arena/b60d6f04-fl-studio-ai https://github.com/MaciekTwrd/FL-STUDIO-ai.git C:\FL-AI-AGENTS
```

**macOS:**
```
git clone -b arena/b60d6f04-fl-studio-ai https://github.com/MaciekTwrd/FL-STUDIO-ai.git ~/FL-AI-AGENTS
```

### Wariant B — ręczne pobranie z projektu Arena

1. W projekcie Arena (tam, gdzie czytasz tę instrukcję) otwórz panel plików.
2. Pobierz te pliki: `opencode.json`, cały folder `.opencode/agents/` (7 plików `.md`),
   oraz (opcjonalnie) `RODZINA-AGENTOW.md` i 2× `ANALIZA-*.md`.
3. Stwórz folder docelowy: `C:\FL-AI-AGENTS` (Windows) lub `~/FL-AI-AGENTS` (macOS).
4. **Odtwórz strukturę folderów** — to ważne, bo pliki muszą leżeć dokładnie tak:

```
FL-AI-AGENTS/
├── opencode.json
├── .opencode/
│   └── agents/
│       ├── maestro.md
│       ├── rytm.md
│       ├── melodia.md
│       ├── uklad.md
│       ├── inzynier.md
│       ├── kontroler.md
│       └── analityk.md
├── RODZINA-AGENTOW.md            (opcjonalnie, do czytania)
├── ANALIZA-flstudio-mcp.md       (opcjonalnie)
└── ANALIZA-modele-OpenCode-free.md (opcjonalnie)
```

> 💡 Folder `.opencode` zaczyna się od kropki, więc **na Windows w Eksploratorze może być
> ukryty** — nie szukaj go „na oko", użyj komendy z Krok 3.2.

**Checkpoint ETAP 2:** ☐ folder `FL-AI-AGENTS` istnieje i ma powyższą strukturę.

---

# ✅ ETAP 3 — Sprawdź, że wszystkie pliki są na miejscu (3 minut)

**Krok 3.1 — Wejdź do folderu:**

**Windows:**
```
cd C:\FL-AI-AGENTS
```
**macOS:**
```
cd ~/FL-AI-AGENTS
```

**Krok 3.2 — Wypisz pliki (żeby zobaczyć też ukryty folder):**

**Windows (PowerShell):**
```
Get-ChildItem -Recurse -Force | Select-Object FullName
```
**macOS:**
```
find . -type f
```

**Co musisz zobaczyć (8 plików obowiązkowych):** ☐

```
opencode.json
.opencode/agents/maestro.md
.opencode/agents/rytm.md
.opencode/agents/melodia.md
.opencode/agents/uklad.md
.opencode/agents/inzynier.md
.opencode/agents/kontroler.md
.opencode/agents/analityk.md
```

**Jeśli czegoś brakuje:** wróć do ETAPU 2 (prawdopodobnie nie odtworzyłeś podfolderu
`.opencode/agents/` albo plik pobrał się pod inną nazwą — nazwy muszą być dokładne,
małymi literami).

**Checkpoint ETAP 3:** ☐ wszystkie 8 plików na miejscu.

---

# ✅ ETAP 4 — Pierwsze uruchomienie: czy Maestro się załadował? (5 minut)

**Krok 4.1 — Upewnij się, że jesteś w dobrym folderze** (z ETAPU 3):
```
pwd
```
(Windows PowerShell też rozumie `pwd`.) Ścieżka musi kończyć się na `FL-AI-AGENTS`.

**Krok 4.2 — Uruchom OpenCode:**
```
opencode
```

**Krok 4.3 — Sprawdź, kto jest szefem.** W oknie OpenCode wpisz:
```
/agents
```
Na liście **musi być `maestro`** (i sześciu specjalistów jako subagenci).

- Jeśli `maestro` jest i jest wybrany → ✅ świetnie.
- Jeśli widzisz tylko `build` i `plan` → **konfiguracja nie wczytała się**:
  1. Sprawdź, czy `pwd` wskazuje na `FL-AI-AGENTS` (Krok 4.1),
  2. zamknij OpenCode (Ctrl+C albo zamknij terminal), wróć do Krok 4.1 i uruchom ponownie,
  3. dalej nic? Otwórz `opencode.json` w Notatniku i sprawdź, czy nie ma literówki
     (plik jest krótki — 8 linijek; nie zmieniaj cudzysłowów ani przecinków).

**Krok 4.4 — Sprawdź model Maestro.** W tym sam oknie:
```
/models
```
Szukaj pozycji **`DeepSeek V4.1 Flash 1214 Free`**. Jeśli jest → ✅ (wybierze się sama
przez plik `maestro.md`). Jeśli jej nie ma — nic nie rób teraz, naprawimy w ETAPIE 5.

**Checkpoint ETAP 4:** ☐ `/agents` pokazuje maestro + 6 specjalistów.

---

# ✅ ETAP 5 — Sprawdź „mózgi" wszystkich agentów (10 minut)

**Po co:** każdy agent ma w swoim pliku wpis `model: opencode/<id>`. Darmowa lista modeli
**rotuje** — jeśli jakiegoś modelu zabraknie, agent nie ruszy, dopóki nie podmienisz ID
na zapasowy.

**Krok 5.1 — Zapisz sobie tę tabelkę** (to Twoja mapa awaryjna — agent → jego model → zapas):

| Agent | Model podstawowy (ID w pliku) | Zapas 1 | Zapas 2 |
|---|---|---|---|
| maestro | `opencode/deepseek-v4.1-flash-free` | `opencode/hy4-flash-free` | `opencode/iceman-free` |
| rytm | `opencode/flint-v1.1-free` | `opencode/nemotron-3.5-lightning-free` | `opencode/deepseek-v4.1-flash-free` |
| melodia | `opencode/big-pickle` | `opencode/deepseek-v4.1-flash-free` | `opencode/subq-savant-1.4-free` |
| uklad | `opencode/muse-ember-1.1-free` | `opencode/subq-savant-1.4-free` | `opencode/hy4-flash-free` |
| inzynier | `opencode/hy4-flash-free` | `opencode/deepseek-v4.1-flash-free` | `opencode/nemotron-3.5-super-vl-free` |
| kontroler | `opencode/nemotron-3.5-super-vl-free` | `opencode/mimo-v2.6-flash-free` | `opencode/deepseek-v4.1-flash-free` |
| analityk | `opencode/mimo-v2.6-flash-free` | `opencode/nemotron-3.5-super-vl-free` | `opencode/hy4-flash-free` |

**Krok 5.2 — Porównaj z listą `/models`** (w OpenCode): dla każdego z 7 modeli
podstawowych sprawdź, czy jest na liście. ☐

**Krok 5.3 — Jeśli czegoś braknie → podmień na zapasowy:**
1. Zamknij OpenCode (Ctrl+C / zamknij terminal).
2. Otwórz plik brakującego agenta, np. `.opencode/agents/melodia.md`
   (Notatnik, VS Code — co wolisz).
3. Znajdź jednolinię:
   ```
   model: opencode/big-pickle
   ```
4. Zamień CAŁY ID na zapasowy z tabeli, np.:
   ```
   model: opencode/deepseek-v4.1-flash-free
   ```
5. Zapisz plik (Ctrl+S). Uruchom OpenCode ponownie — config czytany jest na starcie.

**Checkpoint ETAP 5:** ☐ wszystkie 7 podstawowych modeli obecne w `/models`
(lub podmienione na zapasowe).

---

# ✅ ETAP 6 — Pilot do FL: jedna kontrola (5 minut)

**Masz już MCP skonfigurowane** — nie konfigurujemy nic od nowa. Robimy tylko **jedną
kontrolę**, żeby mieć pewność, że w nowym folderze pilot działa i nie jest podwójnie.

**Krok 6.1 — W otwartym OpenCode wpisz:**
```
/mcps
```
Na liście powinien być serwer dający narzędzia `fl_*` (nazwa typu `fl-studio`).

**Krok 6.2 — Test: napisz w oknie czatu:**
```
Wykonaj fl_ping i podaj status.
```
- Status **READY** (lub jakikolwiek odpowiedź z `status` i `next`) → ✅ pilot działa, koniec.
- **Nic / błąd narzędzia** → pilot nie jest podpięty w TYM folderze. Rozwiązanie:
  w pliku `opencode.json` sekcja `"mcp"` już jest i właśnie po to — zamknij OpenCode,
  uruchom ponownie z folderu `FL-AI-AGENTS` i powtórz Krok 6.2.

**Krok 6.3 — Kontrola podwójnego pilota (ważne!):** jeśli `/mcps` pokazuje **DWA**
serwery dające narzędzia `fl_*` (np. Twój stary + mój `fl-studio`), narzędzia się dublują.
Zostaw jeden — najprościej: otwórz `opencode.json` i **usuń całą sekcję `"mcp": { … }`**
(pod nią zostaje sam `"default_agent"`), bo Twój stary pilot już działa:

```jsonc
// PRZED (zostaw):
{
  "$schema": "https://opencode.ai/config.json",
  "default_agent": "maestro",
  "mcp": {
    "servers": {
      "fl-studio": { "type": "local", "command": ["uvx", "fl-studio-mcp"], "enabled": true, "timeout": 60000 }
    }
  }
}

// PO (zostaw, jeśli Twój stary pilot już działa gdzie indziej):
{
  "$schema": "https://opencode.ai/config.json",
  "default_agent": "maestro"
}
```
Zapisz, zamknij i uruchom OpenCode od nowa.

**Checkpoint ETAP 6:** ☐ `fl_ping` odpowiada z poziomu Maestro; jest tylko JEDEN pilot.

---

# ✅ ETAP 7 — Pierwsza prawdziwa sesja z rodziną (15–20 minut)

Wszystko gotowe. Zasada na start: **najpierw plan, potem zatwierdzasz, potem wykonanie** —
tak jest zaprojektowana rodzina (jedna zmiana naraz, masz kontrolę, wszystko cofalne).

**Krok 7.1 — Sesja startowa.** W OpenCode napisz:

```
Rozpocznij sesję produkcji: fl_ping, potem fl_get_project_state i fl_get_channel_state.
Załóż production/song-bible.md z tym, co odczytałeś (BPM, kanały, patterny).
```

**Co się stanie:** Maestro odpyta FL (pilot z ETAPU 6), zbierze stan i założy plik
`production/song-bible.md` („księga utworu" całej rodziny).
Jeśli OpenCode zapyta o **zgodę na zapis pliku** — to normalne, czytaj i zatwierdzaj.
✅ Sukces: dostajesz krótki raport ze stanem projektu.

**Krok 7.2 — Pierwsze zlecenie dla specjalisty (bez zapisu).** Napisz:

```
Zaprojektuj 4-barowy groove house na 128 BPM: kick four-on-floor, clap na 2 i 4,
offbeat open-hat. Zleć to agentowi RYTM przez narzędzie task i pokaż mi JEGO PLAN
przed jakimkolwiek zapisem do FL.
```

**Co się stanie:** Maestro wywoła specjalistę RYTM (dostanie świeżego „mózga" Flinta),
ten zwróci raport ze statusem `PLAN` i listą komend `fl_set_step_grid` — a Maestro
**niczego nie zapisze**, dopóki nie powiesz „tak".
✅ Sukces: widzisz plan: które kanały, jakie siatki (`x...x...x...x...`), długość frazy.

**Krok 7.3 — Zatwierdzenie i wykonanie.** Napisz:

```
Zatwierdzam plan. Wykonaj zapisy, a potem zleć KONTROLERowi weryfikację zrzutem
ekranu (fl_screenshot) i podaj jego werdykt PASS albo FAIL.
```

**Co się stanie:** Maestro zapisze siatki partiami (każda z odczytem kontrolnym),
a Kontroler obejrzy zrzut okna FL i wyda werdykt. Jeśli FAIL — zobaczysz dlaczego
(zły bar, zły kanał) i poprawkę.
✅ Sukces: raport z `verified` przy zapisach + werdykt weryfikacji.

**Krok 7.4 — (Opcjonalnie) drugi specjalista.** Napisz:

```
Teraz MELODIA: zaproponuj 4-taktową progresję i–VI–III–VII w C minor i prosty motyw
na ten groove — też najpierw PLAN, z argumentami time_bars/length_bars.
```

**Po co to tyle kroków:** dzięki temu nauczysz się rytmu pracy rodziny
(plan → akceptacja → zapis → weryfikacja), zanim powierzymy jej cały utwór.

**Checkpoint ETAP 7:** ☐ przeszedłeś cały cykl: odczyt → plan specjalisty →
zatwierdzenie → zapis → weryfikacja wizualna.

---

# ✅ ETAP 8 — Jak wywoływać specjalistów (3 minuty)

Masz trzy sposoby (od najbardziej zalecanego):

1. **Przez Maestro (zalecane) — po prostu piszesz, co chcesz, a on deleguje:**
   „Zleć INŻYNIEROwi diagnozę miksu po peak watch i pokaż jego raport."
   ✅ Maestro pilnuje kolejności, zapisów i undo — najlepszy tryb na co dzień.

2. **Bezpośrednio przez `@` (szybki skrót):** zacznij wpisać `@` i wybierz z listy, np.:
   ```
   @rytm pokaż siatki wszystkich kanałów bębnowych w bieżącym patternie (tylko odczyt)
   ```
   ⚠️ Drobny niuans: `@` to *sugestia* dla modelu — czasem Maestro obsłuży zadanie sam,
   zamiast odesłać do specjalisty. Jeśli chcesz mieć **pewność**, że zadanie trafi do
   specjalisty, dopisz wprost: „…i przekaż to przez narzędzie task agentowi RYTM".

3. **Nawigacja (przydatne):** `/agents` — lista i wybór agenta; `Tab` / `Shift+Tab` —
   przełączanie między agentami głównymi; strzałki w podsesjach — podgląd, co robi
   specjalista w tle.

**Checkpoint ETAP 8:** ☐ potrafisz wywołać specjalistę i zobaczyć jego raport.

---

# ✅ ETAP 9 — Rozwiązywanie problemów (ściągawka, gdy coś pójdzie nie tak)

| Co widzisz | Przyczyna | Co robisz |
|---|---|---|
| `nie rozpoznano polecenia: opencode` | Nowo zainstalowany, terminal nie odświeżył PATH | Zamknij terminal, otwórz nowy, powtórz |
| Wersja `1.17` lub starsza | Za stara wersja (brak darmowych modeli) | `opencode upgrade --major`, nowy terminal |
| Brak `maestro` w `/agents` | Zły folder albo literówka w `opencode.json` | `pwd` → musi być `FL-AI-AGENTS`; sprawdź plik; uruchom ponownie |
| „Model niedostepny" / „Model unavailable" | Model wypadł z darmowej listy (rotacja!) | ETAP 5: podmień `model:` w pliku agenta na zapasowy z tabeli |
| Komunikat o limicie / „usage limit" | Wspólny limit dzienny darmowych modeli | Pracuj dalej innym agentem albo wróć jutro; awaryjnie agenci na zapasach (Tabela5.1) |
| `HTTP 403` na model | Próba użycia darmowego modelu poza OpenCode | Darmowe modele = tylko w OpenCode |
| `fl_ping` nie odpowiada | Pilot niepodpięty w tym folderze / dubel pilotów | ETAP 6: `/mcps`, zostaw jeden wpis, uruchom ponownie z `FL-AI-AGENTS` |
| Dwa serwery `fl_*` na liście | Stary + nowy pilot naraz | ETAP 6, Krok 6.3 — usuń sekcję `mcp` z `opencode.json` |
| Maestro robi wszystko sam, nie wywołuje specjalistów | Nie dostał wyraźnego zlecenia | Dopisz wprost: „…i przekaż to przez narzędzie task agentowi RYTM" |
| Specjalista pisze, że „nie może zapisywać" | **Tak ma być** — zapisuje tylko Maestro | Zatwierdź jego PLAN i poproś Maestro o wykonanie |
| `FL_BUSY` | Otwarty dialog w FL Studio | Zamknij okno dialogowe w FL i powtórz (jedyny „FL-owy" wyjątek) |
| Maestro pyta o zgodę na zapis/polecenie | Bezpieczeństwo OpenCode | Czytaj i zatwierdzaj (Ctrl+Y / wybór w oknie) — to normalne |
| Chcę zmienić model agenta na stałe | — | Edytuj linię `model:` w `.opencode/agents/<nazwa>.md`, zapisz, nowa sesja |

---

# ✅ ETAP 10 — Rutyna i utrzymanie (co robić w przyszłości)

1. **Co 2 tygodnie (2 minuty):** wpisz `/models` i porównaj z Tabelą z ETAPU 5.
   Czegoś brakuje → podmień ID w pliku agenta na zapasowy. Tyle.
2. **Aktualizacja OpenCode (raz na kilka tygodni):**
   ```
   opencode upgrade
   ```
   (zamknij i uruchom ponownie po aktualizacji).
3. **Nowy utwór = nowa sesja:** zamknij OpenCode, otwórz od nowa w `FL-AI-AGENTS`,
   napisz do Maestro świeży brief (Krok 7.1 jako wzór). Song Bible zaczynasz od nowa
   albo dopisujesz nowy rozdział.
4. **Gdy wypali limit dzienny:** rodzina automatycznie (wg tabel backupów) przechodzi
   na modele zapasowe — wystarczy, że podmienisz `model:` w pliku problematycznego agenta.
5. **Co czytać, gdy chcesz zrozumieć „dlaczego tak":**
   - `RODZINA-AGENTOW.md` — projekt, kontrakt raportów, pipeline, polityka limitów,
   - `ANALIZA-modele-OpenCode-free.md` — charakterystyki modeli i prywatność,
   - `ANALIZA-flstudio-mcp.md` — co mostek potrafi i czego nie potrafi.

---

# 🎯 CHECKLIST KOŃCOWY — odhacz, zanim powiesz „działa"

- ☐ `opencode --version` → `2.x` (lub `1.18+`)
- ☐ Folder `FL-AI-AGENTS` z `opencode.json` i `.opencode/agents/` (7 plików)
- ☐ W OpenCode: `/agents` pokazuje **maestro** + rytm, melodia, uklad, inzynier, kontroler, analityk
- ☐ `/models` zawiera 7 modeli podstawowych (albo podmieniłeś brakujące na zapasowe)
- ☐ `fl_ping` odpowiada z poziomu Maestro; `/mcps` = jeden pilot
- ☐ Przeszedłeś pełny cykl z ETAPU 7: plan specjalisty → Twoja akceptacja → zapis → weryfikacja PASS
- ☐ Wiesz, gdzie edytować model agenta (linia `model:` w jego pliku) i masz Tabelę backupów

**Jeśli wszystkie siedem ✓ — infrastruktura rodziny agentów jest wdrożona i działa.
Miłej produkcji 🎛️** (Dokumentację projektu masz w `RODZINA-AGENTOW.md`.)
