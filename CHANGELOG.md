# Changelog

All changes made to this project will be documented here.

When adding changes, please follow the standards at the link below:
https://keepachangelog.com/en/1.0.0/

## [Unreleased]

### Fixed

- `assert_pod_status` ignores failed pods owned by a Job that eventually
  succeeded (Job backoff retry leftovers are no longer treated as failures).
