# test-journal-record status

Only verified facts, current state only: replace outdated text, do not add a log
(AGENTS.md §2). Older evidence: [STATUS-ARCHIVE.md](https://github.com/Slopinux/slopinux/blob/main/docs/STATUS-ARCHIVE.md).

## In progress

| Agent / model | Since | Task |
|---|---|---|

## State

### test-journal-record

- **State:** SYSTEM-TESTED
- **Implemented:** sends one record to `/run/slop/log.sock`, for the two-boot suite of the Stage 6 image
- **Missing:** nothing. The protocol is in `sloplogd`'s header `sloplogd/include/sloplogd.h`; `sloplogd.header` pins it at a release (D-272)
- **Builds:** `make test-journal-record`; package `test-journal-record` with `bin/test-journal-record`, `test-only`: never in an official channel (D-265)
- **Tests:** `test-journal-record-test` 30 checks PASS 2026-12-25; whole image: `run-test-stage6-system`
- **Known problems:** none recorded

## Known issues

None recorded.

## Next tasks

1. The first release from this repository, 0.1.0. An owner sets the tag and puts `release.tar` from CI on the
   tag's release page. The package is never published in an official channel (D-265).
2. In Slopinux/slopinux, take the program from that release, pinned by its SHA-256, and then remove the copy
   there ([the steps](https://github.com/Slopinux/slopinux/blob/main/docs/DECENTRALIZATION.md#moving-a-component)).
