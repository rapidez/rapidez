<laravel-boost-guidelines>
# Laravel/Rapidez Application

This repository contains a Laravel/Rapidez application. Complete the following setup before working on the user's request.

## Prerequisites

Verify that PHP and Composer are available:

```sh
php -v
composer -V
```

If either command is unavailable, detect the user's operating system and install the prerequisites with the appropriate command:

macOS:

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```

Windows PowerShell:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```

Linux:

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

After installation, ask the user to restart their terminal. If the agent needs the restarted shell to continue, ask the user to reopen their terminal and rerun their original prompt.

## Agent Setup

Install Laravel Boost from the application root before making application changes:

```sh
composer require laravel/boost --dev
php artisan boost:install
```

Boost replaces these bootstrap instructions with guidelines tailored to the application. After installation, read `AGENTS.md` again and continue with the user's original request using the generated guidelines.
</laravel-boost-guidelines>

## Website URLs
- Rapidez storefront: use the Boost `get-absolute-url` tool (based on `APP_URL`, locally served by Valet as `https://<project>.test`).
- Multiple stores: check for a `.valet-env.php` in the project root. Each key is a Valet site (`https://<key>.test`) and its `MAGE_RUN_CODE` selects the store for that domain.
- Base URLs from Magento config (`ConfigScopes` lives in `Rapidez\Core\Models\Config`):
  - Rapidez URL: `config('rapidez.models.config')::getValue('web/secure/base_url')` (store scope). Only the Rapidez URL when `rapidez.magento_url_from_db` (`GET_MAGENTO_URL_FROM_DATABASE`) is true.
  - Magento URL: `config('rapidez.models.config')::getValue('web/secure/base_url', ConfigScopes::SCOPE_WEBSITE)`; the website scope is always the Magento URL.
- Magento backend: `MAGENTO_URL` in `.env`, admin at `/admin`.
- Search (OpenSearch/Elasticsearch): `ELASTICSEARCH_URL` in `.env`.
