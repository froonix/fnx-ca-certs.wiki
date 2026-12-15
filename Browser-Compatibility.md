Notes for package `fnx-browser-policies`:

- Chromium 132 and later: `/etc/chromium/policies/managed/froonix-ca.json`.
  Check under `chrome://policy`. If multiple `CACertificates` files are set,
  the one last in alphabetical order takes precedence; the lists are not merged.
- Firefox: `/etc/firefox/policies/policies.json`. Check under `about:policies`.
  This file belongs to this package; other Firefox policies must be included
  (in `debian/browser-policies.sh`). Removed CAs remain in existing profiles.
- The policy files are configuration files: only `apt-get purge` removes them.
