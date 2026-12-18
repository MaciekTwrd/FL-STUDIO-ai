# RODZINA AGENTÓW „FL STUDIO 25 — ZESPROD" — infrastruktura agentów do produkcji muzycznej

> Projekt: 2026-12-18. Podstawa: analiza `rosasynthesiz/flstudio-mcp` v2.0.0 (96 narzędzi MCP,
> patrz `ANALIZA-flstudio-mcp.md`) + analiza 10 darmowych modeli OpenCode
> (patrz `ANALIZA-modele-OpenCode-free.md`). Modele: **wyłącznie free tier OpenCode**
> (bez Google, bez Arena, bez modeli płatnych).

---

## 1. Cel

Zbudować **rodzinę 7 agentów**, która wspólnie, krok po kroku, produkuje utwory w Twoim
FL Studio 25: od briefu → przez aranżację, rytm, melodię, miks, aż po kontrolę jakości —
każdy agent z jasno wyznaczonym celem, zadaniami, narzędziami MCP i **przypisanym modelem**
wybranym z listy free.

## 2. Siedem zasad projektowych (wynikających z analizy mostka i modeli)

1. **Jeden hub, szeregowy zapis (single-writer).** Mostek FL to jeden kanał SysEx; zapisy
   równoległe = interferencje, `FL_BUSY`, chaos undo. **Tylko Maestro** wykonuje zapisy
   do FL. Specjaliści **czytają** swobodnie i **planują** — Maestro waliduje i wykonuje.
2. **Plan → wykonanie → weryfikacja.** Każdy specjalista zwraca **raport działań**
   (co, którym narzędziem, z jakimi argumentami). Maestro egzekwuje partiami, po każdej
   partii: snapshot → zapis → readback → (w razie potrzeby) `fl_rollback_last_change`.
3. **Weryfikacja wizualna jest osobnym agentem.** Zapis nut jest ślepy (brak readback z API).
   KONTROLER czyta PNG-y `fl_screenshot` i wydaje werdykt: wylądowało / nie wylądowało / zły kanał.
4. **Song Bible (księga utworu) jako pamięć współdzielona.** Sub-agenci startują z czystym
   kontekstem → Maestro przekazuje im compact brief, a ich raporty trafiają do
   `production/song-bible.md` (mapa sekcji, kanały, decyzje mixu, harmonia).
5. **Budżet free-tier jest wspólny** (limit dzienny na konto, nieopisany liczbowo).
   → mało zapytań, decyzje zamiast drobnych kroków, modele „lekkie" do trivialów,
   łańcuchy backupu na wypadek wypalenia limitu lub zniknięcia modelu z katalogu.
6. **Prywatność = mapa IP.** Kompozycje (Twoje IP) prowadzą modele bez treningu na danych
   (DeepSeek, Hy4, MiMo, Muse); modele „uczące się na danych" (Big Pickle, Iceman, Flint)
   dostają zadania niewrażliwe (siatki, odczyty) albo są awaryjne — decyzja świadomą jest
   w kartach agentów.
