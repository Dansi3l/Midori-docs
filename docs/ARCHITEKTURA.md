# Architektúra

Tento dokument vysvetľuje, **ako Midori funguje ako celok**: z čoho sa skladá, kadiaľ ide správa,
ako sa rozhoduje, ktorý model odpovedá, ako funguje pamäť a prečo sú veci spravené tak, ako sú.

[← späť na README](../README.md)

---

## 1. Dva počítače, jedna Midori

| | **Victus** (`Vic/`) | **Camellia** (`Camillia/`) |
|---|---|---|
| Čo to je | môj herný notebook (Windows, RTX 3050) | domáci server (Linux), beží nonstop |
| Úloha | „telo“: uši, hlas, tvár, GPU | „mozog“: rozhovor, pamäť, rozhodovanie |
| Spúšťa sa | `python main.py` | `python main_camellia.py` |
| HTTP port | **8000** (`/speak`, `/mascot`, `/status`) | **8001** (API + web + `/api/...`) |
| Ďalšie služby | Ollama `:11434`, GPT-SoVITS `:9880`, maskot UDP `:8765` | Discord bot, Edupage, OpenRouter, Tavily |

Oba počítače sú v jednej **Tailscale** sieti (adresy `100.x.x.x`), takže sa vidia, aj keď som na internáte
na inej Wi-Fi. Obe API prijímajú požiadavky **iba z Tailscale a z localhostu** – ostatná sieť dostane `403`.

**Prečo je mozog na serveri a nie na notebooku?** Server je zapnutý stále. Midori tak funguje aj keď
mám notebook vypnutý: odpíše na Discorde, pošle pripomienku, sleduje rozvrh. Notebook pridáva to,
čo server nemá: mikrofón, reproduktor, obrazovku a silnú GPU.

---

## 2. Cesta jednej správy

### Hlasom („hey Midi“)

```
[Dan povie "hey Midi"]
      │
      ▼  Vic: Wake_modul (Vosk, presná fráza + hlasitosť + dĺžka)
      ▼  Vic: Engine_modul – cinknutie, pauza hudby, nahrávanie, Silero VAD (kedy som dohovoril),
      │       faster-whisper → text
      ▼  POST /submit {"text": ...}  ──── Tailscale ────►  Camellia
                                                            │
                                     Autonomy.submit() → udalosť "user_message" (priorita 100)
                                                            ▼
                                     Conversation.respond()
                                       • "remember this ..." → fakt hneď do pamäte
                                       • "remind me ..."     → pripomienka
                                       • treba hľadať?       → rozhodnutie LLM → Tavily/Wikipedia
                                                            ▼
                                     Brain.ask_stream() – zloží prompt a streamuje odpoveď
                                       (Ollama na Victuse, alebo OpenRouter)
                                                            │ každá hotová veta:
      ┌──── POST /speak {"text": veta} ◄────────────────────┘
      ▼
  Vic: md_format.to_plain → GPT-SoVITS → reproduktor
       pick_emotion → maskot zmení tvár, keď veta zaznie
       po poslednej vete: hlasitosť späť, hudba znova hrá
```

### Cez web alebo Discord

Rovnaký mozog, iba vstup a výstup sú iné:

- **Web** (`POST /api/chat`) – odpoveď sa ukladá do „chat feedu“, stránka sa každú sekundu pýta na nové
  správy a ukazuje aj rozpísanú odpoveď (veta po vete). Voliteľne `[x] nahlas` → odpoveď zaznie aj na Victuse.
- **Discord** (súkromná správa botovi) – odpoveď sa vráti ako text.
- V oboch prípadoch server povie Victusu `POST /mascot thinking`, aby maskot „premýšľal“, kým príde prvá veta.

### Midori sa ozve sama

```
autonomy_loop (každé 2 s) → AutonomyController.step()
   • je čas na check-in? (náhodný interval, medián ~25 min, v noci dlhšie, keď neodpovedám – ešte dlhšie)
   • nie som AFK, nehrám hru, nie som v Discord hovore, nepočúvam nahlas hudbu?
   • pick_intent(): uhol správy vyberá KÓD (otázka na deň / myšlienka na tému / spomienka /
     fakt o mne / niečo, čo si vyhľadala / reakcia na udalosť – "skončil hru", "vrátil sa po prestávke")
   • Brain.ask_system() → model odpovie TALK: ... / SEARCH: ... / NONE
```

