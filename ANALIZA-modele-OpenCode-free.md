# Analiza darmowych modeli OpenCode (lista z załącznika)

> Stan: 2026-12-18. Źródła: oficjalna dokumentacja OpenCode (Console models, Go, Privacy),
> endpoint `https://opencode.ai/inference/v1/models` (specyfikacje techniczne), karty producentów
> (DeepSeek, NVIDIA, Subquadratic, Meta), porównywarki (Vals AI, OpenCode Compare), dev.to Model Watch.
> **Zakres:** dokładnie 10 modeli z załącznika. **Wykluczone zgodnie z poleceniem:** modele Google
> (Gemini) i Arena — na liście ich nie ma; modele płatne (GPT, Claude, Grok, Qwen, Kimi…) też nie
> wchodzą w grę, bo to nie jest darmowy tier.

---

## 1. Jak działa darmowy tier OpenCode — reguły gry

| Reguła | Szczegóły |
|---|---|
| **Tylko wewnątrz OpenCode** | Darmowe modele chat działają wyłącznie w kliencie OpenCode. Z innego klienta (nawet z poprawnym kluczem Console) → **HTTP 403**. |
| **Wymagana wersja** | OpenCode **1.18.0+** (zalecane v2); w v1 darmowych modeli już nie ma. |
| **Limit dzienny na konto** | Serwerowy, wspólny dla darmowych modeli, **nieopisany liczbowo** w dokumentacji. Zmiana modelu nie resetuje limitu. (Osobny limit mają: Muse Ember 1.1 Free i SubQ Savant 1.4 Free.) |
| **Rotacja — „for a limited time"** | Lista zmienia się co tygodnie/dwa (z historii: zniknęły m.in. GLM-5.3-Flash Free, MiniMax M3.1, Beam, LongCat; weszły Hy4, SubQ, Muse Ember…). **Nie buduj procedur na modelu bez planu B.** |
| **Wyłączenie listy** | `OPENCODE_DISABLE_FREE_MODELS=1` — usuwa je z katalogu (dla Ciebie niepotrzebne). |
| **Cena** | 0 $ za input/output/cache dla wszystkich 10 (potwierdzone w tabeli Pricing Console). |
| **Prywatność — trzy klasy** | **ZDR/bez treningu:** DeepSeek V4.1 Flash, Hy4 flash, MiMo-V2.6-Flash (domyślnie). **Bez treningu, z retencją:** Muse Ember 1.1 (30 dni), SubQ Savant 1.4 (retencja + wgląd przy nadużyciach). **Trening na danych:** Big Pickle, Iceman (retencja + poprawa modelu), Flint 1.1 (30 dni + poprawa). **Trial NVIDIA:** oba Nemotrony — logowane, „nie wysyłać danych poufnych". |
| **Co wolno wysyłać** | Projekt muzyczny nie jest danymi poufnymi, ale **niewydane, oryginalne motywy/aranżacje to Twoja własność intelektualna** — modele „trainujące na danych" (Big Pickle, Iceman, Flint) odstaw do zadań niewrażliwych albo trzymaj jako awaryjne. |

---

## 2. Tabela zbiorcza (10 modeli z załącznika)

