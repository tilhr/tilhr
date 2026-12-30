<!-- provenloom-banner:start -->
<picture>
  <source media="(max-width: 720px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tilhr/tilhr/main/assets/readme-banner/v2/terrain-signal/compact-dark.svg">
  <source media="(max-width: 720px)" srcset="https://raw.githubusercontent.com/tilhr/tilhr/main/assets/readme-banner/v2/terrain-signal/compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tilhr/tilhr/main/assets/readme-banner/v2/terrain-signal/wide-dark.svg">
  <img width="100%" alt="Provenloom decorative banner." src="https://raw.githubusercontent.com/tilhr/tilhr/main/assets/readme-banner/v2/terrain-signal/wide-light.svg">
</picture>
<!-- provenloom-banner:end -->

# Tyler Rodgers

Independent research and engineering on infrastructure reliability, Linux systems, and automation. The work asks practical questions: What should trigger an alert? How can a release be verified? What evidence is enough to declare recovery?

## Start here

- [Browse research](https://tilhr.github.io/research-and-case-studies/overview/): Read working papers with evidence and limitations alongside each finding.
- <a name="reliability-simulation-labs"></a><a name="engineering-challenges"></a>[Run an engineering challenge](https://tilhr.github.io/research-and-case-studies/labs/): Try interactive labs built around fictional scenarios.
- [Reproduce an offline test](https://github.com/tilhr/buprint-sync#try-a-complete-review): Replay a buprint Sync inventory approval using sample data. See the [tested revision](https://github.com/tilhr/buprint-sync/tree/31825eca617fde762709844ec392d182e568914c#try-a-complete-review) and [passing checks](https://github.com/tilhr/buprint-sync/actions/runs/48135271678). Live Windows capture validation is still pending.

## Barndoor

Barndoor is an independent infrastructure reliability project. Its public case studies focus on three decisions:

- <a name="reliability-decisions-across-a-monitoring-platform"></a><a name="service-health-and-verified-recovery"></a>**When to trust a backup.** [Run the recovery evidence demo](https://github.com/tilhr/research-and-case-studies#runnable-example-recovery-evidence) to see how missing, stale, or recent restore evidence changes a recovery decision. The demo uses synthetic data.
- <a name="change-management-on-a-shared-public-host"></a><a name="verifying-a-public-web-release"></a>**What to verify after a release.** [Read the release verification case](https://github.com/tilhr/research-and-case-studies/blob/main/before-the-alarm.md#4-three-decisions-from-barndoor) to see why checking what visitors receive and confirming the deployed revision are separate tests.
- <a name="human-review-for-ai-assisted-operations"></a><a name="traceable-search-for-engineering-decisions"></a>**When automation should stop.** [Read the automation case](https://github.com/tilhr/research-and-case-studies/blob/main/before-the-alarm.md#5-when-ai-joins-the-control-loop) for a rule operators can test: hold a proposed action when evidence is stale, the revision doesn’t match, or the action falls outside the approved scope.

**[TX-01](https://github.com/tilhr/tx-01)** is a compact edge-infrastructure rack with independent ESP32 instrumentation, modular 3D-printable fabrication, and evidence-driven commissioning. The portable telemetry prototype has passed host-side tests; physical hardware qualification is pending.

## Other work

**[Glyphburn](https://github.com/tilhr/glyphburn)** is a browser typing arcade with a sci-fi cockpit. Type incoming words to intercept hazards and fly through 30 destinations.

**Haystack** is a Discord app for simulated trading. The [user guide](https://tilhr.github.io/haystack/) and [documentation checks](https://github.com/tilhr/haystack/blob/main/.github/workflows/validate.yml) are public. Implementation and operational details are not published.

### Legacy contributions

- **Tilhr Technology** — an early developer-community website and web design portfolio.
- **Æthergen (MintSuite LLC)** — contributed to the concept, gameplay development, and technical direction of a collaborative Unreal Engine virtual-reality game project.
- **MintSuite landing page** — built the startup’s company landing page as part of its early web development.
- **West Bay USA** — historical community website for a Clash of Clans clan.
- **[TM44](https://github.com/tilhr/TM44)** — archived Discord application documentation; the implementation is not published in the repository.
- **[Tip Calculator](https://github.com/tilhr/Tip-Calculator)** — collaborative JavaScript coursework with original requirements and design artifacts.

Historical projects are not maintained services.

[LinkedIn](https://www.linkedin.com/in/tilhr/)
