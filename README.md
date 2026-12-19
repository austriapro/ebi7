# ebi7

Working repository for ebInterface 7.0

The AUSTRIAPRO working group (AK) "ebIlling" prepares ebInterface 7.0, aligned with the European e-invoicing norm EN 16931:2026.
The starting point is a gap analysis of ebInterface 6.1 against EN 16931:2026.
Every Business Term (BT) and Business Group (BG) of the EN with a gap was turned into a GitHub issue, which is discussed in the AK workshops.

## Content

| Path | Content |
|---|---|
| [`Decision Log.md`](Decision%20Log.md) | Decisions and tasks per workshop (in German) |
| [`input/Vergleich ebi 6.1 EN 2026/`](input/Vergleich%20ebi%206.1%20EN%202026/) | Gap analysis ebInterface 6.1 vs. EN 16931:2026 (Excel and PDF) |
| [`ws1/`](ws1/) | Presentation of workshop 1 |
| [`ws3/`](ws3/) | Sample ebInterface 6.1 instance of ÖBB (workshop 3) |

## Issues

Each issue covers one EN Business Term or Business Group (e.g. `[BT-3] Invoice type code (Partial)`), with the gap analysis result, the proposed action and the open points.
The decision of the AK is documented as a comment on the issue.
Element names in the proposals are working names - the decision comments are authoritative.

Issues #102 and #103 are follow-ups that came up while checking the decisions for consistency.

### Labels

| Label | Meaning |
|---|---|
| [`status:approved`](https://github.com/austriapro/ebi7/labels/status%3Aapproved) | Discussed and approved |
| [`status:denied`](https://github.com/austriapro/ebi7/labels/status%3Adenied) | Discussed and denied |
| [`status:undecided`](https://github.com/austriapro/ebi7/labels/status%3Aundecided) | Discussed, but no decision was taken yet |
| [`status:discussionpoint`](https://github.com/austriapro/ebi7/labels/status%3Adiscussionpoint) | To be discussed in the AK |
| [`status:finding`](https://github.com/austriapro/ebi7/labels/status%3Afinding) | A finding on an already decided issue (e.g. an inconsistency with another decision) that needs to be confirmed by the AK |

Issues without a `status:` label have not been discussed yet.

### Useful filters

* [Open findings to discuss](https://github.com/austriapro/ebi7/issues?q=is%3Aissue+label%3Astatus%3Afinding)
* [Not yet discussed](https://github.com/austriapro/ebi7/issues?q=is%3Aissue+is%3Aopen+-label%3Astatus%3Aapproved+-label%3Astatus%3Adenied+-label%3Astatus%3Aundecided)
* [Undecided](https://github.com/austriapro/ebi7/issues?q=is%3Aissue+label%3Astatus%3Aundecided)