Uhol vyberá kód náhodne s váhami, nie model – inak by model s tým istým promptom vyberal stále to isté.

---

## 3. Ktorý model odpovedá

```
              ┌───────────────────────────── _ensure_provider() pred každým volaním ─────────────────────────────┐
              │  Ollama na Victuse beží?  ── nie ──► OpenRouter                                                  │
              │  má nainštalovaný qwen3:8b? ─ nie ──► OpenRouter                                                 │
              │  Victus hlási "busy" (hra, plná GPU/CPU)? ─ áno ──► OpenRouter                                   │
              │  zlyhal lokálny model za posledných 5 min? ─ áno ──► OpenRouter                                  │
              │  inak ──► Ollama (qwen3:8b)                                                                      │
              └──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Prepnutie počas tej istej správy:** ak Ollama do 30 s nepošle prvé slovo, vráti chybu alebo prázdnu
  odpoveď, tá istá správa sa pošle na OpenRouter a lokálny model sa 5 minút nepoužíva (`_fail_over`).
- **Záťaž PC:** `Vic/Modul/Load` meria každé 2 s hru (podľa okna), hru na celú obrazovku, GPU (`nvidia-smi`)
  a CPU. Vlastná práca Midori (Ollama generuje, SoVITS hovorí) sa nepočíta. Stav „busy“ platí 3 minúty
  a Victus ho obnovuje, takže sa nezasekne, ani keď klient spadne.
- **Revízia pamäte** ide naschvál na OpenRouter (silnejší model, nikam sa neponáhľa), viď nižšie.

Prečo dvaja poskytovatelia: lokálny model je zadarmo, súkromný a rýchly, keď GPU nič iné nerobí.
OpenRouter je záchrana, keď je notebook vypnutý alebo hrám.

---

## 4. Ako sa skladá prompt

`Brain.ask_stream()` poskladá pre každú odpoveď:

1. **Osobnosť** (`get_system_instructions`) – charakter, záujmy, pravidlá (nehovorí o tom, čo vidí na obrazovke,
   nevymýšľa si, žiadne emoji…) + **fakty o mne** z pamäte.
2. **Kontext:** posledné aplikácie a čo práve robím, veci, ktoré si sama vyhľadala, jej posledná vlastná správa
   (aby na ňu nadviazala, nie ju zopakovala), kedy bola vypnutá.
3. **Rozvrh** – iba keď sa v posledných správach objaví škola/hodina/zajtra… Dni sú pomenované s dátumom
   a „prvá hodina zajtra“ je už vypočítaná, aby si malý model nepomýlil dni.
4. **Aktuálny čas.**
5. **História** – posledných 8 správ.
6. **Spomienky** – 4 najpodobnejšie staré výmeny (podľa významu).
7. **Výsledky vyhľadávania** – hneď pred mojou správou, aby ich model neprehliadol.
8. **Moja správa.**

Typická veľkosť: 2 500 – 3 100 tokenov (limit lokálneho modelu je 8 192).

Odpoveď sa číta ako stream a posiela sa **po vetách** – Midori začne hovoriť skôr, než dopíše celú odpoveď.
Ak by prvá veta zopakovala niečo, čo už povedala, odpoveď sa raz vygeneruje znova.

---

## 5. Pamäť

Pamäť má tri vrstvy:

| Vrstva | Súbor | Čo obsahuje | Ako sa používa |
|---|---|---|---|
| **Fakty** | `partials/memory.json` | trvalé veci o mne („Dan wants to learn Russian“) | všetky idú do promptu |
| **Rozhovory** | `partials/conversation_memory.json` | každá výmena, staršie zhrnuté do blokov | 4 najpodobnejšie idú do promptu |
| **Vektory** | `partials/memory_vectors.npz` | embedding každej výmeny | hľadanie podľa významu |

### Ako vznikajú fakty

Kedysi model rovno ukladal fakty a buď ukladal hlúposti, alebo (keď bol prísny) nič. Teraz:

```
5 min ticha  →  revízia nových výmien (OpenRouter, silnejší model)
                 model navrhne: fakt + typ + ako dlho platí + DOSLOVNÝ CITÁT z mojej správy
                        │
                        ▼  kontroly v KÓDE (nie v prompte):
                 • je o Danovi? • platí roky/mesiace? • nie je to dočasné? • citát naozaj existuje v mojich správach?
                        │
         ┌──────────────┼───────────────────────────┐
         ▼              ▼                           ▼
   už to vie       podobný kandidát            nový kandidát
   (+1 potvrdenie)  z iného dňa → ULOŽÍ SA SÁM  → otázka v Discord #memory  ✅ / ❌ / odpoveď = moje znenie
                                                  (nepotvrdený po 14 dňoch zmizne)
