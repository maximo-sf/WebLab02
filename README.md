# Weblab 2: Security in Apache and DNS

Continuation of lab 1 on the `192.168.57.0/24` network (host `192.168.57.1`):

- **DNS (`dns`)**: `ns1.olimpo.test` (`192.168.57.10`)
- **Web (`web`)**: `mercurio.olimpo.test` (`192.168.57.11`), serving `apolo.olimpo.test` and `atenea.olimpo.test`

## Quick Start

```bash
vagrant up
hurl --test tests/test-weblab2.hurl
```

## Project Structure

- `Vagrantfile`: definition of the `dns` and `web` virtual machines.
- `dns-provision.sh`: DNS provisioning and `curl` installation.
- `apache2-provision.sh`: Apache configuration, `alumno` user creation, and permissions.
- `files/`: site/zone configurations and test pages.
- `tests/test-weblab2.hurl`: automated tests with Hurl.
- `img/`: screenshots.

## 1. Basic Authentication in `/privado`

Block in the site configuration to enable `.htaccess` with `AllowOverride AuthConfig`:

```apache
<Directory /var/www/apolo.olimpo.test/privado>
    AllowOverride AuthConfig
    Require all granted
</Directory>
```

Syntax check and service reload:

![Apache configtest and reload](img/1.png)

Creation of the credentials file outside `DocumentRoot` for `alumno` (`root:www-data`, mode `640`):

![Creating the user alumno](img/2.png)

Contents of `/var/www/apolo.olimpo.test/privado/.htaccess`:

![The .htaccess file](img/3.png)

Access checks:
- Without credentials (`401`):

![Without credentials](img/4.png)

- Valid credentials (`200`):

![Valid credentials](img/5.png)

- Wrong password (`401`):

![Wrong password](img/6.png)

## 2. IP Restriction in `/solo-ip`

Blocked only for the host (`192.168.57.1`), keeping access for all other IPs (including `192.168.57.10`).

Test page:

![solo-ip page](img/7.png)

Rule using `<RequireAll>` and `Require not ip`:

Syntax check and reload:

![solo-ip configtest](img/8.png)

Checks:
- From the host (`403` with `Host: apolo.olimpo.test` header):

![Request from the host](img/9.png)

- From `ns1.olimpo.test` (`200`):

![Request from the DNS server](img/10.png)

## 3. Domain Restriction in `/solo-dominio`

Blocked for clients in the `olimpo.test` domain using reverse (`PTR`) and forward (`A`) DNS resolution.

Reverse resolution (`192.168.57.10` -> `ns1.olimpo.test`):

![Reverse resolution](img/11.png)

Forward resolution (`ns1.olimpo.test` -> `192.168.57.10`):

![Forward resolution](img/12.png)

Syntax check and reload after applying `Require not host olimpo.test`:

![solo-dominio configtest](img/13.png)

Checks:
- From `ns1.olimpo.test` (`403`):

![Blocked from DNS](img/14.png)

- From the host (`200`):

![Allowed from host](img/15.png)

## 4. Automation with Scripts

Provisioning managed in `Vagrantfile` via `dns-provision.sh` (installs `curl`) and `apache2-provision.sh` (copies configurations, creates `alumno` with `htpasswd -cbB`, and sets permissions).

## 5. Tests with Hurl

Test cases in `tests/test-weblab2.hurl` executed from the host:
1. `/privado/` without credentials -> `401`
2. `/privado/` with valid credentials -> `200`
3. `/privado/` with wrong password -> `401`
4. `/solo-ip/` from the host -> `403`
5. `/solo-dominio/` from the host -> `200`

Execution result:

![Hurl results](img/16.png)