# doc_audit – Audit specifications and contracts locally, with evidence instead of claims

🇩🇪 [Deutsche Fassung](README.md)

[![doc_audit – watch the demo video](https://img.youtube.com/vi/x9morrk0HVk/hqdefault.jpg)](https://youtu.be/x9morrk0HVk)

**Demo in under 2 minutes:** made-up spec with pitfalls, real check run, report with evidence, invented AI claims turn RED, NIS2 profile – https://youtu.be/x9morrk0HVk

doc_audit checks technical specifications, tenders and contracts **entirely on your own machine**.
No upload, no cloud – the document never leaves the computer.

> This repository is a **showcase**. It demonstrates what doc_audit can do, with a real report and a
> real self-test. The source code is not public. The example reports are the tool's original German output.

## The principle: the AI proposes, Python verifies

Language models sound convincing even when they make things up. That is why doc_audit trusts the model with nothing:

1. **Fixed rules without AI** find missing mandatory information, contradictory values, very short deadlines,
   uncapped contractual penalties and vague terms such as “reasonable” or “without undue delay”.
2. **A local language model** extracts obligations, deadlines, liability and requirements, each with a
   verbatim quote, page and paragraph.
3. **Evidence check:** every quote is searched for in the original document. A finding only counts if the
   quote appears verbatim on the stated page in the stated paragraph.

## Traffic light

| | Rule check (risk in the document) | AI finding (evidence for the statement) |
|---|---|---|
| 🔴 | mandatory item missing, contradiction, uncapped penalty | not provable from the document, or an invented number |
| 🟡 | very short deadline, vague term, unusual clause | only present in paraphrase, or wrong page/paragraph |
| 🟢 | – | quoted verbatim, page and paragraph correct |

A green AI finding means *“the statement is proven”*, not *“the clause is harmless”*.

## Example: a fictional specification with built-in traps

The test document is a three-page specification for maintaining a refrigeration plant. It is entirely fictional.
Result with `qwen3:14b`: **overall RED**. Findings include:

- Availability **99.9 %** on page 1, but **99.5 %** on page 3
- Penalty of **2 % of the annual fee per started hour**, **with no cap**
- **No place of jurisdiction**, **no liability cap**
- 2-hour response time, “reasonable” liability, automatic contract renewal

Full report (German): [`beispiel/lastenheft_kuehlanlage.pruefung.md`](beispiel/lastenheft_kuehlanlage.pruefung.md)
(plus a machine-readable JSON version).

## New: NIS2 profile for security and incident-response plans

Since December 2025, around 29,500 companies in Germany fall under the NIS2 implementation act.
Many have written policies and emergency plans, but nobody has checked whether the mandatory items of the
German BSI Act are actually covered. With `--profil nis2` the auditor checks exactly that, fully locally:

- **§ 30(2) BSIG:** all ten mandatory areas, from risk analysis, backup and supply chain to cryptography
  and multi-factor authentication
- **§ 32 BSIG, reporting deadlines:** early warning within 24 hours, notification within 72 hours, final
  report within 1 month. Longer deadlines are RED; days, weeks and months are converted.
- **§ 38 BSIG:** management implements and supervises, management training

Every mandatory item gets a reference with page, paragraph and verbatim quote. A topic that only appears
in a heading does not count as evidence (YELLOW).

**Example:** a fictional IT incident-response plan. Overall **RED**, findings:

- Initial report to the BSI only after **48 hours** (24 allowed)
- Final report only after **6 weeks** (1 month allowed)
- Backups **never tested for restore**
- **Nothing on** cryptography, multi-factor authentication, effectiveness reviews or management training

Full report (German): [`beispiel/notfallplan_nis2.pruefung.md`](beispiel/notfallplan_nis2.pruefung.md)

GREEN here means “the topic is covered in the document”, not “the measure is sufficient”. The profile is a
pre-check and replaces neither legal advice nor an audit.

## Self-test

51 checks, 4 of them live against the local model, all passed:

![Self-test](selbsttest.png)

Among other things, wrong model answers are simulated: an invented clause and an invented number turn RED,
a wrong page reference turns YELLOW. Real-world edge cases are covered too: line breaks mid-sentence,
numbers written as words (“three working days”), decimal deadlines (“0.5 hours”), a model that fails or
omits the page number, and empty documents. For NIS2 it is also verified that compliant deadlines raise no
false alarm and that a “fault report” to suppliers does not count as a BSI notification.

## Further properties

- Every report contains the SHA-256 of the audited document.
- An audit log chains each entry to the hash of the previous one, so later edits are detectable.
- Existing reports are backed up before being overwritten.
- Rules live in a configuration file and can be adapted per industry without code changes.

## Limits

- Scanned PDFs without a text layer need OCR first.
- The result is a pre-check and does not replace legal advice.
- What the model misses does not appear as an AI finding. That is why the fixed rules always run as well.

## Related

[config-guard-showcase](https://github.com/RubynVedder/config-guard-showcase): the same principle for
changes to plant and grid parameters, with snapshot and rollback.

## Contact

Interested in a demo or an adaptation for your own documents? Reach out via [LinkedIn](https://www.linkedin.com/in/rubyn-v-442989351/).

---

Ideas, concepts and implementations in collaboration with Richel Vedder.
