# MTX Számla – Claude Code bővítmény

Az [MTX Számla](https://mtxszamla.hu) magyar online számlázó szolgáltatás bővítménye a Claude Code-hoz. A bővítménnyel a Claude Code az MTX Számla MCP-szerverén (`https://mtxszamla.hu/mcp`) keresztül egy cég számlázásán dolgozhat: partnert és terméket keres, új partnert vesz fel, számla-, helyesbítő és sztornó piszkozatot készít, piszkozatot módosít, számlákat kér le és listáz, megnézi a más programban kiállított, a NAV-ból letöltött számlákat, majd előnézet és az Ön jóváhagyása után kiállítja, illetve e-mailben elküldi a számlát. A kiállított számla automatikus NAV-adatszolgáltatással jár.

English version: [README.en.md](README.en.md)

## Telepítés

A Claude Code-ban:

```
/plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin
/plugin install mtx-szamla@mtxszamla
```

Vagy a parancssorból:

```
claude plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin
claude plugin install mtx-szamla@mtxszamla
```

Telepítés után a Claude Code bekéri az **MTX Számla MCP-kulcsot**.

## Az MCP-kulcs beszerzése

1. Az MTX Számlában a cég adminisztrátora kapcsolja be az MCP-hozzáférést: **Rendszer → API-kapcsolatok → MCP fül**, az **MCP-hozzáférés ennél a cégnél** kapcsoló (alapértelmezés: kikapcsolva).
2. Ugyanezen a fülön kattintson az **MCP-kulcs létrehozása** gombra. A kulcs **egyszer** jelenik meg, ezért azonnal adja meg a Claude Code kérésére.

## Fontos: először TESZT kulccsal próbálja ki

- **Az első kipróbáláshoz TESZT kulcsot adjon meg.** TESZT módban a számlák csak a NAV tesztrendszerébe kerülnek, és számlaküldő e-mail nem megy ki. A kulcs alapértelmezett módja az MCP-kulcs létrehozásakor TESZT.
- **Éles módban ajánlott a „Kliens-tesztmód (számla csak piszkozat)” beállítás bekapcsolása** a kulcson (Rendszer → API-kapcsolatok): ilyenkor a számla kizárólag piszkozatként készülhet el, sorszám, NAV-beküldés és számlaküldés nélkül. A tesztelés végén kikapcsolva ugyanez a kulcs élesben számláz.
- **A kulcs a Claude Code biztonságos hitelesítőadat-tárolójában marad.** Nem kerül a repóba, és nem kerül a beszélgetésbe sem: a bővítmény a kulcsot csak a kérés `Authorization` fejlécében küldi el.
- **A kiállítás és az e-mail-küldés mindig kifejezett jóváhagyást kér.** A kiállított számla sorszámot kap, és elindul a NAV-adatszolgáltatás; ez nem vonható vissza, javítani csak helyesbítő számlával vagy sztornóval lehet.

## Használat

A bővítmény tartalmaz egy skillt is, amely előírja a biztonságos menetet (cégadatok lekérése, üzemmód ellenőrzése, partner, piszkozat, előnézet, jóváhagyás, kiállítás). Kérheti a nevével is: `/mtx-szamla:mtx-invoicing`, vagy egyszerűen kérje a Claude-tól, hogy állítson ki számlát az MTX Számlával.

## Jogi tájékoztatók

- [Általános szerződési feltételek](https://mtxszamla.hu/aszf)
- [Adatkezelési tájékoztató](https://mtxszamla.hu/adatkezeles)
- [Impresszum és elérhetőség](https://mtxszamla.hu/impresszum)

Kiadó: MATRIX CBS Kft. · [mtxszamla.hu](https://mtxszamla.hu)
