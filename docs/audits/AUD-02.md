# AUD-02 — Production and Local Environment Equivalence

## Identification

- Task: PORT-20261210-02
- Investigation date: 2026-12-14
- Status: Resolved
- Outcome: Production compliant
- Corrective implementation required: No

## Objective

Determine whether discrepancies previously observed in externally
indexed content originated from a GitHub Pages deployment defect,
stale HTTP caching, or outdated search engine indexing.

## References

- Local baseline: d0cd1715229e4d866b4eb0b5dc54eff8e34d7507
- Remote reference: 5ce4a4a852fa81dabe2419094fe489336ca259bf
- Branch: main
- Production: https://eduardo45mp.github.io/portfolio/
- Latest observed deployment run: 49363666443

## Methodology

- Inspect local Git status and remote references.
- Fetch remote references without modifying working-tree files.
- Compare local and remote commits.
- Inspect GitHub Actions deployment history.
- Inspect production HTTP response headers.
- Compare SHA-256 hashes of versioned and published assets.
- Inspect homepage structure and internal references.
- Validate production routes and expected resource URLs.

## Results

### Repository equivalence

The remote branch was four commits ahead of the local baseline.
All four commits updated only data/github-stats.json.

No structural differences were identified between the local
and remote website assets.

### Deployment history

Five consecutive deployment workflow runs completed successfully
between 2026-12-10 and 2026-12-14.

The latest observed deployment was associated with the remote
reference commit.

### Production integrity

| Result | Count |
| --- | ---: |
| Identical across all three references | 22 |
| Identical to the updated remote reference | 1 |
| Unexpected mismatches | 0 |
| HTTP errors during integrity comparison | 0 |
| Total verified assets | 23 |

All 23 inspected production assets matched the remote reference
byte-for-byte, as verified using SHA-256.

The only expected difference from the local baseline was
data/github-stats.json.

### HTTP caching

Production returned HTTP 200 with consistent ETag,
Last-Modified and Content-Length headers.

The observed cache lifetime was 600 seconds.

No stale content was detected during the investigation.

### Navigation and resource availability

All five project page directory URLs returned HTTP 200.

The homepage root and explicit index.html URL returned HTTP 200.

Four resource URLs returned HTTP 404:

- /portfolio/fav.ico
- /portfolio/i18n/en-GB.json
- /portfolio/robots.txt
- /portfolio/sitemap.xml

The favicon and translation failures are attributable to
existing implementation issues, rather than deployment
inconsistencies.

### Related backlog items

- AUD-01: Five legacy project pages reference #projects
  instead of #work.
- AUD-04: No HTML consumer of data-stats-root was identified
  in tracked files. Further investigation is required.
- AUD-06: Four legacy project pages reference an incorrect
  favicon path.
- AUD-10: The translation loader requests en-GB.json,
  while the tracked resource is named en.json.
- AUD-12: Direct localStorage access requires functional
  validation under storage restrictions.

These findings remain within their respective backlog scopes.

## Limitations

- Historical search engine indexing was not independently verified.
- The original discrepancy observed on 2026-12-07 cannot
  be retrospectively attributed to a specific cause.
- The unauthenticated GitHub Pages configuration API
  returned HTTP 404.
- Interactive browser testing was outside this investigation.
- The integrity comparison covered 23 selected website assets,
  not every file in the repository.
- The robots.txt check covered the portfolio subdirectory,
  not the origin-level robots.txt.

## Conclusion

The production environment was consistent with the remote
repository reference at the time of investigation.

No current deployment defect or stale HTTP content was detected.

Outdated search engine indexing remains a plausible but
unconfirmed explanation for the historical discrepancy.

AUD-02 is resolved without corrective implementation.

## Change control

No application files, deployment workflows or production
configuration were modified during the investigation.
