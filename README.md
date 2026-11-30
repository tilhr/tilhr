# Tyler Rodgers

I’m a critical environment technician. Outside work, **Barndoor** is my ongoing computer science project. I built the physical server and continue to develop the software stack that runs on it, from Linux services and monitoring to Discord applications. I practice ethical engineering by limiting what public dashboards expose and keeping an operator in control of consequential changes.

[LinkedIn](https://www.linkedin.com/in/tilhr/) · [Engineering portfolio](https://tylerrodgers.space/) · [Public build log](https://tylerrodgers.space/build-log/)

## Reliability decisions across a monitoring platform

One day my dashboard showed a service as down. The service was fine. I’d pointed its dashboard entry at the wrong health check. After fixing the mapping, I looked at a related source of confusion. Old warnings could still look current, depending on which screen I opened. The dashboard, Discord tools, and APIs now use the same rule for deciding whether an event still needs attention.

Backups raised a similar question. A completed job told me I had a backup. To find out whether I could use it, I had to restore it. The recovery view now shows when the backup ran, whether verification passed, and the result of the latest restore drill. If a drill fails, that attempt stays in the history even after a later one succeeds.

On July 8, all 15 monitored services passed their checks and the deployed dashboard matched the copy in Git. The part I wanted to remember was the original mistake. When a service looks down, the monitor is one of the things worth checking. [June 29–July 8 build notes](https://tylerrodgers.space/build-log/)

## Change management on a shared public host

When I added a website to Barndoor, it shared a reverse proxy with sites that people could already visit. That changed my checklist. As well as opening the new site, I checked the existing ones and followed a redirect to see whether it kept the page path. The sites stayed online while Caddy reloaded its certificates.

A later rename was smaller than it first sounded. The public site needed a new identity, but the services could keep their existing names. I kept the change to the site files, compared the deployed copies with Git, and checked seven public routes, their redirects, and the pages meant to stay private. There was no need to restart a service for that release. [July 10 and August 16 build notes](https://tylerrodgers.space/build-log/)

## Human review for AI-assisted operations

I sometimes find three accounts of the same change in my lab. Git has what I intended to ship, a live check shows what was running, and my notes explain what I thought had happened. When they disagree, I want to be able to see where each answer came from.

That’s why I built **Chronicle**, an offline way to search my project notes and decisions. It gives me the source alongside an answer and flags old or conflicting information. When I use that context to review a proposed change, I check that the proposal still refers to the right revision and files. I tested it with an outdated revision, an altered file manifest, and a change outside the allowed scope. All three were rejected. I still review what goes into my notes. [August 2 build notes](https://tylerrodgers.space/build-log/)

## Other things I’ve worked on

| Project | What I worked through |
| --- | --- |
| Edge monitoring | A Raspberry Pi can stop reporting while its last reading still says “healthy.” I made the age of the reading visible and tested what happens when reports arrive late, stop, or resume. |
| Touchscreen console | My Pi registered one panel twice. I traced it to two settings claiming the same hardware, rebooted, and checked the display, touch input, and watchdog on the device itself. |
| Power monitoring | I wanted to be able to look back at an outage and tell when power went out and when it came back. The UPS view shows the current reading and records those transitions separately. |
| Linux and Windows tools | I worked on making warnings, failures, and skipped checks readable across shell scripts. I checked the output in PowerShell 7 and Windows PowerShell 5.1, including with color turned off. |
| Haystack | A Discord app I run for paper trading. Each server has its own simulated portfolios and leaderboard. [Discord paper trading guide](https://tilhr.github.io/haystack/) · [Project](https://github.com/tilhr/haystack) · [Page checks](https://github.com/tilhr/haystack/blob/main/scripts/validate_pages.py) · [Workflow](https://github.com/tilhr/haystack/blob/main/.github/workflows/validate.yml) |
| Earlier work | Some C++ data structures coursework and a web calculator I worked on with a team. The calculator repo still has the original wireframes and a later repair. [Learn-Cpp](https://github.com/tilhr/Learn-Cpp) · [Calculator repair](https://github.com/tilhr/Tip-Calculator/pull/1) |

[Platform architecture](https://tylerrodgers.space/barndoor/) · [Current work](https://tylerrodgers.space/now/)
