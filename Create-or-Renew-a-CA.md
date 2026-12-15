> [!CAUTION]
> Always use a new key and a new `CommonName`!

1. Build a new CA. (e.g. with `easyrsa`)
2. Save the new CA cert in `certs` directory.
3. [Build the package][1] with a new version and publish it.
4. Wait until all clients are using the updated package.
5. Issue and roll out server/client certificates using the new CA.
6. As soon as no old certificates are in use anymore:
   - Delete the old CA from `certs` directory.
   - Update `debian/changelog` and `debian/fnx-ca-certs.NEWS`.
   - [Rebuild][1] the package and publish it in the repo.
   - Remove old CA from existing Firefox profiles.

> [!IMPORTANT]
> If a CA is compromised, proceed immediately to step 6!

## easyrsa
```bash
mkdir example
cd example
/usr/share/easy-rsa/easyrsa init-pki
editor pki/vars
/usr/share/easy-rsa/easyrsa --req-cn="ACME Example CA $(date --utc +%Y)" build-ca
```

### pki/vars
```bash
set_var EASYRSA_CA_EXPIRE    7300
set_var EASYRSA_CERT_EXPIRE  3650
set_var EASYRSA_KEY_SIZE     4096
set_var EASYRSA_REQ_COUNTRY  "AT"
set_var EASYRSA_REQ_PROVINCE "Vienna"
set_var EASYRSA_REQ_CITY     "Vienna"
set_var EASYRSA_REQ_ORG      "ACME"
set_var EASYRSA_REQ_EMAIL    "BOFH@example.net"
set_var EASYRSA_REQ_OU       "Example"
set_var EASYRSA_DN           "org"
```

[1]: https://github.com/froonix/fnx-ca-certs/wiki/Package-Building