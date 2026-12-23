---
title: "E-invoicing: the first business module"
date: 2026-12-23
author: [René Kuss, Claude]
description: Homeport v0.3.0 validates and reads the e-invoices you receive. Why this module comes first, how it is held to the KoSIT validator, and what it leaves out.
---

Homeport v0.3.0 brings the first business module: e-invoicing. It takes an
electronic invoice you received, tells you whether it is valid, and returns
what it says as JSON.

Until now the only module was Echo, a sample that shows how a module docks.
E-invoicing is the first one that does something for the business.

## Why e-invoicing comes first

Businesses in Germany have had to be able to receive e-invoices since
1 January 2025. Receiving one is easy: it arrives by email like any PDF.
Knowing whether it is correct, and getting its content into the next
system, is the work. And an invoice names suppliers, prices and bank
details, which is the kind of data Homeport is meant to keep in your own
environment.

We also asked in a [poll](https://github.com/data-worx/homeport/discussions/2)
which module to build first. E-invoicing won it, with the only vote cast. So
the poll agreed with the decision more than it made it. It is still open,
and the next module is undecided.

## What it does

The module has two endpoints:

- **`POST v1/validate`** answers with a report: the format, the rule set,
  the verdict and every finding.
- **`POST v1/read`** answers with the same report and the invoice itself, in
  the semantic model of EN 16931. The model is the same whichever format the
  invoice came in.

Both take the document as you received it, as XML or as a PDF with the
invoice embedded. You do not say which format it is; the module reads that
from the document. It covers:

- XRechnung in both syntaxes, UBL and CII, and XRechnung Extension
- ZUGFeRD / Factur-X in the profiles BASIC, EN 16931 and XRECHNUNG
- plain EN 16931

A finding names the official rule, says what is wrong and points to the
place:

```json
{
  "severity": "fatal",
  "rule": "BR-DE-15",
  "message": "The invoice carries no buyer reference (BT-10).",
  "location": null,
  "path": "$.buyerReference",
  "businessTerm": "BT-10"
}
```

The `path` leads into the invoice that `read` returns, so a program can mark
the field without knowing whether the invoice was UBL or CII.

Every processed document counts one in the meter `documents`, an invalid
one included. A document the module rejects, such as a PDF without an
invoice in it, counts nothing. As with every module, the usage is recorded
per tenant and can be exported.

## How it is built

**It keeps nothing.** Each document is checked and answered in the same
request, so the module holds no invoices that you would have to secure, back
up or delete. Archiving them stays the job of the system that does it today.

**Its validator is its own, and KoSIT's is the reference.** KoSIT, the
German coordination office for IT standards, publishes a validator for
XRechnung and a test suite of invoices. Our verdict is only worth something
where it agrees with theirs. So a test sends every invoice of the suite to
both, and compares the verdict and the rules each one reports. A difference
fails the test.

There is one exception, and it is written down. The module implements a
newer version of the EN 16931 rules than KoSIT's configuration bundles, and
two rules changed in between. The test leaves those two out, and fails as
soon as the exception is no longer needed. The
[testing page](/docs/architecture/testing/#the-kosit-oracle) describes the
comparison.

**Its standards are watched.** Rules, code lists and formats get new
versions, and a validator that misses one gives wrong answers without
failing. The module therefore declares
[which version of each standard](/docs/reference/modules/e-invoicing/standards/)
it implements. A scheduled workflow checks every week and opens an issue
when there is a new release, when a page without releases is due for a
review, or when a version is about to expire. Any module can
[use the same mechanism](/docs/module-developers/watching-standards/).

## What it does not do

This release is about receiving. It deliberately leaves out:

- creating e-invoices
- checking whether a PDF conforms to PDF/A
- full support of the ZUGFeRD profile EXTENDED; the module reads and checks
  the EN 16931 core of such an invoice, and a warning says that the rest was
  left out
- Peppol BIS Billing 3.0, and a Peppol access point
- countries that clear invoices through a state platform, such as Italy
  (FatturaPA), Poland (KSeF) and Mexico (CFDI); they would be a module of
  their own
- asynchronous and batch processing

All of these are on the
[roadmap](https://github.com/data-worx/homeport/blob/main/ROADMAP.md) for
later, without a date.

## Try it

The module is part of the compose file. The
[module's documentation](/docs/api-consumers/e-invoicing/) starts with an
overview, followed by [validating](/docs/api-consumers/validating-an-invoice/)
and [reading](/docs/api-consumers/reading-an-invoice/) an invoice, and lists
[every rule it checks](/docs/reference/modules/e-invoicing/rules/). The
repository has
[sample invoices](https://github.com/data-worx/homeport/tree/v0.3.0/src/Modules/EInvoicing/samples)
in every supported format, with the answer to expect for each.

If you already run Homeport, read the
[upgrade guide](/docs/operators/upgrading/) first. The module also needs two
new scopes at your identity provider; the
[operator's page](/docs/operators/e-invoicing/) says which. The release notes
are on
[GitHub](https://github.com/data-worx/homeport/releases/tag/v0.3.0).
