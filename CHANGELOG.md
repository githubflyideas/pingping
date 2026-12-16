# Changelog

All notable changes to pingping are documented here. Releases before this
file was added are described on the GitHub Releases page.

## 0.7.16 - 2026-12-16

- Code comments are now English only, enforced by a guard test in CI;
  localized UI strings are unchanged. One error message that was still
  in Chinese now reads in English.

## 0.7.15 - 2026-12-14

- The web server now bounds slow connections with header and idle
  timeouts.
