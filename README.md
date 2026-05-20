# SMB Workflows Router — Meta Agent Skill

> The entry point for SMB owners. Diagnoses what you actually need, then routes to the right specialist skill.

A Claude / Cursor / Codex / Copilot **meta-skill** for small-business owners who describe problems in symptoms ("my numbers don't add up", "I'm overwhelmed") rather than specifics.

## The problem this solves

SMB problems span multiple domains. A "customer hasn't paid" problem touches CRM, accounting, and contracts all at once. SMB owners don't know which specialist skill they need — they just know they're stuck.

This skill diagnoses, prioritizes, and routes.

## Install

```bash
# Install this router alone
npx skills add fengyiqicoder/smb-workflows-router

# Or install the full SMB stack at once
npx skills add fengyiqicoder/smb-workflows-router \
                  fengyiqicoder/quickbooks-month-end-close \
                  fengyiqicoder/paypal-stripe-reconciliation \
                  fengyiqicoder/hubspot-pipeline-cleanup \
                  fengyiqicoder/docusign-contract-extractor \
                  fengyiqicoder/m365-meeting-prep \
                  fengyiqicoder/gmail-receipt-tracker
```

## Quick start

Say things like:
> "I need help running my business"
>
> "I'm behind on everything"
>
> "Help me get organized"
>
> "I don't know where to start"

The router will do a **5-minute triage** and recommend the right specialist skill.

## The 5-minute triage

Four questions, 1-10 pain scoring:

1. **Money clarity** — Do you know your cash position TODAY?
2. **Customer pipeline** — Could you predict next month's revenue ±20%?
3. **Compliance** — Are taxes / payroll / required filings current?
4. **Operations** — Could you take a 2-week vacation safely?

Highest-pain area → matching specialist skill.

## Specialist skills it routes to

| Symptom | Routes to |
|---------|-----------|
| "Books don't match the bank" | [quickbooks-month-end-close](https://github.com/fengyiqicoder/quickbooks-month-end-close) |
| "Stripe payouts off" | [paypal-stripe-reconciliation](https://github.com/fengyiqicoder/paypal-stripe-reconciliation) |
| "Pipeline is a mess" | [hubspot-pipeline-cleanup](https://github.com/fengyiqicoder/hubspot-pipeline-cleanup) |
| "Should I sign this?" | [docusign-contract-extractor](https://github.com/fengyiqicoder/docusign-contract-extractor) |
| "Prep for my meeting" | [m365-meeting-prep](https://github.com/fengyiqicoder/m365-meeting-prep) |
| "Find my receipts" | [gmail-receipt-tracker](https://github.com/fengyiqicoder/gmail-receipt-tracker) |

## Common combination workflows

The router knows when problems need multiple specialists:

- **"Get me ready for tax time"** → receipt tracker → reconciliation → close
- **"Pre-fundraise"** → close → pipeline cleanup → meeting prep
- **"Pre-acquisition diligence"** → close → reconciliation → contract review → pipeline

## Who this is for

- **First-time SMB owners** who don't know where to start
- **Founders** in operator-overload mode
- **Anyone overwhelmed** by simultaneous business problems

## License

MIT.
