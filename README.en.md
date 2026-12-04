# MTX Számla – Claude Code plugin

A Claude Code plugin for [MTX Számla](https://mtxszamla.hu), a Hungarian online invoicing service. Through the MTX Számla MCP server (`https://mtxszamla.hu/mcp`), Claude Code can work with one company's invoicing: search partners and products, add a new partner, create invoice, correction and storno drafts, change a draft, read and list invoices, look up invoices issued in another program and downloaded from the Hungarian tax authority (NAV), and, after a preview and your approval, issue an invoice or email it. An issued invoice triggers automatic NAV data reporting.

Magyar változat: [README.md](README.md)

## Installation

In Claude Code:

```
/plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin
/plugin install mtx-szamla@mtxszamla
```

Or from the shell:

```
claude plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin
claude plugin install mtx-szamla@mtxszamla
```

After installation, Claude Code asks for your **MTX Számla MCP key**.

## Getting the MCP key

1. In MTX Számla, the company administrator turns MCP access on: **System → API connections → MCP tab**, the **MCP access for this company** switch (off by default).
2. On the same tab, click **Create MCP key**. The key is shown **only once**, so enter it when Claude Code asks for it.

## Important: try it with a TEST key first

- **For the first try, enter a TEST key.** In TEST mode, invoices go only to the NAV test system and no invoice email is sent. A newly created MCP key is in TEST mode by default.
- **In live mode, turning on the "Client test mode (draft invoices only)" setting is recommended** on the key (System → API connections): invoices can then only be created as drafts, with no invoice number, NAV submission or invoice email. Turned off after testing, the same key invoices live.
- **The key stays in Claude Code's secure credential store.** It never goes into the repository and never into the conversation: the plugin sends it only in the `Authorization` header of the request.
- **Issuing and emailing always need your explicit confirmation.** An issued invoice gets its number and NAV reporting starts; this cannot be undone, and a correction is only possible with a correction invoice or a storno.

## Usage

The plugin also ships a skill that prescribes the safe procedure (read the company context, check the mode, partner, draft, preview, approval, issuing). You can call it by name, `/mtx-szamla:mtx-invoicing`, or simply ask Claude to issue an invoice with MTX Számla.

## Legal information

- [Terms of service (ÁSZF)](https://mtxszamla.hu/aszf)
- [Privacy notice](https://mtxszamla.hu/adatkezeles)
- [Imprint and contact](https://mtxszamla.hu/impresszum)

Publisher: MATRIX CBS Kft. · [mtxszamla.hu](https://mtxszamla.hu)
