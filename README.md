# Stateful App for Claude

Stateful brings property management, accounting and investor reporting together for landlords, flippers, builders and developers. Keep separate books for LLCs or individual owners and track each property’s costs. This plugin connects Claude to one Stateful workspace through the remote MCP server at https://withstateful.com/mcp.

Version 2.1.0 is prepared for Stateful's 110-tool cash-accounting and secure-onboarding candidate. Source version is not evidence of deployment or directory approval. Claude can inspect full journal lines, the general ledger, trial balance, financial statements, paginated bank transactions, property GL basis, documents, leases, reconciliation and investor reports.

Supported preview and commit workflows cover the chart of accounts, acquisitions and sales, transaction coding/posting, reconciliation, fixed assets and depreciation, rental accounting, vendors and invoices, partner capital, period close and workspace permissions. Review the complete preview and explicitly approve before saving. Atomic batches and durable operation receipts protect retries. Posted journal history stays immutable; supported corrections are auditable.

A property disposal workflow inspects closing statements, matches real bank wires, reconciles cost basis, prepares a complete accounting plan and verifies statements, investor held/sold status and the rent roll. It does not initiate a sale or send funds. Already-posted bank cash must not be posted twice.

One connection covers one workspace. Existing connections need renewed consent for new write scopes. Capabilities, entity grants, MFA and period locks still apply. K-1 output is a worksheet, not a filed tax return. Co-owned property sales, corrected sale wires, coordinated reversal of completed sales or paid subledgers, paid invoice credits/refunds and some administration remain unsupported. Document extraction requires server configuration; original documents must be inspected and extracted fields reviewed.

## Install

In the Claude desktop app:

1. In Claude, open Connectors and choose Add custom connector.
2. Follow the prompts to sign in. The server URL is https://withstateful.com/mcp.
3. Open a chat and ask Claude to use Stateful.

Stateful will ask you to authorize a small set of tools the first time you use it.

On the web, the install button on https://withstateful.com/connectors prefills the connector name Stateful and the server URL. You still review those values and follow the prompts to sign in.

In Claude Code, add this marketplace and install the plugin:

```text
/plugin marketplace add sundeep868/stateful-claude-plugin
/plugin install stateful-app@stateful
```

Sign in with your Stateful account and choose one workspace. One connection is one workspace. Connect again to use another. There is no client secret to paste. Claude registers itself and sends you to Stateful.

The Claude plugin is named **Stateful App** (`stateful-app`) to distinguish it from unrelated plugins. The publisher label is `withstateful.com` so the directory can distinguish it from an unrelated author also named Stateful. The marketplace remains `stateful`; the server endpoint and workspace authorization are unchanged. Existing users of the earlier `stateful` plugin entry should install the new entry explicitly. Directory review and publication are separate from this source release.

## Skills

- `get-started` guides new or returning users through secure account setup, connection, workspace discovery, approval and verification. Ask Claude: “Help me set up Stateful for my properties, accounting and investor reports.” Account creation, verification, billing and bank authentication stay in Stateful; return to the same chat to continue.
- `monthly-close` reads the month's profit and loss, balance sheet, cash flow, and items still in review.
- `rent-check` reads the rent roll and outstanding rent, and records a ledger payment only after you confirm.
- `k1-prep` reads capital accounts and the K-1 worksheet for one LLC and tax year.

The onboarding guide is generated in the [Stateful application repository](https://github.com/sundeep868/Stateful) from `integrations/openai-plugin/skills/get-started/SKILL.md`. Run `node scripts/ops/sync-agent-onboarding.mjs` there and copy the resulting Claude skill into this repository for a plugin release. The public guide at https://withstateful.com/skills.md is deployed with the application. A source change does not publish a directory update.

## Privacy and support

Questions and confirmed writes go to the Stateful workspace you connect. The privacy policy is https://withstateful.com/privacy. The terms are https://withstateful.com/terms. Write support@withstateful.com or use https://withstateful.com/support. Do not send sign-in codes or bank login details.

Start free with up to 2 doors and 2 entities, with no card required. Free includes chat accounting within those existing limits. Larger workspaces can use the existing Investor or Enterprise plans through owner-approved hosted checkout. Current pricing and workspace eligibility at https://withstateful.com/pricing take precedence. Invited investors do not need another paid plan to view shared reports.

For a potential deal, the free flip and investment-memo tools at https://withstateful.com/try do not require a paid workspace. Try one complete analysis as a guest; sign in to save and keep using both tools. These web tools do not post to the books and are not exposed through MCP. Claude can help plan setup before a connector is available.

![Stateful](./icon.png)
