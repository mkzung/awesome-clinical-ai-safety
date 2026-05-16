# Contributing

Thanks for considering a contribution to **awesome-clinical-ai-safety**. This list is curated, not exhaustive — the goal is high signal-to-noise for practitioners working on AI systems in regulated healthcare settings.

## Submission Criteria

Every entry must satisfy **all** of the following:

1. **Primary source or established secondary source.** Government documents, peer-reviewed papers, official guidance from standards bodies, recognised academic centres, or canonical reference implementations. Blog posts and vendor write-ups are accepted only when they are the primary source for the resource being linked.
2. **Clinical relevance.** The resource must address AI in a clinical, regulatory, or healthcare-delivery context. General ML papers without clear clinical framing belong elsewhere.
3. **Freshness.** Resources should still be maintained, accurate, or historically canonical. Out-of-date guidance that has been formally superseded should be replaced by its successor.
4. **No marketing.** Pure product pitches, press releases without substantive content, and SEO landing pages are not accepted. Tooling entries must link to the actual artefact (repo, spec, docs) rather than a sales page.
5. **Stable URL.** If a resource doesn't have a canonical URL that's likely to survive, omit it rather than link to a fragile page.

## How to Submit

1. Fork the repo.
2. Add your entry in the appropriate section, keeping the format:
   ```
   - [Name](url) — one-line crisp description.
   ```
   Description should fit on one line, avoid superlatives, and explain *why this matters* to a clinical AI safety practitioner.
3. Keep entries alphabetised within a section only if that section is already alphabetised; otherwise, place by chronology or topical grouping consistent with neighbours.
4. Run `npx awesome-lint` locally before opening a PR.
5. Open a pull request with a brief justification explaining why the entry meets the criteria above.

## What Will Be Rejected

- Vendor pages without primary technical content.
- Personal blog posts that summarise primary sources already on the list.
- Resources behind hard paywalls when an open primary source exists (e.g., link the preprint rather than the closed journal version when both exist).
- Conference proceedings volumes that are already covered by a top-level entry to the venue.
- Tools that are unmaintained (no activity in 2+ years) unless they are historically canonical.

## Removing Entries

If you find an entry that's broken, superseded, or no longer meets the criteria, open a PR removing it with a brief explanation. Curation is as much about subtraction as addition.

## Code of Conduct

By participating, you agree to abide by the [Contributor Covenant](code-of-conduct.md).
