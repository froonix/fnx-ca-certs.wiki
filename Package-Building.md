> [!TIP]
> Build in the VM using the oldest supported Debian version.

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