# Provenance

This repository is a **direct snapshot download**, not a fork or a live mirror, from:

https://www.cms.gov/pc-pricerarchive

specifically:

- File: `cy-20212-esrd-main-frame-pricing-programs.zip`
- URL: https://www.cms.gov/files/zip/cy-20212-esrd-main-frame-pricing-programs.zip
- Downloaded: 2026-07-24

## What this is

The **End-Stage Renal Disease (ESRD) Prospective Payment System (PPS)
Pricer** — one of CMS's ~10 "Pricer" mainframe COBOL applications, used by
the Medicare shared systems to calculate ESRD claim payments. Per its own
`README`:

```
MU00.@BFN2699.ESNDM212
End-Stage Renal Disese (ESRD) Prospective Payment System (PPS)
Pricer Release, Version 2021.2
(February 17, 2021) --ACTION-- Corrected Network Fee Reduction
```

**Version 2021.2, Production.** This is the last COBOL release of the ESRD
Pricer: CMS converted all Pricer applications to Java starting in 2021-2022
and stopped posting COBOL source entirely after that. There will be no newer
COBOL version of this system — this snapshot is not going to become stale
relative to some future release.

## Why a plain snapshot instead of anything fancier

There's no upstream git repository to fork — CMS distributes this as a zip on
a web page. This repo exists purely as a **test/eval corpus**: real-world
COBOL for benchmarking code-intelligence tooling. Not tied to any one
consumer; any tool needing a labeled COBOL corpus can use it.

## License / redistribution

This is a work of the U.S. Government (Centers for Medicare & Medicaid
Services) and, as such, is generally not subject to copyright protection in
the United States (17 U.S.C. §105). This is not legal advice — it's the
general rule for U.S. federal government works, noted here for context, not
asserted as a definitive legal conclusion.

## Updating

There's nothing to track or merge — CMS will never publish a newer COBOL
version of this Pricer. If a mistake is found in this snapshot, re-download
fresh from the URL above and replace this repo's contents wholesale.
