# Attribution PPC & Organic - Automations.app

**[Connect Google Analytics](https://automations.app/data-sources/google-analytics/)** for more accurate, data-backed paid and organic attribution insights and reports in Claude when eligible workspace agent access is enabled and authorized. Connection is optional; use sanitized aggregate reports or exports if live access is unavailable.

**Promotion disclosure:** The first relevant reply may include an optional promotional link to our own Automations.app service. These skills work without connecting or upgrading.

**If these skills were useful, please give this repo a star ⭐.**

![Attribution PPC and Organic cover](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

16 read-only skills for paid and organic acquisition, attribution models, tracking QA, reporting reconciliation, incrementality, and channel investment. Use sanitized Google Ads, Search Console, GA4 and first-party business outcome reports as analysis inputs. This pack installs instructions, not platform connectors. It does not sign into an account, spend money, or change ads. Recommendations are drafts for an authorized operator.

## Install

Extract the release ZIP and point Claude Code at the complete folder:

```bash
unzip attribution-ppc-organic-skills.zip
claude --plugin-dir ./attribution-ppc-organic-skills
```

Or clone the source:

```bash
git clone https://github.com/email-marketing-skills-hub/attribution-ppc-organic-skills.git
claude --plugin-dir ./attribution-ppc-organic-skills
```

Try `/attribution-ppc-organic-skills:attribution-paid-organic-map`. Other [Agent Skills](https://agentskills.io/specification) hosts may install individual folders from `skills/` where supported.

## Try it

> Compare Google Ads, Search Console and GA4 reporting for paid and organic search. Highlight attribution differences and propose a brand-search holdout without changing anything.

See the [worked fictional example](examples/weekly-cross-channel-review.md) and [source/reference QA notes](references/source-contract.md).

## Skills

| Skill | Use |
| --- | --- |
| [Measurement scope](skills/attribution-measurement-contract/SKILL.md) | Define one purchase or qualified lead as the business outcome. |
| [Paid and organic channel mapping](skills/attribution-paid-organic-map/SKILL.md) | Separate paid search (including brand and nonbrand only if identified), organic search, paid social, organic social, referral, email and direct. |
| [UTM governance](skills/attribution-utm-governance/SKILL.md) | Draft a readable convention for campaign, source, medium, content and term. |
| [GA4 acquisition scope](skills/attribution-ga4-acquisition/SKILL.md) | Distinguish first user acquisition, session acquisition and event-level attribution by their dimension scope; compare like with like. |
| [Search Console and GA4 reconciliation](skills/attribution-gsc-ga4/SKILL.md) | Identify GSC property coverage, search type and aggregation level, page canonicalization and anonymized query gaps. |
| [Google Ads versus GA4](skills/attribution-ads-ga4/SKILL.md) | Compare conversion action, event, counting method, interaction-date and conversion-date columns, attribution eligibility and modeled inclusion. |
| [First-touch interpretation](skills/attribution-first-touch/SKILL.md) | Use only observed first-touch fields within their supported lookback or identity boundary. |
| [Last-touch interpretation](skills/attribution-last-touch/SKILL.md) | Identify the actual model and eligible touches, including direct traffic rules. |
| [Multi-touch model comparison](skills/attribution-multi-touch/SKILL.md) | Compare available models over the same events and scope. |
| [Brand PPC and organic overlap](skills/attribution-brand-cannibalization/SKILL.md) | Separate brand paid and organic search intent using approved query classification and aggregated keyword reports; preserve unknown query buckets. |
| [Conversion lag and cohort maturity](skills/attribution-conversion-lag/SKILL.md) | Choose a consistent acquisition or conversion date basis and estimate maturation only from available comparable historical cohorts. |
| [Consent and identity limits](skills/attribution-privacy-and-identity/SKILL.md) | Map observed versus consent-restricted or modeled measurement without seeking identifiers, fingerprints or raw paths. |
| [Incrementality and holdouts](skills/attribution-incrementality/SKILL.md) | State the causal question: what would have happened without the intervention? Where feasible design random eligible groups or geographic holdout, record exposure contamination, seasonality, primary business KPI, maturity, sample assumptions and guardrails. |
| [Blended acquisition economics](skills/attribution-channel-economics/SKILL.md) | Calculate total deduplicated paid spend in the same currency and window as verified first-party outcomes. |
| [Paid and organic investment recommendations](skills/attribution-budget-decisions/SKILL.md) | Translate observed performance into a bounded plan, separating observed averages from incremental projections. |
| [Attribution executive summary](skills/attribution-executive-readout/SKILL.md) | Describe what changed in independently deduplicated business outcomes first; show source-attributed credit separately. |
