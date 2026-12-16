# Security Policy

This policy applies to every package published from a repository of the
[solidora](https://github.com/solidora) organization.

## Scope

Reports about the packages a solidora repository publishes are in scope. Reports about a
third-party library a package adapts or integrates with should go to that project instead,
unless the issue is specifically in how the solidora package uses it.

A solidora package is not a validation layer: validate untrusted input in your application,
before it reaches the package. A repository's `ARCHITECTURE.md` describes what its packages do
check, and what they leave to you.

## Dependencies

Solidora packages declare **no runtime dependencies**. A package that adapts a third-party
library declares it, and any sibling package it needs, as a peer dependency, which your
application installs and picks the version of. Nothing a repository installs to build and test
itself is reachable from a published package, and CI fails a package that declares one.

The dependency checks are deliberately asymmetric:

- Every push audits the whole dependency tree against the commit it builds on, and **fails** on
  an advisory the push introduces, so the tree does not get worse.
- Advisories already present are **reported, not blocking**. They sit in build and test
  tooling, which no published package pulls in.
- Pull requests also run GitHub's dependency review, for licenses and the actions the
  workflows use.

Packages are published from CI with npm provenance, so each published version carries a signed
attestation tying it to the commit and workflow that built it. `npm audit signatures` verifies
it from an installed tree, and each version's page on npm shows it under Provenance.

## Supported Versions

Only the **latest published version of each package** is supported with security fixes; there
are no maintained long-term-support branches.

## Reporting a Vulnerability

Please report suspected vulnerabilities privately, not through a public issue, using GitHub's
private vulnerability reporting:

1. Go to the **Security** tab of the affected repository.
2. Click **Report a vulnerability**.
3. Include the affected package(s) and version(s), a description of the vulnerability and its
   impact, and steps to reproduce or a minimal example, if available.

This opens a private draft security advisory visible only to the maintainers, so no report
content or reporter contact details are exposed publicly.

If confirmed, a fix will be prioritized and released as a patch version through the normal
release process, and credit will be given in the advisory and release notes unless you'd prefer
to stay anonymous.

Please do not open a public issue for a suspected vulnerability until a fix has been released.
