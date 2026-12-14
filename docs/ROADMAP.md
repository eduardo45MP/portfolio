# Portfolio roadmap

The roadmap lives in the repository and is intentionally absent from the homepage. The public page describes who Eduardo is, what he builds, selected evidence and how to contact him.

## Completed in the editorial redesign

- Repositioned Eduardo Peixoto as founder and software engineer.
- Shifted the vocabulary toward software, products, automation, business systems and entrepreneurship.
- Consolidated the homepage into seven large content blocks.
- Kept the existing logo as a compact digital signature.
- Added distinct professional and editorial portraits.
- Replaced icon-led project cards with four visual case studies.
- Reduced GitHub to a concise technical-evidence section.
- Removed roadmap, future-feature and redundant statistics content from the homepage.
- Added responsive navigation, consistent spacing tokens and restrained interactions.
- Added optimised WebP project screenshots.
- Updated bilingual content and repository documentation.

## Quality and release

- Complete manual cross-browser review in Chromium and Firefox on the release candidate.
- Run Lighthouse in the deployed GitHub Pages environment and record the report.
- Confirm all external destinations immediately before release.
- Review the final diff through a pull request before merging into the published branch.

## December 2026 — Audit and recovery

### Scope

- Repository and commit history audit.
- Production environment verification.
- Identification of incomplete functionality and technical debt.
- Review of README, ROADMAP, AGENTS and architecture documentation.
- Consolidation and prioritisation of the development backlog.

### Schedule

- Planned start: 2026-12-08.
- Planned completion: 2026-12-13.
- Preliminary audit initiated: 2026-12-07.

### Technical baseline

- Repository: https://github.com/eduardo45MP/portfolio
- Production: https://eduardo45mp.github.io/portfolio/
- Reference branch: `main`.
- Baseline commit: `6ebacbd7d0683f1e48da6c452fa0e1d13c213136`.
- Baseline date: 2026-12-07.
- Local repository synchronised through a fast-forward update.
- 232 commits incorporated into the local main branch.
- Working tree clean.
- Historical redesign branch preserved.
- Local HTTP server successfully tested.
- Latest GitHub Pages deployment reported as successful.

### Audit progress

- [x] Establish repository baseline.
- [x] Review branch divergence and commit history.
- [x] Synchronise local repository with remote main.
- [x] Start local HTTP environment.
- [x] Perform preliminary desktop visual inspection.
- [x] Inspect local HTTP request logs.
- [x] Complete production environment verification.
- [ ] Complete functional and responsive testing.
- [ ] Complete documentation review.
- [ ] Consolidate final development backlog.
- [ ] Publish audit closure report.

### Backlog management

Backlog entries may represent confirmed defects, technical debt,
validation tasks, improvements or investigations.

An investigation does not constitute confirmation of a defect.
Its outcome must be documented before corrective implementation
is authorised.

#### Status definitions

- `Confirmed`: sufficient evidence establishes the issue.
- `Investigation`: further evidence or a technical decision is required.
- `Pending validation`: a verification activity has not been completed.
- `In progress`: investigation or implementation has started.
- `Resolved`: acceptance criteria have been satisfied.
- `Dismissed`: investigation established that no corrective action is required.

#### Priority definitions

- `High`: functional integrity, navigation or release reliability.
- `Medium`: usability, maintainability or quality assurance.
- `Low`: repository housekeeping or non-critical improvements.

### Backlog overview

| ID | Description | Priority | Status |
| --- | --- | --- | --- |
| AUD-01 | Legacy project anchor references | High | Confirmed |
| AUD-02 | Production and local environment equivalence | Medium | Resolved |
| AUD-03 | Outdated architecture documentation | Medium | Confirmed |
| AUD-04 | GitHub statistics automation relevance | Medium | Investigation |
| AUD-05 | Legacy project page visual consistency | Medium | Confirmed |
| AUD-06 | Legacy project page favicon references | Medium | Confirmed |
| AUD-07 | Lighthouse and cross-browser validation | Medium | Pending validation |
| AUD-08 | Historical redesign branch lifecycle | Low | Investigation |
| AUD-09 | Excessive spacing during anchor navigation | Medium | Investigation |
| AUD-10 | English translation resource HTTP 404 | High | Confirmed |
| AUD-11 | Mobile and responsive layout validation | Medium | Pending validation |
| AUD-12 | Language and theme preference persistence | Medium | Pending validation |

### AUD-01 — Legacy project anchor references

- [ ] Resolve AUD-01.
- Type: Bug.
- Priority: High.
- Status: Confirmed.
- Identified: 2026-12-07.

#### Description

The redesigned homepage uses `#work` as the identifier
for the selected projects section. Legacy project pages
still contain references to `index.html#projects`.

These references may prevent visitors from returning
directly to the intended homepage section.

#### Scope

- `index.html`
- `projects/`
- Repository documentation
- Publicly shared portfolio URLs

