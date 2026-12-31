# cra-watch

**Does anything you ship have a known-exploited vulnerability right now?**

On **11 September 2026** the EU Cyber Resilience Act's reporting obligations became
enforceable. Under Article 14 of Regulation (EU) 2024/2847, a manufacturer of a
product with digital elements made available on the EU market must report an
**actively exploited** vulnerability to their coordinating national CSIRT and ENISA
**within 24 hours** of becoming aware of it.

Note the wording. Not "critical". Not "CVSS 9.8". Not "there's a PoC on GitHub".
**Actively exploited.** That is a far smaller set than your vulnerability scanner's
output — and it is the only set that starts a 24-hour clock.

**No install?** Paste a lockfile or SBOM into the free browser checker — parsed
client-side in your browser (component names and versions are queried against
the public OSV.dev API; no file contents are uploaded to us):
<https://cra.toledotechnologies.com/check/>

Most tools hand you 400 CVEs and let you work out which ones matter. `cra-watch`
answers one question:

> Of everything I actually ship, is any of it on the list of things being exploited
> in the wild today?

```
  2 KEV MATCH(ES) - MANUAL DECISION REQUIRED NOW

  CVE-2021-44228  (GHSA-jfh8-c2jp-5v3q)
    component      org.apache.logging.log4j:log4j-core 2.14.1  [Maven]
    known as       Apache Log4j2 Remote Code Execution Vulnerability
    KEV listed     2021-12-10   ransomware use: Known

  If you confirm exploitation in your product, the clock is:

    Early warning     within 24h    2026-09-15 08:40:10 UTC
    Notification      within 72h    2026-09-17 08:40:10 UTC
    Final report      within 14 days after a corrective or mitigating measure is available.
                      No final-report date is inferred from awareness alone (Art. 14(2)(c)).
```

## Install

No account, no signup, no telemetry. Standard library only — Python 3.9+.

```bash
curl -fsSL https://raw.githubusercontent.com/ntoledo319/cra-watch/main/cra_watch.py -o cra-watch
chmod +x cra-watch
./cra-watch scan
```

Or clone:

```bash
git clone https://github.com/ntoledo319/cra-watch.git
cd cra-watch && python3 cra_watch.py scan /path/to/your/project
```

Homebrew:

```bash
brew tap ntoledo319/cra
brew install cra-watch
```

As a pre-commit hook — runs only when a lockfile changes, so it never blocks a
commit in a repo that has no dependency manifest:

```yaml
repos:
  - repo: https://github.com/ntoledo319/cra-watch
    rev: v1.1.0
    hooks:
      - id: cra-watch
```

Exit codes are CI-shaped: `0` nothing on KEV, `1` at least one KEV match, `2` no
dependency manifests found.

## Use

```bash
cra-watch scan                      # scan the current directory
cra-watch scan /path/to/project     # scan somewhere else
cra-watch scan --sbom sbom.json     # scan a CycloneDX or SPDX SBOM
cra-watch scan --json               # machine-readable, for CI
cra-watch clock --at 2026-09-14T09:00:00Z   # 24h & 72h deadlines from awareness
cra-watch clock --at 2026-09-14T09:00:00Z --fix-at 2026-09-18T12:00:00Z  # + 14d final report
```

**Exit codes** — designed to be a CI gate:

| code | meaning |
|---|---|
| `0` | no KEV matches |
| `1` | at least one KEV match, human decision required |
| `2` | nothing scannable found |

### In CI (GitHub Action)

