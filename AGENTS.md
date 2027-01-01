# Repository guidance

This fork packages systemd units and Bash helpers for installing and enrolling Defined Networking's `dnclient`. Read `README.md` and the affected script before making lifecycle changes. `install` installs binaries and templates; `bin/dnctl` owns enrollment/configuration; `units/` holds service templates.

## Critical behavior

- `dnctl stop` targets only `dnclient@<network>.service`. The client template has no unenrollment hook.
- Stopping `dnctl.service`, even manually, runs `dnctl unenroll` (`ExecStop`).
- Reloading `dnctl.service` runs `dnctl reenroll` (`ExecReload`). It calls `unenroll` before attempting `enroll`.

Stopping or reloading `dnctl.service` can delete the remote host and remove `/etc/defined/<network>/`. Before deletion, `unenroll` checks for a nonempty API key and the network's `dnclient.yml`. Outside shutdown, it tries to stop the client before local cleanup and start it afterward.

Shutdown unenrolls by default. A detected reboot skips unenrollment unless `DN_UNENROLL_ON_REBOOT=true`. `DN_SKIP_UNENROLL=true` skips unenrollment even with that override. On reload, either skip exits the helper before `enroll`. Preserve these distinctions and test lifecycle changes on disposable hosts.

The units use `envsubst`: copying raw templates directly does not produce installed units. Preserve network-instance naming and `dnclient` service notification compatibility. The README has historical version examples; inspect the actual installer and intended client version rather than assuming those examples describe a current deployment.

Lighthouse and relay flags are mutually exclusive. Lighthouses require static addresses and a nonzero listen port; relays also require a nonzero port. Keep API key scopes, role/network identity, cloud-instance naming, and service dependencies explicit.

## Verification

The README lists Bash 4.2+, systemd, envsubst, jq, and curl prerequisites. No automated CI or test suite was found in the current tree. Review template output and lifecycle behavior in an isolated systemd VM before deployment. Installation and `dnctl` commands can change network access; do not run them on a live host merely to verify documentation.

Keep `/etc/defined/dnctl` credential values out of logs and patches. Preserve upstream license and attribution; document fork-specific lifecycle changes in the README.
