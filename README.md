# Tyler Rodgers

I’m a datacenter technician and the builder behind **Barndoor**, my self-hosted infrastructure platform. The part I enjoy most is figuring out what an operator can trust when something goes wrong. Barndoor gives me a place to test that question on physical hardware, in deployment tooling, and during actual restore drills.

[Engineering portfolio](https://tylerrodgers.space/) · [Platform architecture](https://tylerrodgers.space/barndoor/) · [Engineering build log](https://tylerrodgers.space/build-log/)

## Featured case study · A network operations center I tested at the touchscreen

I built a Raspberry Pi 5 appliance that puts host health, UPS readings, and recent events on a seven-inch, 800×480 touchscreen. The Pi runs the operator display. The main server runs the services it monitors.

**The fault.** During bring-up, the Pi registered duplicate display and touch devices. I traced the duplication to automatic panel detection and a manual overlay both claiming the same hardware. I kept automatic detection, removed the redundant overlay, and added a diagnostic check for the expected device count.

**How I accepted the fix.** I rebooted the appliance and checked for one active panel and one touchscreen. Then I operated the dashboard by touch, checked thermals, and verified the 30-second hardware watchdog. Those tests answer a question a desktop screenshot can’t answer. *After a reboot, can I walk up to the panel and use it?*

The wallboard also had to make repeated events readable on a small screen. It groups adjacent matching events within five minutes and displays their count. Different severities stay separate, and the original event history remains available. [July 25–26 build notes](https://tylerrodgers.space/build-log/)

## Recovery engineering · When should a backup turn green?

A backup job can finish successfully while the operator still has no proof the data will restore. I made Barndoor’s recovery status depend on three pieces of evidence. The backup must be recent, verification must pass, and a restore drill must succeed. A newer successful drill can resolve an earlier failure while the failed attempt stays in the history.

I applied that distinction to operations tooling as well. Maintenance checks now surface blocking restart, readiness, and final-health failures. An operator can look at the recovery record and see **which check earned the green indicator**. [Recovery model](https://tylerrodgers.space/barndoor/) · [June 29 build notes](https://tylerrodgers.space/build-log/)

## More engineering case studies

| Project | Engineering decision | What I checked |
| --- | --- | --- |
| **Authenticated edge telemetry** | A Pi Zero sends signed health reports. Report age is part of the health decision, so an old healthy reading expires. | Synthetic tests exercise healthy, stale, outage, malformed-report, and recovery cases without taking the live node offline. |
| **UPS monitoring** | I used Network UPS Tools to distinguish an ongoing power condition from a change that deserves an event. | Operators can trace loss and restoration of power while the dashboard continues to show the current UPS reading. |
| **Shipping a public site from bare metal** | I launched Barndoor Labs through Caddy and later reconciled the public site with its reviewed source. | At launch I checked HTTPS, redirects, and existing sites. In August I verified seven public routes and that the deployed files matched source. |
| **One health model for several consoles** | The dashboard, Discord tools, and operator scripts share service checks and distinguish active incidents from resolved ones. | At the July 8 release checkpoint, the deployed dashboard matched the repository and all **15 monitored services** passed their checks. |
| **Offline knowledge retrieval** | I built Chronicle to retrieve project decisions with their sources and make conflicting or stale evidence visible. | Its companion review workflow rejects mismatched context and altered manifests. A generated answer still needs human review before it enters maintained notes. |
| **Operator tooling across Linux and Windows** | I standardized how nested Bash, Python, Node, and PowerShell checks report a warning, failure, or skipped step. | I tested PowerShell 7 and Windows PowerShell 5.1, including forced-color and color-free output, and checked file hashes and rollback copies. |

[Platform and hardware](https://tylerrodgers.space/barndoor/) · [Dated test and release notes](https://tylerrodgers.space/build-log/) · [Current engineering work](https://tylerrodgers.space/now/)

## Haystack on Barndoor

Haystack is a Discord app for paper trading. It runs on Barndoor, my self-hosted infrastructure project. Each Discord server has its own simulated portfolios and leaderboard. I maintain a public documentation site where users can look up commands, understand the simulation, and find the app’s data policies.

| Explore | What you can inspect |
| --- | --- |
| [Haystack project](https://github.com/tilhr/haystack) | User documentation, product scope, and links to the app |
| [Page validation](https://github.com/tilhr/haystack/blob/main/scripts/validate_pages.py) | The Python checks behind the documentation site |
| [GitHub Actions workflow](https://github.com/tilhr/haystack/blob/main/.github/workflows/validate.yml) | How the repository runs those checks |
| [Project website](https://tm44.link/haystack) | The public entry point for Discord users |

## Earlier work

[Learn-Cpp](https://github.com/tilhr/Learn-Cpp) collects my data structures coursework. [Tip Calculator](https://github.com/tilhr/Tip-Calculator) preserves a team web project, including its requirements, wireframes, and implementation.

[Engineering portfolio](https://tylerrodgers.space/) · [Build log](https://tylerrodgers.space/build-log/) · [Project links](https://tm44.link)
