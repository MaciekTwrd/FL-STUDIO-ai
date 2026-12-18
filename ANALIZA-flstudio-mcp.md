# Analiza repozytorium: `rosasynthesiz/flstudio-mcp`

> Analiza wykonana 2026-12-18 na podstawie klonu repozytorium (main, stan po v2.0.0),
> README, `docs/`, `skills/`, kodu źródłowego oraz dokumentacji MCP/OpenCode.
> Źródło: https://github.com/rosasynthesiz/flstudio-mcp

---

## 1. Identyfikacja i specyfikacja podstawowa

| Cecha | Wartość |
|---|---|
| Repozytorium | `rosasynthesiz/flstudio-mcp` (207★, licencja **MIT**) |
| Pakiet PyPI | `fl-studio-mcp` (wersja **2.0.0**) |
| Wersje (tagi) | **v1.0.0** (2026-05-26, pierwsze wydanie publiczne, **67 narzędzi**) → **v2.0.0** (2026-11-27, **96 narzędzi**) |
| Stan main | po v2.0.0 + 1 poprawka (fix: aktywne filtry EQ przy intentach) |
| Autor | rosasynthesiz (produkt komercyjny na rosasynthesiz.com, ale kod MIT i darmowy) |
| Język / runtime | Python **3.10–3.13**, build hatchling |
| DAW | **FL Studio 2025+** (testowane na 26.1 Producer Edition) — pokrywa Twoje FL Studio 25 |
| Systemy | Windows 10/11, macOS; Linux (nie testowany) |
| Klient AI | dowolny klient MCP: Claude Code/Desktop, Cursor, Codex, **OpenCode** |
| Transport MCP | **stdio** (`uvx fl-studio-mcp`), udostępnianie mostka przez socket `127.0.0.1:9787` |
| Status | Beta (Development Status 4) |

**Uwaga dotycząca „1.0.0”:** wskazane przez Ciebie wydanie `v1.0.0` to pierwsze publiczne
wydanie (67 narzędzi, maj 2026). Obecna wersja to **2.0.0** (96 narzędzi, listopad 2026) —
analiza dotyczy głównie niej, bo to ją dostaniesz z `uvx fl-studio-mcp`; różnice w §7.

**Zależności (kluczowe):** `fastmcp >=2,<5` (testowane 4.2), `pydantic`, `mido`,
`python-rtmidi`; na Windows dodatkowo `pyautogui` + `pygetwindow`. Opcjonalne extrasy:
`[audio]` (librosa/soundfile/numpy/scipy + ffmpeg na PATH), `[audio-accurate]`
(torch + torchcrepe/CREPE, ~500 MB), `[audio-chords]` (Basic Pitch ONNX, wymaga
`pip install --no-deps basic-pitch==0.4.0`).

**CLI:** `fl-studio-mcp setup | connect | doctor | --list-ports`, plus
`fl-studio-mcp-daemon` (dla klientów bez możliwości odbioru MIDI, np. Claude Desktop z Microsoft Store).

---

## 2. Jak to działa — architektura krok po kroku

```
Klient AI (OpenCode / Claude / Cursor)
        │  stdio (MCP)
        ▼
fl-studio-mcp  (serwer Python, FastMCP — nasz kod, 96 narzędzi)
        │  mido + python-rtmidi, komunikaty SysEx
        ▼
Wirtualne porty MIDI:  "FLStudioMCP RX" / "FLStudioMCP TX"  (Windows: loopMIDI)
        │  routing po numerze Port (dokładnie ten sam RX i TX, np. 42)
        ▼
Silnik MIDI FL Studio
        ▼
device_FLStudioMCP.py  — skrypt kontrolera w sandboksie Pythona FL
        OnMidiMsg()  → odbiera żądania
        device.midiOutSysex() → odpowiedzi
        API FL: transport / mixer / kanały / patterny / pluginy
```

### 2.1 Dlaczego MIDI, a nie pliki lub HTTP

FL uruchamia skrypty kontrolera w **zablokowanym sandboksie** — bez dostępu do systemu
plików, sieci i subprocessów. Udokumentowane błędy z FL 24+ (skrypt v40, Python 3.12.1):

