> [!TIP]
> Add `.N` after the `YYYY.MM.DD` version string if you need multiple releases per day.
> Add `~testN` (or similar suffixes) for pre-release test builds.

```bash
dch -v "$(date --utc +%Y.%m.%d)"
dch -r
debuild # -us -uc
dh_clean
```

## Certificate file names
`certs/Froonix-<purpose>-CA-<date>.crt`, one CA per file. Names must be
unique across all CAs because they are used to create the links in
`/etc/ssl/certs`.