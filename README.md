# Midori Documentation

Midori je osobná AI spoločníčka, ktorá žije na mojom počítači a na domácom serveri.
Rozpráva sa so mnou hlasom, cez web aj cez Discord, pamätá si, čo je o mne dôležité,
sama sa občas ozve, pripomína mi veci, sleduje môj školský rozvrh a vie si niečo
vyhľadať na internete. Na obrazovke ju zastupuje animovaný maskot.

Projekt je zároveň moja maturitná práca a dlhodobý osobný projekt.

> Autor: Daniel · jazyk kódu: Python 3 · LLM: Ollama (lokálne, `qwen3:8b`) + OpenRouter (záloha)

---

## Obsah

- [Čo Midori vie](#čo-midori-vie)
- [Architektúra v skratke](#architektúra-v-skratke)
- [Štruktúra priečinkov](#štruktúra-priečinkov)
- [Rýchly štart](#rýchly-štart)
- Podrobná dokumentácia:
  - [docs/ARCHITEKTURA.md](docs/ARCHITEKTURA.md) – ako to celé spolupracuje, tok správy, rozhodnutia
  - [docs/INSTALACIA.md](docs/INSTALACIA.md) – inštalácia, `.env`, `config.json`, Discord, Tailscale
  - [docs/MODULY.md](docs/MODULY.md) – popis každého modulu
  - [docs/API.md](docs/API.md) – HTTP endpointy, príkazy v termináli a na Discorde
  - [docs/Midori-2026-12-01.excalidraw](docs/Midori-2026-12-01.excalidraw) – veľká mapa architektúry (otvor na excalidraw.com alebo v rozšírení pre VS Code)
  - [Vic/structure.txt](Vic/structure.txt) – tok správy v ASCII
  - [Vic/notes.txt](Vic/notes.txt) – denník vývoja

---

## Čo Midori vie

| Oblasť | Čo robí |
|---|---|
| **Rozhovor** | odpovedá po vetách (streaming), má vlastnú stálu osobnosť, pamätá si posledné správy |
| **Hlas** | prebudenie slovom „hey Midi“ (Vosk), prepis reči (faster-whisper), hlas (GPT-SoVITS) |
| **Web** | chat v štýle terminálu, prehľad stavu, pripomienky, pamäť, logy (chránené tokenom) |
| **Discord** | rozhovor v súkromných správach, pripomienky do kanála, schvaľovanie spomienok ✅/❌ |
| **Pamäť** | fakty o mne (s mojím schválením), spomienky na staré rozhovory vyhľadávané podľa významu (embeddingy) |
| **Autonómia** | sama sa ozve v náhodných, ale rozumných chvíľach (po hre, po prestávke, neskoro v noci…) |
| **Vyhľadávanie** | sama rozhodne, kedy treba hľadať; Tavily → SearXNG → Wikipedia → DuckDuckGo |
| **Pripomienky** | „remind me in 20 minutes…“, denné pripomienky, doručenie hlasom alebo na Discord |
| **Škola** | rozvrh z Edupage, zmeny a zrušené hodiny, upozornenie na učebňu pred hodinou |
| **Maskot** | priehľadné okno na ploche, emócie podľa toho, čo hovorí, žmurkanie, „premýšľanie“ |
| **Spoľahlivosť** | lokálny model, a keď nejde (alebo hrám hru), automaticky OpenRouter |

---

## Architektúra v skratke

Projekt beží na **dvoch počítačoch**, prepojených cez **Tailscale** (súkromná VPN):

```
┌──────────────── VICTUS (môj notebook, Windows) ───────────────┐      ┌──────────── CAMELLIA (domáci server, Linux) ─────────────┐
│  Vic/main.py  – klient                                         │      │  Camillia/main_camellia.py  – „mozog“                     │
│   • mikrofón: wake word + prepis reči                          │ HTTP │   • rozhovor, osobnosť, prompt                            │
│   • reproduktor: GPT-SoVITS hlas                               │◄────►│   • pamäť, spomienky, revízia faktov                      │
│   • maskot (mascot.py)                                         │ Tail-│   • autonómia (sama sa ozve), pripomienky, škola          │
│   • sledovanie okna a záťaže PC                                │ scale│   • vyhľadávanie, Discord bot, web UI                     │
│   • Ollama (GPU) – lokálny LLM                                 │      │   • výber LLM: Ollama na Victuse / OpenRouter             │
└────────────────────────────────────────────────────────────────┘      └───────────────────────────────────────────────────────────┘
                                                                              ▲                    ▲
                                                                       web prehliadač         Discord (mobil)
```

- **Camellia** beží stále, takže Midori je dostupná aj keď je notebook vypnutý (Discord, web, pripomienky).
- **Victus** dáva Midori „telo“: hlas, uši, tvár (maskot) a výkonnú GPU pre lokálny model.
- Keď Victus nie je dostupný alebo je zaťažený hrou, mozog prepne na **OpenRouter**.

Podrobne: [docs/ARCHITEKTURA.md](docs/ARCHITEKTURA.md).

---

## Štruktúra priečinkov

```
Midori_test/
├── README.md               ← tento súbor
├── docs/                   ← podrobná dokumentácia
├── Camillia/               ← SERVER (mozog), beží na domácom serveri
│   ├── main_camellia.py    ← spúšťací súbor, HTTP API, web, Discord, prepojenie modulov
│   ├── requirements.txt    ← Python balíky servera
│   ├── web/index.html      ← webové rozhranie
│   ├── Modul/              ← moduly (Brain, Memory, Autonomy, …)
│   ├── partials/           ← dáta: pamäť, pripomienky, config, logy
│   └── models/             ← stiahnutý model pre embeddingy (vytvorí sa sám)
└── Vic/                    ← KLIENT, beží na notebooku Victus
    ├── main.py             ← spúšťací súbor: terminál, API pre server, hlas
    ├── mascot.py           ← okno maskota (PySide6)
    ├── requirements.txt    ← Python balíky klienta
    ├── structure.txt       ← tok správy v ASCII (podrobne v docs/ARCHITEKTURA.md)
    ├── Modul/              ← moduly (Engine, Wake, TTS, Load, …)
    ├── partials/           ← config, zvuky, obrázky maskota (partials/mascot)
    ├── whisper-model/      ← model na prepis reči
    ├── vosk-model/         ← model na rozpoznanie „hey Midi“
    ├── emotions/           ← iba testovacie obrázky, nepoužívajú sa
    └── notes.txt           ← denník vývoja
```

---

## Rýchly štart

Podrobný postup je v [docs/INSTALACIA.md](docs/INSTALACIA.md). V skratke:

**Server (Camellia):**
```bash
cd Camillia
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
# vyplniť .env (OPENROUTER_API_KEY, WEB_TOKEN, DISCORD_..., EDUPAGE_..., TAVILY_API_KEY)
python main_camellia.py          # API + web na porte 8001
```

**Klient (Victus):**
```powershell
cd Vic
python -m venv venv; .\venv\Scripts\activate
pip install -r requirements.txt
ollama pull qwen3:8b             # lokálny model (Ollama musí počúvať aj na Tailscale IP)
python main.py                   # terminál na príkazy, API na porte 8000, spustí aj maskota
```

Potom: web na `http://<Tailscale IP Camellie>:8001/`, alebo napísať botovi na Discorde, alebo povedať „hey Midi“.
