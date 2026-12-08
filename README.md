# Tyler Rodgers

Tyler works on critical infrastructure in Texas. Outside work, Tyler builds and maintains Barndoor, a Linux server and software stack for personal projects. Running both the hardware and software stacks makes it possible to trace how failures show up across layers and document what an operator needs to verify before declaring a service recovered.

**Start here:** [Before the Alarm](https://github.com/tilhr/research-and-case-studies/blob/main/before-the-alarm.md) · [buprint Sync replay](https://github.com/tilhr/buprint-sync/tree/e9ad988d410a29d71325c5c59c064d6fb2ce1952#try-a-complete-review) · [Haystack user guide](https://tilhr.github.io/haystack/)

### Selected work

**Research and Case Studies**  
**Claim:** An alert is useful only if it leaves time to act and verify. **Evidence:** [Before the Alarm](https://github.com/tilhr/research-and-case-studies/blob/main/before-the-alarm.md) ties that idea to operator records and published postmortems. **Limit:** The proposed Haystack experiment has not been run.

**buprint Sync**  
**Claim:** Imported observations don't change inventory without operator approval. **Evidence:** [Reproducible SQLite replay](https://github.com/tilhr/buprint-sync/tree/e9ad988d410a29d71325c5c59c064d6fb2ce1952#try-a-complete-review). **Limit:** Live Windows qualification of the public build is pending.

**Haystack**  
**Claim:** A Discord app for simulated trading, with no real orders. **Evidence:** [User guide](https://tilhr.github.io/haystack/) and [public documentation and site checks](https://github.com/tilhr/haystack). **Limit:** The public repository doesn't include the application backend.

## Barndoor

**Barndoor is an ongoing applied computer science project.** It supports personal websites, Discord applications, and monitoring tools.

The work spans service checks, deployments, and recovery testing. Public dashboards expose only selected information, and consequential changes stay under human review.

[Barndoor case studies](#service-health-and-verified-recovery) · [Haystack user guide](https://tilhr.github.io/haystack/)

[Engineering portfolio](https://tylerrodgers.space/) · [Platform architecture](https://tylerrodgers.space/barndoor/) · [Build log](https://tylerrodgers.space/build-log/) · [LinkedIn](https://www.linkedin.com/in/tilhr/)

<a name="reliability-decisions-across-a-monitoring-platform"></a>

### Service health and verified recovery

Unified incident reporting across Barndoor’s dashboard, Discord tools, and APIs. Each interface uses the same rule to distinguish active incidents from resolved events. An operator can switch views during an investigation and see the same incident state, with the original events available for review.

Recovery status is traceable to three checks. The latest backup must be recent, its integrity check must pass, and a restore drill must succeed. The history retains each drill, so an operator can see exactly which restore supports the current status.

At the July 8, 2026 release, **all 15 monitored services passed their health checks**. The public dashboard and API passed their smoke tests, and the deployed dashboard files matched the reviewed Git revision by hash. [Recovery and monitoring release notes](https://tylerrodgers.space/build-log/)

<a name="change-management-on-a-shared-public-host"></a>

### Verifying a Public Web Release

Released a new HTTPS site and verified that public pages returned the expected responses and redirects preserved the requested paths.

A later deployment was limited to website files. Verification compared the deployed files with the reviewed Git revision and covered seven public routes, canonical redirects, and expected access behavior.

<a name="human-review-for-ai-assisted-operations"></a>

### Traceable search for engineering decisions

**Chronicle v0.1** is an offline tool for finding past engineering decisions and tracing each result to its source. It distinguishes reviewed Git history, observations from the running system, and operator notes. When records disagree, the search result flags the conflict and keeps the underlying evidence visible.

A companion review workflow binds each proposed change to a Git revision and an approved set of files and commands. The August 2 acceptance tests confirmed that it rejected outdated revisions, altered manifests, and actions outside the approved scope. A human reviewer decides which results enter the maintained documentation. [Chronicle design and acceptance tests](https://tylerrodgers.space/build-log/)

### Applications and operator tools

| Project | Implementation and validation |
| --- | --- |
| Edge monitoring | Applied freshness checks to authenticated Raspberry Pi reports. Tested stale readings, outages, and recovery offline. Wrote a runbook so another operator can trace a stale reading through the logs, restore reporting, or roll back a change. [Runbook overview](https://tylerrodgers.space/build-log/) |
| Operator console | Deployed an 800 × 480 Raspberry Pi 5 wallboard for service and power telemetry. Verified touch input on the physical display after reboot and checked the hardware watchdog. |
| UPS monitoring | Separated live power readings from power-loss and restoration events so an operator can reconstruct an outage from the event history. |
| Cross-platform tooling | Standardized status reporting across Bash, Python, Node.js, and PowerShell checks. Validated color and plain-text output in PowerShell 7 and Windows PowerShell 5.1. |
| Haystack | Built a Discord paper-trading app with separate portfolios and leaderboards for each server. GitHub Actions validates page structure and local links on the public documentation site. [User guide](https://tilhr.github.io/haystack/) · [Repository](https://github.com/tilhr/haystack) · [Page checks](https://github.com/tilhr/haystack/blob/main/scripts/validate_pages.py) · [Workflow](https://github.com/tilhr/haystack/blob/main/.github/workflows/validate.yml) |

## Professional background and teaching

Earlier experience includes data center work in Santa Clara and contract IT project management for Tri-Valley Ice. At Transit Systems Engineering in Oakland, Tyler planned office infrastructure that let engineers keep collaborating on CAD projects during cloud outages.

Tyler teaches by starting with a task the learner wants to do and letting them take the keyboard. Working through the decisions together gives them room to ask questions and practice an approach they can use on their own.

Earlier software work includes C++ data structures coursework and a team-built web calculator with its original requirements and wireframes. [Learn-Cpp](https://github.com/tilhr/Learn-Cpp) · [Calculator maintenance PR](https://github.com/tilhr/Tip-Calculator/pull/1) · [Current engineering work](https://tylerrodgers.space/now/)
