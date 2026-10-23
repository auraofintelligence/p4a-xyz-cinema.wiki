# What is connected, and what still needs work

[Wiki home](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Home) · [Find a place](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Places-and-coverage) · [Next jobs](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Progress) · [Original reports](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Source-library)

The recovered national maps, place records, navigation and research refresh reached a published website edition. Some source records, local stories and checks remain unfinished.

Here, **integration** means joining the parts so they work together: a place record, its boundaries, the people and events attached to it, the pages displaying it, and the links between those pages. A working map does not mean that every part of a place's civic story is complete.

This record was updated on **23 October 2026, Australia/Brisbane**, after Luke reported adding content that had been stuck locally and at integrations. The report did not identify a particular failed external service or connector, so that part remains unspecified.

## What readers can now find

The reviewed edition provides national council and electorate maps across all eight jurisdictions. The national map leads directly to jurisdiction electorate maps. Map choices appear before long state summaries, and council directories lead to the relevant council's wards instead of mixing every level into one list.

The state research refresh updated eight overview summaries, 419 affected place records and 40 event records. Existing Victoria and Redlands work was retained. Follow [Places and coverage](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Places-and-coverage) for the routes and the limits of that coverage.

## Remaining work

| What needs attention | Useful next step |
| --- | --- |
| Match current officeholders to their evidence | Some complete WA Parliament and SA Council refresh reads were blocked. Named NSW departures and full federal verification still need follow-up. Check the relevant source before changing a person's record, keeping earlier dates visible. [Research limits](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/docs/releases/2026-10-23-state-research-refresh.md). |
| Check which council and ward boundaries apply | Some NSW ward sources still need review or have access/reuse restrictions. SA's retained ward structures precede the next periodic-election edition, which remains unverified. Keep editions separate. [Boundary work still open](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/places/qa/ward-integration-2026-10-17.md). |
| Complete older election records | SA individual vote-transfer stages, WA numerical historical results, earlier Tasmanian ballots and several older council results remain partial. Keep a past ballot separate from who holds office now. [Historical record limits](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/places/qa/state-coverage-2026-10-17.md). |
| Build fuller local journeys | Many places still need their issues, motions, attributable voting reasons, comparable statistics, cultural context, proposals, participation and outcomes connected. Compare one named place before making a broad completion claim. [Place-coverage question, COH-03](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Question-COH-03). |
| Complete a fresh check of clicking through the pages | Try selecting a place, inspecting it, opening its detail page, then using Back and Forward. Some recent automatic click attempts did not activate the controls, so that part of the review is inconclusive. It does not establish that the website controls are broken. [Reading-route question, COH-04](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Question-COH-04). |

One older gap is resolved: the NSW Legislative Council list no longer has the earlier 41-of-42 omission. The 23 October refresh records the sourced casual-vacancy replacement. Do not carry that historical gap forward as current. Other missing records remain visible, and new local Twinkles remain for grassroots authorship.

## If a connection does not work

Record the starting page, what you selected, what you expected and what happened instead. Include the place or record involved and any message shown. That makes a reading problem, missing source, data mismatch and failed service connection easier to distinguish.

For a maintainer, also record the source edition and which original file supplies the record. The [small-place update guide](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/docs/agents/fractal-election-updates.md) explains how to change that record and check the pages using it.

## What reached the published source

The following history identifies the website editions behind this review. A revision is a saved version of the repository, identified by the code in the first column.

| Revision | Change | Recorded scope |
| --- | --- | --- |
| [a3057c1](https://github.com/auraofintelligence/p4a-xyz-cinema/commit/a3057c1ed6d7074860dc151f3bfffeebcdaf2c4f) | National council and electorate foundation | 2,080 place pages, 33 directories and 49 map layers across all eight jurisdictions; deeper Victoria and Redlands work retained. |
| [106146a](https://github.com/auraofintelligence/p4a-xyz-cinema/commit/106146af6163747b1edaaee31e03dfe4fdb7c281) | Sitemap file-format correction | The source and public sitemap keep identical file contents across computer systems. |
| [1b81a14](https://github.com/auraofintelligence/p4a-xyz-cinema/commit/1b81a14f42048789851fa61d570b04939cc69a82) | Direct map navigation | Clearer map choices and return routes between council, electorate and federal pages. |
| [310e6a8](https://github.com/auraofintelligence/p4a-xyz-cinema/commit/310e6a87d480c8367c5f95345286c4f89267af59) | State research and council directories | The scoped research refresh and council-first lists described above. |

Exact reviewed source: `310e6a87d480c8367c5f95345286c4f89267af59`. The [refresh log](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/refresh-log.md) records the completed data/page integration and generation work. The remaining work above is still open.

## Publication and checks

GitHub records successful [Pages build and deployment](https://github.com/auraofintelligence/p4a-xyz-cinema/actions/runs/39902000897) and [Civic place checks](https://github.com/auraofintelligence/p4a-xyz-cinema/actions/runs/39902001704) for that exact source. Deployment completed at **14:46 Brisbane on 23 October**, followed by checks at **14:49**. These remote results were checked for the recovered-content wiki update.

The saved reports record 997,937 national checks and all 2,081 place contracts passing. A place contract checks expected record/page relationships; it is not a complete review of every person, source or local journey.

The [browser record](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/places/qa/browser-review.json) covers ten scenarios across 29 paths. Direct destinations, rendered links, layer controls and browser history were checked, while the fresh automatic click attempts were inconclusive. Earlier navigation reviews keep their own scope. Physical-device, screen-reader and exhaustive multi-browser testing were not performed. The [national-check report](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/places/qa/national-validation.json) records the automated work.

The [research release note](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/docs/releases/2026-10-23-state-research-refresh.md) was written before publication and still says that step is pending. The later GitHub results establish publication; its source limits remain applicable. The earlier 17 October handoffs similarly describe their own stage of work.

This page documents the published edition. It does not establish that proposed connections between projects are operating services. Oceania and Native Nations retain their own purposes and authority.
