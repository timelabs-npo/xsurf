# Build and TestFlight status

Snapshot: 29 November 2026. These are distinct tracks; a PR or simulator artifact is not a signed beta.

| Track | Evidence |
| --- | --- |
| Signed internal baseline | xsurf **0.3.0 (1005.1)**, source `c45fcc79bdac3db1f1bdf251eeabc7dfb0ab8dbc`, [release workflow history](https://github.com/timelabs-npo/xsurf/actions/workflows/testflight.yml). This is the last verified signed internal build in this handoff. It is not a public download. |
| Main at handoff | Gameplay source `fbb94a0637c64920469afa39da20344e92cd8158` before handoff changes. Newer source is not evidence of a newer signed build. |
| Test-only candidate | [PR #23](https://github.com/timelabs-npo/xsurf/pull/23), [unsigned iOS run](https://github.com/timelabs-npo/xsurf/actions/runs/46030715244). Evidence for simulator pause/background/resume and retry; not a TestFlight candidate that has been signed or promoted. |
| Afterglow prototype | [PR #22](https://github.com/timelabs-npo/xsurf/pull/22), [unsigned iOS run](https://github.com/timelabs-npo/xsurf/actions/runs/46000146854). Safe route finished in 30.38 game seconds in the simulator. Risk route, physical-device performance and player response are unverified. |
| Public beta and X | No verified public beta link for this line. X callback/composer plumbing has been checked separately; authenticated end-to-end posting and engagement are not established. |

## Release and collaboration

1. Review the exact candidate and compare it with the signed baseline. Use the [unsigned workflow](https://github.com/timelabs-npo/xsurf/actions/workflows/unsigned-ios.yml) and review the simulator artifacts, not just the badge.
2. For internal delivery, use reviewed main and the protected signed workflow. Verify Apple processing, exact build and intended group. Add physical-device observations independently. Do not claim an install from an upload receipt.
3. Before external beta, verify publisher/support and privacy metadata, reviewer access, build approval and link behavior. Use the [external beta checklist](PUBLIC_BETA.md).
4. Keep the existing Apple app ID `6837899703` and bundle `org.timelabs.moleculefoundry` unless a separate migration is approved. The repo and product names can change independently of signing and application identity. Earlier chemistry builds shared this app record; installing a new build can replace the existing app on the device.

For a PR, write one sentence on the player problem, indicate the code path and list evidence plus what was not run. Keep integration permissions separate from GitHub read access.
