# MTX Számla – Claude Code-bővítmény

Az [MTX Számla](https://mtxszamla.hu) magyar online számlázó szolgáltatás bővítménye a Claude Code-hoz. A bővítmény az MTX Számla MCP-szerverén (`https://mtxszamla.hu/mcp`) keresztül egy cég számlázásához biztosít hozzáférést.

A Claude Code lekérheti a cég számlázási beállításait, partnereket és termékeket kereshet, új partnert vehet fel, valamint számlapiszkozatokat készíthet és módosíthat, beleértve a helyesbítő és a sztornószámlák piszkozatait is. Lekérheti és listázhatja a számlákat, éles kapcsolattal pedig a más programban kiállított, NAV-ból letöltött kimenő számlákat is.

A számla kiállításához és e-mailes küldéséhez külön-külön előnézet és kifejezett jóváhagyás szükséges. A kiállításkor a számla sorszámot kap, és a rendszer sorba állítja az automatikus NAV-adatszolgáltatást, a demó cég kivételével.

English version: [README.en.md](README.en.md)

## Telepítés

A Claude Code-ban futtassa a következő parancsokat:

```
/plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin
/plugin install mtx-szamla@mtxszamla
```

Vagy a parancssorban:

```
claude plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin
claude plugin install mtx-szamla@mtxszamla
```

A bővítmény bekapcsolásakor a Claude Code bekéri az **MTX Számla MCP-kulcsát**.

## Az MCP-kulcs létrehozása

1. A cég adminisztrátora az MTX Számlában nyissa meg a **Rendszer → API-kapcsolatok** menüpont **MCP** fülét, és kapcsolja be az **MCP-hozzáférés ennél a cégnél** beállítást. Alapértelmezés szerint ki van kapcsolva.
2. Ugyanezen a fülön kattintson az **MCP-kulcs létrehozása** gombra. A kulcs csak egyszer jelenik meg: a Claude Code erre szolgáló kulcsbekérő mezőjében adja meg.

## Fontos: először TESZT-kulccsal próbálja ki

- **Az első próbához TESZT-kulcsot adjon meg.** Az új MCP-kulcs alapértelmezés szerint TESZT üzemmódú. A tesztszámlákról csak a NAV tesztrendszere kap adatszolgáltatást (a demó cég számláiról egyáltalán nincs adatszolgáltatás), és a rendszer nem küld számlát e-mailben.
- **Éles kulcsnál javasoljuk a „Kliens-tesztmód (számla csak piszkozat)” beállítás bekapcsolását** a Rendszer → API-kapcsolatok menüpontban. Így a számlák csak piszkozatként készülhetnek el, sorszám, NAV-adatszolgáltatás és e-mailes küldés nélkül. A beállítás kikapcsolása után az éles kulccsal ismét kiállíthatók számlák, ha a kapcsolat jogosultságai ezt lehetővé teszik.
- **A kulcs a Claude Code biztonságos hitelesítőadat-tárolójában marad.** Nem kerül a bővítmény fájljaiba, a kódtárba vagy a beszélgetésbe. A bővítmény a kulcsot kizárólag az MCP-kérés `Authorization` fejlécében továbbítja.
- **A kiállításhoz és az e-mailes küldéshez külön-külön kifejezett jóváhagyás szükséges.** Éles kapcsolaton alapértelmezés szerint a kiállításhoz és a küldéshez a cég adminisztrátorának jóváhagyása is szükséges az MTX Számlában. A számla kiállítása visszafordíthatatlan: a számla sorszámot kap, és a rendszer sorba állítja a NAV-adatszolgáltatást, a demó cég kivételével. Kiállított számla csak helyesbítő számlával vagy sztornószámlával javítható.

## Használat

A bővítmény számlázási útmutatót (skillt) is tartalmaz. Ez a cégadatok lekérdezésétől és az üzemmód ellenőrzésétől a partner keresésén, a piszkozat készítésén és az előnézeten át a jóváhagyásig és a kiállításig vezeti a Claude-ot.

Az útmutató a `/mtx-szamla:mtx-invoicing` paranccsal is elindítható, vagy egyszerűen kérje meg a Claude-ot, hogy állítson ki számlát az MTX Számlával.

## Biztonság

A biztonsági fékeket az MTX Számla szervere érvényesíti, a Claude nem kerülheti meg őket:

- A bővítmény előnézetet ad a kiállítás és az e-mailes küldés előtt. Mindkét
  művelethez külön megerősítés szükséges.
- Éles kapcsolaton alapértelmezés szerint a cég adminisztrátorának is jóvá kell
  hagynia a számla kiállítását és e-mailes küldését az MTX Számlában, jelszavas vagy hardverkulcsos megerősítéssel.
- A kiállítást korlátok, összeghatár, automatikus felfüggesztés és vészfék védi; a levél csak
  a partner rögzített címére mehet.
- A kapcsolat az MTX Számla *API-kapcsolatok* oldalán bármikor felfüggeszthető vagy
  visszavonható; minden hívás szerepel a Kérés-naplóban.

Részletek: [MCP-integráció, 12. Biztonság](https://github.com/MATRIX-CBS-Kft/mtxszamla-docs/blob/main/mcp/mcp-integracio.md).

## Jogi tájékoztatók

- [Általános szerződési feltételek](https://mtxszamla.hu/aszf)
- [Adatkezelési tájékoztató](https://mtxszamla.hu/adatkezeles)
- [Impresszum és elérhetőség](https://mtxszamla.hu/impresszum)

Kiadó: MATRIX CBS Kft. · [mtxszamla.hu](https://mtxszamla.hu) · Licenc: MIT
