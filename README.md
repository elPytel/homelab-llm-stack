# Homelab llm stack

- [Homelab llm stack](#homelab-llm-stack)
  - [Architektura](#architektura)
  - [WebUI](#webui)
  - [Instalace](#instalace)
  - [Modely](#modely)
    - [Doporučené modely](#doporučené-modely)
    - [Ostatní modely](#ostatní-modely)
    - [Smazání staženého modelu](#smazání-staženého-modelu)
  - [Automatické spouštění](#automatické-spouštění)
    - [Kontrola stavu a diagnostika](#kontrola-stavu-a-diagnostika)
  - [Přidání dalších uživatelů](#přidání-dalších-uživatelů)
    - [Povolení modelů pro běžné uživatele (Globální nastavení)](#povolení-modelů-pro-běžné-uživatele-globální-nastavení)


Docker files pro spouštění LLM (Large Language Model) stacku v domácím prostředí.

Produční HW: Bazzite VM s passtrough GTX 1070 Ti (8 GB VRAM) a 16 GB RAM.

Testovací HW: P330 i5-8500T s 24 GB RAM (CPU režim).

## Architektura
Jako backend pro modely jsme vybrali kombinaci **Ollama (backend) + Open WebUI (frontend)**:

```txt
┌────────────────────────────────────────────────────────┐
│  Bazzite VM (s passthrough GTX 1070 Ti)                │
│                                                        │
│  ┌──────────────────────┐    ┌──────────────────────┐  │
│  │ Sunshine / Steam     │    │ Ollama (Docker/Podman│  │
│  │ (aktivní při hraní)  │    │ kontejner s GPU)     │  │
│  └──────────────────────┘    └──────────▲───────────┘  │
│                                         │ API: 11434   │
│                              ┌──────────┴───────────┐  │
│                              │ Open WebUI           │  │
│                              │ (web pro síť :3000)  │  │
│                              └──────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

## WebUI

WebUI je dostupné na adrese: [http://localhost:3000](http://localhost:3000)

Nebo na adrese stroje v lokální síti kde je stack spuštěný.

## Instalace

Instalaci a první spuštění provede Makefile jediným příkazem:

```bash
make
```

Příkaz postupně:

1. Spustí `install.sh`, který podle distribuce nainstaluje potřebné závislosti:
  - Debian/Ubuntu: Docker, Docker Compose plugin, Make a cURL.
  - Bazzite/Fedora: Podman a `podman-compose` pomocí `rpm-ostree`, pokud chybí.
2. Vytvoří `.env` z `.env.example` a připraví adresáře `config/ollama/` a `config/open-webui/`.
3. Zkontroluje dostupnost NVIDIA GPU pomocí `nvidia-smi`. Pokud je GPU dostupná, přidá `compose.gpu.yml` a spustí Ollamu s GPU akcelerací.
4. Stáhne image `docker.io/ollama/ollama:latest` a `ghcr.io/open-webui/open-webui:latest` a spustí kontejnery na pozadí.
5. V kontejneru Ollama ověří a případně stáhne modely uvedené v Makefile.

Na Bazzite může instalace Podmanu nebo `podman-compose` vyžadovat restart systému. Po restartu spusť instalaci znovu:

```bash
make
```

Po úspěšném dokončení je WebUI dostupné na [http://localhost:3000](http://localhost:3000). První spuštění může trvat déle kvůli stažení image a modelů.

> [!tip]
> Chvíli to může trvat než poprvé WebUI naběhne, dejte mu čas (pár minut).

## Modely

Seznam modelů je v proměnné `MODELS` v [Makefile](Makefile). Chybějící modely stáhne `make up` nebo samostatně `make ensure-models`.

### Doporučené modely

| Model | Velikost | Na co |
|---|---|---|
| `qwen3.5:9b` | asi 6,6 GB | Hlavní model na chat, nástroje a obrázky |
| `qwen3.5:4b` | asi 3,3 GB | Rychlé dotazy, na P330 (CPU) nebo když chceš šetřit VRAM |

Na GTX 1070 Ti (8 GB VRAM) zabere `qwen3.5:9b` většinu paměti. S delším kontextem nebo při současném hraní se část modelu může přesunout do RAM a odpovědi se zpomalí. Skutečné rozložení mezi GPU a CPU ukáže `ollama ps` uvnitř kontejneru:

```bash
docker exec ollama ollama ps   # na Bazzite: podman exec ollama ollama ps
```

> [!note]
> Qwen3.5 potřebuje novější verzi Ollamy. Pokud stažení skončí chybou kvůli staré verzi, aktualizuj image (`docker compose pull` nebo `podman-compose pull`) a spusť `make up` znovu.

### Ostatní modely

S podporou pro volání funkcí (nástrojů):
- `ministral-3:8b`: Instruktorová verze Mistralu 8B s podporou pro volání funkcí.
- `mistral:instruct`: Oficiální novější Mistral 7B (v0.3). Na P330 zabere cca 5,5 GB RAM, na GTX 1070 Ti se vejde celý do VRAM a zbyde místo pro kontext.
- `olmo-3:7b-instruct-q4_K_M`: FOSS model od Allen Institute zaměřený na transparentnost vah a datasetů.
- `qwen2.5-coder:7b`: Model zaměřený na programování.

Bez podpory pro volání funkcí (webUI vyhodí chybu `does not support tools`):

- `mistral:7b-instruct-q4_K_M`: Starší instruktážní verze Mistralu bez formátu pro volání funkcí.
- `zephyr:7b-beta-q4_K_M`: Komunitní fine-tune původního Mistralu 7B laděný na přirozenou konverzaci (DPO).

### Smazání staženého modelu

`make list` si kontejner Ollama v případě potřeby spustí sám. Na Bazzite použij místo `docker` příkaz `podman`.

1. Vypiš stažené modely a jejich velikosti:
   ```bash
   make list
   ```
2. Smaž model podle přesného názvu z výpisu (včetně tagu za dvojtečkou):
   ```bash
   docker exec ollama ollama rm zephyr:7b-beta-q4_K_M
   ```
3. Odeber model i z proměnné `MODELS` v [Makefile](Makefile), jinak ho příští `make up` stáhne znovu.

## Automatické spouštění

V Bazzite (který je postavený na atomické Fedoře s immutable kořenem) je standardem pro orchestraci kontejnerů bez root práv **systemd user service** s **Podmanem** nebo **Docker Compose**.

Nejčistší a nejspolehlivější sysadmin cesta pro Bazzite je vytvořit systemd unitu pod vaším uživatelem. Ta zajistí, že se stack nastartuje ihned po bootu virtuálky.

Tento příkaz vytvoří systemd unitu a rovnou ji nastartuje:

```bash
make systemd-install
```

> [!tip]
> Součástí je automatická kontrola změn v repu a `git pull`. 

### Kontrola stavu a diagnostika

Zda se stack správně zavedl a jaké má logy, zkontrolujete standardními příkazy:

```bash
# Stav služby
systemctl --user status ai-stack.service

# Sledování logů při bootu
journalctl --user -u ai-stack.service -f
```

Při každém dalším startu Bazzite systemd automaticky zavolá `make up`, Makefile detekuje přítomnost NVIDIA karty a Ollama s WebUI okamžitě naběhnou s GPU akcelerací.

## Přidání dalších uživatelů

### Povolení modelů pro běžné uživatele (Globální nastavení)

1. Přihlaste se do Open WebUI pod svým Admin účtem.
2. Vlevo dole klikni na svůj Profil -> Administrátorský panel (Admin Panel).
3. Přejděte do záložky Nastavení (Settings) -> Modely (Models).
4. Zkontroluj nastavení Viditelnost modelů (Model Visibility).