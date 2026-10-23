# Maintain a coherent workbench

[Home](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Home) · [Working with agents](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Working-with-agents) · [Question register](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Question-register)

Start with the smallest useful change: an unclear idea relationship, a moved source, a place event, a broken route or an evidence label. Name the problem and its maintained source before editing outputs.

## The wiki and website have different source workflows

**This wiki is authored directly as GitHub Wiki Markdown.** Preserve page names, meaningful headings and full wiki links. The sidebar and footer are navigation, and the question/progress/decision pages are ordinary editable records. There is no wiki HTML generator or website search feature to rebuild.

**Website maintenance follows the repository’s own sources and rules.** The recovered national expansion is published at source `310e6a87`; [Integration status](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Integration-status) separates source, delivery and evidence coverage. The initial wiki task excluded publication of its website-shaped versions. The later focused national publication is a separate recorded event; this update edits the wiki only.

## Maintained source and dependency map

| Subject | Canonical source and dependent work |
| --- | --- |
| Policy and Twinkle rooms | Many reviewed pages begin in `content/rooms/`; inspect the room’s actual publisher before changing generated HTML. |
| National places | `content/places/councils.json`, `state.json` and `federal.json` feed the national adapter. Read the target’s [canonical-data guide](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/places/AGENTS.md). |
| One place or event | The [fractal update guide](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/docs/agents/fractal-election-updates.md) documents `tools/build-national-places.py --place <stable-place-id>`, actual dependants, historical records and scoped checks. A place filter still updates same-layer dependants and shared directories. |
| Visitor navigation and maps | `tools/national_place_links.py` applies visitor routes after legacy and national builds. Preserve map → search/select → inspect → open and the reciprocal parent routes; review shared navigation after generation. |
| Contracts and discovery | Renew affected evidence before binding contracts. The fractal guide documents national validation, clock/geometry/delivery checks, `tools/check-civic-navigation.py`, contract checks and human/discovery sitemap builders. Do not reuse an old PASS after changing bound bytes. |

The pinned [publication review](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/docs/releases/2026-10-23-national-expansion-publication.md) records implemented scope, delivery fixes and remaining gaps. Its pre-push review is not itself the deployment result; use Integration status for the later publication evidence. Historical reports retain their own dates and limitations.

## A bounded change

1. Read the current request, [published agent rules](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/AGENTS.md), relevant level-specific guide and [source library](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Source-library). Identify the exact source revision and compare any remaining local differences; do not classify the published national expansion as local-only.
2. Identify the maintained source, affected wiki pages and actual dependants. Preserve unrelated work.
3. Make the explanation or record change. Keep the human purpose, choices, evidence limits and source dates.
4. Check links, headings, meaning and the surrounding journey. A navigation repair is not a fresh evidence check.
5. Update the relevant question and [Progress](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Progress). Record a decision only if a real decision and its scope are available.
6. Record publication separately from local preparation. Leave a useful handover with remaining gaps.

## Avoid parallel sources that drift

An idea page here should explain purpose, relationships, status and where to read further. Keep detailed policy, records and source editions at their maintained destinations. If two pages disagree, compare their purposes and sources before choosing a single summary; do not silently erase an unresolved difference. [COH-01](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Question-COH-01) is the first job for that comparison.

A stable wiki address is useful even after retirement. Leave an explanation and an onward link rather than deleting the page without context. Keep the five question IDs stable; new jobs take new IDs. Correct the source of a copied error and inspect its real dependants.

## Handover record

Record the request, edited sources/pages, source versions, exact checks and their limits, unresolved questions, decision state and publication state. For source claims, distinguish observation dates from check dates and implementation review. Do not assign a person or community a role they have not accepted.

Preserve the [navigation contract](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Navigation-contract) when maintaining the website. Link the current national routes and record real discrepancies without rewriting chronology: a later wiki repair is not a website rebuild, new source check or new deployment.

**Review trigger:** source ownership, routes, rules, workflow or available evidence changes. No unattended maintenance, recurring audit or automatic publication is established by this handbook.
