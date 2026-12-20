# Changelog

All notable changes to pingping are documented here. Releases before this
file was added are described on the GitHub Releases page.

## 0.7.17 - 2026-12-17

- amd64 release binaries are now built with `GOAMD64=v1` pinned
  explicitly, so they keep running on older x86-64 CPUs instead of
  depending on the Go toolchain default.

## 0.7.16 - 2026-12-16

- Code comments are now English only, enforced by a guard test in CI;
  localized UI strings are unchanged. One error message that was still
  in Chinese now reads in English.

## 0.7.15 - 2026-12-14

- The web server now bounds slow connections with header and idle
  timeouts.
