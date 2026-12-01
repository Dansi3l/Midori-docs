# API a príkazy

Všetky spôsoby, ako sa s Midori dá komunikovať: HTTP endpointy, príkazy v termináli, na Discorde a hlasom.

[← späť na README](../README.md)

> Oba servery prijímajú požiadavky iba z **Tailscale** (`100.64.0.0/10`) a **localhostu**, inak `403`.
> Endpointy `/api/...` navyše vyžadujú hlavičku `Authorization: Bearer <WEB_TOKEN>`.

---

## Camellia (server, port 8001)

### Interné endpointy (volá ich Victus)

| Metóda | Cesta | Telo | Čo robí |
|---|---|---|---|
| POST | `/submit` | `{"text": "..."}` | správa od Dana (hlas / terminál) → odpoveď; vráti `{"ok", "message"}` až po celej odpovedi |
| POST | `/notify` | `{"event_type", "text", "source", "priority", "metadata"}` | udalosť z Victusa: `foreground_app_changed`, `idle_changed`, `wake_word`, `load_changed` (záťaž ide priamo do LLM, nie do fronty) |
| POST | `/client_uptime` | `{"summary": "..."}` | riadok „kedy bol Victus zapnutý“ do promptu |
| POST | `/config/update` | `{"config": {...}}` | Victus poslal nové nastavenia → prepíše `partials/config.json`, znovu načíta LLM |
| POST | `/ping` | – | stav spojenia: IP Victusa, sieť, Ollama, llama.cpp, klient, aktuálny model, čas štartu |
| POST | `/status` | – | stav autonómie (režim, stav Dana, ďalší check-in o …) |
| POST | `/log` | – | posledné udalosti a akcie autonómie |
| POST | `/reminders` | `{"delete": N}` (voliteľné) | zoznam pripomienok, prípadne zmaže N-tú |
| POST | `/school?notify=1` | – | hneď načíta rozvrh z Edupage, vráti súhrn; `notify=1` pošle aj prehľad |
| POST | `/checkin` | – | vynúti autonómny check-in (test) |
| POST | `/memory-review` | – | hneď spustí revíziu pamäte (test) |
| POST | `/restart` | – | reštart servera (o sekundu, aby sa stihla vrátiť odpoveď) |

### Web (`/api/...`, s tokenom)

| Metóda | Cesta | Čo robí |
|---|---|---|
| GET | `/` | webová stránka (bez tokenu, token si pýta sama) |
| GET | `/api/overview` | stav pre záložku *prehľad* |
| GET | `/api/chat?after=ID` | nové správy chatu (všetky kanály) + rozpísaná odpoveď `partial` |
| POST | `/api/chat` | `{"text": "...", "speak": false}` – pošle správu; odpoveď príde cez `GET /api/chat` |
| GET | `/api/reminders` | pripomienky |
| POST | `/api/reminders` | `{"text": "in 20 minutes to check the oven"}` – pridá pripomienku |
| DELETE | `/api/reminders/{n}?expect=text` | zmaže; `expect` chráni pred zmazaním nesprávnej, ak sa zoznam medzitým zmenil (`409`) |
| GET | `/api/logs?after=ID` | nové riadky logu |
| POST | `/api/restart` | reštart servera |
| GET | `/api/memory?kind=facts\|midori` | fakty |
| POST | `/api/memory?kind=…` | `{"text": "..."}` – pridá fakt |
| PUT | `/api/memory/{n}?kind=…` | `{"text": "...", "expect": "starý text"}` – upraví |
| DELETE | `/api/memory/{n}?kind=…&expect=…` | zmaže |

---

## Victus (klient, port 8000)

| Metóda | Cesta | Telo | Čo robí |
|---|---|---|---|
| POST | `/speak` | `{"text": "...", "notify": true}` | jedna veta od Midori: toast, emócia maskota, hlas (ak beží SoVITS) |
| POST | `/mascot` | `{"cmd": "thinking" \| "release"}` | maskot premýšľa / prestane (správy z webu a Discordu) |
| GET | `/status` | – | `{"status": "ok"}` – server tak zisťuje, či klient beží |
| GET | `/sovits_status` | – | beží GPT-SoVITS? |

Maskot (`mascot.py`) počúva UDP na `127.0.0.1:8765`: `{"emotion": "happy1", "hold": 4}`, `{"cmd": "show" | "hide" | "release" | "quit"}`.

---

## Príkazy v termináli (Victus)

| Príkaz | Čo robí |
|---|---|
| `/help` | zoznam príkazov |
| `/settings` | nastavenia (model, poskytovateľ, SoVITS, pamäť, auto search, chat v termináli…), po uložení sa pošlú na server |
| `/sovits` | zapne / vypne hlas (GPT-SoVITS) |
| `/ping` | spojenie so serverom a stav Victusa očami servera |
| `/status` | stav autonómie |
| `/log` | posledné akcie autonómie |
| `/checkin` | vynúti check-in |
| `/memory-review` | hneď spustí revíziu pamäte |
| `/reminders` | zoznam pripomienok; `/reminders del N` zmaže |
| `/school`, `/school notify` | načíta rozvrh; `notify` pošle aj prehľad |
| `/wake off`, `/wake on` | vypne / zapne „hey Midi“ |
| `/reset-server` | reštartuje server a počká, kým naskočí |
| `/quit`, `/exit` | ukončí klienta |
| `!text` | pošle správu Midori priamo z terminálu (bežne sa píše na webe) |

---

## Discord

**Súkromná správa botovi** = rozhovor s Midori. Príkazy:

| Príkaz | Čo robí |
|---|---|
| `!status` | stav Victusa a aktuálny model |
| `!reminders`, `!reminders del N` | pripomienky |
| `!mem` | kandidáti na fakty |
| `!mem ok N` / `!mem no N` | ulož / zahoď kandidáta |
| `!mem edit N text` | ulož kandidáta s mojím znením |

**Kanál `#memory`:** pod otázkou „🧠 Nový fakt?“ reakcia ✅ uloží, ❌ zahodí, odpoveď na správu (s @mention)
uloží moje znenie.

**Kanál `#reminders`:** sem chodia pripomienky (keď som AFK alebo je Victus vypnutý), prehľad rozvrhu,
zmeny v rozvrhu a učebňa pred hodinou.

---

## V reči (čo Midori rozpozná sama)

| Napíšem / poviem | Čo sa stane |
|---|---|
| `remind me in 20 minutes to check the oven` | jednorazová pripomienka (aj `at 17:30`, `at 5 pm`, `tomorrow at 7:10`, `pripomeň mi o 10 minút …`) |
| `remind me every morning to drink water` | denná pripomienka po zobudení (`every evening` = 20:00, `every night` = 22:00, `every day at 8:00`, `every day` = náhodne cez deň) |
| `remember this: ...` / `add to memory ...` | fakt sa uloží hneď |
| `search ...`, `look up ...`, `vyhľadaj ...` | hľadanie na internete |
| otázka na fakty, novinky, ceny, počasie… | Midori sama rozhodne, či hľadať |
| otázka na školu, hodinu, zajtra… | do odpovede sa pridá rozvrh |

Hlasom navyše: `goodbye` / `stop listening` ukončí počúvanie, `pause music`, `play music`, `next song`, `skip song`
ovládajú hudbu.