```
open(path, "w")      → SystemError: <class '_io.FileIO'> returned NULL ...
os.open(..., O_CREAT) → TypeError: bad argument type for built-in operation
os.makedirs(...)      → SystemError: mkdir returned NULL ...
```

Moduły `_io` i `json` istnieją, ale **części zapisujące nie są udostępnione**.
Skrypt `.pyscript` Piano Roll działa w innym (luźniejszym) sandboksie z I/O, ale wykonuje
się tylko po ręcznym wyzwoleniu przez użytkownika — nie da się go uruchamiać w tle.
Jedynym „always-on" hookiem jest skrypt kontrolera, a jedynym kanałem, który FL przepuszcza,
jest **MIDI**. SysEx mieści dowolne payloady → służy jako transport dla komend JSON.

### 2.2 Format wire (protokół)

Pomiędzy `F0` a `F7` (ramka SysEx):

```
[0]      0x7D                    Manufacturer ID (prywatny zakres MIDI)
[1..3]   "MCP" (0x4D 0x43 0x50)  magic — ignorujemy obcy SysEx
[4]      direction               0x01 żądanie | 0x02 odpowiedź | 0x03 heartbeat
[5..12]  8 znaków ASCII [a-z0-9] request-id (korelacja żądanie→odpowiedź)
[13..]   base64(UTF-8 JSON)      payload
```

base64, bo znaki ∈ `[A-Za-z0-9+/=]` < 128 → mieszczą się w bajtach danych SysEx bez
dalszego kodowania (33% narzutu przy payloadach rzędu bajtów–kilkuset bajtów jest obojętne).

- **Korelacja odpowiedzi:** serwer jest wielowątkowy (`mido` callback w wątku tła);
  wątek główny blokuje się na `threading.Event` kluczowanym request-id. Spóźnione
  odpowiedzi po timeoucie są porzucane.
- **Heartbeat:** FL wysyła SysEx co **500 ms** z `OnIdle`; `is_alive()` = `teraz − ostatni ≤ 3.0 s`.
  Dzięki temu `fl_ping` odróżnia: FL nie działa / FL się zawiesił / zdrowy (podaje wiek heartbeatu).
- **Routing portów w FL:** skrypt kontrolera wysyła na urządzenie **wyjściowe o tym samym numerze Port**
  co jego urządzenie wejściowe. Dlatego RX i TX muszą mieć **ten sam numer Port** (dok. 42).

### 2.3 Mostek MIDI w praktyce (platformy)

- **macOS/Linux:** serwer **sam tworzy** dwa wirtualne porty o wspólnej nazwie `FLStudioMCP`;
  skrypt kontrolera deklaruje ją w `supportedDevices`, więc FL sam je podpina, sparowuje
  i włącza — **zero klikania** w MIDI Settings. Można wyłączyć: `FLSTUDIO_MCP_VIRTUAL_PORTS=0`.
- **Windows:** Windows nie pozwala programom tworzyć portów MIDI → potrzebny **loopMIDI**
  z dwoma portami nazwanymi dokładnie `FLStudioMCP RX` i `FLStudioMCP TX` + jeden krok
  w Options → MIDI Settings (Controller type `FLStudioMCP`, ten sam numer Port dla RX i TX).

### 2.4 Współdzielenie mostka (kilka klientów, jedno FL)

- **Bez demona (domyślnie):** pierwszy uruchomiony serwer MCP jest **właścicielem portów MIDI**
  i serwuje protokół liniowy na `127.0.0.1:9787`; kolejne serwery **dołączają się** do niego,
  a gdy właściciel wyjdzie — następny przejmuje rolę. Dlatego kilka sesji/klientów może
  pracować na jednym FL naraz.
- **Daemon** (`FLSTUDIO_MCP_TRANSPORT=daemon`) — tylko dla klientów bez własnego odbioru MIDI
  (Microsoft Store Claude Desktop). Stare `FLSTUDIO_MCP_TRANSPORT=tcp` też działa.
- **Project token:** kontroler raportuje token (sesja kontrolera + licznik zmieniający się
  przy każdym wczytaniu projektu). Zapisy i undo niosą token; **kontroler odrzuca polecenie
  ze starym tokenem** — stary wpis undo nigdy nie „wyląduje" w innym projekcie.

