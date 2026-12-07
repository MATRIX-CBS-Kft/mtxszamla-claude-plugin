# MTX Számla (mtx-szamla)

## Magyar

Claude Code-bővítmény magyar, NAV-adatszolgáltatással járó számlák kiállításához, lekérdezéséhez és e-mailes küldéséhez az MTX Számla MCP-szerverén (`https://mtxszamla.hu/mcp`) keresztül.

Telepítés: futtassa a `/plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin`, majd a `/plugin install mtx-szamla@mtxszamla` parancsot.

Az első próbához **TESZT-kulcsot** adjon meg. Éles kulcsnál a „Kliens-tesztmód (számla csak piszkozat)” beállítás ajánlott.

A kulcs a Claude Code biztonságos hitelesítőadat-tárolójában marad; nem kerül a bővítmény fájljaiba, a kódtárba vagy a beszélgetésbe. A számla kiállításához és e-mailes küldéséhez külön-külön kifejezett jóváhagyás szükséges. Éles kapcsolaton alapértelmezés szerint a kiállításhoz és a küldéshez a cég adminisztrátorának jóváhagyása is szükséges az MTX Számlában.

Részletes útmutató (kulcs létrehozása, éles üzemmód, jogi tájékoztatók): [README.md](../../README.md).

## English

A Claude Code plugin for issuing, retrieving, and emailing Hungarian invoices with NAV reporting through the MTX Számla MCP server (`https://mtxszamla.hu/mcp`).

To install, run `/plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin`, then `/plugin install mtx-szamla@mtxszamla`.

Use a **TEST key** for your first trial. For a live key, we recommend enabling “Client test mode (draft invoices only)”.

Claude Code keeps the key in its secure credential store; it is not saved in the plugin files or repository, or included in the conversation. Issuing an invoice and emailing it each require explicit confirmation. By default, live connections also require the company administrator’s approval in MTX Számla to issue or email invoices.

For the full guide (key creation, live mode, and legal information), see [README.en.md](../../README.en.md).
