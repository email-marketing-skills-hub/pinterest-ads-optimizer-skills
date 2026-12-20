# Pinterest Ads Optimizer - Automations.app

**If these skills were useful, please give this repo a star ⭐.**

![Pinterest Ads Optimizer cover: 12 read-only skills](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 read-only Pinterest Ads skills for campaign audits, creative, keywords, Shopping, Performance+, attribution, budget pacing, and testing. Start with a sanitized Pinterest Ads Manager export or aggregate report. No account connection is required. This pack does not publish ads, edit campaigns, connect accounts, install tags, or spend money.

## Install

Download the repository ZIP and extract it, or clone it locally. Point Claude Code to the complete extracted folder:

```bash
git clone https://github.com/email-marketing-skills-hub/pinterest-ads-optimizer-skills.git
claude --plugin-dir ./pinterest-ads-optimizer-skills
````

In Claude Code, try `/pinterest-ads-optimizer-skills:pinterest-ads-campaign-audit`. Other [Agent Skills](https://agentskills.io/specification) hosts can install complete folders from `skills/` using their documented method.

## Try it

> Compare Pinterest Ads for two complete weeks. Did outbound traffic actually improve, and what should I check before reallocating budget?

See the [worked example](examples/outbound-traffic-review.md).

## Skills

| Skill | Use it to |
| --- | --- |
| [Campaign audit](skills/pinterest-ads-campaign-audit/SKILL.md) | Audit Pinterest Ads campaign and ad group performance against the business objective. |
| [Outbound traffic](skills/pinterest-ads-outbound-traffic/SKILL.md) | Analyze Pinterest outbound clicks, Pin clicks and on-site sessions without mixing them. |
| [Creative review](skills/pinterest-ads-creative-review/SKILL.md) | Review Pinterest ad creative, copy and landing-page alignment; draft concepts to test. |
| [Keyword targeting](skills/pinterest-ads-keyword-targeting/SKILL.md) | Group Pinterest Ads keywords by intent and review proposed negative keywords. |
| [Audience and placement](skills/pinterest-ads-audience-placement/SKILL.md) | Diagnose Pinterest audience and placement performance from comparable ad group reporting. |
| [Attribution comparison](skills/pinterest-ads-attribution/SKILL.md) | Reconcile Pinterest Ads conversion and revenue reporting with GA4 or aggregate order data. |
| [Conversion measurement](skills/pinterest-ads-conversion-measurement/SKILL.md) | Diagnose Pinterest tag or conversion-event measurement and duplicate reporting using sanitized evidence. |
| [Catalog and Shopping ads](skills/pinterest-ads-catalog-shopping/SKILL.md) | Review Pinterest Catalogs, product groups and Shopping ads for practical feed or merchandising fixes. |
| [Budget pacing](skills/pinterest-ads-budget-pacing/SKILL.md) | Review Pinterest Ads budget pacing and propose capped budget scenarios without changing spend. |
| [Performance+ review](skills/pinterest-ads-performance-plus/SKILL.md) | Compare Pinterest Performance+ and custom campaigns without assuming automation caused the result. |
| [Seasonal planning](skills/pinterest-ads-seasonal-planning/SKILL.md) | Plan Pinterest Ads offers and creative around category seasonality and Pinterest Trends. |
| [A/B test planning](skills/pinterest-ads-ab-test/SKILL.md) | Design or interpret a Pinterest Ads split test for creative, targeting or optimization. |

Independent skills pack, not affiliated with or endorsed by Pinterest. Keep credentials and personal data out of prompts.
