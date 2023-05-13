_Default location for [GetSSL](https://github.com/srvrco/getssl)'s config file: `~/.getssl/getssl.cfg`_

Required minimal configuration to use this script:

```bash
VALIDATE_VIA_DNS="true"
DNS_ADD_COMMAND="$HOME/scripts/acme-dns-desec --add"
DNS_DEL_COMMAND="$HOME/scripts/acme-dns-desec --del"
```

Recommended, but not required:

```bash
#CHECK_ALL_AUTH_DNS="true"
AUTH_DNS_SERVER="ns1.desec.io"

DNS_WAIT=10
DNS_EXTRA_WAIT=60
```
