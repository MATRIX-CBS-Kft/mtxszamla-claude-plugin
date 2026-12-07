# MTX Számla – Claude Code plugin

A Claude Code plugin for [MTX Számla](https://mtxszamla.hu), a Hungarian online invoicing service. The plugin provides access to invoicing for one company through the MTX Számla MCP server (`https://mtxszamla.hu/mcp`).

Claude Code can view the company's invoicing settings, search partners and products, add partners, and create and edit invoice drafts, including corrective and cancellation invoice drafts. It can retrieve and list invoices and, with a live connection, look up outgoing invoices issued in other software and downloaded from the Hungarian tax authority (NAV).

Issuing an invoice and emailing it each require a preview and explicit confirmation. When an invoice is issued, it receives an invoice number and automatic reporting to NAV is queued, except for the demo company.

Magyar változat: [README.md](README.md)

## Installation

Run the following commands in Claude Code:

```
/plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin
/plugin install mtx-szamla@mtxszamla
```

Or from the command line:

```
claude plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin
claude plugin install mtx-szamla@mtxszamla
```

When the plugin is enabled, Claude Code asks for your **MTX Számla MCP key**.

## Creating an MCP key

1. In MTX Számla, the company administrator opens the **MCP** tab under **System → API connections** and enables **MCP access for this company**. This setting is off by default.
2. On the same tab, click **Create MCP key**. The key is displayed only once: enter it in Claude Code's dedicated key prompt.

## Important: use a TEST key first

- **Use a TEST key for your first trial.** A new MCP key defaults to TEST mode. Test invoices are reported only to the NAV test system (the demo company's invoices are not reported at all), and no invoice emails are sent.
- **For a live key, we recommend enabling “Client test mode (draft invoices only)”** under System → API connections. Invoices can then be prepared as drafts only, without invoice numbers, NAV reporting, or invoice emails. Disabling the setting allows the live key to issue invoices again, provided the connection has permission to do so.
- **Claude Code keeps the key in its secure credential store.** The key is not saved in the plugin files or repository, or included in the conversation. The plugin sends it only in the `Authorization` header of the MCP request.
- **Issuing an invoice and emailing it each require explicit confirmation.** By default, live connections also require the company administrator’s approval in MTX Számla to issue or email invoices. Issuance is irreversible: the invoice receives its number, and NAV reporting is queued, except for the demo company. An issued invoice can only be corrected with a corrective invoice (helyesbítő számla) or a cancellation invoice (sztornó).

## Usage

The plugin includes an invoicing guide (skill). It guides Claude through retrieving company settings, checking the mode, finding the partner, creating a draft, presenting a preview, obtaining confirmation, and issuing the invoice.

Invoke the skill with `/mtx-szamla:mtx-invoicing`, or simply ask Claude to issue an invoice with MTX Számla.

## Security

The security brakes are enforced by the MTX Számla server, so Claude cannot bypass them:

- The plugin shows a preview before issuing or emailing an invoice. Both actions
  require a separate confirmation.
- By default, live connections also require a company administrator to approve
  issuing and emailing invoices in MTX Számla, confirming with a password or a hardware key.
- Issuance is protected by limits, an amount range, automatic suspension and an emergency
  brake; invoices can only be emailed to the partner's stored address.
- The connection can be suspended or revoked at any time on the *API connections* page of MTX
  Számla; every call is recorded in the Request log.

Details: [MCP integration, 12. Security](https://github.com/MATRIX-CBS-Kft/mtxszamla-docs/blob/main/mcp/mcp-integration.en.md).

## Legal information

- [Terms of service (ÁSZF)](https://mtxszamla.hu/aszf)
- [Privacy notice](https://mtxszamla.hu/adatkezeles)
- [Publisher details and contact](https://mtxszamla.hu/impresszum)

Publisher: MATRIX CBS Kft. · [mtxszamla.hu](https://mtxszamla.hu) · License: MIT
