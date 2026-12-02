---
name: capture-workflows
description: Use to find and qualify government opportunities, make bid/no-bid decisions, research incumbents and competitors, identify teaming partners, and manage capture pipelines.
---

# GovTribe Capture Workflows

Before your first GovTribe search, reuse the search-mode guidance in this conversation. If needed, retrieve the [Choose a mode section](https://govtribe.com/docs/govtribe-for-agents/guides/choose-a-search-mode-and-write-queries#choose-a-mode) with the Documentation tool’s `article_urls` selector. Alternatively, retrieve it with `Documentation` using `collections=["govtribe-for-agents"]` and `article_names=["Choose a search mode and write queries"]`.

## Research workflows

Choose references that match the request. For follow-ups, keep the active opportunity and company context. Tailor reports to their intended audience: internal capture teams, partners or government buyers.

- **Find opportunities for our company or pipeline:** [Relevant Opportunities](references/relevant-opportunities.md).
- **Analyze an opportunity or decide whether to bid:** [Bid / No-Bid Review](references/conduct-bid-no-bid-review.md).
- **Who is the incumbent?** Read the PWS and amendments found with `Search_Government_Files` (notice ID in `federal_contract_opportunity_ids`). Check named contracts or orders with `Search_Federal_Contract_Awards` and parent vehicles with `Search_Federal_Contract_IDVs`. [Find Incumbent](references/find-incumbent-for-federal-contract-opportunity.md) covers predecessor verification.
- **Who might bid, and how do we compare?** [Likely Bidders](references/likely-bidders.md); [Black Hat Review](references/conduct-black-hat-review.md) for competitor strengths and countermoves.
- **Find or assess teaming partners:** [Likely Bidders](references/likely-bidders.md) covers capabilities and buyer access. For [expressed interest](references/team-on-an-opportunity.md), pass the federal notice’s `federal_meta_opportunity_id` in `teamable_ids` to `Search_Teaming_Interests`. Assess proposed workshare with [Past Performance Match](references/past-performance-match.md).
- **Which past performance fits this requirement?** [Past Performance Match](references/past-performance-match.md).
- **Expand into a federal buyer office:** [Federal Buyer Expansion Plan](references/federal-buyer-expansion-plan.md).
- **Create or manage pipelines and pursuits:** [Manage Pipelines and Pursuits](references/workspace-pipeline-operations.md).
- **Review pipeline progress and missing opportunities:** [Review My Pipeline](references/review-my-pipeline.md).

## Supporting references

- [Team On An Opportunity](references/team-on-an-opportunity.md): Use GovTribe teaming interests, match requests and team management.
- [Set Up Recurring Checks](references/relevant-opportunities.md#5-set-up-recurring-checks): Save useful searches or update existing monitors and their email cadence.
- [Price-to-Win Review](references/conduct-price-to-win-review.md): Apply pricing evidence from `govtribe-pricing-data` to pursuit decisions.
- [GAO Bid Protest Evidence](references/gao-bid-protest-evidence.md): Assess protest-related pursuit risk.
- **Set-aside, subcontracting-limit or other regulatory gates:** read the clause the solicitation incorporates with `Get_Regulation_Section`, in the edition the buyer applies. `govtribe-proposal-workflows` reference `references/acquisition-regulations.md` covers editions, agency deviations, supplements and citations.
- **Existing company and proposal files:** [Search_User_Files](https://govtribe.com/docs/govtribe-for-agents/tools/search-user-files-mcp-tool) for discovery; [Vector-store content retrieval](https://govtribe.com/docs/govtribe-for-agents/guides/vector-store-content-retrieval) for supporting passages. Use native file tools for originals or unsupported formats.

Use `govtribe-file-templates` for template masters and revision checks, `govtribe-govcon-writing` for narrative, and the host’s native capabilities for file creation and editing. Use `govtribe-proposal-workflows` to prepare or revise a requested response, including RFIs and sources-sought responses.