#### Acceptance criteria

- Inventory references to `#projects`.
- Correct obsolete internal references.
- Evaluate backward compatibility for previously shared URLs.
- Verify navigation from every project page.
- Confirm that the intended projects section is reached.

### AUD-02 — Production and local environment equivalence

- [x] Resolve AUD-02.
- Type: Investigation.
- Priority: Medium.
- Status: Resolved.
- Resolved: 2026-12-14.
- Identified: 2026-12-07.

#### Description

The latest GitHub Pages deployment was reported as successful.
However, externally indexed content still appeared to reflect
an earlier version of the homepage.

This may be caused by stale search indexing rather than
an actual deployment inconsistency.

No production deployment defect has been confirmed.

#### Acceptance criteria

- Inspect the live GitHub Pages environment directly.
- Compare production against the local reference commit.
- Verify homepage structure, assets and navigation.
- Distinguish deployment inconsistencies from stale indexing.
- Document the investigation outcome.

#### Investigation outcome

Production integrity verified on 2026-12-14.
All 23 inspected assets matched the remote reference.
No deployment defect was identified.
Historical indexing discrepancies remain unconfirmed.

Full report: [AUD-02 investigation](audits/AUD-02.md).

### AUD-03 — Outdated architecture documentation

- [ ] Resolve AUD-03.
- Type: Technical debt.
- Priority: Medium.
- Status: Confirmed.
- Identified: 2026-12-07.

#### Description

The architecture documentation contains references that
no longer correspond to the repository structure.

The architecture document filename also contains
a spelling error.

#### Scope

- `docs/archtecture.md`
- `README.md`
- `README.pt-BR.md`
- Documentation references

#### Acceptance criteria

- Update the documented directory structure.
- Document the current homepage architecture.
- Document internationalisation resources.
- Document GitHub Actions workflows and generated data.
- Correct the architecture document filename.
- Update all affected documentation links.
- Remove obsolete architectural references.

### AUD-04 — GitHub statistics automation relevance

- [ ] Resolve AUD-04.
- Type: Investigation.
- Priority: Medium.
- Status: Investigation.
- Identified: 2026-12-07.

#### Description

The editorial redesign removed redundant GitHub statistics
from the homepage. However, the automated statistics
collection workflow remains active.

The workflow continues generating commits and updating
`data/github-stats.json`.

Its current consumers and operational value must be evaluated
before any modification or removal.

#### Scope

- `.github/workflows/github-stats.yml`
- `.github/workflows/static.yml`
- `scripts/github-stats.mjs`
- `scripts/main.js`
- `data/github-stats.json`

#### Acceptance criteria

- Identify all consumers of generated GitHub statistics.
- Determine whether the automation remains necessary.
- Evaluate its impact on repository history and deployments.
- Document the decision to retain, modify or discontinue it.
- Preserve functionality that depends on the generated data.

### AUD-05 — Legacy project page visual consistency

- [ ] Resolve AUD-05.
- Type: Technical debt.
- Priority: Medium.
- Status: Confirmed.
- Identified: 2026-12-07.

#### Description

The redesigned homepage follows a new editorial visual
system, while inspected legacy project pages retain
the previous visual identity.

The coexistence of both systems is documented and may
represent an intentional transitional state.

#### Acceptance criteria

- Inventory existing project pages.
- Compare their visual systems with the homepage.
- Identify typography, colour, navigation and spacing differences.
- Define the intended shared visual architecture.
- Establish a migration strategy.
- Preserve project-specific technical content.

### AUD-06 — Legacy project page favicon references

- [ ] Resolve AUD-06.
- Type: Bug.
- Priority: Medium.
- Status: Confirmed in inspected source files.
- Identified: 2026-12-07.

#### Description

Inspected legacy project pages contain favicon references
that do not correspond to the current asset location.

The homepage successfully loads `img/fav.ico`.

#### Acceptance criteria

- Inventory favicon references across all HTML pages.
- Correct invalid relative paths.
- Confirm successful HTTP responses for favicon resources.
- Validate both local and GitHub Pages environments.

### AUD-07 — Lighthouse and cross-browser validation

- [ ] Resolve AUD-07.
- Type: Quality assurance.
- Priority: Medium.
- Status: Pending validation.
- Identified: 2026-12-07.

#### Description

The roadmap requires cross-browser testing and Lighthouse
validation. Completion evidence has not yet been established
during the current audit.

#### Acceptance criteria

- Test the homepage in Chromium and Firefox.
- Test representative project pages.
- Run Lighthouse against the deployed environment.
- Record performance, accessibility, best practices and SEO results.
- Document identified regressions.
- Create additional backlog entries where necessary.

### AUD-08 — Historical redesign branch lifecycle

- [ ] Resolve AUD-08.
- Type: Investigation.
- Priority: Low.
- Status: Investigation.
- Identified: 2026-12-07.