Install from [GitHub Marketplace (`cra-watch`)](https://github.com/marketplace/actions/cra-watch):

```yaml
# .github/workflows/cra-watch.yml
name: cra-watch
on:
  schedule: [{ cron: "0 6 * * *" }]   # the KEV catalogue changes; your answer can too
  push:
jobs:
  kev:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ntoledo319/cra-watch@v1.1.0
        with:
          json-output: cra-watch.json
          fail-on-match: "true"
```

You can also pass `sbom: path/to/sbom.json` to scan a CycloneDX or SPDX JSON SBOM directly instead of walking the repository tree.

Run it on a **schedule**, not just on push. The KEV catalogue gains entries
continuously. A repository that was clean yesterday can be a reporting question
today without a single line of your code changing. That is the whole reason this
needs to be a cron job and not a one-off audit.

## What it reads

Walks your tree (skipping `node_modules`, `vendor`, `target`, `.venv`, …) and parses:

| Ecosystem | Files |
|---|---|
| npm | `package-lock.json`, `npm-shrinkwrap.json`, `yarn.lock`, `pnpm-lock.yaml` |
| PyPI | `requirements*.txt` (pinned `==`), `poetry.lock`, `Pipfile.lock` |
| Go | `go.sum` |
| crates.io | `Cargo.lock` |
| RubyGems | `Gemfile.lock` |
| Packagist | `composer.lock` |
| NuGet | `packages.lock.json` |
| Maven | `gradle.lockfile` |
| SBOM | CycloneDX JSON, SPDX JSON (`--sbom`) |

## How it decides

```
your lockfiles  ──▶  OSV.dev  ──▶  advisories  ──▶  CVE aliases
                                                         │
              CISA Known Exploited Vulnerabilities  ──────┤
                                                         ▼
                                              the intersection
                                        = your reporting shortlist
```

Two free, authoritative, public sources. [OSV.dev](https://osv.dev) resolves
package+version to advisories. The [CISA KEV
catalogue](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) is the
closest thing to a public register of what is genuinely being exploited. The
intersection is small enough to act on.

KEV is cached locally for 6 hours (`--refresh` to force).

## The honest caveats

**This is engineering tooling, not legal advice.** It does not tell you whether to
file. It tells you which handful of components deserve the ten minutes of human
thought that produce that decision.

Three things it deliberately does not claim:

1. **A KEV listing is not proof of exploitation in *your* product.** Article 14's
   test is whether the vulnerability is being actively exploited in the product
   you placed on the market. If the vulnerable code path is unreachable in your
   build, the answer may be no. The Commission's July 2026 guidance is explicit
   that reachability matters for third-party components. `cra-watch` cannot judge
   reachability. A person has to.
2. **KEV is not the legal definition of "actively exploited."** It is a US
   government catalogue, it lags, and it is not exhaustive. Your own telemetry,
   an incident report from a customer, or a credible threat-intel feed can start
   the clock before CISA ever lists the CVE.
3. **Clean output is not a compliance certificate.** It means these two public
   sources do not currently intersect for your dependency graph. That is a useful
   fact and a dated, reproducible one. It is not immunity.

What you should do with either result is the same: **write down what you knew, when
you knew it, and why you decided as you did.** That contemporaneous record is what
defends the decision months later — far more than any scanner's output.

## Scope, plainly

`cra-watch` covers **third-party components you declare in a lockfile**. It does not
scan your own source for vulnerabilities, does not do reachability analysis, does
not read binaries or container images, and does not detect vendored or
statically-linked code that never appears in a manifest. Those are real gaps and
you should know about them rather than discover them.

## Related

The free tool finds the shortlist. Deciding and filing under a 24-hour UTC clock is a
process problem — who is accountable, what the early warning says when you still
know almost nothing, what evidence defends a decision *not* to report.

- **[Free synthetic evidence-log sample](https://cra.toledotechnologies.com/samples/cra-evidence-sample.html)** — preview how observations stay separated from reportability decisions during an open investigation.
- **[CRA 24-Hour Reporting Kit ($149, instant download)](https://toledotechnologies.gumroad.com/l/cra-reporting-kit)** — Article 14 decision tree, worked UTC clocks (actively exploited vulnerability vs. severe incident), fill-in early-warning / 72-hour / final-report templates, contemporaneous evidence log, roles for the first 24 hours, and a 30-minute tabletop dry-run (6 editable Markdown files + combined PDF).
- **[Vulnerability Handling Starter Pack ($29)](https://toledotechnologies.gumroad.com/l/starter-pack)** — RFC 9116 `security.txt`, coordinated disclosure policy, intake & triage runbook, advisory/CVE process, and the 5 baseline files that belong in every repo.
- **[`pld-watch` (free, MIT)](https://github.com/ntoledo319/pld-watch) & [EU Product Liability Directive Kit ($149)](https://toledotechnologies.gumroad.com/l/pld-kit)** — for the separate post-December 2026 strict-liability question under Directive (EU) 2024/2853 (*which components you ship are past upstream end-of-life and can no longer receive security updates?*).

## Further reading & free interactive tools (EUR-Lex cited)

- **[CRA Article 14 reporting template & live UTC deadline calculator](https://cra.toledotechnologies.com/cra-reporting-template/)** — statutory 24h / 72h / final-report field outlines + client-side UTC clock calculator (`Art. 14(2)(c)` 14d post-fix vs `Art. 14(4)(c)` 1 month post-72h).
- **[CRA product classification & conformity assessment finder](https://cra.toledotechnologies.com/cra-product-classification/)** — interactive Annex III Class I / Class II / Annex IV Critical & Article 32 self-assessment vs notified-body finder.
- **[CRA 2026 vs 2027 readiness checklist (interactive)](https://cra.toledotechnologies.com/cra-compliance-checklist/)** — browser-local 12-item checklist splitting live Art. 14 obligations from 11 Dec 2027 Annex I obligations.
- **[Free browser EU PLD EOL checker & scope check](https://cra.toledotechnologies.com/eol-check/)** · **[EU CRA vs EU PLD side-by-side](https://cra.toledotechnologies.com/cra-vs-pld/)**
- **Free templates:** [Technical documentation (Annex VII)](https://cra.toledotechnologies.com/cra-technical-documentation/) · [EU Declaration of Conformity (Annex V)](https://cra.toledotechnologies.com/cra-eu-declaration-of-conformity/) · [User instructions (Annex II)](https://cra.toledotechnologies.com/cra-annex-ii-user-information/) · [CVD & `security.txt`](https://cra.toledotechnologies.com/vulnerability-disclosure-policy-template/)
- **Article 14 & core guides:** [Article 14 reports](https://cra.toledotechnologies.com/article-14/) · [ENISA Single Reporting Platform (Art. 16)](https://cra.toledotechnologies.com/enisa-single-reporting-platform/) · [Which CSIRT to notify (EU & non-EU)](https://cra.toledotechnologies.com/which-csirt-to-notify/) · [CRA penalties & small-firm relief (Corrigendum OJ L 2025/90555)](https://cra.toledotechnologies.com/cra-penalties/) · [Actively exploited](https://cra.toledotechnologies.com/actively-exploited/) · [Severe incidents](https://cra.toledotechnologies.com/severe-incident/) · [Legacy products (Art. 69(3))](https://cra.toledotechnologies.com/products-already-on-market/) · [Open-source & stewards](https://cra.toledotechnologies.com/open-source-cra/) · [Support period](https://cra.toledotechnologies.com/support-period/) · [SBOM & BSI TR-03183-2](https://cra.toledotechnologies.com/sbom-requirements/)
- **Auf Deutsch:** [Alle 22 deutschsprachigen Leitfäden, Vorlagen & interaktiven Tools (CRA & EU-Produkthaftung)](https://cra.toledotechnologies.com/de/)

## Licence

MIT © Toledo Technologies LLC. Use it, fork it, ship it in your pipeline.

Not affiliated with, endorsed by, or connected to ENISA, the European Commission,
or CISA. Data is fetched from their public feeds at runtime.
