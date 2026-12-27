# Elan press driver backport for OBS

GitHub Actions checks libfprint [MR !654](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/654) daily. When a driver-only update applies cleanly to the current TOD base, Actions regenerates the patch and pushes it to `release`. It triggers [home:megamaced/libfprint](https://build.opensuse.org/package/show/home:megamaced/libfprint) with the package-scoped `runservice` token in `OBS_PRODUCTION_TOKEN`.

The manifest in `release` pins the upstream Git commit, the `master` commit it is based on, and packaging input digests. These changes fail the refresh for review:

- the TOD base or other packaging inputs
- the MR's edits to shared code, build files or unit test registration
- upstream edits to a shared C file that the MR also edits
- lines that set device routing, match thresholds or match results, and any existing definition in `elanpress.h`
- part of the driver landing in upstream `master`

A rebased MR is accepted. The refresh moves the pinned version onto the new `master` base with a Git merge and requires every shared file to match the new version. Other driver and matcher changes are applied automatically, including scoring changes, which can affect whether a fingerprint matches. The backport leaves out the MR's USB recording tests and the upstream commits that the MR was rebased onto.

Actions pushes `release` before OBS builds, and each OBS target publishes separately. A build that fails on one target does not hold back the others.

For interrupted jobs, rerun the workflow. It verifies the patch, fetched Git revision, and build histories across the configured OBS targets and reports any repositories still publishing. GitHub can disable the daily schedule in a public repo after 60 days of inactivity. Manual dispatch also runs the check.
