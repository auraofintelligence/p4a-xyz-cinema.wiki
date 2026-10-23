# Make a clear, connected update

[Wiki home](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Home) · [Work with an AI assistant](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Working-with-agents) · [Choose an open question](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Question-register)

Start with one useful improvement: explain an unfamiliar term, repair a link, correct a fact or show how two ideas connect. Find the original record, make the smallest relevant change and check what else uses it.

## What are you changing?

| Change | Where to start |
| --- | --- |
| A wiki explanation, heading or reading link | Edit this GitHub Wiki's Markdown page directly. Check related pages and the sidebar. |
| A fact shown on the website | Find the maintained source file before editing the displayed page. Use the detailed guide for that kind of record below. |
| An election, officeholder or boundary | Keep the relevant institution, event and boundary edition separate. Check a current official source. |
| A proposed policy or project relationship | Explain the purpose, alternatives, status and source. A clearer explanation does not make the proposal adopted. |

The wiki and website are maintained separately. Their [publication history and remaining gaps](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Integration-status) show which website edition this wiki reviewed.

## Work through one change

1. **Name the problem.** Identify the confusing sentence, missing connection, disputed claim or broken route.
2. **Find the original.** Use the [source library](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Source-library). For website work, the maintained source is the file from which a page is built; changing only the displayed copy can let the error return.
3. **Find what else uses it.** A shared record may appear on a map, detail page, directory and summary. These are its dependent pages.
4. **Make the change.** Keep the purpose clear, preserve unrelated work and retain the dates of facts you did not recheck.
5. **Read the journey.** Follow the links a reader would use. Check headings, meaning and the next step as well as file destinations.
6. **Leave a short record.** Update the relevant question and [Progress](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Progress). Say what changed, what was checked and what remains open. Record publication when it actually happens.

## Keep one explanation connected to its original

Wiki pages explain purpose, relationships, status and where to read further. Detailed policy and data remain at their maintained destinations. If two pages disagree, compare their sources and purposes; record a real unresolved difference instead of silently choosing one.

[Question 1](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Question-COH-01) asks for a small comparison between summaries and their original sources.

Keep existing page names and question IDs stable. If a page is retired, leave an explanation and an onward link so older links still help the reader. Correct a copied error at its original source and inspect the pages that use it.

## Leave the next person a useful handover

Record the request, pages or records changed, source edition, checks completed, remaining questions and whether the work is prepared or published. Distinguish when evidence applies, when it was checked and when the explanation changed. Only record a person's role or decision when it is actually established.

## Detailed website maintenance

These technical guides refer to reviewed website source **`310e6a87d480c8367c5f95345286c4f89267af59`**. Compare later repository changes before using them.

| Work | Source and guide |
| --- | --- |
| Policy and Twinkle rooms | Many reviewed pages begin in `content/rooms/`. Find the room's actual publishing script rather than assuming every page uses that folder. |
| National places | `content/places/councils.json`, `state.json` and `federal.json` supply the place records. The [place-data guide](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/content/places/AGENTS.md) explains how the builders use them. |
| One place or event | The [small-place update guide](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/docs/agents/fractal-election-updates.md) documents `tools/build-national-places.py --place <stable-place-id>`. That command can also change related maps and shared directories; inspect those results. |
| Map and visitor links | `tools/national_place_links.py` applies routes after existing page builds. Preserve selection, details, Open and return routes. Follow the [navigation guide](https://github.com/auraofintelligence/p4a-xyz-cinema/wiki/Navigation-contract). |
| Automated checks | Place contracts check expected relationships between records and pages. They bind their results to particular file versions, so renew affected evidence after changing those files. The small-place guide lists navigation, map, clock, contract and sitemap checks. |

Read the [repository's maintenance rules](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/AGENTS.md) and the [publication review](https://github.com/auraofintelligence/p4a-xyz-cinema/blob/310e6a87d480c8367c5f95345286c4f89267af59/docs/releases/2026-10-23-national-expansion-publication.md) for their full scope. Earlier reports retain their own dates; the later actual publication results are recorded in Integration status.

Revisit this guidance when sources, routes, tools or responsibilities change. Maintenance work and its publication are recorded when they occur; this handbook is not an automatic monitoring service.
