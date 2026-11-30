# Tyler Rodgers

I work in datacenter operations. Outside work, I design and operate **Barndoor**, a personal infrastructure platform that runs public websites, Discord applications, and monitoring on bare-metal Linux. I’m interested in leading infrastructure teams responsible for change management, incident response, and recovery.

The operating question I keep coming back to is what the next person on shift needs to know. If a service looks down, which check should they trust? If a rollout passes, what has it actually proved? These are three decisions I’ve worked through on Barndoor.

[LinkedIn](https://www.linkedin.com/in/tilhr/) · [Engineering portfolio](https://tylerrodgers.space/) · [Public build log](https://tylerrodgers.space/build-log/)

## Reliability decisions across a monitoring platform

The operations dashboard reported a service down because its registry entry pointed to the wrong backend check. I corrected the mapping. That incident exposed a broader problem. A responder had to work out whether a warning described a live failure, an old event, or a fault in the monitoring itself.

I moved the distinction between active and resolved events into one shared rule used by the dashboard, Discord operations tools, and platform APIs. I also set a higher bar for declaring recovery. A green backup status requires a recent backup, successful verification, and a passing restore drill. A later successful drill can resolve a failed attempt while preserving both in the incident history.

At the July 8 release checkpoint, **all 15 monitored services passed their checks**, the deployed dashboard matched its reviewed source, and the public interface and API passed their smoke tests. An operator investigating a red indicator can trace it to its check. Someone reviewing a green recovery result can see which restore drill earned it. [June 29–July 8 engineering log](https://tylerrodgers.space/build-log/)

## Change management on a shared public host

Launching a new site put several existing sites in the scope of one change. They shared a host and a reverse proxy. I wrote release criteria for the sites already serving traffic as well as the one I was launching. I checked the public routes over HTTPS, tested that redirects preserved the requested path, and confirmed the existing sites stayed online while Caddy reloaded its certificates.

A later change introduced a new public product identity and raised a different question. How much infrastructure actually needed to change? I kept Barndoor as the runtime name and limited the rollout to the public site. On August 16, **seven public routes passed acceptance**. The deployed files matched reviewed source, canonical redirects worked, and access restrictions held. DNS, proxy configuration, and running services needed no changes for that release.

Those checks answered two distinct questions for the release decision. File comparison established what shipped. Requests against the public site established what a visitor could reach. [July 10 launch and August 16 release record](https://tylerrodgers.space/build-log/)

## Human review for AI-assisted operations

A repository records what was approved. A live check records what was running at a particular moment. An operator’s note may explain why the two differ. Combining them into one confident answer would hide a disagreement that matters during an incident.

I built **Chronicle**, an offline tool for retrieving project decisions with citations. It preserves the source of each claim and surfaces stale, conflicting, or missing evidence. I then designed the handoff for proposed changes. Each proposal is tied to a source revision and a defined scope. A person decides whether a verified result belongs in the maintained record.

The August 2 release rejected proposals based on outdated revisions, altered manifests, and actions outside the approved scope. That gave me a practical division of responsibility. Repetitive evidence gathering can be automated. Accepting a change to the operating record has an identifiable human decision point. [August 2 design and release notes](https://tylerrodgers.space/build-log/)

## Field engineering and selected work

| Project | Decision and evidence |
| --- | --- |
| **Edge monitoring** | A remote Pi’s last healthy report can outlive its connection. I made report age part of the health decision and tested stale data, outages, partial failures, and recovery offline. I documented the diagnostic and recovery sequence for the next operator. |
| **Touchscreen operations console** | I traced duplicate display and touch devices to two configuration paths claiming the same hardware. After a reboot I verified one panel, one touch device, and a working watchdog, then operated the console by touch. |
| **Power monitoring** | I separated the current UPS reading from events such as power loss and restoration. The operator can reconstruct the sequence of an outage without sifting through repeated readings. |
| **Cross-platform operator tools** | I standardized how nested Linux and Windows checks report warnings, failures, and skipped steps. I verified the behavior in PowerShell 7 and Windows PowerShell 5.1, including color-free output and rollback copies. |
| **Haystack** | I run a Discord paper-trading app on Barndoor. Each server has separate simulated portfolios and a leaderboard. Its public documentation has automated page checks. [Discord paper trading guide](https://tilhr.github.io/haystack/) · [Project](https://github.com/tilhr/haystack) · [Validation code](https://github.com/tilhr/haystack/blob/main/scripts/validate_pages.py) · [Workflow](https://github.com/tilhr/haystack/blob/main/.github/workflows/validate.yml) |
| **Earlier software work** | My C++ coursework covers data structures. A team-built web calculator preserves the requirements, wireframes, implementation, and a later bug fix. [Learn-Cpp](https://github.com/tilhr/Learn-Cpp) · [Calculator repair](https://github.com/tilhr/Tip-Calculator/pull/1) |

[Platform architecture](https://tylerrodgers.space/barndoor/) · [Dated engineering notes](https://tylerrodgers.space/build-log/) · [Current work](https://tylerrodgers.space/now/)
