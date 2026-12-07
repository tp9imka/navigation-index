# NTS pool

`repo:pendulum-project/nts-pool` - <https://github.com/pendulum-project/nts-pool>

| stars | language | license | last push | archived | maturity | quick-build fit |
|---|---|---|---|---|---|---|
| 17 | Rust | Apache-2.0 | 2026-12-03 | False | active-research | low |

Server side for a pool of NTS time servers: a key-exchange front end that hands clients to member servers while keeping authentication end to end.

**Why it matters:** Authenticated public time at pool scale is a prerequisite for using network time as an anti-spoofing cross-check.

**Build notes:** Background reading for the authenticated-time story; not needed to build a demo.

**Concepts:** [Timing and time transfer](../../catalog/concepts/timing.md)

**Tags:** `nts`, `ntp-pool`, `rust`

**Domains:** multi

## Related

- same_org: [ntpd-rs](../../catalog/repos/trifectatechfoundation__statime.md)

## Referenced by

- [ntpd-rs](../../catalog/repos/trifectatechfoundation__statime.md) (same_org)

_Indexed by lane(s): timing_

_GitHub metadata fetched 2026-12-07._
