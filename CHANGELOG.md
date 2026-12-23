# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.0] - 2026-12-23

### Added

- A second devlog post introduces e-invoicing, the first business module:
  why it comes first, what it does with an invoice you received, how it is
  held to the KoSIT validator, and what it deliberately leaves out.

### Changed

- The documentation under `/docs/` now describes Homeport v0.3.0. It adds
  the first module, e-invoicing: how to run it, how to validate and read an
  invoice with it, and a reference of the rules it checks and the standards
  it implements. The type URI of a module's problem, such as
  `/modules/e-invoicing/problems/unknown-syntax`, leads to the page that
  explains it when you open it in a browser.
- The start page describes Homeport v0.3.0 with its first module,
  e-invoicing: it reads XRechnung and ZUGFeRD / Factur-X and validates them
  in agreement with the KoSIT validator, so finance can check incoming
  e-invoices before they reach the ERP. The module is no longer marked as
  planned and links its documentation, the status links the release v0.3.0,
  and the poll now asks which module comes next.
- The architecture diagram on the start page names e-invoicing as the first
  module from the catalog, where it used to say "Module A".

### Fixed

- Long inline code in the documentation, such as a file path, wraps on a
  narrow screen instead of running past the edge of the page.
- Identifiers such as `BR-01`, `BT-10` or `EINV-RULE-SET-UNKNOWN` stay on
  one line in the tables of the documentation instead of breaking at the
  hyphen.

## [0.4.1] - 2026-11-19

### Added

- The start page lists the three newest devlog posts, with their date and
  a line on what each is about, in English and German, so a new post is
  visible without opening the devlog.

## [0.4.0] - 2026-11-19

### Added

- Every documentation page is also served as Markdown at `index.md` next
  to it, with absolute links, and has a *Copy as Markdown* button, so you
  can hand a page to an AI assistant without the navigation around it.
  `/llms.txt` lists every documentation page with the URL of its Markdown.
  The button fetches from this site only; nothing is sent elsewhere.
- A devlog at `/devlog/`: dated posts on how Homeport is built and why,
  newest first, with an RSS feed at `/devlog/index.xml` that this site
  builds itself, so subscribing tells no third party. It is English only
  and linked from the navigation in both languages. The first post
  introduces Homeport v0.2.0 and its admin portal.

### Changed

- The start page describes Homeport v0.2.0. It names the admin portal, in
  which the operator manages tenants, plans and clients and reads modules,
  usage and the audit log; the audit log and the admin portal in
  `docker compose up` are no longer marked as planned, and the status links
  the release v0.2.0. The first module is being decided now.
- The documentation under `/docs/` now describes Homeport v0.2.0. It adds
  the admin portal with a screenshot of each screen, the admin API,
  upgrading, the request flow, ADR 0020 and five new problem types.

## [0.3.0] - 2026-11-12

### Added

- The Homeport documentation is on the site under `/docs/`, taken from the
  Homeport v0.1.0 release, so it describes the version you run. It is
  arranged by reader — operators, module developers, API consumers,
  architecture with the ADRs, and reference — and linked from the header
  in both languages; the documentation itself is English only.

### Changed

- The start page leads with a new claim, "Business services in your own
  infrastructure – multi-tenant, metered, open source.", and a subline that
  names what is included. The old claim needed explaining to everyone who
  read it.
- The modules section shows three planned examples of business modules:
  EDIFACT, e-invoicing and bank statement formats.
- The start page describes Homeport v0.1.0 as it runs today: the status
  reads "Alpha · v0.1.0" and links the release and the quickstart, what
  runs is written in the present tense, and everything not there yet
  carries a "Planned" badge. The modules section links the poll that
  decides the first business module.

### Fixed

- The landing page links to the module contract at its new place in the
  Homeport repository; the old link returned 404.
- Deploying a release again no longer builds the site anew. Each release
  carries its build as an archive, and a redeploy or a rollback publishes
  exactly that archive.
- A Homeport problem type URI such as
  `https://homeport.data-worx.de/problems/validation` opened in a browser
  now leads to the page that explains the type, and `/problems/` to the
  list of all types, instead of ending in "not found".

## [0.2.0] - 2026-10-24

### Added

- A shared link to the site shows a preview with the Homeport logo and
  claim, the page title and its description.

## [0.1.1] - 2026-10-24

### Fixed

- `security.txt` is published at `/.well-known/security.txt`; the first
  release left it out.

## [0.1.0] - 2026-10-24

### Added

- The website: a start page in English and German with the Homeport design,
  self-hosted fonts and no cookies or external requests. It works without
  JavaScript.
- The start page describes what Homeport is built to do: its pillars and
  features, what it offers each team, how it works and its module model.
- A switch between the light and the dark theme. Without JavaScript the page
  follows the system setting.
- An imprint and a privacy policy in German and English, linked from the
  footer of every page. The German versions are authoritative.
- The site is published at <https://homeport.data-worx.de>, deployed from
  release tags.
- A `security.txt` at `/.well-known/security.txt` that tells security
  researchers to write to `security@data-worx.de`.
