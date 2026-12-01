# Weblab 2: Seguridad en Apache y DNS

Continuación del laboratorio 1 sobre la red `192.168.57.0/24` (host `192.168.57.1`):

- **DNS (`dns`)**: `ns1.olimpo.test` (`192.168.57.10`)
- **Web (`web`)**: `mercurio.olimpo.test` (`192.168.57.11`), sirviendo `apolo.olimpo.test` y `atenea.olimpo.test`

## Ejecución rápida

```bash
vagrant up
hurl --test tests/test-weblab2.hurl
```

## Estructura del proyecto

- `Vagrantfile`: definición de las máquinas `dns` y `web`.
- `dns-provision.sh`: aprovisionamiento DNS e instalación de `curl`.
- `apache2-provision.sh`: configuración de Apache, usuario `alumno` y permisos.
- `files/`: configuraciones de sitios/zonas y páginas de prueba.
- `tests/test-weblab2.hurl`: pruebas automatizadas con Hurl.
- `img/`: capturas de pantalla.

## 1. Autenticación básica en `/privado`

Bloque en la configuración del sitio para habilitar `.htaccess` con `AllowOverride AuthConfig`:

```apache
<Directory /var/www/apolo.olimpo.test/privado>
    AllowOverride AuthConfig
    Require all granted
</Directory>
```

Validación y recarga del servicio:

![Comprobación y recarga de Apache](img/privado-configtest.png)

Creación del fichero de credenciales fuera del `DocumentRoot` para `alumno` (`root:www-data`, modo `640`):

![Creación del usuario alumno](img/privado-htpasswd.png)

Contenido de `/var/www/apolo.olimpo.test/privado/.htaccess`:

![Archivo .htaccess](img/privado-htaccess.png)

Pruebas de acceso:
- Sin credenciales (`401`):

![Sin credenciales](img/privado-401.png)

- Credenciales correctas (`200`):

![Credenciales correctas](img/privado-200.png)

- Contraseña incorrecta (`401`):

![Contraseña incorrecta](img/privado-mala-contrasena.png)

## 2. Restricción por IP en `/solo-ip`

Bloqueo solo para el host (`192.168.57.1`), manteniendo acceso al resto de IPs (incluida `192.168.57.10`).

Página de prueba:

![Página solo-ip](img/solo-ip-pagina.png)

Regla con `<RequireAll>` y `Require not ip`:

![Configuración solo-ip y solo-dominio](img/solo-config.png)

Validación y recarga:

![Configtest solo-ip](img/solo-ip-configtest.png)

Comprobaciones:
- Desde el host (`403` con cabecera `Host: apolo.olimpo.test`):

![Petición desde el host](img/solo-ip-403.png)

- Desde `ns1.olimpo.test` (`200`):

![Petición desde el servidor DNS](img/solo-ip-200.png)

## 3. Restricción por dominio en `/solo-dominio`

Bloqueo para clientes del dominio `olimpo.test` mediante resolución inversa (`PTR`) y directa (`A`).

Resolución inversa (`192.168.57.10` -> `ns1.olimpo.test`):

![Resolución inversa](img/solo-dominio-reverse.png)

Resolución directa (`ns1.olimpo.test` -> `192.168.57.10`):

![Resolución directa](img/solo-dominio-directa.png)

Validación y recarga tras aplicar `Require not host olimpo.test`:

![Configtest solo-dominio](img/solo-dominio-configtest.png)

Comprobaciones:
- Desde `ns1.olimpo.test` (`403`):

![Bloqueado desde el DNS](img/solo-dominio-403.png)

- Desde el host (`200`):

![Permitido desde el host](img/solo-dominio-200.png)

## 4. Automatización con scripts

Aprovisionamiento gestionado en `Vagrantfile` mediante `dns-provision.sh` (instala `curl`) y `apache2-provision.sh` (copia configuraciones, crea `alumno` con `htpasswd -cbB` y ajusta permisos).

Salida de `vagrant up`:

![Salida de vagrant up](img/script-provision.png)

## 5. Pruebas con Hurl

Casos en `tests/test-weblab2.hurl` ejecutados desde el host:
1. `/privado/` sin credenciales -> `401`
2. `/privado/` con credenciales válidas -> `200`
3. `/privado/` con contraseña errónea -> `401`
4. `/solo-ip/` desde el host -> `403`
5. `/solo-dominio/` desde el host -> `200`

Resultado de ejecución:

![Resultados Hurl](img/hurl-tests.png)