# John Finnerty

I'm a software developer and technology consultant in Christchurch, New Zealand. I build Android and desktop tools and help New Zealand businesses with websites, email and connectivity.

My current focus is [RustUse](https://github.com/johnfinnerty-nz/RustUse), a native Windows 11 computer-use daemon and MCP proxy built in Rust. [See the architecture and test notes](https://finnerty.me/projects/rustuse.html). I also build [PrintR](https://github.com/johnfinnerty-nz/PrintR) for local-network printing from Android through Windows or Linux.

[About my work](https://www.johnfinnerty.co.nz/about-john-finnerty.html) · [Software projects](https://finnerty.me/projects/) · [Consulting case studies](https://www.johnfinnerty.co.nz/projects.html) · [Source archive](https://finnerty.me/git/)

## Selected open-source contributions

Recent changes I contributed to other repositories, reviewed and merged by their maintainers. Merge dates are UTC.

- [Node.js QUIC documentation](https://github.com/nodejs/node/pull/65947). I documented when flow control causes `writev()` to reject with `ERR_INVALID_STATE`. I also added an example that uses `ondrain()` to check whether to retry after `writeSync()` returns `false`. Merged 15 September 2026. [Archived Node.js change](https://archive.softwareheritage.org/swh:1:rev:fa10566e6f148ee2a14c26e437642bc21498b86a). The Node.js [24.22.0 LTS](https://nodejs.org/en/blog/release/v24.22.0) and [26.10.0](https://nodejs.org/en/blog/release/v26.10.0) release notes credit this change.
- [Sentry .NET MongoDB sample](https://github.com/getsentry/sentry-dotnet/pull/5551). I removed the Sentry trace sampling setting from the sample and configured the OpenTelemetry tracer provider to sample every trace. Merged 9 September 2026. [Archived Sentry change](https://archive.softwareheritage.org/swh:1:rev:0004ef864fa79fb0090c715d68be2d31e7055192).
- [VEDA documentation: sidebar link](https://github.com/team-odsi/veda-docs/pull/292). Corrected a quickstart notebook sidebar link. Merged 17 September 2026.

These are individual code or documentation contributions, not employment, partnerships or endorsements. The linked pull requests show the exact scope and review history.

## Current project focus

- [A reversible CSV import](https://finnerty.me/reversible-csv-import.html) uses a fictional inventory to demonstrate review holds, scoped imports and rollback.
- [What does a prototype prove?](https://finnerty.me/projects/evidence-patterns.html) pairs three public project examples with a worksheet for recording observations and limits.

### RustUse

RustUse is my native Windows 11 computer-use daemon (`win-agentd.exe`) and thin MCP stdio proxy (`win-agent-mcp.exe`) written in Rust. It keeps Direct3D11 screen capture, UI Automation, offline Windows OCR and a sandboxed QuickJS-NG engine warm in one process under the MIT licence.

- [Architecture diagram and test evidence](https://finnerty.me/projects/rustuse.html)
- [Public repository](https://github.com/johnfinnerty-nz/RustUse)
- [RustUse v0.1.0 release archive and SHA256SUMS.txt](https://github.com/johnfinnerty-nz/RustUse/releases/tag/v0.1.0)

### Salience

Salience is a private Android prototype exploring low-friction personal check-ins, calm interface wording and local-first design thinking. The public material documents interface decisions and prototype states; it does not present Salience as a medical product, treatment tool, public service or app-store release.

- [Salience project notes on GitHub](https://github.com/johnfinnerty-nz/salience-project-notes)
- [Salience project page on finnerty.me](https://finnerty.me/projects/salience.html)

### PrintR

PrintR is my active local-network printing project for Android, Windows and Linux. The September 1.1 development work includes a desktop dashboard, document conversion and Android pairing over pinned HTTPS.

- [Project evidence and real application screenshots](https://finnerty.me/projects/printr.html)
- [Successful Windows, Linux and Android verification run](https://github.com/johnfinnerty-nz/PrintR/actions/runs/35485154742)
- [Recorded validation and remaining release gates](https://github.com/johnfinnerty-nz/PrintR/blob/ded072d1000cb88eb6bebb2e663db08bacc552cf/docs/validation-1.1.0.md)

I have also tested PrintR and confirmed it works on my own printer. That hands-on check is separate from the documented mock-mode screenshots and is not a claim of wider printer compatibility. The latest [PrintR Android release is 1.1.1](https://github.com/johnfinnerty-nz/PrintR/releases/tag/v1.1.1). The Windows and Linux agents remain at 1.1.0.

## Public repositories

- [RustUse](https://github.com/johnfinnerty-nz/RustUse) - native Windows 11 computer-use daemon and MCP stdio proxy in Rust (Direct3D11CaptureFramePool, UI Automation, offline WinRT OCR and QuickJS-NG).
- [PrintR](https://github.com/johnfinnerty-nz/PrintR) - Android-to-Windows and Linux local-network printing project with real screenshots, test evidence, setup notes and security documentation.
- [Public Build Note Generator](https://github.com/johnfinnerty-nz/public-build-note-generator) - dependency-free browser utility for drafting evidence-aware project build notes.
- [Salience source snapshot](https://github.com/johnfinnerty-nz/salience-source) - privacy-reviewed source snapshot for an in-development local-first Android and web prototype.
- [Care Finder source](https://github.com/johnfinnerty-nz/healthcare-finder-nz) - an in-development New Zealand support-information prototype exploring clearer first steps to established services. Public source and [project notes](https://finnerty.me/projects/care-finder-aotearoa.html) document the work; it is not a clinical or official service.

## Selected work

| Project | Current public reference |
| --- | --- |
| RustUse | [Architecture and test notes](https://finnerty.me/projects/rustuse.html) |
| Cookr | [Cooking-planning project note](https://finnerty.me/projects/cookr.html) |
| Care Finder Aotearoa | [Support-information prototype notes](https://finnerty.me/projects/care-finder-aotearoa.html) |
| NZ Live Radio | [New Zealand radio-directory project note](https://finnerty.me/projects/nz-live-radio.html) |
| RTL Radio | [SDR and radio-monitoring project note](https://finnerty.me/projects/rtl-radio.html) |
| APAA | [Public-data archive reference](https://finnerty.me/apaa/) |
| Salience | [Private Android prototype notes](https://github.com/johnfinnerty-nz/salience-project-notes) |

## Main-site project case studies

- [Care Finder Aotearoa case study](https://www.johnfinnerty.co.nz/projects/care-finder-aotearoa.html)
- [Cookr case study](https://www.johnfinnerty.co.nz/projects/cookr.html)
- [NZ Change Map case study](https://www.johnfinnerty.co.nz/projects/nz-change-map.html)
- [NZ Political Promise Tracker case study](https://www.johnfinnerty.co.nz/projects/nz-political-promise-tracker.html)
- [Project Jaunt case study](https://www.johnfinnerty.co.nz/projects/project-jaunt.html)
- [Code Red Aotearoa case study](https://www.johnfinnerty.co.nz/projects/code-red-aotearoa.html)

## Working approach

My public project pages explain the problem being explored, the implementation evidence available and the current project status. They describe limitations and link to the relevant source or project notes. Early-stage work is labelled as such rather than presented as a launched product.

For project context and contact details, visit [finnerty.me](https://finnerty.me/) or [johnfinnerty.co.nz](https://www.johnfinnerty.co.nz/).