### 2.5 Mostek nut (Piano Roll) — pisanie nut

API FL **nie ma** wywołania uruchamiającego `.pyscript`. Rozwiązanie:

1. Serwer **generuje i nadpisuje** plik `MCP_Apply.pyscript` w `Settings/Piano roll scripts/`.
2. Użytkownik raz na sesję FL wybiera w Piano Roll: **Tools → Scripting → MCP → MCP Apply**
   („uzbrojenie" — skierowanie skrótu „uruchom ostatni skrypt" na ten plik).
3. Przy każdym zapisie serwer: fokus na FL (osascript/AppleScript na macOS, Win32 na Windows)
   → skrót **Cmd+Opt+Y** (macOS) / **Ctrl+Alt+Y** (Windows) → FL ponownie czyta plik.
4. Skalowanie czasu w generowanym skrypcie: `bar = score.PPQ * 4` (FL 26.1: PPQ=96 → 384 ticków/bar).
   **Nie „naprawiać"** — inaczej cała fraza ląduje w pierwszym barze.

**Zapis nut jest ślepy** (brak odczytu nut z API) → weryfikacja: `grep '^NOTES' MCP_Apply.pyscript`
(jaźda tego, co zostanie zapisane) + `fl_screenshot` z linijką barów.

### 2.6 Warstwa bezpieczeństwa (każde narzędzie zapisowe)

```
safe_write:  snapshot zakresu → zapis → readback (swieży tick, retry co 0.4 s)
             → ewentualny rollback → odpowiedź {before, after, verified, attempts, hint}
```

- **Changelog:** `~/.flstudio-mcp/changelog.jsonl`, rotujący deque **50 ostatnich zapisów**,
  powiązany z projektem; `fl_rollback_last_change` cofa ostatni zapis; wpis z innego
  projektu jest **odrzymywany**, nigdy nie stosowany.
- **Dry-run:** `fl_set_dry_run` — podgląd „co by się zmieniło" bez zmiany projektu.
- **Verified writes:** każdy zapis parametru jest ponownie odczytywany; `verified: false`
  + `hint` + faktyczna wartość zamiast fałszywego echa.
- **Zapisy wsadowe:** `fl_plugin_set_params` = wiele gałek jednego pluginu → **jeden krok undo**.
- `fl_undo` — jeden krok undo FL **poza** warstwą rollback (może anulować rollback — ostrzeżenie).
- Zmiany destruktywne (`fl_undo`, preset next/prev) są oznaczone, więc klient MCP pyta o zgodę.

---

## 3. Możliwości — 96 narzędzi + 6 resource'ów