```

- „remember this …“ uloží fakt hneď, bez otázok.
- Podobnosť faktov sa porovnáva **podľa významu** (embeddingy), nie podľa slov.
- Výmeny čakajú na revíziu vo vlastnom rade (`review_queue`), takže sa nestratia pri dlhom rozhovore,
  pri `<end>` ani pri reštarte.

### Spomienky podľa významu

Každá výmena sa premení na vektor (384 čísel) modelom `BAAI/bge-small-en-v1.5` cez **fastembed** (beží na CPU
servera). Moja nová správa sa premení tiež a vyberú sa výmeny, ktorých vektor „mieri rovnakým smerom“
(kosínusová podobnosť ≥ 0,6). Preto otázka „school is so exhausting“ nájde „just another boring day in school“,
hoci nemajú spoločné slová. Šum (príkazy, chybové hlášky, jednoslovné správy) sa do indexu nedostane.
Keď fastembed chýba, použije sa staré hľadanie podľa slov.

---

## 6. Vlákna a zámok

Server robí viac vecí naraz, každá vo vlastnom vlákne:

| Vlákno | Čo robí |
|---|---|
| uvicorn (hlavné) | HTTP API a web |
| `autonomy_loop` | každé 2 s jeden krok autonómie (check-iny, pripomienky, revízia pamäte) |
| `watchdog.loop` | každých 5 s kontrola, či žije Victus, Ollama, klient |
| `school.run` | Edupage každých 5–60 min, upozornenia na učebňu |
| `discord` | vlastná asyncio slučka bota |
| `memory-recall` | jednorazovo pri štarte prepočíta chýbajúce vektory |

Všetko, čo generuje odpoveď alebo zapisuje pamäť, ide cez **jeden zámok** (`interaction_lock`), aby
sa dve odpovede nemiešali a súbory sa nezapisovali naraz. JSON súbory sa zapisujú bezpečne
(najprv `.tmp`, potom výmena), takže pád počas zápisu ich nepoškodí.

---

## 7. Kam idú upozornenia

| Čo | Kam |
|---|---|
| odpoveď na hlas / terminál | hlas na Victuse + toast |
| odpoveď na web | web chat (+ hlas, ak je `[x] nahlas`) |
| odpoveď na Discord DM | Discord DM |
| pripomienka, keď som pri PC | hlas na Victuse |
| pripomienka, keď som AFK alebo je Victus vypnutý | Discord kanál `#reminders` s @pingom (záložne ntfy) |
| rozvrh, zmeny, učebňa | Discord kanál `#reminders` (záložne ntfy) |
| návrh nového faktu | Discord kanál `#memory` |

Všetky správy zo všetkých kanálov sa zároveň ukladajú do **chat feedu** (`partials/chat_feed.json`),
takže webový chat ukazuje celý rozhovor bez ohľadu na to, odkiaľ prišiel.

---

## 8. Dôležité rozhodnutia a prečo

| Rozhodnutie | Prečo |
|---|---|
| Uhol autonómnej správy vyberá kód, nie model | rovnaký prompt = model vyberá stále to isté |
| Hľadanie rozhoduje samostatné krátke volanie (NONE / SEARCH) | 8B model nepoužíva tagy v odpovedi spoľahlivo a TTS by vyslovilo vetu skôr, než by prišiel tag |
| Fakty cez schránku s citátom a schválením | prísny prompt neukladal nič, voľný ukladal odpad; kód vie overiť citát, model nie |
| Rozvrh s vypočítanou „prvou hodinou zajtra“ | malý model si mýlil dnes a zajtra |
| Markdown od Midori sa neobmedzuje, iba sa prekladá | v termináli farby, pre hlas a toast čistý text (`md_format`) |
| API iba pre Tailscale | internátna Wi-Fi nesmie vedieť rozprávať mojím PC |
| OpenRouter ako záloha všade | Midori má odpovedať, aj keď je notebook vypnutý alebo hrám |
