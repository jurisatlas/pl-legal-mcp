[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Polski**

# Oficjalne wyszukiwanie prawa i orzecznictwa dla asystenta AI — Polska (`pl-legal-mcp`)

Ten bezpłatny serwer Model Context Protocol (MCP) działający w trybie tylko do odczytu łączy wybraną aplikację AI (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) bezpośrednio z systemem ISAP/ELI Sejmu RP (`isap.sejm.gov.pl`) oraz bazami orzeczeń (SAOS i Portal Orzeczeń Sądów Powszechnych) dla **Polska**.

**Bezpłatny & Open Source (MIT) · Tylko do odczytu z oficjalnych portali · Bez kluczy API · Bez dostępu do plików prywatnych · Odinstalowanie 1 kliknięciem**

---

## Prosta instalacja (Bez programowania, bez ZIP)

> [!TIP]
> **Instalator w 1 pliku (Bez rozpakowywania ZIP):** Pobierz tylko jeden plik poniżej i kliknij dwukrotnie — automatycznie pobierze wszystkie potrzebne pliki z GitHuba w tle i otworzy okno kreatora. Pełny ZIP (`<> Code` → `Download ZIP`) jest dostępny opcjonalnie.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/pl-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/pl-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Potrzebujesz wielu krajów? Użyj **[Zunifikowanego instalatora wielokrajowego (jurisatlas/cli)](https://github.com/jurisatlas/cli)** lub **[jednolitego serwera (jurisatlas-mcp)](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Pobierz 1 plik:** Kliknij link Windows (`.bat`) lub macOS (`.command`) powyżej (albo opcjonalnie pełny ZIP).
2. **Kliknij dwukrotnie, aby uruchomić:** Instalator sam pobierze najnowsze pliki z GitHuba w tle i otworzy okno konfiguracji.
3. **Połącz aplikacje AI:** Sprawdź automatycznie wykryte programy AI (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), kliknij **Install to Selected AI Clients** i uruchom ponownie aplikację AI.

**Uwaga dla ChatGPT Desktop / Web i Claude Web:** Te aplikacje łączą się przez zdalny adres HTTPS MCP (`--transport streamable-http`, zobacz poniżej).

### Jak połączyć przez link MCP lub JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `pl-legal-mcp` via `https://github.com/jurisatlas/pl-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `pl-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Widzisz ostrzeżenie Windows SmartScreen lub macOS Gatekeeper? (Normalne i bezpieczne)</b></summary>

- **Windows (SmartScreen):** Kliknij **Więcej informacji** → **Uruchom mimo to**.
- **macOS (Gatekeeper / Sequoia):** Otwórz **Ustawienia systemowe → Prywatność i ochrona** i kliknij **Otwórz mimo to**.

</details>

**Bezpieczeństwo i odinstalowanie 1 kliknięciem:** Działa wyłącznie w trybie tylko do odczytu z publicznych rejestrów prawnych i nigdy nie czyta prywatnych dokumentów. Aby odinstalować, otwórz instalator ponownie i kliknij **Uninstall / Remove**.

---

## Wypróbuj od razu: 3 przykładowe prompty

1. > Zweryfikuj sygnaturę/akt `I CSK 123/23 or Dz.U. 2024 poz. 100` w oficjalnych rejestrach dla Polska, wskaż czy to oficjalne potwierdzenie i streść główną tezę.
2. > Wyszukaj obowiązujące przepisy i orzecznictwo dla Polska dotyczące konkretnego zagadnienia prawnego wraz z oficjalnymi linkami.
3. > Przedstaw strukturę instancji sądowych w Polska i znajdź najnowsze wyroki sądów apelacyjnych.

---

## Instancje sądowe i oficjalne źródła

| Instancja | Objęte sądy |
|:---|:---|
| **I instancja (Sądy rejonowe, okręgowe i WSA)** | Sądy Rejonowe (318 District Courts), Sądy Okręgowe (47 Regional Courts in 1st instance) & Wojewódzkie Sądy Administracyjne (16 WSA) |
| **II instancja (11 Sądów apelacyjnych)** | 11 Sądów Apelacyjnych (Warszawa, Kraków, Wrocław, Poznań, Gdańsk, Katowice, Łódź, Lublin, Białystok, Rzeszów, Szczecin) & Sądy Okręgowe (Appellate divisions) |
| **Sąd Najwyższy, NSA i Trybunał Konstytucyjny** | Sąd Najwyższy (SN), Naczelny Sąd Administracyjny (NSA) & Trybunał Konstytucyjny (TK) |

- **Sejm ELI Official REST API (api.sejm.gov.pl/eli):** [https://isap.sejm.gov.pl](https://isap.sejm.gov.pl) (`isap.sejm.gov.pl`, `dziennikustaw.gov.pl`, `sejm.gov.pl`)
- **SAOS Open API & Portal Orzeczeń Sądów Powszechnych (orzeczenia.ms.gov.pl — Rejonowe, Okręgowe & Apelacyjne):** [https://www.saos.org.pl](https://www.saos.org.pl) (`saos.org.pl`, `orzeczenia.ms.gov.pl`, `sn.pl`, `nsa.gov.pl`, `trybunal.gov.pl`)

---

<details>
<summary><b>Dokumentacja techniczna dla programistów (6 narzędzi MCP, 3 prompty, uvx, ręczny JSON i Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Poland. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Poland, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Courts of Appeal (Sądy Apelacyjne), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Poland. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Poland citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/pl-legal-mcp/archive/refs/heads/main.zip pl-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/pl-legal-mcp/archive/refs/heads/main.zip pl-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "pl-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/pl-legal-mcp/archive/refs/heads/main.zip",
        "pl-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "pl-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/pl-legal-mcp/archive/refs/heads/main.zip",
        "pl-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **To nie jest porada prawna:** JurisAtlas służy wsparciu badań prawnych. Zawsze weryfikuj treść aktów w Dzienniku Ustaw i rejestrach sądowych. Tylko `VERIFIED_OFFICIAL_RECORD` pochodzi z oficjalnego API. ([MIT License](../LICENSE))
