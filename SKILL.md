# IEEE Conference Paper Submission

## Plan the paper set before drafting

- Map the whole set first when one system or study becomes several papers. Give each paper one distinct question, contribution and evidence base, and name the umbrella paper that later papers can cite instead of repeating it.

- Reserve material when the same work will become a thesis or later study. State what each paper may disclose and what stays reserved, such as the main experiments, the strongest novelty claim or unpublished results, so early papers do not spend the later work.

- Write in neutral scientific language and remove product promotion, roadmap promises and sales claims. Describe the system by what it is and what it uses, and correct category errors before drafting around them.

- Keep a banned terms list from the user's corrections and sweep every paper for it before delivery. Apply each correction to the full set, including titles, tables, captions, references and file names, not only to the paper named in the correction.

- Never present invented measurements as test results. Label simulation, modelling assumptions and illustrative values as such, and tie every reported number to data, a reproducible run or a cited source.

## Settle titles, authors and evidence

- Put the system or project name at the front of the title when the user asks for that pattern. Keep titles unabbreviated, not overlong, and scientific enough to raise curiosity, preferring precise rarer wording over generic claims.

- Confirm the author list, affiliation and email for each paper separately, because an umbrella paper and derived papers may differ. After any author change, sweep the body for plural author references, disclosure statements and acknowledgements that no longer match.

- Enrich the evidence before polishing prose. Add comparison tables, test tables, graphs and diagrams that answer the paper question.

## Preflight the exact IEEE file

- Start from the venue template or the IEEE A4 two column template and verify the rendered PDF page by page. A document that is still one column, uses the wrong page size or falls back to a default look is not ready, however finished the text feels.

- Check margins and column gutter against the submission checker with headroom above the minimum, because rounding at the threshold fails uploads. Treat a checker error as a defect in every sibling paper built from the same source and fix the set, not one file.

- Justify the references and inspect them rendered, not only in the source. Check headings, captions, equations, tables and figures for overflow, overlap and unreadable scaling on every page.

- Deliver matching Word and PDF files for each paper, with tidy title based file names in the pattern the user specifies for the set. When several papers go together, use one ordered folder per paper with both files and a readme that names the recommended venues.

- Reopen the final files after the last edit and confirm the title, authors, page count and format inside them. A renamed older export is a failed delivery.

## Report originality checks honestly

- Run plagiarism and human writing checks on the full text when the user asks, and report the tool, the date, the exact score and what text was checked for each paper.

- Name the checker accurately. A free web checker score is not a Turnitin score, and an overlap estimate against the user's own sources is not an institutional result.

- State plainly once that acceptance, a plagiarism ceiling and a human checker floor cannot be guaranteed. Then report the actual scores, including targets that remain unmet, instead of repeating the target as if it were the result.

- Improve weak scores by genuine rewriting, better structure and stronger original evidence. Never promise that a detector or reviewer outcome has been secured.

## Recommend only venues that can receive the paper

- Verify each recommended venue at the organiser or IEEE source before listing it. Confirm the IEEE status, the organiser, the submission deadline, the event date and place, the page limit and whether review is blind.

- Confirm submission is actually open and the portal accepts papers. Remove venues that are closed, erroring or unclear from the recommendation, and label any last choice venue as such with the reason.

- Give the complete bundle in the first recommendation for every venue, covering the call for papers website, the EDAS or EasyChair submission link, the deadline, the event date and the organiser. A list the user has to chase for links is unfinished.

- Rank by the user's stated priority, such as country or reputable campuses first, then by deadline and event date. Give one primary venue per paper plus alternatives, and warn against submitting the same paper to several venues at once.

- Choose the track or topic from the venue call for papers and the paper contribution, and say why that track fits. Do not leave the user to guess from a screenshot of the topic list.

- Close a submission by reporting the venue, track, paper identifier and status read back from the portal. Prepared, uploaded and confirmed in the portal are different states.

## Prove format and price the venue honestly

- Distinguish a phone or web preview that reflows a document into one column from the file itself. When the user questions the format, render the first page of the PDF and show it, with the full width title block and two column body visible, instead of arguing from the source.

- Quote the registration fee for the author's actual tier, such as non student and non member, in every venue recommendation. A student or member price the author cannot claim is a wrong price.