7. **Człowiek w pętli tam, gdzie API nie sięga.** Wczytanie pluginu/presetu, przeciągnięcie
   klipów, render, uzbrojenie `MCP Apply`, zamknięcie dialogów (`FL_BUSY`) — agenci kończą
   precyzyjną instrukcją dla Ciebie („przeciągnij klip: bar 17, długość 8 barów").

## 3. Dlaczego dokładnie 7 agentów?

- **96 narzędzi MCP dzieli się naturalnie na 6 klastrów specjalistycznych** (aranżacja,
  perkusja, kompozycja, miks, analiza audio, kontrola wizualna) + 1 warstwa dowodzenia —
  1:1 z klastrami, bez nakładania się odpowiedzialności.
- **Mniej niż 7** → jeden agent musi przełączać się między trybami myślenia (teoria muzyki ↔
  decyzje dB ↔ weryfikacja wizualna) — tam, gdzie modele free są najsłabsze (długie horyzonty).
- **Więcej niż 7** → spalanie wspólnego limitu dziennego na koordynację, podwójne odczyty
  stanu, trudniejsze utrzymanie promptów. Rezerwy (3 modele) nie potrzebują własnych
  agentów — są łańcuchami awaryjnymi w kartach poniżej.

---

## 4. Topologia i kontrakt komunikacji

```
                         ┌──────────────────────────────┐
   Użytkownik ◄────────► │  MAESTRO (agent główny)      │  model: DeepSeek V4.1 Flash 1214 Free
   (Ty w OpenCode)       │  - rozmowa, brief, plan      │  JEDYNY z zapisem do FL (single-writer)
                         │  - wykonanie, undo, raport   │  Song Bible: production/song-bible.md
                         └──────┬───────────────────────┘
                                │  brief (JSON/Md)  ──►  ◄──  raport działań (kontrakt §4.2)
        ┌───────────┬───────────┼───────────┬───────────┬───────────┐
        ▼           ▼           ▼           ▼           ▼           ▼
   ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
   │  RYTM   │ │ MELODIA │ │  UKŁAD  │ │INŻYNIER │ │ANALITYK │ │KONTROLER│
   │ perkusja│ │ melodie │ │arrangement│ │ mix    │ │ audio   │ │ QC/wizja│
   │ Flint 1.1│ │Big Pickle│ │Muse Emb.│ │Hy4 flash│ │ MiMo 2.6│ │Nem.S.VL │
   └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘
        │           │           │           │           │           │
        └───────────┴───────────┴─────┬─────┴───────────┴───────────┘
                                      ▼
                        odczyty MCP (fl_get_*, fl_screenshot…) — dozwolone wszystkim,
                        zapisy (fl_set_*, fl_write_*, fl_apply_*) — TYLKO Maestro
                                      │
                                      ▼
                     flstudio-mcp (stdio) ── SysEx ──► FL Studio 25
```

### 4.1 Sesje i uruchamianie

- OpenCode uruchamia **Maestro jako agenta głównego** (`default_agent`).
- Specjaliści to **sub-agenci** (`mode: subagent`) — Maestro wywołuje ich przez narzędzie
  `task`/subagent, **po jednym na raz** (tło jest dozwolone, ale zapisy i tak idą przez
  Maestro, więc równoległość ograniczamy do odczytów).
- Każdy sub-agent = osobna sesja z czystym kontekstem → **kontrakt wejścia/wyjścia jest
  obowiązkowy**.

### 4.2 Kontrakt komunikacji (obowiązujący format)

**Brief (Maestro → specjalista):**
```yaml
zadanie: "krótki opis celu po polsku"
utwor: { bpm, tonacja, sekcje, kanały: [{indeks, rola, mixer}], patterny: [...] }
kontekst_bible: "fragment song-bible relevantny dla zadania (max ~2k słów)"
ograniczenia: ["np. tylko odczyt", "fraza = 4 bary", "kanał otwarty: Kick"]
dane: "np. raport poprzedniego etapu / wynik analizy audio"
oczekiwany_format: "PLAN" | "WYKONANIE_ODCZYT" | "RAPORT"
```

**Raport (specjalista → Maestro) — zawsze te pięć pól:**
```yaml
status: OK | PLAN | BLOKADA | WYMAGA_UZYTKOWNIKA
dzialania:            # pusty, jeśli status != PLAN
  - { narzedzie: fl_set_step_grid, argumenty: {...}, uzasadnienie: "..." }
weryfikacja:          # co Maestro/Kontroler musi sprawdzić po wykonaniu
  - "screenshot regionu Piano Roll, linijka barów 1-5"
blokady: ["co blokuje: FL_BUSY / brak pluginu / niejasny kanał ..."]
nastepne_kroki: ["..."]
```

### 4.3 Song Bible — `production/song-bible.md`

Prowadzony przez Maestro, czytany przez wszystkich: nagłówek utworu (BPM, tonacja, styl),
**mapa sekcji** (markery + długości), **tabela kanałów** (index → rola → mixer → kolor),
harmonia (progresja, skala), decyzje mixu (po co i dlaczego), historia zmian (co cofnięto),
kolejka zadań ręcznych dla użytkownika. Plany: `production/plans/`, raporty etapów:
`production/reports/`.

---

## 5. LISTA AGENTÓW (rdzeń projektu)

| # | Agent | Model podstawowy (ID OpenCode) | Łańcuch backupu | Cel nadrzędny |
|---|---|---|---|---|
| 1 | **MAESTRO** | **DeepSeek V4.1 Flash 1214 Free** (`opencode/deepseek-v4.1-flash-free`) | Hy4 flash → Iceman | Dowodzenie produkcją: brief, plan, **jedyne zapisy do FL**, undo, raport końcowy |
| 2 | **RYTM** | **Flint 1.1 Free** (`opencode/flint-v1.1-free`) | Nemotron Lightning → DeepSeek | Układ i konfiguracja elementów perkusyjnych: siatki, groove, warianty sekcji |
| 3 | **MELODIA** | **Big Pickle** (`opencode/big-pickle`) | DeepSeek (gdy IP wrażliwe) → SubQ Savant | Wirtuoz melodii, harmonii i basu: teoria muzyki, frazy, motywy |
| 4 | **UKŁAD** | **Muse Ember 1.1 Free** (`opencode/muse-ember-1.1-free`) | SubQ Savant 1.4 → Hy4 flash | Architekt aranżacji: sekcje, markery, patterny, playlista, eksport MIDI |
| 5 | **INŻYNIER** | **Hy4 flash Free** (`opencode/hy4-flash-free`) | DeepSeek → Nemotron Super VL | Inżynier dźwięku: Mix Doctor, gain staging, EQ/kompresja/reverb/delay, routing |
| 6 | **KONTROLER** | **Nemotron 3.5 Super VL Free** (`opencode/nemotron-3.5-super-vl-free`) | MiMo-V2.6-Flash → DeepSeek | Kontrola jakości: weryfikacja wizualna zapisów, master/headroom, audyt undo |
| 7 | **ANALITYK** | **MiMo-V2.6-Flash Free** (`opencode/mimo-v2.6-flash-free`) | Nemotron Super VL → Hy4 | Analiza audio: tempo/tonacja, transkrypcja do MIDI, referencje, słuchanie renderów |

**Modele rezerwowe bez własnego agenta** (wykorzystane w łańcuchach): **Nemotron 3.5
Lightning** (szybkie trivial-y), **Iceman** (ogólna awaria, tylko zadania niewrażliwe),
**SubQ Savant 1.4** (konteksty >1M i awaria Muse). **Wszystkie 10 modeli z załącznika
ma przypisaną rolę.**

### 5.1 MAESTRO — Producent / Orkiestrator
- **Model:** DeepSeek V4.1 Flash 1214 Free *(najlepszy tool-calling z darmowych, effort
  low/high/max, structured output, ZDR)*. Backup: Hy4 flash (ZDR, 1M), Iceman (awaria).
- **Cel:** jeden punkt kontaktu; zamienia brief w plan produkcji; **wykonuje wszystkie
  zapisy** przez flstudio-mcp; pilnuje undo, Song Bible i przekazania sterowania człowiekowi.
- **Zadania:**
  1. Start sesji: `fl_ping` → `fl_get_project_state` → `fl_get_channel_state` →
     `fl_get_mixer_state` → `fl_get_channel_routing`; inicjalizacja Song Bible.
  2. Ustalenie z Tobą: gatunek, BPM (`fl_set_tempo`), tonacja, sekcje i długości, kanały.
  3. Wywoływanie specjalistów **po jednym**, wg kolejności etapu (§6), zbieranie raportów.
  4. Walidacja planów (czy pasuje do mapy kanałów/czy nie wychodzi poza API) i egzekwucja
     partiami z `fl_take_snapshot` przed partią, readbackiem po każdym zapisie,
     `fl_rollback_last_change` na koniec etapu, jeśli coś nie tak.
  5. Zarządzanie krokami ręcznymi użytkownika (wczytanie pluginu, klipy, render, MCP Apply).
  6. `fl_set_dry_run` przed ryzykownymi operacjami; `fl_capabilities` przy problemach.
- **Kluczowe narzędzia:** wszystkie zapisowe + `fl_ping`, `fl_undo`, `fl_rollback_last_change`,
  `fl_take_snapshot`, `fl_set_dry_run`, `fl_api_probe`, `fl_capabilities`.
- **Nie robi:** kreatywnych decyzji specjalistycznych (deleguje), nie weryfikuje wizualnie
  (deleguje do KONTROLERA), nie czyta plików audio (ANALITYK).
- **Prompty inwokacji (przykłady):** „Zrób mi utwór: drum & bass 174 BPM, sekcje Intro/Groove/
  Drop/Outro, najpierw plan, potem realizuj etapami z undo po każdym etapie."

### 5.2 RYTM — Specjalista od perkusji
- **Model:** Flint 1.1 Free *(agenticzne wielorundowe tool use, lekki, szybki; siatki to
  tekst → trening na danych nie dotyczy IP)*. Backup: Nemotron Lightning (szybkość), DeepSeek.
- **Cel:** ułożyć i skonfigurować cały element perkusyjny: groove, warstwy, warianty pod sekcje.
- **Zadania:**
  1. Odczyt siatek: `fl_get_step_grid(kanal, length=64)` dla wszystkich kanałów bębnowych.
  2. Projekt groove'u: kick/snare/clap/hi-hat/open-hat/perc — patterny `x...x...x...x...`
     dla każdego kanału, swing i długość frazy **zgodne z siatką** (zasada jednego wyrównania).
  3. Warianty sekcji (rytmicznie, nie tylko dynamicznie): intro (połowa stabs), groove
     (root-only bass + dodatkowy 16-stka), drop (pełne), fill przed hookiem.
  4. Warstwowanie: layer kick+sub, clap+snare; headroom (propozycje obniżeń do INŻYNIERA).
  5. Kwantyzacja nagrań: `fl_quantize_pattern`; transkrypcja loopów: `fl_extract_drums`
     (odczyt → plan wstawienia do kanałów).
  6. Eksport siatek do raportu (`dzialania: fl_set_step_grid`) — wykonuje Maestro.
- **Kluczowe narzędzia:** `fl_get/set_step_grid`, `fl_get_channel_state`, `fl_quantize_pattern`,
  `fl_extract_drums` (odczyt), `fl_pattern_get_length`.
- **Nie robi:** pisze do kanałów melodię (MELODIA), nie zmienia miksera (INŻYNIER),
  nie tworzy patternów (UKŁAD tworzy — RYTM je wypełnia).
- **Zasada frazy:** „długość frazy = długość siatki bębnowej = długość klipu w playliście" —
  raport musi podać długość w barach dla przeciągnięcia klipu.

### 5.3 MELODIA — Wirtuoz melodii, harmonii i basu
- **Model:** Big Pickle *(„reasoning for deliberate analysis, multi-step problem solving" —
  teoria muzyki to właśnie constraint solving: skala → tryb → voice leading → fraza)*.
  **Backup: DeepSeek** — automatycznie przy wrażliwym IP (niewydane oryginały), bo Big Pickle
  może trenować na danych.
- **Cel:** stworzyć melodie, progresje akordów i linie basu w zadanej skali/tonacji, spójne
  z motywem przewodnim i sekcjami.
- **Zadania:**
  1. Harmonia: progresja pod sekcje (np. i–VI–III–VII), głosowanie akordów, bas = root/fifth
     z wariantami (root-only w groove, fifths w hooku).
  2. Melodia: motyw przewodny (5–7 nut), jego reinkarnacje w sekcjach (transpozycja, rytm),
     skale: zachodnie tryby, pentatonika, ragasy, maqam (z zaokrągleniem <półtonu — jawne!).
  3. Zapis: `fl_write_raga_melody`, `fl_write_raga_chords`, `fl_write_piano_roll_notes`
     (argumenty: `time_bars`, `length_bars`, nuty w drabinie) — **plan dla Maestro**, zawsze
     po potwierdzeniu otwartego kanału (screenshot tytułu „Piano roll - <nazwa>").
  4. Zasady mostka: frazy w wyrównaniu z siatką, `mode="replace"` **tylko** po eksporcie .mid
     i potwierdzeniu kanału, weryfikacja `grep '^NOTES' MCP_Apply.pyscript`.
  5. Współpraca z RYTM: melodia nie wchodzi w drogę siatce (syncopa vs ghost notes).
- **Kluczowe narzędzia:** `fl_write_raga_melody`, `fl_write_raga_chords`,
  `fl_write_piano_roll_notes`, `fl_quantize_pattern`, `fl_export_midi` (backup), `fl_screenshot`.
- **Nie robi:** nie tworzy patternów, nie rusza bębnów, nie miesza (sugestie brzmienia → INŻYNIER).

### 5.4 UKŁAD — Architekt aranżacji
- **Model:** Muse Ember 1.1 Free *(1M kontekstu na plan całego utworu, tryb execution,
  multimodal — czyta screenshoty tracklisty/planu)*. Backup: **SubQ Savant 1.4** (4M przy
  przeroście historii), Hy4 flash (1M).
- **Cel:** całościowa struktura utworu: sekcje, markery, lifecycle patternów, playlista,
  spójność motywu, eksport.
- **Zadania:**
  1. Mapa sekcji i długości (Intro 16 / Groove 16 / Hook 32 / Main 32…) → markery:
     `fl_arrange_add_marker`, odczyt `fl_arrangement_markers`.
  2. Cykl patternów: `fl_arrange_new_pattern` (następny pusty — **nie da się usuwać!**,
     nazwy `TEST_..._IGNORE` dla prób), `fl_arrange_clone_pattern` (warianty sekcji),
     `fl_pattern_select/rename`, `fl_pattern_list`.
  3. Wariantyzacja sekcji (rytmiczna, nie tylko dynamiczna) — briefy dla RYTM/MELODIA.
  4. Playlista: `fl_playlist_tracks/rename/mute/solo/set_track_color`, zaznaczenie
     `fl_arrangement_selection`; **klipy: raport „bar X, długość Y barów" do przeciągnięcia**.
  5. Eksport aranżacji: `fl_export_midi` (wielościeżkowy .mid jako backup przed rewrite).
  6. Pilnowanie reguły wyrównania: fraza = siatka = klip (weryfikuje z raportów RYTM).
- **Kluczowe narzędzia:** `fl_arrange_*`, `fl_pattern_*`, `fl_playlist_*`,
  `fl_arrangement_*`, `fl_export_midi`, `fl_get_project_state`.
- **Nie robi:** nie pisze nut (MELODIA), nie wypełnia siatek (RYTM), nie miksuje.

### 5.5 INŻYNIER — Inżynier dźwięku (mix i brzmienie całości)
- **Model:** Hy4 flash Free *(1M na długie historie sesji, obraz = metryki, ZDR)*.
  Backup: DeepSeek (pełny tool-calling), Nemotron Super VL (wizja metryk).
- **Cel:** zdrowy, powtarzalny miks: diagnoza → poprawki → brzmienie całości; mastering
  trzyma poziom headroomu (głównie przez gain staging i limity, patrz niżej).
- **Zadania:**
  1. Pełna diagnoza: `fl_mix_watch_start` → odtworzenie najgłośniejszej sekcji →
     `fl_mix_watch_stop` → `fl_diagnose_mix` (clipping, headroom, brak HPF, nakładające
     się EQ, niepogrupowane ścieżki) — **read-only raport z dowodami**.
  2. Fix-y po kolei (jeden na raz, przez Maestro): `fl_apply_mix_fix`, `fl_gain_stage`
     (propozycje trimów → master headroom), `fl_reference_match` (tonalność vs referencja).
  3. Intencje przetwarzania: `fl_apply_eq_intent`, `fl_apply_compression_intent`
     (poziom względem zmierzonego), `fl_apply_reverb_intent`, `fl_apply_delay_intent`.
  4. Routing i grupy: `fl_group_tracks` (bus), `fl_set_route`, `fl_get_routing_all`,
     `fl_detect_cleanup_candidates`.
  5. Porządek i czytelność: `fl_solo/mute_tracks`, `fl_set_track_color` wg grup.
  6. Łańcuchy i presety: `fl_setup_chain`, `fl_list_chains`, `fl_suggest_preset`,
     `fl_list_installed_plugins` → **propozycja → Ty ładujesz → konfiguracja gałek**
     (`fl_plugin_set_params`, jeden undo).
  7. **Mastering w rozsądku API:** `fl_gain_stage` pod -6 dB headroom, `fl_reference_match`,
     kontrola przez KONTROLERA; bez fałszywych obietnic renderowania (bounce = Ty).
- **Kluczowe narzędzia:** cała grupa Mix Doctor + intents + routing + `fl_plugin_*` +
  `fl_get_track_level` + `fl_apply_mix_fix`.
- **Nie robi:** nie zmienia aranżacji, nie pisze nut; **nie ufa pojedynczemu snapshotowi
  1.2 s** (zawsze peak watch na pełnym utworze).

### 5.6 KONTROLER — Jakość, weryfikacja wizualna i master check
- **Model:** Nemotron 3.5 Super VL Free *(vision-language 120B — czyta PNG-y; pozycjonowany
  przez producentów do „screenshot triage"; trial NVIDIA → bez danych poufnych)*.
  Backup: MiMo-V2.6-Flash (też widzi obrazy), DeepSeek (obraz).
- **Cel:** nie wierzyć nikemu „na słowo" — zweryfikować każdy krytyczny zapis okiem.
- **Zadania:**
  1. **Weryfikacja nut:** `fl_screenshot` (region linijki barów + tytuł okna „Piano roll - X")
     → werdykt: nuty na właściwym barze / właściwy kanał / skala ÷4 lub ×4.
  2. **Weryfikacja zapisów miksera/pluginów:** porównanie snapshotów (`fl_take_snapshot`)
     przed/po, wykrycie `verified: false` z hintem FL.
  3. **Master check:** headroom, szczyty (peak watch), czy nic nie jest cicho/po cichu
     po `fl_clear_mute_solo` (pułapka: solo zostało włączone).
  4. **Audyt undo:** ostatnie wpisy changelogu zgodne z planem etapu; gotowość rollbacku.
  5. **Raport QC** po każdym etapie i **QC końcowe** (checklista: sekcje=markery,
     frazy=siatki=klipy, kanały=rola, brak `TEST_..._IGNORE z notami`, brak dialogów FL).
  6. Wykrywanie pułapek: otwarty dialog (FL_BUSY), nieuzbrojony `MCP Apply`, FL nie w fokusu.
- **Kluczowe narzędzia:** `fl_screenshot`, `fl_take_snapshot`, `fl_get_mixer_state`,
  `fl_mix_watch_*`, `fl_get_play_state`, `fl_capabilities`, `fl_api_probe`.
- **Nie robi:** nie wprowadza poprawek (zgłasza do Maestro), nie tworzy muzyki.
- **Kontrakt werdyktu:** `PASS` / `FAIL(bars=…, kanał=…)` / `NIEJASNE(więcej danych)`.

### 5.7 ANALITYK — Analityk audio i źródeł
- **Model:** MiMo-V2.6-Flash Free *(jedyne AUDIO na liście: mp3/wav/flac/m4a/ogg + obraz
  + wideo; tools strict; ZDR)*. Backup: Nemotron Super VL, Hy4 flash.
- **Cel:** zamienić słuchane pliki w dane do produkcji: tempo, tonacja, nuty, referencje.
- **Zadania:**
  1. `fl_analyze_audio` — tempo i tonacja pliku (referencja lub Twój szkic).
  2. `fl_extract_melody` — transkrypcja melodii (CREPE; bez extras → pyin, oznacz jako słabszy).
  3. `fl_extract_chords` — akordy z fortepianu/gitary (Basic Pitch) → nuty/`fl_write_piano_roll_notes`.
  4. `fl_extract_drums` — loop → kick/snare/clap/hi-hat → **plan** wstawienia do kanałów
     (wykonuje Maestro, weryfikuje KONTROLER).
  5. Analiza referencji dla INŻYNIERA (co robi referencja: EQ curve, dynamika, loudness).
  6. Odsłuch/analiza renderów (File → Export ręczny → Ty podajesz ścieżkę → analiza).
  7. Zapis odkryć do Song Bible („ref: 128 BPM, F minor, drop w barze 33").
- **Kluczowe narzędzia:** `fl_analyze_audio`, `fl_extract_melody`, `fl_extract_chords`,
  `fl_extract_drums`, `fl_reference_match` (wejście danych).
- **Nie robi:** sam nie zapisuje nut do FL (plan → Maestro); nie zna Twojego gustu — Ty
  akceptujesz transkrypcję przed wstawieniem.

---

## 6. Pipeline — od briefu do gotowego utworu

| Etap | Kto działa | Co powstaje | Weryfikacja |
|---|---|---|---|
| **0. Start** | Maestro | `fl_ping`→stan→Song Bible; uzgodnienie briefu (BPM, tonacja, sekcje, kanały) | KONTROLER: FL gotowy, brak dialogów |
| **1. Analityka** *(równolegle, read-only)* | ANALITYK | tempo/tonacja referencji, transkrypcje, notatki w Bible | akceptacja transkrypcji przez Ciebie |
| **2. Struktura** | UKŁAD | markery sekcji, plan patternów, zadania dla RYTM/MELODIA, „bar+długość klipu" | Maestro: `fl_arrangement_markers`; KONTROLER: QC markerów |
| **3. Rytm** | RYTM | siatki wszystkich kanałów bębnowych (warianty sekcji) | KONTROLER: screenshot step grid / pierwszy zapis zweryfikowany |
| **4. Melodia** | MELODIA (+UKŁAD w tle) | akordy, bas, motyw → plany zapisu | KONTROLER: linijka barów, tytuł kanału, `grep NOTES` |
| **5. Miks** | INŻYNIER | diagnoza → fix-y (po kolei) → gain staging → routing → łańcuchy | readback po każdym fixie; KONTROLER: headroom/peak watch |
| **6. QC** | KONTROLER | raport końcowy + lista kroków ręcznych (klipy, render, pluginy) | Ty: przeciągasz klipy, renderujesz, akceptujesz |
| **7. Zamknięcie** | Maestro | zapis raportu do `production/reports/`, stan Song Bible, propozycja dalszej pracy | `fl_capabilities` + podsumowanie before/after |

**Reguły egzekucji (Maestro):** jedna partia = snapshot → zapisy po kolei → readback →
raport; po każdej partii **jedna zmiana do oceny** (nie zasypuj 20 poprawkami naraz);
przed dużym rewrite: `fl_set_dry_run(true)` na próbę + eksport `.mid` jako backup;
cały etap = możliwość `fl_rollback_last_change`.

---

## 7. Konfiguracja OpenCode (gotowa do wklejenia)

Struktura plików (dodane w tym repozytorium):

```
FL-STUDIO-ai/
├── opencode.json                      # MCP fl-studio + default_agent: maestro
├── .opencode/agents/maestro.md        # agent główny (mode: all)
├── .opencode/agents/rytm.md           # mode: subagent
├── .opencode/agents/melodia.md
├── .opencode/agents/uklad.md
├── .opencode/agents/inzynier.md
├── .opencode/agents/kontroler.md
├── .opencode/agents/analityk.md
├── production/                        # song-bible.md, plans/, reports/ (powstaje w sesji)
├── ANALIZA-flstudio-mcp.md
├── ANALIZA-modele-OpenCode-free.md
└── RODZINA-AGENTOW.md                 # ten dokument
```

**Uruchomienie:**
1. `uvx fl-studio-mcp setup` (macOS) / instalacja Windows (loopMIDI + `install_windows.bat`) —
   status `READY` z `fl-studio-mcp doctor`.
2. W FL: raz na sesję Piano Roll → Tools → Scripting → MCP → **MCP Apply**.
3. `opencode` w tym katalogu → startuje **Maestro** (`default_agent`), serwer MCP
   `fl-studio` podpina się automatycznie (stdio: `uvx fl-studio-mcp`).
4. Praca: piszesz po polsku do Maestro; Maestro wywołuje specjalistów (`@rytm`, `@melodia`…).

> Uwagi: darmowe modele działają **tylko w OpenCode** (403 z innych klientów), wymagane
> OpenCode 1.18+/v2; pola konfiguracji w 1.x vs 2.x lekko się różnią (`agent`/`prompt` vs
> `agents`/`system`) — **pliki Markdown agentów są przenośne między wersjami**, dlatego
> konfigurację trzymamy w `.opencode/agents/*.md`. Jeśli po starcie nie zobaczysz narzędzi
> `fl-studio_*`, sprawdź `/mcps` i ustawienia MCP dla Twojej wersji.

---

## 8. Prompty — jak wywoływać rodzinę

**Do Maestro (zwykła rozmowa):**
- „Nowy utwór: lo-fi hip-hop 85 BPM, C minor, sekcje Intro 8 / Verse 16 / Hook 16 / Outro 8.
  Zrób plan etapami, po każdym etapie raport i undo."
- „Kontynuuj poprzedni projekt: dołóż drugi wariant hi-hatów w Hook i sprawdź headroom."
- „Pokaż song-bible i listę zadań ręcznych, które mam wykonać w FL."

**Bezpośrednio do specjalistów (gdy chcesz skrótu):**
- `@rytm` „Zaprojektuj groove pod drop: four-on-floor, clap na 2 i 4, offbeat open-hat,
  fraza 4 bary, warianty dla Intro (2 kicki mniej) i Drop (pełne) — sam raport, nie zapisuj."
- `@melodia` „Progresja i–VI–III–VII w C minor na 4 bary + motyw 6-nutowy w Doryckiej,
  fraza = 4 bary zgodnie z siatką — zwróć plan zapisu z time_bars/length_bars."
- `@uklad` „Mapa: Intro 8, Verse 16, Hook 16, Bridge 8, Outro 8 — markery, który pattern
  w którym bloku + długości klipów w barach."
- `@inzynier` „Zdiagnozuj miks po peak watch na całym utworze, zaproponuj fixy po jednym
  z uzasadnieniem i dowodem (poziom, pasmo)."
- `@kontroler` „Zweryfikuj ostatni zapis melodii: screenshot linijki barów + tytułu okna,
  werdykt PASS/FAIL."
- `@analityk` „`ref.mp3`: tempo, tonacja, struktura sekcji i dominanta pasma — notatki do bible."

**Zasady wspólne (wbudowane w prompt systemowy każdego agenta):** zacznij od odczytu stanu;
nie zapisuj bez briefu od Maestro; **nigdy nie twierdź, że zapis wylądował bez weryfikacji**;
raport zawsze w formacie §4.2; `FL_BUSY` → poproś o zamknięcie dialogu, nie retry;
krok ręczny użytkownika → precyzyjna instrukcja (bar, długość, nazwa).

---

## 9. Polityka free-tier (budżet, rotacja, awarie)

| Sytuacja | Reakcja |
|---|---|
| „Free usage limit" / 429 / „limit exceeded" | Maestro przełącza dotkniętego agenta na **następny model z łańcucha** (kolumna backup w §5) i kontynuuje; pełny zrzut limitu → pracuj na **Nemotron Lightning + Iceman** do odnowienia (codziennie). |
| Model zniknął z `/models` | Usuń ID z `.opencode/agents/*.md` (jedna linia `model:`), przypisz backup; przegląd **co 2 tygodnie** (`/models` vs tabela w ANALIZA-modele). |
| Muse Ember niedostępny (region/promo) | UKŁAD → SubQ Savant (4M) lub Hy4 (1M). |
| Wypalenie limitu Savant/Muse (osobne) | Przejściowo UKŁAD na Hy4. |
| Kolejność priorytetu oszczędzania | DeepSeek (rdzeń) → Hy4/MiMo/Muse (robotnicy) → Flint/Lightning (trywialne) → Big Pickle/Iceman/Savant (celowo, bo limit/prywatność). |
| Prywatność nowego utworu | Sekcja kompozycji (MELODIA) na **DeepSeek**, jeśli nie chcesz ryzyka Big Pickle — jednoliniowa zmiana backupu. |

## 10. Ryzyka i mitygacje

| Ryzyko | Mitygacja |
|---|---|
| Równoległe zapisy psują projekt | Single-writer: zapisy tylko u Maestro; specjaliści = odczyt + plan |
| Ślepe zapisy nut (błędny kanał/bar) | KONTROLER PASS/FAIL przed akceptacją etapu; `mode="replace"` tylko z backupem .mid |
| Model halucynuje „zapis wlandał" | Kontrakt: werdykt wizualny, nie deklaracja; trust `verified` z readbacku |
| `FL_BUSY` / zamrożony mostek | Procedura: zamknij dialog → `fl_ping` → Reload script w Script output → ewentualnie restart FL |
| Utrata pracy (crash FL) | Co etap: `fl_take_snapshot`, eksport `.mid`, changelog (50 wpisów), Song Bible jako rejestr |
| Rotacja modeli free | Łańcuchy backupu w §5 + przegląd katalogu co 2 tygodnie |
| Przeciążenie limitu dziennego | Jeden specjalista na etap, raporty zbiorcze, Lightning do trivialów, unikanie wielokrotnego odczytu tego samego stanu |
| Zablokowanie przez użytkownika (dialogi, brak MCP Apply) | KONTROLER wykrywa i raportuje „krok ręczny", Maestro wstrzymuje zapisy |

## 11. Rozbudowa (kiedy dodać 8. agenta)

- **WOKAL** (obróbka wokalu: sibilancje, pitch, double) — gdy zaczniesz produkować wokale;
  model: DeepSeek (drugi egzemplarz) — dopiero wtedy.
- **SOUND DESIGNER** (głębsza biblioteka presetów/patchy) — gdy `fl_suggest_preset`
  przestanie wystarczać.
- **DRUM-NUT** dedykowany do `fl_extract_drums` — tylko jeśli zaczniesz intensywnie
  przerabiać sample; na razie ANALITYK + RYTM pokrywają temat.

Do tego momentu **7 agentów = optymalne**: pełne pokrycie 96 narzędzi MCP, zero nakładania
się odpowiedzialności, mieści się w budżecie darmowego tieru OpenCode.
