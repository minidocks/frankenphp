FrankenPHP docker image ([minidocks/frankenphp](https://hub.docker.com/r/minidocks/frankenphp))
===============================================================================================

[FrankenPHP](https://frankenphp.dev/) is the Modern PHP App Server written in Go.

Configuration by environment variables
--------------------------------------

- `PHP_EXT_*=0/1` - enable/disable php extension (e.g. `PHP_EXT_XDEBUG=1`)
- `PHP_*=value` - set PHP configuration in `php.ini`
  (e.g. `PHP_MEMORY__LIMIT=0`)

Installed applications
----------------------

- [Composer](https://getcomposer.org/): Dependency Manager for PHP (`composer`).
- [PsySH](https://psysh.org/): A runtime developer console, interactive debugger
  and REPL for PHP.

Modules
-------

OPcache is built into PHP starting with PHP 8.5.

| module           | 8.x | 8.6 | tag    |
|------------------|:---:|:---:|--------|
| apcu             |  ✓  |  ✓  | base   |
| bcmath           |  ✓  |  ✓  | latest |
| calendar         |  ✓  |  ✓  | base   |
| cgi              |  ✓  |  ✓  | latest |
| ctype            |  ✓  |  ✓  | base   |
| curl             |  ✓  |  ✓  | base   |
| dom              |  ✓  |  ✓  | base   |
| exif             |  ✓  |  ✓  | base   |
| excimer          |  ✓  |  ✓  | latest |
| ffi              |  ✓  |  ✓  | latest |
| fileinfo         |  ✓  |  ✓  | base   |
| ftp              |  ✓  |  ✓  | latest |
| gd               |  ✓  |  ✓  | latest |
| gettext          |  ✓  |  ✓  | latest |
| gmp              |  ✓  |  ✓  | latest |
| iconv            |  ✓  |  ✓  | base   |
| intl             |  ✓  |  ✓  | intl   |
| json             |  ✓  |  ✓  | base   |
| ldap             |  ✓  |  ✓  | latest |
| mbstring         |  ✓  |  ✓  | base   |
| memcached        |  ✓  |  ✓  | latest |
| mongodb          |  ✓  |  ✓  | latest |
| mysqli           |  ✓  |  ✓  | latest |
| mysqlnd          |  ✓  |  ✓  | latest |
| opcache          |  ✓  |  ✓  | base   |
| opentelemetry    |  ✓  |  ✓  | latest |
| openssl          |  ✓  |  ✓  | base   |
| pcntl            |  ✓  |  ✓  | base   |
| pcov             |  ✓  |  ✓  | latest |
| pdo_mysql        |  ✓  |  ✓  | latest |
| pdo_pgsql        |  ✓  |  ✓  | latest |
| pdo_sqlite       |  ✓  |  ✓  | latest |
| pgsql            |  ✓  |  ✓  | latest |
| phar             |  ✓  |  ✓  | base   |
| posix            |  ✓  |  ✓  | base   |
| protobuf         |  ✓  |  ✓  | latest |
| redis            |  ✓  |  ✓  | latest |
| session          |  ✓  |  ✓  | base   |
| simplexml        |  ✓  |  ✓  | base   |
| soap             |  ✓  |  ✓  | latest |
| sockets          |  ✓  |  ✓  | base   |
| sodium           |  ✓  |  ✓  | base   |
| spx              |  ✓  |  ✓  | latest |
| sqlite3          |  ✓  |  ✓  | latest |
| tokenizer        |  ✓  |  ✓  | base   |
| xdebug           |  ✓  |  ✓  | latest |
| xml              |  ✓  |  ✓  | base   |
| xmlreader        |  ✓  |  ✓  | base   |
| xmlwriter        |  ✓  |  ✓  | base   |
| xsl              |  ✓  |  ✓  | latest |
| zip              |  ✓  |  ✓  | latest |

Usage
-----

Check the installed FrankenPHP version:

```bash
docker run --rm minidocks/frankenphp frankenphp version
```

Tags
----

Tags select the PHP version. Each build installs the latest FrankenPHP package
available for that PHP version from [Henderkes](https://pkg.henderkes.com/).

| Tag         | Size                                                                                                               |
|-------------|--------------------------------------------------------------------------------------------------------------------|
| latest, 8.6 | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/latest?style=flat-square&logo=docker&label=size) |
| 8.6-base    | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.6-base?style=flat-square&logo=docker&label=size)      |
| 8.6         | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.6?style=flat-square&logo=docker&label=size)           |
| 8.6-intl    | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.6-intl?style=flat-square&logo=docker&label=size)      |
| 8.5-base    | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.5-base?style=flat-square&logo=docker&label=size)      |
| 8.5         | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.5?style=flat-square&logo=docker&label=size)           |
| 8.5-intl    | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.5-intl?style=flat-square&logo=docker&label=size)      |
| 8.4-base    | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.4-base?style=flat-square&logo=docker&label=size)      |
| 8.4         | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.4?style=flat-square&logo=docker&label=size)           |
| 8.4-intl    | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.4-intl?style=flat-square&logo=docker&label=size)      |
| 8.3-base    | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.3-base?style=flat-square&logo=docker&label=size)      |
| 8.3         | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.3?style=flat-square&logo=docker&label=size)           |
| 8.3-intl    | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.3-intl?style=flat-square&logo=docker&label=size)      |
| 8.2-base    | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.2-base?style=flat-square&logo=docker&label=size)      |
| 8.2         | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.2?style=flat-square&logo=docker&label=size)           |
| 8.2-intl    | ![](https://img.shields.io/docker/image-size/minidocks/frankenphp/8.2-intl?style=flat-square&logo=docker&label=size)      |
