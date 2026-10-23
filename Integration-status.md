# Integration status: recovered content and unfinished connections

[Home](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Home) · [Places and coverage](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Places-and-coverage) · [Progress](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Progress) · [Sources](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Source-library)

Updated **23 October 2026, Australia/Brisbane**, after Luke reported adding last week's content that had been stuck locally and at integrations. The recovered national maps, place records, navigation and research refresh are now in the website source and have a successful deployment. The wiki's earlier local-only description is superseded.

This record separates the recovered publication from unfinished source joins and civic journeys. Luke's report does not identify a particular failed external service or connector, so none is diagnosed here.

## What reached the published source

| Revision | Change | Meaning for readers and maintainers |
| --- | --- | --- |
| [a3057c1](https://github.com/auraofintelligence/p4a-xyz-cinema/commit/a3057c1ed6d7074860dc151f3bfffeebcdaf2c4f) | National council and electorate foundation | All eight jurisdictions; 2,080 place pages, 33 directories and 49 map layers; deeper Victoria and Redlands work retained |
| [106146a](https://github.com/auraofintelligence/p4a-xyz-cinema/commit/106146af6163747b1edaaee31e03dfe4fdb7c281) | Sitemap portability correction | Canonical and public sitemap copies keep identical bytes across platforms |
| [1b81a14](https://github.com/auraofintelligence/p4a-xyz-cinema/commit/1b81a14f42048789851fa61d570b04939cc69a82) | Direct civic map navigation | National map opens jurisdiction electorate maps; compact reciprocal map choices precede summaries |
| [310e6a8](https://github.com/auraofintelligence/p4a-xyz-cinema/commit/310e6a87d480c8367c5f95345286c4f89267af59) | State research refresh and layered council directories | Eight overview reviews; 419 affected place records and 40 new events; councils lead to their own wards instead of a flat mixed-level list |

Exact reviewed source: `310e6a87d480c8367c5f95345286c4f89267af59`. The repository's [refresh log](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/refresh-log.md) records completed integration and generators. See [Places and coverage](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Places-and-coverage) for routes and current counts.

## Publication and checks

GitHub reports successful [Pages build and deployment](https://github.com/auraofintelligence/p4a-xyz-cinema/actions/runs/39902000897) and [Civic place checks](https://github.com/auraofintelligence/p4a-xyz-cinema/actions/runs/39902001704) for that exact revision. Deployment completed at **14:46 Brisbane on 23 October**, followed by checks at **14:49**. These are actual remote results, separately checked for this wiki update.

The [research release note](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/docs/releases/2026-10-23-state-research-refresh.md) is a pre-push review and still says publication is pending. Its recorded checks and limitations remain useful; the later successful GitHub runs supersede that publication status. Likewise, 17 October adapter reports describe the work at their own handoff time.

The latest saved validation reports 997,937 national assertions and all 2,081 registered contracts passing. It does not certify every official source, person or local journey. The current browser review covers ten scenarios across 29 paths; fresh runtime click verification was inconclusive because automation returned without activating controls. It is an evidence limitation, not a finding that website links are broken. Earlier navigation reviews retain their separate dated scope. Physical-device, screen-reader and exhaustive multi-browser review are not claimed. See the [browser record](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/places/qa/browser-review.json) and [national validation](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/places/qa/national-validation.json).

## Remaining work

| Work area | Evidence and next useful step |
| --- | --- |
| Current office and source joins | Complete WA Parliament and SA Council refresh reads were blocked; retained facts keep their earlier dates. Named NSW roster removals and full federal verification remain follow-up. Reconcile confirmed vacancies/processes to independently sourced identities before replacing current-member cards. [Research limits](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/docs/releases/2026-10-23-state-research-refresh.md) |
| Council/ward geography | NSW still has electoral-edition reconciliation, unparsed Ballina KML and permission/access constraints. SA's retained ward structures precede the next periodic-election edition, which remains unverified. Preserve edition labels and rights rather than inventing missing boundaries. [Ward integration report](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/places/qa/ward-integration-2026-10-17.md) |
| Historical ballots and results | SA individual transfer stages, WA numerical historical results, earlier Tasmanian ballots and several older council results remain partial. Keep ballot affiliation, current office and separate events distinct. [State integration report](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/places/qa/state-coverage-2026-10-17.md) |
| Deeper local journeys | Issues, exact motions, attributable voting reasons, compatible statistics, cultural context, proposals, participation and outcomes remain incomplete. Use a named place and a coverage matrix to identify the next missing connection. New Twinkles remain for grassroots authorship. [COH-03](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Question-COH-03) |
| Interaction evidence | Repeat a bounded selection → inspect → open → Back/Forward check with an activation method that actually operates the controls. Preserve the inconclusive result until replaced by observed evidence. [COH-04](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Question-COH-04) |

The older NSW 41-of-42 Council roster gap is **resolved** in the 23 October refresh by the sourced casual-vacancy replacement. Do not carry it forward from the historical report as an open gap. Other missing records remain explicit; no unnamed member, candidate, winner or exact date is inferred.

## Continue from a concrete connection

Record the affected place/page, canonical record or source, intended connection, observed failure, exact edition, attempted step and evidence still needed. Follow the [fractal update guide](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/docs/agents/fractal-election-updates.md): update the smallest actual place/event, rebuild its dependants, review the resulting pages, then record source, implementation and publication dates separately.

This wiki update documents the recovered website edition. It does not publish another website version, refresh political evidence independently or establish the proposed project interfaces as operating services. Oceania and Native Nations retain their distinct purposes and authority.
