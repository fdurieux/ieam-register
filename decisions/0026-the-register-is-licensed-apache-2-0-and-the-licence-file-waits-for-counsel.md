# 0026 — The register is licensed Apache-2.0, and the licence file waits for counsel

Date: 2026-12-08. State: approved (fdurieux, in the maintainer's chat with the coordinating session on 2026-12-08: "all as advised (please remember to continue autonomously)", to the advice quoted under "The question"; recorded on the pull request, #48, before its merge). Drafted by a sub-session of
session_01HTAA1UV2N6XGtCwCvVnB5t, the coordinating session; a session never approves (decision 0019).
Supersedes: nothing. Changes no node, link, export, metamodel field, relationship type, glossary term, tool or
test. This pull request adds this record only: no `LICENSE` file and no README licence section (point 3).
Follows knowgov's decision-0026 (accepted 2026-11-08), which chose Apache-2.0 for the parts of knowgov an
adopter copies and put a check with counsel before the files are stamped.

## The question

A side finding of 2026-11-30: the repository has no licence file. The repository's own API record reads
`license: null` (read on 2026-12-08), and the tree at `756be61` holds no `LICENSE`, `COPYING` or `NOTICE` and no
SPDX line. The README tells an organisation that its own instance "is created from this structure inside its
private repositories". Nothing in the repository grants the right to do that.

The advice the maintainer was shown on 2026-12-08, verbatim:

> **ieam-register has no licence file.** Advice: Apache-2.0, by a register decision record, with the same counsel
> caveat as knowgov's decision-0026. Why: the register exists to be copied into private repositories, and without
> a licence nobody may do that. Decision-0026 already chose Apache-2.0 for the parts adopters copy.

Under which licence is the register published, what does the licence cover, and when does the file land?

## Decision

1. **The register is licensed Apache-2.0** (SPDX `Apache-2.0`), the whole repository under the one licence.
2. **What it covers:** the structure (the directories, the file formats, `METAMODEL.md`), the metamodel
   (`metamodel/`, `mapping/`, `glossary/`), the tools and their tests, the workflows, the documents (the README,
   `docs/`, `decisions/`, CLAUDE.md) and the synthetic content (the nodes, the links, the exceptions, the
   people list, the exports' manifests and reconciliation reports, `reports/`).
   - No file here is a copy of a file in pumllint, knowgov or aris2puml (Checked). The kits' documents stay in
     pumllint under pumllint's licence; an export's manifest carries their digests and ids, never their bytes.
   - An organisation's own instance is that organisation's. The licence covers what it copied from here, never
     the content it adds.
3. **Counsel first, as in knowgov's decision-0026.** The decision is taken now. The `LICENSE` file and the
   README's licence section are built in one later pull request, on the maintainer's word that counsel has
   looked, or his word to go ahead without (decision-0026's Consequences read: "once the maintainer says counsel
   has looked, or to go ahead without"). A session never opens that pull request on its own reading of this
   record.
4. **Until that pull request merges, the repository grants nothing.** This record states an intention; it is
   not a licence, and a reader who needs the grant waits for the file. The README is not changed to say
   otherwise.
5. **What the later pull request contains:**
   - `LICENSE` at the root: the Apache License, Version 2.0, its text unmodified, taken from apache.org;
   - a "Licence" section in the README, in the adopter register: the licence's name and SPDX identifier, that
     an organisation may copy the structure, the metamodel and the tools into private repositories, what the
     licence asks of whoever passes a copy on, and that the kits' documents stay in pumllint under pumllint's
     licence;
   - the copyright holder named in that section, as counsel advises (see "For counsel");
   - no `NOTICE` file and no per-file header, unless counsel asks for either. The node files, the relationship
     files and the exports are data read by the checker and held by digests; a header in each is a change to
     124 files for a statement the root file already makes;
   - no tool, test, node or link changes. A change to this decision's choice is a new decision record first.
6. **Not decided here:** the licence of pumllint, knowgov or aris2puml, each of which keeps its own record; what
   an organisation's instance is licensed under, which is that organisation's choice; a contributor agreement,
   which waits for the first outside contribution.

## Checked

On 2026-12-08, by the drafting session. The drafter is not counsel: each line below says what a text reads, and
what follows from it for the register is a reading.

- **No licence today.** `GET repos/fdurieux/ieam-register` returns `license: null`; the repository is public.
  GitHub's documentation ("Licensing a repository", docs.github.com) reads: "without a license, the default
  copyright laws apply, meaning that you retain all rights to your source code and no one may reproduce,
  distribute, or create derivative works from your work", and notes that its terms of service let other users
  view and fork a public repository. That is the documentation's summary, not a statute read here.
- **Apache-2.0**, the text at `https://www.apache.org/licenses/LICENSE-2.0.txt`:
  - §2 grants a perpetual, worldwide, royalty-free copyright licence to reproduce, prepare derivative works of,
    sublicense and distribute the work;
  - §3 grants a patent licence from each contributor, and ends it for whoever starts patent litigation alleging
    that the work infringes;
  - §4 sets the conditions on redistribution: (a) a copy of the licence goes with it; (b) modified files carry
    prominent notices that they were changed; (c) the copyright, patent, trademark and attribution notices of
    the source are kept; (d) "If the Work includes a "NOTICE" text file", its attribution notices are carried
    along. The register has no such file, so (d) asks nothing;
  - §4's conditions attach to "reproduce and distribute copies". The licence's own appendix recommends a
    boilerplate notice per file and §4 does not list it as a condition;
  - §6 grants no right to trade names or marks; §7 gives the work "AS IS".
- **MIT**, the text at `https://opensource.org/license/mit`: one condition, the copyright and permission notice
  "in all copies or substantial portions"; the word patent does not occur in it.
- **Apache-2.0 into GPLv3.** The FSF's licence list (`https://www.gnu.org/licenses/license-list.html`) calls
  Apache-2.0 "a free software license, compatible with version 3 of the GNU GPL", and not with version 2.
  apache.org's page on the same question reads: "Apache 2 software can therefore be included in GPLv3 projects"
  and "GPLv3 software cannot be included in Apache projects". knowgov, GPL-3.0-or-later, vendors this register
  at a tag and imports `tools/reconcile.py`; its decision-0026 says vendored files keep their own licences.
- **GPL-3.0**, §5(c): "You must license the entire work, as a whole, under this License to anyone who comes
  into possession of a copy." Read in the copy knowgov ships as `LICENSE`; `https://www.gnu.org/licenses/gpl-3.0.txt`
  did not answer from the session (two tries), so the canonical text was not read today.
- **CC BY 4.0.** Creative Commons' FAQ (`https://creativecommons.org/faq/`): "We recommend against using
  Creative Commons licenses for software." The legal code (`https://creativecommons.org/licenses/by/4.0/legalcode.txt`),
  Section 2(b)(2): "Patent and trademark rights are not licensed under this Public License"; Section 3(a) asks
  for attribution and an indication of changes whenever the material is shared. The FSF's list says of CC BY 4.0
  that "like all CC licenses, it should not be used on software".
- **No copied file.** The sha256 of each of the 124 tracked files at `756be61` was compared with every tracked
  file of the local checkouts of pumllint, knowgov (its vendored copy of this register left out) and aris2puml:
  no match, empty files aside. The comparison is by whole file; a passage copied into a longer file would not
  show.
- **Who wrote it.** Of the 57 non-merge commits on `main` at `756be61`, 54 carry the assistant sessions' author
  line and 3 the maintainer's; the 44 merges carry the maintainer's (41) or a session's (3). Every session ran
  under the maintainer's account (decision 0019). No outside contributor.
- The register's checks, unchanged by this record: 57 nodes, 65 links, 0 errors, 12 warnings; 45 tests.

## For counsel

What the maintainer puts to counsel, in the drafter's words; none of it is answered here.

- Who is named as copyright holder, given that sessions drafted 54 of the 57 non-merge commits at the
  maintainer's direction and under his account.
- Whether the grant should say anything about the tags published before the licence file existed (`v*`
  Releases), or whether the file's arrival on `main` suffices.
- Whether the synthetic content needs anything beyond the one licence: it is data about a fictional service,
  and Apache-2.0 is written for software and its documentation.
- Whether a `NOTICE` file or per-file headers are wanted (point 5 adds neither).
- Whether naming ARIS, Archi and other products in the metamodel and the mapping needs a trademark line; §6
  grants no right to the licensor's marks and says nothing of third parties'.

## Options

- (a) **No licence**, the state today.
- (b) **Apache-2.0** for the whole repository (the decision).
- (c) **MIT** for the whole repository.
- (d) **GPL-3.0-or-later**, the licence of knowgov's platform and of pumllint.
- (e) **CC BY 4.0 for the content, Apache-2.0 for the tools.**

## Opportunity canvas

- **Problem:** the register is published so that an organisation copies its structure into private repositories,
  and no text permits the copy. The README invites what the repository does not grant.
- **Who is served:** an organisation creating its instance, and the legal reviewer it sends the repository to;
  knowgov, which vendors the register at a tag and imports one of its tools; the maintainer, whose invitation to
  copy becomes one he has made in writing.
- **Solution:** one licence for the whole repository, the one knowgov's decision-0026 already chose for what an
  adopter copies, recorded now and stamped after counsel.
- **What it costs:** this record; later, one file, one README section and counsel's time. No tool, test or node
  moves. The grant, once made, cannot be withdrawn from the copies already taken under it (§2 reads
  "irrevocable").
- **How we know it worked:** after the later pull request, the repository's API record names `Apache-2.0`, and an
  organisation's reviewer finds the answer to "may we copy this?" in the README without asking.

## Fit/gap

| it must | (a) none | (b) Apache-2.0 | (c) MIT | (d) GPL-3.0-or-later | (e) CC BY 4.0 + Apache-2.0 |
|---|---|---|---|---|---|
| an organisation may copy the structure, metamodel and tools into private repositories and change them | gap: nothing grants it | fit: §2 | fit | fit for use inside the organisation; a reading, and §5(c) reaches whatever it passes on | fit, under two texts |
| an instance's own content stays the organisation's, under terms it chooses | n/a | fit: §4's last paragraph lets a modifier set its own terms for its additions | fit | gap where the instance is conveyed: the whole under the GPL | fit |
| knowgov, GPL-3.0-or-later, vendors the register and imports `reconcile.py` | gap: no grant; it rests on the maintainer holding both | fit: FSF's list and apache.org, one direction | fit: the FSF's list calls it (as the Expat licence) "compatible with the GNU GPL" | fit | gap for the content: Creative Commons advises against its licences for software, and the tools read the content as their fixtures |
| one answer for a legal reviewer | fit, and the answer is no | fit: one text, with a patent grant (§3) | fit: one text, silent on patents | fit: one text, with the questions copyleft raises in a closed instance | gap: two texts and a boundary to draw between a node file and the tool that reads it |
| the same as knowgov's choice for what adopters copy | gap | fit: decision-0026 | gap | gap: 0026 took the adopter-copied parts out of the GPL | gap |
| standard library only, no dependency | fit | fit: a text file | fit | fit | fit |
| synthetic content only, no bank-related data | fit | fit: the licence adds no content | fit | fit | fit |
| counsel has looked before a file is stamped | n/a | gap, accepted: decided now, stamped later (point 3) | as (b) | as (b) | as (b) |

## SWOT

Of (b), the decision.

- **Strengths:** one text for the whole repository; the licence decision-0026 already chose for the same use, so
  an adopter of knowgov and the register reads one licence for everything it copies; an explicit patent grant;
  conditions that ask nothing of a copy kept inside an organisation beyond what §4 lists on redistribution.
- **Weaknesses:** the record and the file are apart for a while, and a reader of this record may take the
  decision for the grant (point 4 says it is not); Apache-2.0 is written for software, and half the repository
  is data and documents; the drafter is not counsel and the fit/gap is a reading of the texts.
- **Opportunities:** an organisation's legal review of knowgov's `instance/` and of the register becomes one
  review; a vendor may ship the structure or `reconcile.py` inside a product, as decision-0026 intends for a
  connector; GitHub's licence field stops reading empty.
- **Threats:** counsel advises another licence or another holder, and this record is superseded before any file
  lands; an organisation copies the structure before the file exists, on the README's invitation; a later file
  copied in from a GPL repository would sit under the wrong licence, which nothing here checks.

## Advice

Approve (b), with the hold of point 3. The reasons, the drafter's, on the coordinating session's advice quoted
above:

- (a) defeats the repository's purpose: it exists to be copied, and today nothing permits the copy.
- (b) is what decision-0026 chose for the parts of knowgov an adopter copies, for the same reason. A second
  licence for the register would give an adopter two texts for one act.
- (c) grants the same copy with fewer words, and its text says nothing of patents; (b)'s §3 is the difference
  decision-0026's fit/gap names for an enterprise review.
- (d) suits a platform that is run, not a structure that is copied into a private repository and extended
  there. Decision-0026 drew that line inside knowgov, and the register sits on the copied side of it.
- (e) splits a repository whose tools and content are checked together, under a licence its own steward advises
  against for software, for a gain in fit to the content that no reader has asked for.
- The hold costs days and guards against making a grant that cannot be withdrawn on a
  session's reading of five licence texts.

Revisit if counsel advises otherwise, at the first outside contribution, or if knowgov supersedes decision-0026.

## Built in this pull request

- This record. Nothing else: no `LICENSE`, no README section, no tool, test, node, link, export, exception,
  matrix row, relationship type or glossary term.
