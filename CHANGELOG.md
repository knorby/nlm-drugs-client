# Changelog

## 0.1.3

### Patch Changes

- 8e58a20: Refresh the dependency lockfile to resolve the moderate semver ReDoS advisory (GHSA-rfgr-cjwv-66j6) flagged by `npm audit`, update outdated dev dependencies and pre-commit hooks, and pin GitHub Actions to current release SHAs.

## 0.1.2

### Patch Changes

- 632b186: Report 100% test coverage to Codecov, enforce full coverage in CI, and send the default page size when iterating MedlinePlus topics.

## 0.1.1

### Patch Changes

- Publish the real typed NLM client. The 0.1.0 build contained no exports; this
  release ships the actual API — RxNorm, RxTerms, RxClass, DailyMed,
  MedlinePlus Connect, MeSH, PubMed, PubChem, UMLS, and ClinicalTrials.gov
  clients with their types.

## 0.1.0

### Minor Changes

- 2023e91: Initial release.

<!-- Changesets generates entries below this line. Do not edit manually. -->
