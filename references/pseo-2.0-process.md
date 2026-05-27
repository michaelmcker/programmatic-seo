# pSEO 2.0 Process

Programmatic SEO 2.0 means schema-first page systems, not template variable substitution.

Core principle: content is structured JSON. Design is specialized renderers. They never mix.

## Architecture

```text
Niche taxonomy -> JSON schemas -> validated JSON -> specialized renderers -> indexed pages
```

This architecture allows:

- Redesign without regenerating content.
- Content refresh without touching templates.
- Deterministic validation.
- Progressive rollout.
- Performance feedback into the taxonomy and schema.

## Phase 1: Taxonomy Investment

Spend most of the work here.

Identify pattern dimensions:

- What variables exist?
- What is the cross-product?
- Which combinations have search demand?
- Which combinations have differentiated source material?
- Which combinations collide with existing pages?

Build structured context for every node:

- Audience.
- Intent.
- Pain points.
- Key specs or attributes.
- Related products or pages.
- Competitive landscape.
- Source facts.
- Internal-link candidates.

Validate coverage:

- Cross-reference GSC impressions, keyword data, and SERP inspection.
- Remove nodes with zero signal or no unique value.
- Add nodes where demand exists but no taxonomy node covers it.

## Phase 2: Schema Design

Define one JSON schema per page family.

Each schema should include:

- `page_type`
- deterministic slug rules
- deterministic title templates
- meta description field
- hero fields
- required sections
- source fact IDs
- internal link objects
- FAQ fields
- schema.org fields
- validation constraints

Use required fields, optional fields, min/max array counts, enums, and source IDs. The goal is to make bad output hard to accept.

Titles are usually templates, not AI-generated prose.

## Phase 3: Generation

LLMs fill schemas with context-aware data.

Prompt inputs:

- Brand rules.
- Taxonomy node.
- Source facts.
- Page family schema.
- Tone and claim constraints.
- JSON-only instruction.

Validation gates:

- JSON parses.
- Schema validates.
- Required fields are present.
- Array counts are within limits.
- No placeholder text.
- No unsupported claims.
- No fabricated specs.
- No near-duplicate pages.
- Brand rules pass.

## Phase 4: Rendering And Deployment

Build specialized renderers for each page type.

Renderer responsibilities:

- SEO title and meta.
- H1/H2 structure.
- Page-specific sections.
- Data tables, comparison blocks, cards, filters, or tools where useful.
- Breadcrumbs.
- Related pages.
- CTA matched to intent.
- Structured data.

The renderer should consume structured data. It should not hide arbitrary freeform AI prose.

## Phase 5: Progressive Rollout

Recommended rollout:

1. Generate 10-20 representative pages.
2. Human-review the samples.
3. Fix the schema, taxonomy, renderer, and source data.
4. Publish 50-100 pages.
5. Submit sitemap or batch to GSC.
6. Monitor indexation for two weeks.
7. Expand only if quality and indexation are healthy.

Pause expansion if:

- Indexation is weak.
- Google ignores the pages.
- Pages are too similar.
- Crawl errors appear.
- GSC queries do not match intended intent.
- Engagement is poor.

## Phase 6: Feedback Loop

Track:

- Pages generated.
- Pages published.
- Pages indexed.
- Query impressions.
- Ranking distribution.
- Organic traffic.
- Engagement.
- Conversions.
- Internal-link behavior.

Feed results back into:

- Taxonomy expansion.
- Taxonomy pruning.
- Schema revision.
- Renderer improvements.
- Internal linking.
- Content refresh.

## Content Categories

Not all pSEO pages are the same. Diversify across categories:

| Category | Scale Method | Example |
|---|---|---|
| Vehicle/Product Hub | Product x variant | `2024 Ford F-150 floor mats` |
| Resource Pages | Content type x niche | `floor mat maintenance checklist` |
| Comparison Pages | Product x competitor | `TuxMat vs WeatherTech` |
| Use Case Pages | Product x scenario | `best mats for dog owners` |
| Location Pages | Product/service x region | `sod installation in Kelowna` |
| Free Tools | Tool type x niche | `floor mat size finder` |

Resource and utility pages often drive more durable traffic than obvious comparison plays. Do not over-index on comparison pages just because they are easy to imagine.

## Guardrails

- Enforce brand rules at generation time.
- Never fabricate product specs.
- Use source fact IDs for claims.
- Review 10-20 samples before bulk publishing.
- Roll out progressively.
- Drop nodes that cannot produce a useful page.
- Use schema.org markup where it fits the page type.
- Keep internal links and breadcrumbs mandatory.
- Monitor GSC and prune weak pages.

## Expected Outcome

The target is a library of useful long-tail pages that can be indexed, ranked, maintained, and improved.

Healthy signals:

- More than 70 percent indexation within four weeks for a strong batch.
- Ranking growth across long-tail variants.
- Clear page-family winners and losers.
- Engagement that suggests pages are useful.
- Conversions or assisted conversions that justify the system.