#### Description

The branch `redesign/visual-identity-2026` remains available
after integration into `main`.

At the established baseline, the file-level difference
between both branches is limited to generated GitHub
statistics data.

No unique redesign implementation requiring recovery
has been identified.

#### Acceptance criteria

- Verify commit ancestry and merge history.
- Confirm that no exclusive development work remains.
- Determine whether the branch should be retained or deleted.
- Document the decision.
- Obtain explicit approval before branch deletion.

### AUD-09 — Excessive spacing during anchor navigation

- [ ] Resolve AUD-09.
- Type: UX investigation and correction.
- Priority: Medium.
- Status: Investigation.
- Identified: 2026-12-07.

#### Description

Desktop visual inspection identified excessive vertical
space between the persistent navigation header and
section content after following internal anchor links.

The behaviour was observed in the selected projects
and beyond-code sections.

The visual symptom is confirmed. Its technical cause
has not yet been established.

#### Investigation scope

- `css/home.css`
- `index.html`
- `scripts/main.js`
- Section padding
- `scroll-margin-top`
- `scroll-padding-top`
- Header height and positioning
- JavaScript scrolling behaviour
- Responsive spacing rules

#### Acceptance criteria

- Identify the technical cause of excessive spacing.
- Establish an appropriate anchor landing position.
- Prevent section content from being hidden behind the header.
- Preserve intentional editorial spacing during natural scrolling.
- Validate every homepage navigation anchor.
- Validate desktop and mobile behaviour.
- Verify direct navigation through URL fragments.

### AUD-10 — English translation resource HTTP 404

- [ ] Resolve AUD-10.
- Type: Bug.
- Priority: High.
- Status: Confirmed.
- Identified: 2026-12-07.

#### Description

The internationalisation implementation requests
`i18n/en-GB.json`, while the repository contains
`i18n/en.json`.

The local HTTP server recorded the following response:

    GET /i18n/en-GB.json HTTP/1.1 404

The embedded translation fallback may conceal this
resource-loading failure from visitors.

#### Scope

- `scripts/i18n.js`
- `scripts/i18n-data.js`
- `i18n/en.json`
- `i18n/pt-BR.json`
- Language identifiers and resource resolution

#### Acceptance criteria

- Establish a consistent language identifier convention.
- Correct translation resource resolution.
- Ensure English and Portuguese resources return HTTP 200.
- Verify language switching on the homepage and project pages.
- Verify fallback behaviour independently.
- Confirm the absence of translation-related HTTP 404 responses.
- Update internationalisation documentation where necessary.

### AUD-11 — Mobile and responsive layout validation

- [ ] Resolve AUD-11.
- Type: Quality assurance.
- Priority: Medium.
- Status: Pending validation.
- Identified: 2026-12-07.

#### Description

Preliminary desktop inspection was completed.
Mobile and intermediate viewport behaviour has not
yet been systematically validated.

No specific mobile layout defect is currently confirmed.

#### Acceptance criteria

- Test representative mobile, tablet and desktop viewports.
- Verify responsive navigation and menu interactions.
- Verify typography scaling and readability.
- Verify image sizing and cropping.
- Verify anchor navigation.
- Check for horizontal overflow.
- Verify language and theme controls.
- Document any identified defects.

### AUD-12 — Language and theme preference persistence

- [ ] Resolve AUD-12.
- Type: Quality assurance.
- Priority: Medium.
- Status: Pending validation.
- Identified: 2026-12-07.

#### Description

The homepage successfully rendered Portuguese content
and the dark visual theme during preliminary inspection.

However, preference persistence and consistency across
navigation, reloads and browser sessions have not
yet been systematically validated.

#### Acceptance criteria

- Verify language preference persistence after reload.
- Verify theme preference persistence after reload.
- Verify persistence across browser sessions.
- Verify preference consistency between homepage and project pages.
- Verify default behaviour when no preference is stored.
- Verify behaviour when local storage is unavailable.
- Document any inconsistencies.

### Audit closure criteria

- [ ] All identified findings have a backlog identifier.
- [ ] Confirmed defects are distinguished from investigations.
- [ ] Every backlog entry has a priority and acceptance criteria.
- [x] Production and local environments have been compared.
- [ ] Documentation inconsistencies have been recorded.
- [ ] Outstanding validation activities have been identified.
- [ ] Final backlog has been reviewed and approved.
- [ ] Audit closure report has been produced.

Audit closure does not require implementation of every
backlog entry. Unresolved investigations and development
tasks may be carried forward into subsequent stages.

## Later, after the visual system is stable

- Add dedicated Open Graph metadata and `img/social/og-portfolio.jpg`.
- Evaluate dark mode through shared tokens; do not create a separate parallel design.
- Refresh project screenshots when product interfaces materially change.

Future ideas belong here or in project issue trackers, not in the homepage navigation.
