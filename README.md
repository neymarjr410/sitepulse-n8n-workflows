# SitePulse Digital — n8n Community Workflow Templates Pack

> Ready-to-import, zero-secret n8n workflow templates engineered for submission to the official [n8n Creator Hub](https://n8n.io/workflows/). Every template invokes our live Pay-Per-Event Apify Store APIs (`https://apify.com/sitepulsedigital`) and links organically to our free browser tools (`https://sitepulsedigital.com`) and `$49` commercial agency kit (`https://sitepulsedigital.gumroad.com/l/ai-lead-audit-kit`).

---

## Included Templates

| # | File | Monetized Apify Actors Called | Target Audience | Suggested n8n Categories |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `01_b2b_dmarc_ai_search_lead_auditor.json` | `sitepulsedigital~sitepulse-revenue-ai-auditor` (`$0.01/domain`) + `sitepulsedigital~bulk-email-deliverability-dmarc-guard` (`$0.004/domain`) | B2B Agencies, Cold Email Ops, MSPs | Sales, Lead Generation, Marketing |
| **2** | `02_saas_competitor_pricing_changelog_monitor.json` | `sitepulsedigital~saas-pricing-tier-monitor` (`$0.015/page`) + `sitepulsedigital~saas-changelog-feature-monitor` (`$0.015/product`) | SaaS Product Managers, RevOps, VCs | Product, Competitive Intelligence, Operations |
| **3** | `03_ecommerce_cro_wcag_compliance_auditor.json` | `sitepulsedigital~ecommerce-store-conversion-cro-auditor` (`$0.015/store`) + `sitepulsedigital~wcag-ada-accessibility-compliance-auditor` (`$0.015/page`) | Shopify Agencies, DTC Brands, Compliance Teams | Ecommerce, Compliance, Engineering |

---

## Submission Checklist (n8n Creator Portal)
1. Import each `.json` file into any n8n instance (`Workflows -> Import from File`).
2. Verify the Sticky Note setup card sits cleanly above the workflow canvas with zero overlapping nodes.
3. Confirm zero hardcoded credentials (every HTTP Request node uses `Authorization: Bearer {{ $env.APIFY_TOKEN }}`).
4. Submit to `https://creators.n8n.io/` with the matching title, description, and Apify Store links above.
