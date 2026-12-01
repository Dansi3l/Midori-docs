# Moduly

Popis každého súboru: čo robí, s čím spolupracuje a na čo si dať pozor.
Kód je komentovaný po anglicky, táto dokumentácia je po slovensky.

[← späť na README](../README.md)

- [Server – Camellia](#server--camellia)
- [Klient – Victus](#klient--victus)
- [Spoločné moduly](#spoločné-moduly)

---

## Server – Camellia

### `main_camellia.py` – spúšťač a lepidlo

Vytvorí všetky časti, prepojí ich a spustí vlákna a HTTP server.

- **`CamelliaBrainServer`** – drží všetko pokope: `LLM`, `Memory`, `ConversationService`, `AutonomyController`,
  `SchoolWatcher`, `DiscordChat`, `VictusWatchdog`, `UptimeLog`, `interaction_lock`.
  - `notify_dan()` – upozornenia: Discord kanál, a keď nejde, ntfy.
  - `web_text()`, `_discord_text()` – správa z webu / Discordu ide do autonómie ako `user_message`.
  - `memory_notify()`, `_settle_candidate()`, `_mem_command()` – otázky na fakty v `#memory` a `!mem`.
  - `_victus_ready()` – môže Midori práve hovoriť na Victuse? (sieť + klient + Ollama, ak je lokálna)
- **`RemoteTTSProxy`** – posiela vety na Victus (`/speak`) a stav maskota (`/mascot`).
- **`NtfyNotifier`** – záložné push notifikácie cez ntfy.sh.
- **`VictusWatchdog`** – každých 5 s overí ping, Ollamu, llama.cpp a klienta na Victuse, zmeny zapíše do logu.
- **Middleware `only_trusted_clients`** – API iba pre Tailscale a localhost (+ `TRUSTED_NETS`).
- **Endpointy** – pozri [API.md](API.md).
- **`autonomy_loop()`** – každé 2 s jeden krok autonómie pod zámkom.

### `Modul/Brain/Brain_modul.py` – rozhovor s LLM

Trieda `LLM` (singleton) – všetko, čo ide do jazykového modelu.

| Metóda | Čo robí |
|---|---|
| `_reload_provider()` | nastaví poskytovateľa z `config.json` (Ollama / OpenRouter / llama.cpp) |
| `_ensure_provider()` | pred každým volaním: je lokálny model dostupný, má model, nie je Victus busy? inak OpenRouter |
| `_fail_over()` | lokálny model zlyhal → táto správa aj ďalších 5 min ide cez OpenRouter |
| `set_victus_busy()` | Victus hlási hru / záťaž (platí 3 min, obnovuje sa) |
| `get_system_instructions()` | osobnosť Midori + fakty |
| `ask_stream()` | hlavná odpoveď: poskladá prompt (viď [ARCHITEKTURA](ARCHITEKTURA.md#4-ako-sa-skladá-prompt)), streamuje po vetách, rieši `<end>`, opakovanie, timeouty |
| `ask_system()` | autonómne rozhodnutie `TALK` / `SEARCH` / `NONE` |
| `ask_reminder()` | jedna veta, ktorou ohlási pripomienku |
| `decide_search()` | krátke volanie: treba hľadať? vráti dopyt alebo `None` |
| `search()` | → `WebSearch` |
| `review_session_memory()` | navrhne fakty z rozhovoru (prompt `MEMORY_REVIEW_PROMPT`, cez `_review_request` → OpenRouter) |

Konštanty: `LOCAL_FIRST_TOKEN_S = 30`, `LOCAL_BACKOFF_S = 300`, `VICTUS_BUSY_TTL_S = 180`,
`SCHOOL_WORDS` (kedy pridať rozvrh do promptu).

### `Modul/Conversation/Conversation_modul.py` – jedna odpoveď od začiatku do konca

`ConversationService.respond(text, source)` – podľa zdroja (`USER`, `WEB`, `WEB_VOICE`, `DISCORD`, `SYSTEM`,
`REMINDER`, `SCHOOL`):

1. zapíše správu do chat feedu, maskot „premýšľa“,
2. `remember this …` → fakt, `remind me …` → pripomienka,
3. `_run_requested_search()` – výslovné „search …“ alebo automatické rozhodnutie (`QUESTION_HINT` filter + `decide_search`),
4. streamuje odpoveď z `Brain`, vety posiela na Victus (okrem `TEXT_ONLY` kanálov),
5. uloží výmenu (`logs.jsonl`, `finetune_data.jsonl`, pamäť), pri `<end>` ukončí reláciu.

Ďalej: `_respond_autonomous()` (check-in), `_respond_reminder()`, `_respond_school()`,
`review_idle_memory()` (revízia pamäte → `Memory.process_review`), chat feed (`feed_add`, `feed_since`).

### `Modul/Memory/Memory_modul.py` – pamäť

Trieda `Memory`: fakty, rozhovory, stav agenta, pripomienky (`ReminderStore`), kandidáti a spomienky.

| Časť | Metódy |
|---|---|
| načítanie / ukladanie | `load`, `save`, `_write_json` (bezpečný zápis), `_read_json` (rozbitý súbor odloží) |
| fakty | `add`, `is_redundant`, `summary` |
| rozhovory | `record_turn` (+ zhustenie po 8 výmenách), `end_session`, `_add_summary` |
| revízia | `unreviewed_session_turns` / `mark_session_memory_reviewed` (rad `review_queue`) |
| kandidáti | `process_review` (kontroly: o Danovi, trvanlivosť, dočasné slová, **citát** `_dan_said`), `_same_as` (podobnosť podľa významu), `approve_candidate`, `reject_candidate`, `_promote` |
| spomienky | `relevant_context` (podľa významu, záloha `_keyword_context`), `_all_turns`, `_worth_recalling` |
| objavy | `add_discovery`, `pending_discoveries`, `mark_discoveries_told` |

### `Modul/Memory/Recall_modul.py` – hľadanie podľa významu

`SemanticRecall` – embeddingy cez fastembed (`BAAI/bge-small-en-v1.5`, 384 čísel, CPU).
Pri štarte vo vlákne načíta model a uložené vektory (`memory_vectors.npz`) a dopočíta chýbajúce.
`search()` vráti výmeny s kosínusovou podobnosťou ≥ `MIN_SCORE` (0,6), `similarity()` porovná fakty.
Pri zmene modelu sa vektory prepočítajú samé. Bez fastembed vráti `None` a pamäť použije hľadanie podľa slov.

### `Modul/Memory/Candidates_modul.py` – schránka na fakty

`CandidateStore` (`memory_candidates.json`): navrhnuté fakty s citátom a dňami, kedy sa objavili.
`reinforce()` vráti `True`, keď sa kandidát objavil v 2 rôznych dňoch (→ uloží sa sám).
`expire()` zahodí nepotvrdené po 14 dňoch. Čísla kandidátov sa nikdy neopakujú (`last_id`).

### `Modul/Autonomy/Autonomy_modul.py` – Midori sa ozve sama

`AutonomyController.step()` – jeden krok: skontroluje pripomienky, časové situácie, či je čas na check-in,
revíziu pamäte, a spracuje jednu udalosť z fronty (`user_message`, `foreground_app_changed`, `idle_changed`,
`reminder_due`, `check_in`, `school_notice`, `heartbeat`…).

- **Plánovanie check-inu** (`_schedule_next`): log-normálne náhodný odstup, medián 25 min (8 min – 3 h),
  „ukecanosť“ sa mení, keď neodpovedám, odstup sa zdvojnásobuje, v noci ×1,8.
- **Kedy nie** (`_can_check_in`): som AFK, hrám, som v hovore, počúvam nahlas hudbu, alebo po `<end>` 1 hodinu ticho.
- **Situácie** (`_detect_situation`, `_on_return`, `_time_situations`): skončil som hru (≥ 30 min), hovor (≥ 10 min),
  vrátil som sa po prestávke (≥ 25 min), je po polnoci a som hore – dôvod ozvať sa skôr.
- Spadnutý check-in sa aj tak preplánuje (žiadny spam každých 30 s).

### `Modul/Autonomy/Intents.py` – o čom sa ozve

`pick_intent()` náhodne (s váhami) vyberie uhol: otázka na deň, myšlienka na tému (`TOPICS`), návrat
k niečomu, čo som povedal, otázka na fakt o mne, zdieľanie vyhľadaného objavu, alebo samotné hľadanie.
Posledné dva uhly majú nižšiu váhu, aby sa neopakovali. Témy o kóde a projekte sa vynechávajú (`AVOID`).

### `Modul/Action/Action_modul.py` – bezpečnostná brána

`ActionExecutor` povolí iba akcie `respond` a `remember`. Autonómia nemôže nič spustiť ani zmazať.

### `Modul/Event/Event_modul.py` – fronta udalostí

`EventMonitor` – fronta s prioritami (moja správa 100, wake word 50, pripomienka 60, škola 55, check-in 20,
zmena okna 5) a „heartbeat“ každých 5 minút. (Súbor obsahuje aj starú kópiu klasifikátora okien – na serveri sa nepoužíva.)

### `Modul/Reminders/Reminders_modul.py` – pripomienky

- `parse_reminder()` – „remind me in 20 minutes / at 17:30 / tomorrow at 7:10 pm …“ (aj slovensky „pripomeň mi o 10 minút“).
- `parse_daily()` – „every day / every morning / každý večer …“ – ranné čakajú, kým sa zobudím; „every day“
  bez času = náhodná chvíľa medzi 9:00 a 21:00.
- `ReminderStore` – `pop_due()` vráti splatné (jednorazové zmaže, denné ponechá), `pending_items()`, `remove()`.
- Pozor: čas musí mať tvar `17:30` alebo `5 pm` – samotné „at 7“ parser nespozná.

### `Modul/School/School_modul.py` – Edupage

`SchoolWatcher` – každých 5 (ráno) až 60 (v noci) minút načíta rozvrh na dnes a zajtra, porovná so starým
a nahlási zrušené / pridané / presunuté hodiny. Ráno a večer pošle prehľad dňa, pred koncom hodiny pošle,
kde je ďalšia (`_room_alert`). `summary()` dáva text pre prompt s dátumami, prvou hodinou a „čo je teraz / ďalej“.

### `Modul/Search/Search_modul.py` – vyhľadávanie

`WebSearch.search()` skúša zdroje po poradí: **Tavily** (API pre AI, s krátkou odpoveďou) → **SearXNG** (ak je
nastavený) → **Wikipedia** (bez kľúča; z otázky vyberie hlavnú tému, preskakuje „(band)“ a podobné) → **ddgs**.
Výsledky sa hodinu pamätajú. Každé zlyhanie sa zapíše do logu s dôvodom.

### `Modul/Discord/Discord_chat.py` – Discord bot

`DiscordChat` beží vo vlastnom vlákne s vlastnou asyncio slučkou a po výpadku sa sám pripojí znova.
- súkromné správy od majiteľa → rozhovor alebo `!príkaz`,
- `send_channel()` + `format_notice()` – upozornenia do `#reminders` (text s @pingom, nie embed – kvôli notifikácii na mobile),
- `ask_memory()`, `_memory_reaction()`, `_memory_reply()`, `edit_memory()` – otázky na fakty v `#memory`.

### `Modul/Uptime/Uptime_modul.py` – kedy bežala

`UptimeLog` zapisuje štart, „ešte žijem“ (raz za minútu) a stop. Pri ďalšom štarte vie povedať, ako dlho
bola vypnutá a či skončila normálne alebo pádom. Riadok ide do promptu.

### `web/index.html` – webové rozhranie

Jedna stránka bez knižníc, v štýle terminálu. Záložky: **chat** (všetky kanály, vety pod sebou, rozpísaná
odpoveď s kurzorom, `[x] nahlas`), **prehľad** (stav servera, Victusa, LLM, autonómie), **pripomienky**,
**pamäť** (pridať / upraviť / zmazať fakty), **logy** (živý výpis konzoly). Text sa vkladá iba ako
`textContent`, nikdy ako HTML.

---

## Klient – Victus

### `main.py` – klient

- **FastAPI** na porte 8000: `/speak` (veta na vyslovenie), `/mascot` (premýšľanie), `/status`, `/sovits_status`.
- **`SpeechQueue`** – vety sa syntetizujú a prehrávajú v poradí; ďalšia veta sa generuje, kým hrá predošlá.
  Na začiatku „dávky“ stíši systém na 30 %, pozastaví hudbu a po skončení ju vráti.
  Hudbu, ktorú pozastavilo počúvanie, pustí až po dohovorení (`resume_media_after_speech`).
- **SoVITS** – `start_sovits`, `stop_sovits`, `ensure_sovits_running` (cesta k GPT-SoVITS je natvrdo).
- **`VictusClientRuntime`**:
  - terminál – iba príkazy (`/help`), chat je na webe (`terminal_chat` alebo `!text`),
  - `_wake_loop` – čaká na „hey Midi“, potom `Engine.listen_loop`,
  - `_focus_monitor_loop` – každé 2 s: aktívne okno, nečinnosť (10 min), záťaž PC → `/notify` na server,
  - `send_to_camellia()`, `_reset_server()`, `_sync_uptime()`.
- **`open_settings`** – menu nastavení (InquirerPy), po uložení pošle config na server.

### `mascot.py` – okno maskota

Samostatný proces (PySide6): priehľadné okno vždy navrchu, výška 200 px. Prijíma UDP správy na
`127.0.0.1:8765` (`{"emotion": ..., "hold": s}`, `show`, `hide`, `release`, `quit`).
Sám strieda idle tváre (`idle1` 60 %, `idle2` 25 %, `idle3` 15 %, každých 8–20 s), žmurká (`_closing`, `_closed`),
po 6 s premýšľania prepne na `thinking_pondering`. Myš nad postavičkou ju spriesvitní a kliky idú „cez ňu“
do okna pod ňou. **S podržaným Ctrl** je pevná: dá sa ťahať (pozícia sa uloží do `partials/mascot.json`)
a pravý klik otvorí menu (vyskúšanie emócií, ukončenie). Počas hry sa skryje.

### `Modul/Engine/Engine_modul.py` – mikrofón a prepis

Trieda `Midori`: Silero VAD (kedy začínam a končím hovoriť, s „pre-roll“, aby sa neodsekol prvý slovo),
faster-whisper (anglicky, CPU int8), ovládanie hudby (`play/pause`, `next track`) a hlasitosti (pycaw).
Hlasové príkazy počas počúvania: „goodbye / stop listening“ ukončí, „pause music / next song“ ovláda hudbu.

### `Modul/Wake/Wake_modul.py` – „hey Midi“

`WakeWord` cez Vosk s obmedzenou gramatikou a „návnadami“ (podobné slová ako „beer“, „hey media“), aby šum
nepadol na wake word. Prebudí iba **finálny** výsledok, ktorý je presne „hey midi“, s dôverou ≥ 0,85,
dĺžkou 0,35–1,6 s a dostatočnou hlasitosťou.

### `Modul/TTS/TTS_modul.py` – hlas

`TTS.synth()` pošle text na lokálne GPT-SoVITS API (`127.0.0.1:9880/tts`) s referenčným hlasom, vráti zvuk.
`play()` ho prehrá.

### `Modul/Event/Event_modul.py` – čo práve robím

`UserActivityClassifier` z názvu procesu a okna určí stav: `gaming`, `in_call`, `productive`, `busy`,
`talking to Midori`, `afk` (plocha / zamknutie), `idle`; pri hlasnej hudbe `vibing_to_music`.
`ForegroundAppMonitor` číta iba názov procesu a titulok okna – nikdy obsah obrazovky.

### `Modul/Load/Load_modul.py` – záťaž PC

`LoadMonitor.sample()` – „busy“, keď hrám (stav alebo hra na celú obrazovku), alebo je priemer GPU ≥ 60 % /
CPU ≥ 85 % za ~16 s. Vlastná práca Midori sa nepočíta. Vypne sa až po 60 s pokoja, kým je busy, posiela stav
každú minútu.

### `Modul/Mascot/Emotion.py` a `Mascot_link.py`

`pick_emotion()` z vety (a z akcií ako `*giggles*`, `*sighs*`) vyberie tvár podľa kľúčových slov a určí, ako dlho ju držať.
`MascotLink` posiela UDP správy oknu maskota a nikdy nespadne, keď maskot nebeží.

### `test/`

Pokusné skripty z vývoja (deepface, edupage), program ich nepoužíva.

---

## Spoločné moduly

Tieto súbory sú v **oboch** priečinkoch (`Vic/Modul/...` aj `Camillia/Modul/...`) – pri úprave treba zmeniť obe kópie.

### `Logger/Log.py`

`ConsoleLog.log(msg, level)` – farebný výpis `[-| LEVEL |-] text`. Midorin text (`MIDORI`) sa vykreslí s markdownom.
Na Victuse navyše `notify()` – Windows toast. Na serveri sa posledných 400 riadkov drží pre web (`RECENT`).

### `Logger/md_format.py`

Midori môže písať `**tučné**`, `*akcie*`, `` `kód` `` – tento modul to prekladá:
`to_ansi()` pre terminál (farby, kurzíva), `to_plain()` pre hlas, toast, ntfy (akcie preč alebo „(smiles)“),
`actions()` vytiahne akcie pre emócie maskota. Počíta s tým, že pár `**…**` môže byť rozdelený do dvoch viet.

### `Uptime/Uptime_modul.py`

Pozri vyššie (server). Na Victuse rovnaký súbor pre `uptime_client.json`.