| # | Model (ID) | Producent / tożsamość | Kontekst / wyjście | Modalności wejścia | Reasoning | Tools | Prywatność | Rola w rodzinie agentów |
|---|---|---|---|---|---|---|---|---|
| 1 | **Big Pickle** (`big-pickle`) | **stealth** (anonimowy, nieznany) | 200K / 32K (in 160K) | tekst | ✔ | ✔ (+ structured output) | ⚠️ dane → poprawa modelu | **MELODIA** (wirtuoz) |
| 2 | **DeepSeek V4.1 Flash 1214 Free** (`deepseek-v4.1-flash-free`) | **DeepSeek** (`deepseek-v4.1-flash-1214`, update 2026-12-14) | 200K / 32K | tekst + obraz | ✔ (effort low/high/max) | ✔ (auto/none/required/tool) | ✅ ZDR, bez treningu | **MAESTRO** (orkiestrator) |
| 3 | **Flint 1.1 Free** (`flint-v1.1-free`) | **Recursive** (open weights, MoE ~40B/2.5B active) | 262K / — | tekst | ✔ | ✔ (multi-turn tool use) | ⚠️ 30 dni + poprawa modelu | **RYTM** (perkusja) |
| 4 | **Hy4 flash Free** (`hy4-flash-free`) | **Tencent** (Hunyuan 4 Flash) | **1M** / — | tekst + obraz | ✔ | ✔ | ✅ ZDR, bez treningu | **INŻYNIER** (miks) |
| 5 | **Iceman Free** (`iceman-free`) | **stealth** (anonimowy) | 262K / — | tekst | ✔ | ✔ | ⚠️ retencja + poprawa modelu | **rezerwa ogólna** |
| 6 | **MiMo-V2.6-Flash Free** (`mimo-v2.6-flash-free`) | **Xiaomi** (`xiaomi/mimo-v2.6-flash`, open weights, 2026-09-22) | 200K / 32K | tekst + obraz + **audio** + **wideo** | ✔ | ✔ (strict) | ✅ domyślnie ZDR, bez treningu | **ANALITYK** (audio) |
| 7 | **Muse Ember 1.1 Free** (`muse-ember-1.1-free`) | **Meta** („lightweight execution model", agentic) | **1M** / ~270K | tekst + obraz + wideo + plik | ✔ | ✔ | ✅ bez treningu, **retencja 30 dni**; limit dzienny; ograniczenia regionu (polityka Meta) | **UKŁAD** (aranzacja) |
| 8 | **Nemotron 3.5 Lightning Free** (`nemotron-3.5-lightning-free`) | **NVIDIA** (open, 30B-A3B, MoE Mamba-Transformer) | 262K / — | tekst | ✔ | ✔ | ⚠️ trial NVIDIA (logowany) | **rezerwa / szybkie odczyty** |
| 9 | **Nemotron 3.5 Super VL Free** (`nemotron-3.5-super-vl-free`) | **NVIDIA** (open, 120B-A12B, **vision-language**) | do 1M (upstream) / — | tekst + **obraz** | ✔ | ✔ | ⚠️ trial NVIDIA (logowany) | **KONTROLER** (weryfikacja wizualna) |
| 10 | **SubQ Savant 1.4 Free** (`subq-savant-1.4-free`) | **Subquadratic** (closed weights, SSA sparse attention) | **4 194 304** (≈4M, in+out razem) / — | tekst + obraz + PDF | ✔ (**zawsze włączony**, 3 poziomy) | ✔ (ale na własnym API: narzędzi + JSON naraz się nie da) | ✅ bez treningu, retencja + wgląd; **limit dzienny** | **rezerwa / bardzo długie konteksty** |

---

## 3. Karty modeli (szczegóły)

### 3.1 DeepSeek V4.1 Flash 1214 Free — *najlepszy agent z darmowych*
- **Update z 14.12.2026** („1214"), canonical `deepseek/deepseek-v4.1-flash-1214`; opis producenta:
  *„improved long-horizon agentic tasks, computer use, and project building"*.
- Open weights (upstream: MoE 552B/763B, kontekst do 1M — **endpoint OpenCode Free capuje na 200K**).
- Benchmarki (karta DeepSeek / Vals AI): DeepSWE v1.1 **74.2**, Terminal-Bench 2.1 **90.6**,
  #1 open-weight na Vals Index (57.9%); wersja płatna 1214: 60% off → $0.12/$0.48 za 1M.
- **Capabilities (z endpointu):** tools z pełnym wyborem trybu (`auto/none/required/tool`),
  reasoning z effort `low/high/max`, structured output, temperature/top_p/top_k, obraz.
- **Prywatność: zero retention, brak treningu** — jedyny „pewny" model agenticzny na liście.
- **Werdykt:** najlepszy kandydat na **rdzeń dowodzenia** (orchestrator) — tool calling to jego
  naturalny żywioł, a brak retencji pozwala trzymać w kontekście całe briefy produkcyjne.

### 3.2 Muse Ember 1.1 Free — *długie aranżacje od Meta*
- Meta, następca Muse Ember 1.0 (płatny: $0.10/$0.50); promowany jako *„lightweight model built
  for agentic coding tasks"*; **1M kontekstu**, wyjście ~270K, tekst/obraz/wideo/plik.
- **Bez treningu na danych, retencja 30 dni**; **osobny limit dzienny**; dostęp **ograniczony
  regionem** (polityka geograficzna Meta — w niektórych krajach niedostępny; w PL dostępny, wg
  Twojej listy model jest).
- **Werdykt:** idealny na **UKŁAD** — plan całego utworu (sekcje, patterny, markery, motywy)
  mieści się w 1M z zapasem; tryb „execution" pasuje do sekwencji narzędzi aranżacyjnych.
  Ryzyko: limit dzienny + rotacja (pierwotna promo „free until Dec 15" — traktuj jako zmienną).

### 3.3 Hy4 flash Free — *cichy inżynier z Tencent*
- Tencent (Hunyuan 4 Flash), **1M kontekstu**, tekst + obraz, **zero retention / brak treningu**.
- Brak publicznych benchmarków dla wariantu flash — pozycjonowany jako szybki, multimodalny
  model długiego kontekstu; w rodzinie OpenCode warianty „flash" = niskie opóźnienie.
- **Werdykt:** **INŻYNIER miksu**: długie historie sesji (odczyty stanu, decyzje EQ/kompresji),
  wizja (metryki na screenshotach), a ZDR chroni notatki produkcyjne. Backup dla Maestro.

### 3.4 MiMo-V2.6-Flash Free — *jedyny ze słuchem*
- Xiaomi, `xiaomi/mimo-v2.6-flash`, open weights, release 2026-09-22; opis: *„multimodal coding
  agents and long-context automation"*.
- **Unikalna modalność: AUDIO (mp3/wav/flac/m4a/ogg) + wideo** — jedyny model na liście, który
  „posłucha" pliku; do tego obraz, 200K/32K, tools **strict**, reasoning, pełne parametry próbkowania.
- Domyślna prywatność OpenCode: **ZDR, brak treningu** (bez wyjątku w tabeli).
- Sibling (Pro, 1T/42B) ma mocne wyniki agenticzne (DeepSWE 71.9) — Flash jest lżejszy, ale
  wciąż nastawiony na narzędzia.
- **Werdykt:** **ANALITYK** — `fl_analyze_audio`, `fl_extract_melody/chords/drums`, słuchanie
  referencji i renderów; fallback wizyjny dla KONTROLERA.

### 3.5 Nemotron 3.5 Super VL Free — *oczy kontrolera*
- NVIDIA, open, **120B-A12B** multimodal MoE (Mamba-Transformer hybrid), **VL = vision-language**.
- Z rekomendacji DeepInfra: *„low-cost multimodal option… for reading build logs or triaging
  issues with screenshots — use it for the simple steps"*; LiveBench 2.0: coding 54.1,
  long-horizon agentic 12.0 (słaby!) — czyli **nie dowodzić, tylko patrzeć i raportować**.
- Kontekst upstream do 1M (po continued pretraining); endpoint free bywa capowany.
- **Prywatność: trial NVIDIA** — logowany, bez danych osobowych/poufnych.
- **Werdykt:** **KONTROLER** — czyta PNG-y `fl_screenshot` (linijka barów, tytuł kanału okna
  Piano Roll, okno pluginu) i wydaje werdykt „wylądowało / nie wylądowało". Zadanie strukturalne,
  krótkie konteksty — jego słaba strona (agentic) nie przeszkadza.

### 3.6 Nemotron 3.5 Lightning Free — *szybki zwiadowca*
- NVIDIA, open, **30B-A3B**, ta sama hybryda; **MTP speculative decoding** → bardzo szybki
  (akceptacja 4.3–4.7 tokenów na pass); HumanEval 76.9, MBPP 77.0; SWE-bench Verified do 61.8
  pod harnessami agenticznymi (paper), ale w praktycznych testach zewnętrznych długi horyzont
  agenticzny słaby (Terminal-Bench 2.1 ~11%).
- Tekst-only, 262K; **trial NVIDIA** (jak Super VL).
- **Werdykt:** **rezerwa do szybkich, prostych zadań** — odczyty stanu, `fl_ping`, formatowanie
  raportów, drobne decyzje siatki bębnowej, gdy Flint kuleje. Nie do złożonego planowania.

### 3.7 Flint 1.1 Free — *lekkie, agenticzne narzędzie*
- **Recursive** (open weights), MoE **~40B total / ~2.5B active**; 262K, tekst; reasoning ✔,
  tool calling ✔ (multi-turn); zbudowany pod **agentic coding i wielorundowe użycie narzędzi**;
  ocena cost-efficiency 100/100 (OpenCode Compare); kontekst 59/100, multimodal 0/100.
- **Prywatność: dane mogą służyć do poprawy modelu, retencja 30 dni.**
- **Werdykt:** **RYTM** — bębny to praktycznie deterministyczne wyjście tekstowe
  (`x...x...x...x...`), sekwencje narzędzi krótkie i wielorundowe (grid → zrzut → poprawka);
  Flint robi to szybko i tanio. Prywatność OK — siatki perkusyjne to nie IP.

### 3.8 Big Pickle — *anonimowy teoretyk*
- **Stealth** (producent nieznany; OpenCode nie publikuje specyfikacji). Z endpointu: *„Reasoning
  model for deliberate analysis, multi-step problem solving, and tool use"*; **200K/32K** (in 160K),
  tekst; structured output ✔; knowledge 2025-01; release 2025-10-17; open weights: nie.
- **Prywatność: w okresie darmowym dane mogą być użyte do poprawy modelu.**
- **Werdykt:** **MELODIA** — teoria muzyki to typowe „multi-step constraint solving"
  (skala → tryb → prowadzenie głosów → rytm → ograniczenia frazy), a to jest dokładnie opis
  modelu. ⚠️ **Zastrzeżenie:** oryginalne, niewydane melodie = Twoje IP → trzymaj się zasad:
  albo akceptujesz trening na danych, albo awaria przechodzi na DeepSeek (backup).

### 3.9 Iceman Free — *zapasowa lód*
- **Stealth**, reasoning + tool calling, **262K**, tekst-only (wg xKiro: 256K, „anonymous stealth
  reasoning model with tool calling").
- **Prywatność: retencja + poprawa modelu** (jak Big Pickle).
- **Werdykt:** **rezerwa ogólna** — wchodzi, gdy limit wypali którykolwiek z podstawowych modeli;
  do zadań niewrażliwych (odczyty, formatowanie, proste gridy). Nie na pierwszej linii.

### 3.10 SubQ Savant 1.4 Free — *czteromilionowiec*
- **Subquadratic**, closed weights; **kontekst 4 194 304 tokenów** (in+out razem — prompt musi
  zostawić miejsce na odpowiedź); SSA (Subquadratic Sparse Attention) — 575× mniej FLOPs na
  attention @4M; **RULER 92.6% @4M**, AA-LCR 84.5, LongBench V2 68, DeepSWE 66.4; 386 tok/s
  (bardzo szybki output); TTFT: 10.3 s @1M, **45 s @4M** (wolny start na maksymalnym kontekście).
- Reasoning **zawsze włączony** (3 poziomy, tokeny reasoning liczone jako output); na własnym API
  **nie łączy tool calls z structured JSON w jednym żądaniu** (przez OpenCode tool calling działa,
  ale warto znać ograniczenie).
- **Prywatność: bez treningu, ale retencja + wgląd dostawcy**; **osobny limit dzienny** na OpenCode.
- **Werdykt:** **rezerwa kontekstowa** — gdy Song Bible + historia sesji przekroczą 200K–1M
  (pełne raporty mixu, dziesiątki tool-call-i), Savant jednym żądaniem ogarnie całość.
  Minus: wolny TTFT i limit dzienny → nie do interaktywnej pętli „pisz-zerknij".

---

## 4. Ranking pod kątem pracy agenta MCP (tool calling + muzyka)

Kryteria: (1) niezawodność tool calling, (2) structured output, (3) reasoning przy decyzjach,
(4) kontekst, (5) szybkość, (6) prywatność IP, (7) limity/rotacja.

| Miejsce | Model | Uzasadnienie |
|---|---|---|
| 🥇 | **DeepSeek V4.1 Flash 1214** | Najlepsze wyniki agenticzne z darmowych, pełny wybór trybu narzędzi, effort, structured output, ZDR. Jeden model, którego nie trzeba się bać w pętli zapis→readback→rollback. |
| 🥈 | **Muse Ember 1.1** | 1M kontekstu + tryb execution + multimodal; wady: limit dzienny i region. |
| 🥉 | **MiMo-V2.6-Flash** | Jedyne audio, tools strict, ZDR; słabszy od DeepSeek w długich horyzontach, ale niezastąpiony w analizie plików. |
| 4 | **Hy4 flash** | 1M + obraz + ZDR, dobry do „dużo czytania, mało dumania" (stan miksera, intencje). |
| 5 | **Nemotron Super VL** | Perfekcyjny do wąskiego zadania (wizja), fatalny do dowodzenia — trzymać w roli. |
| 6 | **Flint 1.1** | Lekki, szybki, tani w limicie; trening na danych, brak multimodalii. |
| 7 | **SubQ Savant 1.4** | Cztery miliony tokenów to atut zapasowy; powolny start, limit dzienny, retencja. |
| 8 | **Nemotron Lightning** | Szybki, ale słaby w długich horyzontach + trial NVIDIA → tylko proste rzeczy. |
| 9–10 | **Big Pickle / Iceman** | Stealth + trening na danych → używać celowo (creativity vs IP), nie jako rdzeń. |

**Wniosek strukturalny:** darmowy tier daje **jeden mocny rdzeń** (DeepSeek), **dwóch
długokontekstowych** (Muse, Hy4), **jednego multimedialnego** (MiMo), **jednego wizyjnego**
(Super VL), **lekkości** (Flint, Lightning) i **backupy** (Iceman, Savant). Rodzina agentów
powinna rozdać dokładnie te role — patrz `RODZINA-AGENTOW.md`.

---

## 5. Ryzyka wspólne i polityka mitigacji

| Ryzyko | Mitigacja |
|---|---|
| Model znika z katalogu (rotacja) | Każdy agent ma **łańcuch backupowy** (2 modele); kwartalny przegląd listy `/models`; nie kopiuj ID w 10 miejscach — trzymaj w jednej tabeli (config). |
| Wypalony limit dzienny (wspólny dla konta) | Agenci liczą koszt zapytań: **odczyty batchowane**, decyzje zamiast wielu drobnych kroków, Lightning do trivialów; raport limitu = sygnał do backupu. |
| Model „uczy się na Twoich danych" | Mapa prywatności w §1: kompozycja (IP) → modele ZDR (DeepSeek/Hy4/MiMo/Muse); siatki/odczyty → Flint/Iceman. |
| Trial Nemotron (logowanie) | Bez danych osobowych/poufnych — projekt muzyczny OK, ale nie wklejaj tekstów klientowskich/umów. |
| Regiony (Muse Ember) | Backup: SubQ Savant (4M) lub Hy4 (1M). |
| Wolny TTFT (Savant @4M) | Nie w pętli interaktywnej; tylko „duże wczytanie → plan". |
| Ograniczenie narzędzi+JSON (Savant) | Raporty agentów pisz Markdown/tekstem, nie wymuszaj strict JSON na tym modelu. |
| Model kłamie „zapis wylądował" | Kontrakt wyjściowy rodziny: **werdykt weryfikacji** przez KONTROLERA (screenshot) — nie weryfikacja „na słowo" modelu. |
