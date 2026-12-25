# Business Impact Analysis (BIA) Tool

This tool takes you through a business impact analysis in nine steps and checks your entries as you go.

It is a single HTML file. It needs no installation, account or internet connection, and it sends no data anywhere.

## What is a BIA?

A business impact analysis (BIA) works out what happens to an organisation when its work stops, and how quickly that becomes unacceptable. From that it sets which work to restore first, how fast, and what is needed to do it.

It answers five questions:

1. What do we do, and who depends on it?
2. If it stops, how bad is the damage after an hour, a day, a week?
3. When does the damage become unacceptable?
4. What is the least we must keep running, and how soon?
5. Which people, systems, data, suppliers and places does that take?

A BIA looks at consequences, not causes. A risk assessment looks at causes and how likely they are. Continuity and disaster recovery plans then use the results of both.

**Example:** an online shop finds that a stop in order processing becomes unacceptable after 1 day (MTPD). It sets a target of 12 hours to get it running again (RTO) and accepts losing at most 1 hour of order data (RPO). The data is backed up only every 4 hours, so the BIA has found a gap to close.

The full guide is in the tool under **What is a BIA?** It covers reasons, kinds of impact, a worked example with a diagram, roles, results, common mistakes and common questions. You can print it or save it as a PDF for workshop participants.

## Get started