| Grupa | Przykładowe narzędzia | Co robi |
|---|---|---|
| **Transport** | `fl_ping`, `fl_get/set_tempo`, `fl_play/stop/toggle_play`, `fl_record`, `fl_get_play_state`, `fl_get/set_song_position` | status, BPM (10–999), playhead |
| **Stan projektu/miksera/kanałów** | `fl_get_project_state`, `fl_get_mixer_state`, `fl_get_channel_state`, `fl_set_mixer_volume/pan/mute/solo/name`, `fl_set_channel_*`, `fl_take_snapshot` | odczyt wszystkich ścieżek; zapisy liniowe lub w dB |
| **Mix Doctor & gain staging** | `fl_diagnose_mix` (read-only), `fl_apply_mix_fix`, `fl_mix_watch_start/status/stop`, `fl_gain_stage`, `fl_reference_match` | diagnoza całego miksu (clipping, headroom, brak HPF, nakładające się EQ, niepogrupowane ścieżki) z dowodami i propozycją fixu; **peak watch** przez cały utwór; porównanie do referencji |
| **Intencje przetwarzania** | `fl_apply_eq_intent`, `fl_apply_compression_intent`, `fl_apply_reverb_intent`, `fl_apply_delay_intent`, `fl_get_track_level` | muzyczne ruchy (jaśniej/ciemniej/rozmielony…) mapped na realne parametry; kompresja względem zmierzonego poziomu; poziom mierzony z metra |
| **Parametry pluginów** | `fl_plugin_list/get_params/set_param/set_params/overview/find_params/calibrate_param/set_param_value/intent`, `fl_load_plugin` | live resolved param list; **kalibracja jednostki** (dB/Hz/ms/%) przez sweep; `slot=-1` = instrumenty Channel Rack |
| **Presety & łańcuchy** | `fl_list_presets`, `fl_suggest_preset`, `fl_list_chains`, `fl_list_installed_plugins`, `fl_setup_chain`, `fl_plugin_preset` | **z Twojej realnej biblioteki** (baza pluginów FL + foldery presetów na dysku) |
| **Routing** | `fl_get_routing`, `fl_get_routing_all`, `fl_get_channel_routing`, `fl_set_route`, `fl_group_tracks`, `fl_detect_cleanup_candidates` | sends mixer→mixer, grupy do busa, kandydaci do sprzątania (read-only) |
| **Bulk / kolor** | `fl_solo_tracks`, `fl_mute_tracks`, `fl_clear_mute_solo`, `fl_set_track_color`, `fl_set_channel_color`, `fl_get_*_color` | solo/mute/kolor całej grupy (drums, vocals…) jednym wywołaniem |
| **Kompozycja** | `fl_write_piano_roll_notes`, `fl_quantize_pattern`, `fl_write_raga_melody`, `fl_write_raga_chords`, `fl_get/set_step_grid`, `fl_arrange_new_pattern`, `fl_arrange_select_channel`, `fl_arrange_clone_pattern`, `fl_arrange_add_marker`, `fl_export_midi` | nuty, kwantyzacja, **dowolna skala/mode/raga/maqam**, siatka kroków (`x...x...x...x...`), wielościeżkowy eksport .mid |
| **Playlista** | `fl_playlist_tracks/mute/solo/rename/set_track_color`, `fl_arrangement_markers`, `fl_arrangement_selection` | ścieżki playlisty (stronicowane), markery, zaznaczenie czasowe |
| **Patterny** | `fl_pattern_list/select/rename/get_length` | listowanie (paginowane), select/rename = 1 krok rollback, długość w beats/bars/ticks |
| **Undo & introspekcja** | `fl_rollback_last_change`, `fl_undo`, `fl_api_probe`, `fl_take_snapshot`, `fl_set_dry_run` | pełna kontrola cofania; sondowanie modułów API FL (read-only) |
| **Debug wizualny** | `fl_screenshot` | PNG **tylka okna FL** (nie całego ekranu; `whole_screen`/`region` = jawne opt-in), domyślnie `~/.flstudio-mcp/shots/`, auto-cleanup po 7 dniach |
| **Analiza audio** | `fl_analyze_audio` (tempo+tonacja), `fl_extract_melody` (CREPE/pyin), `fl_extract_chords` (Basic Pitch), `fl_extract_drums` (→ kick/snare/clap/hi-hat do step sequencera lub .mid) | wymaga extrasów `[audio]`/`[audio-accurate]`/`[audio-chords]` |
| **Setup** | `fl_capabilities` | raport: co ta instalacja automatyzuje, co wymaga kroku ręcznego |

**6 resource'ów MCP (odczytywane bezpośrednio):** `fl://status`, `fl://project`,
`fl://mixer`, `fl://transport`, `fl://channels`, `fl://patterns`.

---

## 4. Ograniczenia (twarde — własność API FL, zmierzone na FL 26.1.7)

| Nie da się | Konsekwencja dla workflow |
|---|---|
| **Wczytać nowy VST/AU/FLEX** | narzędzia pluginów tylko **konfigurują** istniejące instancje; `fl_load_plugin` zwraca wyjaśnienie + co zrobić ręcznie; `fl_suggest_preset`/`fl_setup_chain` **podpowiadają**, Ty ładujesz |
| **Wczytać preset programowo** | `fl_plugin_preset`: `info` (odczyt), `next`/`prev` (bez rollback!) |
| **Odczytać nuty** | każdy zapis nut jest ślepy → weryfikacja skryptem/screenshotem; `mode="replace"` bez potwierdzenia kanału = kasacja nut |
| **Tworzyć/przemieszczać/ zmieniać klipy playlisty** | agent podaje **dokładny bar i długość**, użytkownik przeciąga |
| **Usuwać patterny** | testowe patterny zostają na zawsze → nazywaj `TEST_..._IGNORE` i czyść nuty |
| **Renderować / wczytywać audio** | bounce ręczny (File → Export); potem agent może przeanalizować plik |
| **Zmieniać routing kanał→ścieżka mixera** | `fl_set_route` = tylko mixer→mixer; złe podłączenie kanału poprawia użytkownik w Channel Rack |
| **Zapisywać krzywe automatyki** | **żadnej** automatyki przez API |
| **Odczytać audio wyjściowe FL** | tylko metryki (`fl_get_track_level`, peak watch) |

