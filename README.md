## Franck Reisner

Recording engineer in Tallinn, Estonia, running [Studio 89](https://studio89.ee) — and acting
as product owner for the software the studio needs.

I define the problem, the users, the scope and the release gates, make the trade-offs, and
direct the implementation (largely with AI engineering agents). These repositories are meant
to show that work: not only the code, but the decisions behind it — including the decision
*not* to ship something yet.

### Portfolio

| Project | What it is | Status |
|---|---|---|
| [**mp32-control**](https://github.com/ShankZappa/mp32-control) | Cross-platform control panel for the Antelope MP32 microphone preamplifier | Released, MIT |
| [**daw-project-cleaner**](https://github.com/ShankZappa/daw-project-cleaner) | Safety-first audit and cleanup of Cubase/Nuendo project archives | In progress — final cleanup steps deliberately locked |
| [**maestro**](https://github.com/ShankZappa/maestro) | Personal AI partner that runs several AI models as one team, with RFC-driven decisions and a safety guard | Working prototype |
| [**riigikogu-indeksid**](https://github.com/ShankZappa/riigikogu-indeksid) | Indicators of how the Estonian parliament works, from open data | Working prototype, not published |
| [**nuendo-project-builder**](https://github.com/ShankZappa/nuendo-project-builder) | Product specification for preparing film sound sessions for Nuendo | Concept only — depends on DAW Project Cleaner |

Each README opens with a **Product owner notes** section: the problem, the key decisions and
why they were made, and what comes next.

### MP32 Control

[**mp32-control**](https://github.com/ShankZappa/mp32-control) is a free, open-source control
panel for the Antelope Audio MP32 microphone preamplifier.

It runs natively on macOS and Windows and serves the same interface to phones and tablets on
the studio network, so gain can be set standing at the microphone rather than back at the
desk. Several computers can control the unit at the same time, with channel names, colours,
groups, stereo links and shared notes syncing between them.

MIT licensed. Not affiliated with, sponsored by, or endorsed by Antelope Audio.

Bug reports and hardware findings are welcome — particularly from anyone running more than
one unit, or a different preamp from the same family, neither of which I can test here.