- Check each organiser's multiple paper policy before recommending several papers to one venue, including any per author cap and whether extra papers carry extra fees. Policies differ by organiser and cannot be assumed from one venue to the next.

- State whether submission is open now or opens on a named date, and give the submit now versus wait choice with the deadline arithmetic when both are possible.

## Verify IEEE status, caps and anonymity before proposing

- Treat verified IEEE as evidence the proceedings publish in IEEE Xplore, read at the organiser or IEEE source. Scopus indexing or another publisher such as AIP or IOP is not IEEE status, and a venue without that evidence never enters an IEEE only shortlist.

- Count papers per venue and per organiser against the cap the user sets, such as two per venue, before writing or submitting more. When a cap is full, find another verified venue and withdraw the excess instead of exceeding the limit.

- Prefer the submission portal the user names, such as EDAS over Microsoft CMT, when choosing between otherwise equal verified venues, and say which portal each recommendation uses.

- Flag a blind review conflict before preparing the file and explain double blind anonymity in plain words before applying it. A named manuscript does not go to a double blind venue, an anonymous manuscript removes author names, affiliations, emails, acknowledgements and self identifying references, and an anonymous version needs the user's agreement when they asked for the named one.

- Sweep acknowledgements and disclosure statements across the whole set when the user orders them removed, and recheck author counts after the sweep.

- Name files with spaces only when the user asks for that pattern, with no hyphens or underscores, and apply it to every file in the set.

- Treat a portal parser warning, such as a Word file read as one page, as a defect to fix and resubmit rather than a warning to report. Check the document sections and page setup, re-export, and confirm the portal reads the real page count.

- Show submission proof the user can open, such as the portal link with paper identifier and Active status, instead of only asserting that submission happened.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for source documents and shared paper bundles the user keeps there.

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading and editing manuscripts the user keeps as documents.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [EDAS](https://edas.info/) for conference submission portals and format checking. Carry the exact conference link and paper file into `browser.browse` and verify the portal state and checker result there.

- [EasyChair](https://easychair.org/) for conference submission portals. Carry the exact conference link and track into `browser.browse` and verify that submission is open there.

## Alternatives for better results

- Build one shared template and checking script for a paper set, then generate every paper from it. Format defects then get fixed once instead of paper by paper.

- Keep a venue shortlist with verified links and deadlines beside the paper set, and refresh it before each submission round. Stale venue data is what produces closed or erroring recommendations.

## Lessons from running a large paper set

- Verify IEEE status as IEEE Xplore evidence at the organiser or IEEE source; Scopus or another publisher is not IEEE. Check the portal link on the organiser site actually points to that conference, not a different one.
- Prefer EDAS when the author wants one portal; some venues use PaperCept or Microsoft CMT, so state the portal per venue before writing.
- Enforce a maximum papers per venue cap before drafting; when excess papers exist, withdraw and move them sequentially: confirm destination open, withdraw, verify Withdrawn status, then submit.
- Double-blind venues need anonymous manuscripts: no name, affiliation, email in text or PDF metadata, placeholder author, identity only in portal metadata; restore named version at camera-ready.
- IEEE A4 preflight values that pass EDAS checkers: top margin 19.6 mm (19.0 fails by rounding), bottom 43 mm, sides 14.32 mm, column gutter 420 twips. Tables fixed layout, total width about 82 mm, grid widths set; verify with pdftotext -bbox that all text stays inside column bounds, table overflow to page edge is a common silent defect.
- Portal metadata: align abstract metadata with manuscript abstract or similarity checkers reject upload; respect title, abstract word, and keyword caps per venue.
- Honest detector reporting: report tool, date, exact score; never guarantee 100% human or under 1% plagiarism; improve by genuine rewriting and stronger evidence.
- Infographic venue data: per paper show title, conference, venue city, submission deadline, camera-ready date, portal link, event dates, indexing (IEEE Xplore, Scopus, Google Scholar) with unverified items marked, never invented.
- Journal route: free Scopus or Google Scholar indexed journals exist but many lists are stale; verify APC and indexing at journal source, expand conference papers substantially, never submit same paper to journal and conference in parallel.
- Fees only after acceptance, quoted at author tier (non-student, non-member), each payment needs explicit approval with exact amount.