**Zapisy, których FL odmawia:** jakiekolwiek pisanie przy otwartym oknie dialogowym
(liczy się welcome screen) → kod `FL_BUSY` — poproś o zamknięcie, **nie retry w pętli**;
też nieudane ścieżki hotkey gdy FL jest w tle.

**Parametry z krokami:** stepped parameters (typ filtra, kolejność, selektory) przeskakują
na swoją siatkę → `verified: false` z faktyczną wartością; część parametrów (szerokości
pasków w Fruity Parametric EQ 2) **ignoruje zapisy entirely**.

**Mikrotonalność:** interwały < półtonu (maqam arabski) zaokrąglane do półtonu; gamaka/Carnatic
dostaje „szkielet skali" — to limit 12-tonowego MIDI, nie narzędzi.

**Zasady „uczciwości" z repo (warto wpiąć do promptów agentów):**
- nigdy nie twierdzić, że zapis nut wylądował bez weryfikacji wizualnej;
- ufać `verified`, nie echu żądania; screenshot dla nut, świeży readback dla miksera;
- jawnie mówić, które akcje były destruktywne; `.mid` eksport jako backup żywych take'ów.

---

## 5. Prompty — jak używać (gotowe wzorce)

### 5.1 Rytm pracy narzucony przez oficjalny skill (`skills/flstudio-production`)

1. **Zawsze zaczynaj od `fl_ping`** — jeśli `status != READY`, podaj użytkownikowi krok
   `next` z odpowiedzi i **stop** (nie retry w ciemno).
2. **Czytaj stan przed pisaniem:** `fl_get_project_state` → `fl_get_channel_state` →
   `fl_get_mixer_state` → `fl_get_channel_routing`.
3. **Ustal mapę sekcji i długość frazy** (markery), odczytaj siatkę bębnową.
4. **Kolejność pisania:** bębny (step sequencer, NIE piano roll) → bas → akordy → motyw,
   **po jednym kanale**, z weryfikacją po pierwszym zapisie do nowego kanału.
5. **Odtwórz i sprawdź poziomy; proponuj jedną zmianę naraz.** Cofanie przez
   `fl_rollback_last_change`. Jasno mów, co jest Twoje do przeciągnięcia (klipy, bounce).

### 5.2 Tabela: intencja → narzędzia (z oficjalnego skilla)

| Chcę | Narzędzia |
|---|---|
| tempo, play, stop | `fl_set_tempo`, `fl_play`, `fl_stop`, `fl_toggle_play` |
| gdzie jesteśmy w utworze | `fl_get_song_position`, `fl_get_project_state` |
| **wzorce bębnowe** | `fl_set_step_grid`, `fl_get_step_grid` — **nie Piano Roll** |
| poziomy miksera | `fl_set_mixer_volume`, `fl_set_mixer_pan` |
| melodia w skali | `fl_write_raga_melody` (mostek Piano Roll) |
| akordy/progresja | `fl_write_raga_chords`, `fl_write_piano_roll_notes` |
| kwantyzacja nagrania | `fl_quantize_pattern` (wymaga uzbrojenego mostka) |
| gałki pluginu (odczyt) | `fl_plugin_list`, `fl_plugin_get_params` (wartości 0..1 + display) |
| jedna gałka | `fl_plugin_set_param` → ufaj `verified`/`attempts`/`hint` |
| kilka gałek jednego pluginu | `fl_plugin_set_params` (seria, **1 krok undo**) |
| preset info / przejście | `fl_plugin_preset` (next/prev **bez rollback**) |
| widzieć FL na ekranie | `fl_screenshot` → potem Read na PNG |
| sekcje | `fl_arrange_add_marker`, `fl_arrangement_markers`, `fl_playlist_*` |

