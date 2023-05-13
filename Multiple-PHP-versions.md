Sometimes it's required to call the PHP interpreter explicitly:

```bash
php7 scripts/acme-dns-inwx --delete "example.com"
php8.2 scripts/acme-dns-inwx --delete "example.com"
```

Or change the [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)) of the executable.