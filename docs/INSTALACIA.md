# Inštalácia a nastavenie

Postup od nuly: server (Camellia), klient (Victus), Tailscale, Discord a všetky nastavenia.

[← späť na README](../README.md)

---

## 1. Tailscale (sieť medzi počítačmi)

1. Nainštaluj [Tailscale](https://tailscale.com) na **server aj notebook** a prihlás oba do rovnakého účtu.
2. Zisti ich adresy (`tailscale ip -4`), napr. server `100.102.176.40`, notebook `100.81.59.88`.
3. Zapíš ich do configov:
   - `Vic/partials/config.json` → `"camellia_ip": "<IP servera>"`
   - `Camillia/partials/config.json` → `"victus_ip": "<IP notebooku>"`
   (bez nich sa použijú predvolené adresy z kódu)

Obe API prijímajú požiadavky iba z Tailscale (`100.64.0.0/10`) a z localhostu. Ak chceš web otvárať aj cez
domácu sieť, pridaj ju do `.env` servera: `TRUSTED_NETS=192.168.1.0/24`.

---

## 2. Server – Camellia (Linux)

### Inštalácia

```bash
cd Camillia
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
# voliteľne: pip install ddgs   (posledná záloha vyhľadávania)
```

| Balík | Na čo |
|---|---|
| `fastapi`, `uvicorn`, `pydantic` | HTTP API a web |
| `requests` | volania LLM, Victusa, Tavily, Wikipedie |
| `python-dotenv` | načítanie `.env` |
| `discord.py` | Discord bot |
| `edupage-api` | školský rozvrh |
| `fastembed`, `numpy` | spomienky podľa významu (pri prvom štarte stiahne model ~67 MB do `models/fastembed`) |

### Súbor `Camillia/.env`

```ini
# --- LLM ---
OPENROUTER_API_KEY=sk-or-...          # záloha, keď nejde lokálna Ollama; aj revízia pamäte

# --- web ---
WEB_TOKEN=nejake-dlhe-heslo           # bez neho je web zamknutý
TRUSTED_NETS=                          # voliteľné: ďalšie siete okrem Tailscale, napr. 192.168.1.0/24

# --- Discord ---
DISCORD_BOT_TOKEN=...
DISCORD_OWNER_ID=123456789012345678   # tvoje Discord ID (bot počúva iba teba)
DISCORD_NOTIFY_CHANNEL_ID=...         # kanál na pripomienky a školu (#reminders)
DISCORD_MEMORY_CHANNEL_ID=...         # kanál na schvaľovanie faktov (#memory)

# --- škola ---
EDUPAGE_USER=...
EDUPAGE_PASSWORD=...
EDUPAGE_SCHOOL=...                    # subdoména školy na edupage.org
SCHOOL_MORNING=06:30                  # ranný prehľad dňa
SCHOOL_EVENING=19:30                  # večerný prehľad na zajtra

# --- vyhľadávanie ---
TAVILY_API_KEY=tvly-...               # 1000 hľadaní mesačne zadarmo
SEARXNG_URL=                          # voliteľné: vlastný SearXNG, napr. http://localhost:8888

# --- záložné notifikácie na mobil ---
NTFY_TOPIC=...                        # bez neho je ntfy vypnuté
NTFY_SERVER=https://ntfy.sh
NTFY_TOKEN=
NTFY_PRIORITY=high
```

Každá časť je nepovinná: bez Discordu nebeží bot, bez Edupage nebeží škola, bez Tavily sa hľadá cez
Wikipediu. Server pri štarte do logu napíše, čo mu chýba.

### Spustenie

```bash
python main_camellia.py
```

Web: `http://<IP servera>:8001/` (prvý raz sa spýta na `WEB_TOKEN`).
Reštart sa dá aj na diaľku: `/reset-server` vo Victuse, tlačidlo na webe, alebo `POST /restart`.

---

## 3. Klient – Victus (Windows)

### Inštalácia

```powershell
cd Vic
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
```

> `torch` (pre Silero VAD) je veľký balík. Ak chýba, počúvanie sa prepne na jednoduchšie rozpoznávanie podľa hlasitosti.

### Modely a externé programy

| Čo | Kde | Poznámka |
|---|---|---|
| **Whisper** (prepis reči) | `Vic/whisper-model/` | faster-whisper model, beží na CPU (int8) |
| **Vosk** (wake word) | `Vic/vosk-model/` | anglický malý model |
| **Ollama** | nainštalovaná vo Windows | `ollama pull qwen3:8b` |
| **GPT-SoVITS** (hlas) | `C:\Users\geroc\Desktop\Midori\GPTSoVITS\` | cesta je natvrdo v `Vic/main.py` (`start_sovits`), API na `127.0.0.1:9880` |
| Referenčný hlas | `Vic/partials/ref_zima.wav` | text referencie je v `TTS_modul.py` |
| Obrázky maskota | `Vic/partials/mascot/*.png` | `Vic/emotions/` sú iba testovacie |

**Ollama musí počúvať aj na Tailscale**, nie iba na localhoste – inak ju server nevidí. Vo Windows nastav
systémovú premennú `OLLAMA_HOST=0.0.0.0` a Ollamu reštartuj.

### Spustenie

```powershell
python main.py
```

Spustí API na porte 8000, wake word, sledovanie okna a záťaže a okno maskota. Terminál slúži na príkazy
(`/help`); chat je na webe. Hlas zapneš príkazom `/sovits` (alebo `auto_start_sovits` v nastaveniach).

---

## 4. Discord bot

1. [Discord Developer Portal](https://discord.com/developers/applications) → *New Application* → *Bot* → skopíruj token do `DISCORD_BOT_TOKEN`.
2. Privilegované intenty netreba (bot číta iba súkromné správy a odpovede s @mention).
3. Pozvi bota na svoj server s právami *View Channel, Send Messages, Add Reactions, Read Message History*
   (voliteľne *Manage Messages*, aby po rozhodnutí zmizli ✅/❌).
4. Vytvor kanály `#reminders` a `#memory`, v Discorde zapni *Developer Mode* a cez pravý klik
   → *Copy ID* skopíruj ich ID do `.env`. Rovnako svoje používateľské ID do `DISCORD_OWNER_ID`.
5. Botovi napíš súkromnú správu – to je rozhovor s Midori. Príkazy začínajú `!` (pozri [API.md](API.md)).

---

## 5. `config.json`

Nastavenia sú v JSON súbore na oboch strojoch. **Pozor:** keď zmeníš nastavenia vo Victuse cez `/settings`,
Victus pošle svoj celý `config.json` na server a prepíše ten serverový. Kľúče, ktoré má mať server,
preto drž aj v `Vic/partials/config.json`.

### Victus (`Vic/partials/config.json`)

| Kľúč | Predvolené | Význam |
|---|---|---|
| `camellia_ip` | `100.102.176.40` | Tailscale IP servera |
| `systemPrompts` | – | `1` = podrobné ladiace výpisy (časy LLM, VAD meter) |
| `auto_start_sovits` | – | `1` = pri štarte spustiť GPT-SoVITS |
| `kill_sovits` | – | `1` = pri ukončení vypnúť GPT-SoVITS |
| `terminal_chat` | `0` | `1` = písať s Midori aj v termináli (inak iba web, alebo `!text`) |
| `listen_beep` | `1` | pípnutie, keď Midori dopočúvala |

### Server (`Camillia/partials/config.json`)

| Kľúč | Predvolené | Význam |
|---|---|---|
| `victus_ip` | `100.81.59.88` | Tailscale IP notebooku |
| `llm_provider` | `ollama` | `ollama` / `openrouter` / `llamacpp` |
| `llm_model` | `llama3.1:8b` | model v Ollame (používam `qwen3:8b`) |
| `openrouter_model` | `openrouter/free` | model na OpenRouteri (záloha) |
| `llamacpp_host`, `llamacpp_port`, `llamacpp_model` | IP Victusa, `8080`, `midori-qwen3` | iba pre `llamacpp` |
| `llm_host` | `localhost` | starý kľúč, číta ho už iba `_victus_ready()`: ak sa rovná `victus_ip`, autonómia čaká aj na Ollamu. Samotná Ollama sa hľadá vždy na `victus_ip`. |
| `review_provider` | `openrouter` | revízia pamäte: `openrouter` alebo `chat` (rovnaký model ako rozhovor) |
| `review_model` | = `openrouter_model` | model na revíziu pamäte |
| `memory_keep` | `1` | `0` = nevkladať spomienky do promptu a nerobiť revíziu |
| `auto_search` | `1` | `0` = hľadať iba na výslovný pokyn („search …“) |
| `phone_notify` | `1` | `0` = neposielať pripomienky a školu na Discord/ntfy |
| `discord_ping` | `1` | `0` = upozornenia v kanáli bez @pingu |
| `systemPrompts` | – | `1` = vypisovať časy LLM a ďalšie ladiace informácie |

---

## 6. Dáta (`partials/`)

Súbory vznikajú samy. Zálohuj hlavne pamäť.

| Súbor (server) | Obsah |
|---|---|
| `memory.json` | fakty o mne |
| `memory_candidates.json` | navrhnuté fakty čakajúce na schválenie |
| `conversation_memory.json` | všetky rozhovory (súhrny + aktuálny) a rad na revíziu |
| `memory_vectors.npz` | embeddingy výmen (dá sa zmazať, prepočíta sa) |
| `agent_memory.json` | stav autonómie, posledné aplikácie, vyhľadané „objavy“ |
| `chat_feed.json` | posledných 300 správ pre web chat |
| `reminders.json` | pripomienky |
| `school.json` | rozvrh na dnes a zajtra, odoslané upozornenia |
| `uptime_server.json` | kedy server bežal a ako skončil |
| `logs.jsonl`, `finetune_data.jsonl` | surový záznam rozhovorov (do budúcna na fine-tuning) |

Ak sa niektorý JSON pokazí, pamäť ho pri štarte odloží ako `*.broken-<dátum>` a začne s prázdnym – nič neprepíše.