### 5.3 Gotowe prompty (kopiuj-wklej) — po polsku, z odpowiednikami z README

**Diagnoza i mix**
- „Zeskanuj mój mix i powiedz, co jest nie tak." *(Scan my mix and tell me what's wrong.)*
- „Uruchom peak watch na najgłośniejszej sekcji, potem zdiagnozuj miksa na szczytach całego utworu."
- „Zaproponuj gain staging dla wszystkich ścieżek z headroomem -6 dB na masterze i zastosuj po mojej akceptacji."
- „Porównaj mój miks z referencją `ref.mp3` pod kątem barwy tonalnej i poziomu."
- „Zastosuj EQ intent: więcej powietrza wokalowi, uciąć bas pod 80 Hz — jednym krokiem, z rollback."

**Pluginy i brzmienie**
- „Ustaw wokal główny łańcuch z moich pluginów: HPF 80 Hz, kompresja 3:1, delikatny de-esser — zapisz wszystkie gałki jednym undo."
- „Zaproponuj vintage preset basu z mojej biblioteki Serum." *(Suggest a vintage bass preset from my Serum library.)*
- „Co ten FabFilter Pro-Q 3 ma teraz na wejściu? Policz pasma i pokaż wartości."

**Kompozycja**
- „Napisz 8-barową melodię w D Doryckiej na wybranym kanale." *(Compose an 8-bar melody in D Dorian and write it to the selected channel.)*
- „Stwórz pattern perkusyjny: kick na 1 i 3, clap na 2 i 4, hi-hat 1/8 z lekkim swingiem, 4 bary."
- „Zrób progresję akordów i–VI–III–VII w C minor, akordy na całe bary."
- „Skopiuj pattern 3 jako wariant sekcji Hook i nadaj nazwę `Hook_v2`."
- „Wyeksportuj tę aranżację do pliku MIDI." *(Export this arrangement to a MIDI file.)*

**Analiza plików audio**
- „Jaki jest tempo i tonacja tego pliku?" *(What tempo and key is this track?)*
- „Wyekstrahuj melodię z tego WAV-a do Piano Rollu."
- „Zamień ten loop bębnowy na nuty: kick/snare/hi-hat do step sequencera moich kanałów."

**Układ i aranżacja**
- „Ustal sekcje: Intro 16 / Groove 16 / Hook 32 / Main 32 barów, dodaj markery, potem powiedz mi jaki pattern wkleić w każdy blok i jakiej długości klip przeciągnąć."

### 5.4 Zasady pisania dobrego prompta do tego mostka

- **Bądź konkretny muzycznie:** skala/tonacja, BPM, liczba barów, nazwa kanału/szczegół
  („na kanale 3", „pattern `Drums_A`"), nie „zrób to lepiej".
