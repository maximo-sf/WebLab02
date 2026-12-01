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

![Apache configtest and reload](img/privado-configtest.png)

Creation of the credentials file outside `DocumentRoot` for `alumno` (`root:www-data`, mode `640`):

![Creating the user alumno](img/privado-htpasswd.png)

Contents of `/var/www/apolo.olimpo.test/privado/.htaccess`:

![The .htaccess file](img/privado-htaccess.png)

Access checks:
- Without credentials (`401`):

![Without credentials](img/privado-401.png)

- Valid credentials (`200`):

![Valid credentials](img/privado-200.png)

- Wrong password (`401`):

![Wrong password](img/privado-mala-contrasena.png)

## 2. IP Restriction in `/solo-ip`

Blocked only for the host (`192.168.57.1`), keeping access for all other IPs (including `192.168.57.10`).

Test page:

![solo-ip page](img/solo-ip-pagina.png)

Rule using `<RequireAll>` and `Require not ip`:

![solo-ip and solo-dominio configuration](img/solo-config.png)

Syntax check and reload:

![solo-ip configtest](img/solo-ip-configtest.png)

Checks:
- From the host (`403` with `Host: apolo.olimpo.test` header):

![Request from the host](img/solo-ip-403.png)

- From `ns1.olimpo.test` (`200`):

![Request from the DNS server](img/solo-ip-200.png)

## 3. Domain Restriction in `/solo-dominio`

Blocked for clients in the `olimpo.test` domain using reverse (`PTR`) and forward (`A`) DNS resolution.

Reverse resolution (`192.168.57.10` -> `ns1.olimpo.test`):

![Reverse resolution](img/solo-dominio-reverse.png)

Forward resolution (`ns1.olimpo.test` -> `192.168.57.10`):

![Forward resolution](img/solo-dominio-directa.png)

Syntax check and reload after applying `Require not host olimpo.test`:

![solo-dominio configtest](img/solo-dominio-configtest.png)

Checks:
- From `ns1.olimpo.test` (`403`):

![Blocked from DNS](img/solo-dominio-403.png)

- From the host (`200`):

![Allowed from host](img/solo-dominio-200.png)

## 4. Automation with Scripts

Provisioning managed in `Vagrantfile` via `dns-provision.sh` (installs `curl`) and `apache2-provision.sh` (copies configurations, creates `alumno` with `htpasswd -cbB`, and sets permissions).

Output of `vagrant up`:

![vagrant up output](img/script-provision.png)

## 5. Tests with Hurl

Test cases in `tests/test-weblab2.hurl` executed from the host:
1. `/privado/` without credentials -> `401`
2. `/privado/` with valid credentials -> `200`
3. `/privado/` with wrong password -> `401`
4. `/solo-ip/` from the host -> `403`
5. `/solo-dominio/` from the host -> `200`

Execution result:

![Hurl results](img/hurl-tests.png)