1. Download `bia-tool.html` and open it in a browser.
2. Choose **Load a worked example** to see a finished analysis of a fictional company.
3. Choose **Delete everything** on the Overview page, then **Start with step 1**.
4. In step 2, replace the placeholder values (see [Settings to change](#settings-to-change)).
5. Choose **Download backup** at the end of each session.

If you used the earlier one-page form in the same browser, the Overview page may offer to add that entry as a process. Its ratings are kept as a note, because they covered only one outage length.

## The nine steps

| Step | What you do | Result |
|---|---|---|
| 1. Scope and ownership | Set what is in scope, who leads and who sponsors the BIA | An agreed scope and plan |
| 2. Impact criteria | Define outage lengths, impact categories and the unacceptable level | One scale for every process |
| 3. Products and services | Record the longest disruption management will accept for each | Prioritised products and services |
| 4. Processes | List each process with its owner, deadlines and worst time for an outage | Process register |
| 5. Impact over time | Rate the damage at each outage length | MTPD for each process |
| 6. Recovery targets | Set the RTO and the minimum level of operation | RTO and MBCO |
| 7. Dependencies and resources | Record what each process cannot run without, and the RPO for systems and data | Dependencies, resource register and RPOs |
| 8. Gaps and actions | Compare targets with what can be achieved today | Gap list and action plan |
| 9. Check and approve | Clear open points and record management's decision | Approved BIA report |

Each step shows who should take part and which source it is based on. **Continue** on the Overview page takes you to the next open point.

## Ways to work faster

| Feature | Where | What it does |
|---|---|---|
| Choose from common processes | Step 4 | Adds processes from a built-in list |
| Paste a list | Step 4 | Adds processes copied from a spreadsheet |
| Quick entry | Step 5 | Asks when the damage first reaches each level, and fills in the grid for you |
| Estimate the financial loss | Step 5 | Works out the loss at each outage length from daily figures |
| Options to consider | Step 8 | Suggests common ways to close each kind of gap |
| What if something fails? | Results | Shows which processes stop if a resource or process fails, when, and at what cost |
| ? buttons | Next to terms | Explain the term in place |
| Dark theme / Light theme | Top of every page | Switches the look. It follows your system until you choose. |

## Terms

| Term | Meaning |
|---|---|
| MTPD | Maximum tolerable period of disruption. How long a process can be down before the damage becomes unacceptable. |
| RTO | Recovery time objective. The target time for getting a process or resource running again. |
| MBCO | Minimum business continuity objective. The reduced level of operation that is good enough during a disruption. |
| RPO | Recovery point objective. How old the recovered data may be. |
| RTA | Recovery time actual. How long recovery really takes. |

## How results are calculated

- **MTPD:** the shortest outage length at which any one category reaches the unacceptable level. You can set a shorter MTPD by hand, with a reason.
- **Longest possible RTO:** MTPD, minus the time to detect and declare a disruption, minus processing time where work must be finished by a deadline.
- **Suggested RTO:** the longest possible RTO minus a buffer, rounded down.
- **Time-critical by dependency:** a process becomes time-critical if a time-critical process cannot run without it.
- **Shared resources:** the strictest RTO and RPO among the time-critical processes that use the resource apply.
- **Gaps:** actual recovery slower than the RTO, backups less frequent than the RPO, unknown or untested recovery times, resources without an alternative, and resources that three or more time-critical processes share.

- **Financial loss:** income per day × share lost for good, plus extra cost per day, multiplied by the days of outage. A one-off amount, such as a contract penalty, is added once its deadline has passed.
- **What if something fails?** assumes that every process needs the failed item from the first moment, that no alternative or workaround is used, and that dependent processes can run on for their bridging time. Losses are added up, so the same lost sale may be counted in more than one process.

The **Method and sources** page in the tool lists every rule and where it comes from.

## Settings to change

These defaults do not come from a standard. Replace them in step 2 with values your management has agreed.

| Setting | Default |
|---|---|
| Time to detect and declare a disruption | 1 hour |
| Buffer | 10% of the MTPD |
| Recovery tiers | RTO up to 4 hours, 1 day and 3 days |

Also review the outage lengths, the wording of the impact levels and the level from which damage is unacceptable. The level descriptions follow an example in BSI Standard 200-4.

## Output

Choose **Export** at the top of any page.

| Format | Content | Use it for |
|---|---|---|
| PDF | Report. Opens the print window, where you choose "Save as PDF". | Sharing and signing |
| Word (.docx) | Report, editable | Adding your own text |
| Excel (.xlsx) | Everything, on ten sheets | Sorting, filtering and further analysis |
| Web page (.html) | Report in a single file | Reading in any browser |
| CSV (.zip) | Nine tables | Loading into other systems |
| Backup (.json) | The whole analysis | Opening it in this tool again |

- PDF, Word and web page come as a **full report** or a **management summary**. The summary has the recovery order, impact, gaps, actions and decision.
- Excel figures are values, not formulas. They do not recalculate if you change a cell.
- The recovery timeline chart is in the PDF and web page, not in Word. Word has the same figures as a table.
- A blank questionnaire for interviews and workshops is on the Overview page.

## Your data

- The analysis is saved in your browser as you type. Clearing browser data deletes it.
- **It is not encrypted.** The same is true of every exported file, so store them where only the right people have access.
- To move to another computer or browser, download a backup and choose **Open a backup** there. This replaces the analysis in that browser.
- **Undo** appears for 15 seconds after you remove or replace something. After that, only a backup brings the data back.
- If the analysis is changed in a second window, the first one stops saving and asks which version to keep.

## Limits

- Several people cannot edit the same analysis at once.
- The recorded approval is a note, not an electronic signature. If the analysis changes afterwards, the approval is marked out of date.
- The tool supports a BIA. It does not make an organisation compliant with a standard, and it does not replace a risk assessment.
- It has been tested in Chromium only, not in Safari or Firefox. The Word and Excel files were checked with LibreOffice and two file-reading libraries, not with Microsoft Office.

## Sources

- [BSI Standard 200-4](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Grundschutz/BSI_Standards/standard_200_4.pdf?__blob=publicationFile&v=8) (German), the main basis for the calculations
- [NIST SP 800-34 Rev. 1](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf), section 3.2
- [NIST glossary](https://csrc.nist.gov/glossary/term/business_impact_analysis), for the definition of a BIA
- [Regulation (EU) 2022/2554 (DORA)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32022R2554), Article 11(5), and the [Canadian Directive on Security Management](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32611), Appendix D, as examples of where a BIA is required
- [ISO/TS 22317:2021](https://www.iso.org/standard/79000.html), checked against the public preview and a published summary
- [ISO 22301:2019](https://www.iso.org/standard/75106.html), clause 8.2.2, checked against published summaries
- [Ready.gov, Business Impact Analysis](https://www.ready.gov/business/planning/impact-analysis)

## Files

| File | Content |
|---|---|
| `bia-tool.html` | The tool |
| `what-is-a-bia.pdf` | The guide from the tool, ready to share |
| `review.md` | Findings in the original form, and how the method and tool were checked |
| `README.md` | This file |
| `earlier/bia-tool-1.html` | The first version of the tool, kept for reference |
| `source/` | The parts the tool is built from. Only needed to change the tool: `python3 source/build.py bia-tool.html` |