- **Jedna zmiana na raz** i prośba o pokazanie „przed/po" (snapshot) przed ryzykownymi zapisami.
- **Nie proś o niemożliwe** (wczytanie pluginu, render, klipy, automatykę) — proś o **plan**
  („powiedz co mam wczytać i gdzie kliknąć"), a o rzeczy możliwe → narzędzia.
- **Weryfikuj:** przy nutach wymagaj screenshotu z linijką barów; przy mixerze świeżego readbacku.
- **FL_BUSY =** zamknij okno dialogowe, nie ponawiaj.
- Przed większą sesją: `fl_set_dry_run(true)` na próbę, na końcu `fl_capabilities` dla raportu.

---

## 6. Instalacja i konfiguracja (skrót)

**macOS (jedna komenda, bez MIDI):**
```bash
uvx fl-studio-mcp setup      # kopiuje skrypt kontrolera, czeka na FL → "Status: READY"
uvx fl-studio-mcp connect    # drukuje wpis MCP do wklejenia (Claude/Cursor/Codex/OpenCode)
```
Potem w FL: otwórz projekt; raz na sesję: Piano Roll → Tools → Scripting → MCP → MCP Apply;
na macOS nadać uprawnienie Accessibility aplikacji uruchamiającej serwer.

**Windows:**
```bat
:: 1. loopMIDI: dwa porty dokładnie "FLStudioMCP RX" i "FLStudioMCP TX" (nie "loopMIDI Port"!)
git clone https://github.com/rosasynthesiz/flstudio-mcp.git
cd flstudio-mcp
scripts\install_windows.bat
:: 2. Options > MIDI Settings: RX → Controller type FLStudioMCP + Port; TX → ten sam numer Port
:: 3. .venv\Scripts\fl-studio-mcp.exe doctor  → "Status: READY"
:: 4. ... connect → wklej wpis MCP
```

**Diagnostyka:** `fl-studio-mcp doctor` — po statusie podaje **jeden** następny krok
(kody m.in. `READY`, `BRIDGE_STOPPED`, niezgodność wersji serwer↔kontroler).
Logowanie mostka: `FLSTUDIO_MCP_LOG=DEBUG`. Po update: powtórz `setup` + restart FL.

---

## 7. v1.0.0 → v2.0.0 (co się zmieniło)

| | v1.0.0 (2026-05-26) | v2.0.0 (2026-11-27) |
|---|---|---|
| Narzędzia | **67** (14 kategorii) | **96** (+ playlista, patterny, głębsze pluginy, screenshot, undo, capabilities, api_probe) |
| Setup | instrukcja krok po kroku (IAC/loopMIDI ręcznie) | `setup`/`doctor`/`connect`; macOS bez MIDI; wirtualne porty auto |
| Daemon | wymagany dla wielu klientów | pierwszy serwer = właściciel MIDI + socket 9787; daemon opcjonalny |
| Undo | rollback projektowy | + **project token** (undo z innego projektu odrzucone), `fl_set_tempo` undoable |
| Zapisy pluginów | bywały ignorowane przez FL | explicit **pickup mode** → „landing przy pierwszym wysłaniu" |
| Widoczność | brak | `fl_screenshot` (okno FL), `fl_undo`, presety, kolory (odczyt), `fl_api_probe` |
| Ekosystem | README | Claude Code plugin marketplace, `server.json` (MCP registry), CI, audio→MIDI (drums/chords) |

**Upgrade z 1.x:** ponów `fl-studio-mcp setup` + restart FL; istniejące porty RX/TX i MIDI
Settings zachowują działanie.

---

## 8. Wnioski dla budowy rodziny agentów (mostek wyznacza architekturę)

1. **Jeden fizyczny mostek, szeregowa komunikacja** — SysEx idzie po jednym porcie; zapisy
   równoległe = ryzyko interferencji i `FL_BUSY`. → topologia **hub-and-spoke**: jeden
   agent-właściciel sesji MCP, pozostali jako pod-agenci zwracający **plany**.
2. **Zapisy ślepe** → osobny agent **weryfikacji wizualnej** (`fl_screenshot` + odczyt PNG)
   wbudowany w pętlę „zapis → zweryfikuj → raportuj".
3. **Kroki ręczne użytkownika** (wczytanie pluginu/presetu, przeciągnięcie klipów, render,
   uzbrojenie `MCP Apply`, zamknięcie dialogów) → agenci muszą **wiedzieć, kiedy przekazać
   sterowanie człowiekowi** i wydawać precyzyjne instrukcje (bar, długość, nazwa).
4. **Undo jako tarcza:** każda partia zapisów = snapshot + `fl_rollback_last_change` na końcu
   etapu; surowe `fl_undo` tylko z ostrzeżeniem.
5. **Jedna zmiana naraz + raport before/after** — kontrakt wyjściowy agenta (patrz
   `RODZINA-AGENTOW.md`).
6. **Odczyty są tanie, zapisy drogie (uwaga użytkownika)** — agenci specjalistyczni mogą
   czytać stan równolegle (kolejka na socket), ale **pisanie tylko przez Maestro**.

---
*Analiza: repo sklonowane i czytane lokalnie (README 29,8 kB, docs/architecture.md,
skills/flstudio-production/*, src/fl_studio_mcp/*, CHANGELOG, pyproject.toml).*
