# Programmatic SEO Work Order Template

Use this when converting a pSEO opportunity into an agent-ready execution plan.

## Work Order

````markdown
# pSEO Work Order: [Brand] - [Page Family]

## Fit Decision

Decision: proceed / narrow / do not proceed

Reason:

- [Evidence]
- [Risk]
- [Required condition]

## Business Context

- Brand:
- Product/service:
- Audience:
- Conversion goal:
- Site/CMS stack:

## Keyword Pattern

- Primary pattern:
- Variables:
- Example queries:
- Search intent:
- Candidate page count:
- Evidence source:

## SERP Intent

- Current ranking page types:
- Common sections:
- Missing opportunities:
- Required page format:

## Data Source Inventory

| Source | Type | Defensibility | Use | Risk |
|---|---|---|---|---|
| [source] | proprietary/product/user/licensed/public | high/medium/low | [fields] | [risk] |

## Taxonomy

Dimensions:

- [dimension]: [values]
- [dimension]: [values]

Node eligibility rules:

- Include when:
- Exclude when:
- Needs human review when:

## Page Families

| Family | Intent | Renderer | Schema | Status |
|---|---|---|---|---|
| [family] | [intent] | [renderer] | [schema] | proposed |

## JSON Schema Outline

```json
{
  "page_type": "",
  "slug": "",
  "title": "",
  "meta_description": "",
  "hero": {
    "headline": "",
    "subheadline": "",
    "primary_cta": ""
  },
  "source_facts": [
    {
      "id": "",
      "claim": "",
      "source": ""
    }
  ],
  "sections": [
    {
      "heading": "",
      "body": "",
      "source_fact_ids": []
    }
  ],
  "internal_links": [
    {
      "label": "",
      "url": "",
      "reason": ""
    }
  ],
  "faqs": [
    {
      "question": "",
      "answer": "",
      "source_fact_ids": []
    }
  ],
  "schema_org": {
    "types": []
  }
}
```

## Renderer Plan

- URL pattern:
- Template/component:
- Required modules:
- Related page logic:
- Breadcrumb logic:
- CTA logic:
- Schema.org types:

## Internal Linking

- Hub page:
- Parent pages:
- Related sibling rules:
- Footer/nav/sitemap inclusion:
- Breadcrumb pattern:

## Rollout

1. Generate sample pages:
2. Review sample pages:
3. Publish first batch:
4. Submit to GSC:
5. Monitor:
6. Expand/prune:

## QA Checklist

- [ ] Search demand validated.
- [ ] SERP intent matched.
- [ ] Taxonomy nodes have unique data.
- [ ] Existing URL cannibalization checked.
- [ ] JSON schema defined.
- [ ] Source facts attached.
- [ ] Outputs validate.
- [ ] Renderer handles all required fields.
- [ ] Internal links and breadcrumbs exist.
- [ ] Structured data validates.
- [ ] Sitemap includes eligible pages.
- [ ] First batch monitored before expansion.

## Risks

- [risk]
- [risk]
- [risk]
````
