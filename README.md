QuantCalendar
---

QuantCalendar is the Quantrinity calendar and contacts server. It serves CalDAV (calendars) and CardDAV (contacts) at `calendar.quantrinity.in`, along with a web admin dashboard.

QuantCalendar is a fork of [Davis](https://github.com/tchapi/davis) by [@tchapi](https://github.com/tchapi) (MIT). Davis is built on [`sabre/dav`](https://github.com/sabre-io/dav) (BSD-3-Clause), Symfony 7 and Bootstrap 5. This fork changes branding and adds Quantrinity repo metadata. The server code, database schema, console commands (`davis:*`) and API are the same as upstream. See [NOTICES.txt](NOTICES.txt) for attribution and the full list of fork changes.

QuantCalendar is not affiliated with or endorsed by the Davis or sabre/dav projects.

## Features

- CalDAV, CardDAV and (optionally) WebDAV, served at `/dav`
- Calendar sharing, scheduling and email invitations
- Public calendars, server-side subscriptions and an automatic birthday calendar
- Web dashboard at `/dashboard` for managing users, calendars, address books and app keys
- Diagnostics page at `/dashboard/diagnostics`
- `/.well-known/caldav` and `/.well-known/carddav` discovery redirects with no web server configuration

## Authentication

These DAV authentication methods (`AUTH_METHOD`) are supported today, all inherited from Davis:

| Method  | Status    | Notes                                           |
|---------|-----------|-------------------------------------------------|
| `Basic` | Available | Users and passwords stored in the database      |
| `IMAP`  | Available | Needs the PHP `imap` extension                  |
| `LDAP`  | Available | Needs the PHP `ldap` extension                  |
| QuantID OIDC | **Planned** | Not implemented. No OIDC code exists in this fork yet |

The `QUANTID_*` variables in [`.env.quantrinity.example`](.env.quantrinity.example) are placeholders for the planned integration with QuantID (`https://id.quantmail.in/oidc`). The application does not read them yet.

Most CalDAV/CardDAV clients (Apple Calendar, Thunderbird, DAVx⁵) only support HTTP Basic credentials. The planned QuantID integration will most likely cover dashboard sign-in, with app keys or app passwords for DAV clients. That design is not final.

Until then, [app keys](https://github.com/tchapi/davis#configuration) (`APP_KEYS_ENABLED=true`) let a trusted backend service act as a user without that user's password.

## Requirements

- PHP 8.2 or later with `pdo_mysql` (or `pdo_pgsql` / `pdo_sqlite`), `gd` and `intl`
- MySQL or MariaDB (recommended), PostgreSQL or SQLite
- Composer 2

## Setup

```shell
composer install --no-dev --optimize-autoloader
cp .env.quantrinity.example .env.local   # then fill in the values
bin/console doctrine:migrations:migrate
```

Required settings:

- `APP_ENV=prod`
- A unique `APP_SECRET` (`openssl rand -hex 16`). The committed `.env` ships a shared default that you must override.
- `DATABASE_DRIVER` and `DATABASE_URL`
- `ADMIN_LOGIN` and `ADMIN_PASSWORD` for the dashboard

Do not change `AUTH_REALM` on an existing installation. Legacy password hashes include the realm and stop working if it changes.

For every configuration variable, IMAP/LDAP settings, mailer setup, WebDAV paths, updating, migrating from Baïkal and web server examples (Caddy, Apache, Nginx), see the [upstream Davis README](https://github.com/tchapi/davis#readme). Those instructions apply unchanged to this fork.

## Ports

| Service | Port   | Source                           |
|---------|--------|----------------------------------|
| Web     | `8089` | [`REPO_MANIFEST.json`](REPO_MANIFEST.json) |

The port is the Quantrinity ecosystem allocation. Point the reverse proxy for `calendar.quantrinity.in` at it. The upstream Docker files in `docker/` have not been changed and still use their own defaults.

## Client setup

| Setting    | Value                                         |
|------------|-----------------------------------------------|
| Server     | `https://calendar.quantrinity.in`             |
| DAV URL    | `https://calendar.quantrinity.in/dav`         |
| Username   | your QuantCalendar username                   |
| Password   | your password, or an app key secret          |

Clients that support discovery only need the server address.

## Development

```shell
php -S localhost:8000 -t public
./vendor/bin/phpunit
PHP_CS_FIXER_IGNORE_ENV=True ./vendor/bin/php-cs-fixer fix
```

After changing translations:

```shell
bin/console translation:extract en --force --domain=messages+intl-icu
```

CI:

- `.github/workflows/ci.yml` is the upstream test suite.
- `.github/workflows/quant-ci.yml` checks `REPO_MANIFEST.json`, requires `LICENSE` and `NOTICES.txt`, runs `composer validate` and runs `php -l` on `src/`.

## License

MIT, inherited from Davis. See [LICENSE](LICENSE). Third-party attribution, including sabre/dav (BSD-3-Clause), is in [NOTICES.txt](NOTICES.txt).
