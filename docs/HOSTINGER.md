# Hostinger shared hosting

The API runs at `https://api.nabakung.com` on Hostinger shared hosting, which has no SSH build step or git deploy. Upload a prebuilt package instead.

## Layout

The whole app goes into `public_html/api`, and the subdomain's document root is `public_html/api/public`:

```
public_html/api/
  .htaccess        refuses every request (guards nabakung.com/api/...)
  .env             created on the server, never uploaded from git
  app/ bootstrap/ config/ routes/ storage/ vendor/ artisan ...
  public/          document root for api.nabakung.com
    .htaccess      Laravel front controller rules
    index.php
```

`public/.htaccess` turns on its own rewrite rules, which replace the parent's deny rule, so requests to the subdomain still work.

## Building the package

On a machine with PHP 8.4 and Composer:

```sh
git archive --format=tar HEAD | tar -x -C /tmp/nabaku-api
cd /tmp/nabaku-api
composer install --no-dev --optimize-autoloader --no-interaction
zip -r nabaku-api-hostinger.zip . -x '.git/*' 'tests/*' 'node_modules/*'
```

Don't run `config:cache` at build time: the cached config would carry the build machine's environment. If you run it on the server later, re-run it after every `.env` change.

## Server setup

1. hPanel > Advanced > PHP Configuration: PHP 8.4, with the `mongodb` and `bcmath` extensions on.
2. Upload the zip to `public_html/api` and extract it there.
3. Copy `.env.hostinger.example` to `.env` and fill in every `CHANGE_ME`. Generate `APP_KEY` with `php artisan key:generate --show`, or any 32 random bytes in base64 prefixed with `base64:`.
4. hPanel > Advanced > Cron Jobs, type **Custom**, every minute (`* * * * *`): `/opt/alt/php84/usr/bin/php /home/<user>/domains/nabakung.com/public_html/api/artisan schedule:run`. Don't use the **PHP** type: it runs `/usr/bin/php`, which is PHP 8.3 on Hostinger and fails Composer's platform check. Without this job, activation and reset emails are never sent.
5. hPanel > Security > SSL: install the free SSL certificate for `api.nabakung.com`.
6. Check `https://api.nabakung.com/up` (liveness) and `https://api.nabakung.com/ready` (MongoDB).
7. MongoDB Atlas > Network Access must allow the Hostinger server's IP address.
