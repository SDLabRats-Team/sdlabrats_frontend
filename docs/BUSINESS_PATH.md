# SD LabRats on the OCS business path

How this site follows Mr. Mortensen's [OCS Business and/or Education path](https://pages.opencodingsociety.com/capstone/ocs-in-a-kit/business-path/). The site went live on Nov 12, 2026, so it is now in the last sprint, **Transition**: documentation, operation and the handoff.

## Roles

| Role | Who |
|---|---|
| Client, Product Owner and organizational Project Manager | San Diego Lab Rats (nonprofit) |
| OCS instructor | Mr. Mortensen |
| Scrum team | Aryan (lead), Kashyap, Aaditya |
| Kanban | the SDLabRats-Team project board |

## The 16 weeks (Trimester 1)

The dates are estimated from the course calendar. Confirm them with Mr. Mortensen.

| Sprint | Weeks | Focus | Status |
|---|---|---|---|
| 1. Discover | about 4 to 7 | The Lab Rats' needs, the first site | Done |
| 2. Model | about 8 to 11 | Data, login, events, the pages | Done |
| 3. Develop | about 12 to 15 | Frontend and backend features; deployed Nov 12 | Done |
| 4. Transition | about 16 to 19 (Dec 7 to Jan 15) | Docs, operating roles, backups, the handoff | **Now** |

**Ceremonies:** a final Client Demo and Issues Review with San Diego Lab Rats, then a retrospective, plus the instructor checkpoints every two weeks.

## Independence

| Stage | Where it is |
|---|---|
| 1. OCS-assisted | **Now.** Built by students and hosted by OCS |
| 2. Organization-enabled | Next: Lab Rats admins manage events and content through the admin pages, with written instructions |
| 3. Organization-independent | Later: Lab Rats controls its own domain, hosting account, repos and data, or arranges support |

**Operating option: Free (prototype), with OCS hosting support.** The business path allows up to one year of AWS hosting support, which may be considered but isn't guaranteed. Production support is not implied. Moving to **Self** or **Plus** is the client's decision.

## Ownership and the handoff

- **Code:** the backend is MIT. The frontend keeps the Apache-2.0 license of the OCS pages template it came from.
- **Repositories:** SDLabRats-Team org (`sdlabrats_frontend`, `sdlabrats_backend`). At the handoff, Lab Rats gets admin access or ownership.
- **Domain:** `sdlabrats.opencodingsociety.com` and `sdlabrats-api.opencodingsociety.com` are OCS subdomains. Independence means a domain Lab Rats controls.
- **Hosting:** the OCS AWS server (Docker on port 8629 behind nginx, certbot HTTPS).

**Operating roles, to agree with the client**

| Responsibility | Owner now | After the handoff |
|---|---|---|
| Deployments (Cockpit `git pull`, then restart the container) | the student team | to agree |
| Billing and hosting | OCS | Lab Rats, or OCS under an agreement |
| Security updates and certificates (certbot renews automatically; the current one runs to Feb 10, 2027) | the student team | to agree |
| Monitoring | none yet | to agree |
| Backups and recovery | the OCS export, import and migration scripts in `sdlabrats_backend` | a schedule and a restore test to agree |
| Content and admin users | the student team | Lab Rats admins |
| Data access (member and contact data) | admins only | Lab Rats |

**Data protection:** write down the backup schedule, how long backups are kept and the restore steps. Test a restore once. The server disk was 99% full in November, so check the space before any rebuild.

**Transition:** Lab Rats needs the logins, these docs and an operating guide to keep the site running, or to hand it to another provider.

## Checklist

- [x] Live with HTTPS (Nov 12)
- [x] MIT backend license
- [ ] Final Demo and Issues Review with San Diego Lab Rats
- [ ] An admin guide for Lab Rats: managing content and users
- [ ] Operating roles agreed and written down
- [ ] Backup schedule and a tested restore
- [ ] A plan for the domain and account handoff (Self, Plus or continued Free)
