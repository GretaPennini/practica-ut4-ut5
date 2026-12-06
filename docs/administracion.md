# Administración del servidor de Náutica Bahía

Greta Pennini Martínez  
Despliegue de Aplicaciones Web  
2º DAW

## 1. Descripción del sistema

Entorno con Docker Compose que aloja dos sitios web estáticos tras un único
servidor Nginx y permite desplegar su contenido mediante SFTP.

| Contenedor | Imagen | Función | Puerto interno | Puerto en el host |
|---|---|---|---|---|
| `web-pennini` | nginx | Sirve los sitios (virtual hosts) | 80, 443 | `HTTP_PORT` (8090), `HTTPS_PORT` (8453) |
| `sftp-pennini` | atmoz/sftp | Recibe los despliegues | 22 | `SFTP_PORT` (2222) |

Esquema:

```
                    ┌─────────────────────── Docker Compose ───────────────────────┐
 navegador / curl ->│ web-pennini (Nginx)  <-- volumen compartido --> sftp-pennini │<- sftp (clave)
  :8090 / :8453     │   nautica.local  /var/www/nautica        /home/webnautica    │   :2222
                    │   tienda.local   /var/www/tienda         /home/webtienda     │
                    │   default_server (444)                                       │
                    └──────────────────────────────────────────────────────────────┘
```

Sitios: 
- `nautica.local` (HTTP redirige a HTTPS, la zona privada es `/admin/`).
- `tienda.local` (HTTP) y un sitio por defecto que cierra la conexión.

## 2. Configuración

| Archivo | Para qué sirve |
|---|---|
| `docker-compose.yml` | Define los servicios, puertos, volúmenes y usuarios SFTP |
| `nginx/conf.d/sitios.conf` | Sitios virtuales, HTTPS, redirección, `/admin/`, logs por sitio |
| `nginx/auth/htpasswd` | Usuarios de la zona privada (contraseña con hash, fuera de Git) |
| `nginx/certs/nautica.crt` / `.key` | Certificado y clave privada (la clave, fuera de Git) |
| `ssh-keys/deploy_key.pub` | Clave pública montada en el servidor SFTP |
| `logs/` | Registros de Nginx (carpeta montada en `/var/log/nginx`) |

Comprobar y recargar sin parar el servicio:

```bash
docker exec web-$ALUMNO nginx -t
docker exec web-$ALUMNO nginx -s reload
```

## 3. Sitios y certificado

- **Nombres:** `nautica.local` y `tienda.local`, resueltos con `--resolve` en curl y con el fichero `hosts` en el navegador.
- **Certificado:** autofirmado RSA 2048, CN `nautica.local`, SAN `nautica.local` y `tienda.local`.
- **Caducidad:** 365 días desde su creación - Fecha de creación: 06/12/2026 - Fecha de caducidad: 05/12/2026.
- **Renovación:** volver a ejecutar `openssl req -x509 ...` con los mismos datos, sustituir los ficheros de `nginx/certs/` y recargar Nginx. En producción se usaría una CA con renovación automática.

## 4. Medidas de seguridad

- **HTTPS y redirección:** el puerto 80 de `nautica.local` solo devuelve un `301` a HTTPS y la zona privada solo se sirve por HTTPS.
- **Versión oculta:** se oculta la versión de nginx con `server_tokens off;`, devuelve cabecera `Server: nginx`.
- **Sitio por defecto:** `default_server` con `return 444;` en 80 y 443, para que peticiones con un `Host` desconocido o por IP no lleguen a ninguna aplicación.
- **Zona privada:** `/admin/` con `auth_basic`, devuelve código 401 sin credenciales, siempre sobre HTTPS para que la cabecera `Authorization` no viaje en claro.
- **SFTP solo con clave y enjaulado:** los usuarios no tienen contraseña, solo entran con clave pública, y cada uno está en chroot en su carpeta, `webtienda` no ve la de nautica.
- **Secretos fuera de Git:** `.gitignore` incluye `*.key`, `nginx/certs/`, `nginx/auth/htpasswd` y `ssh-keys/deploy_key`.

## 5. Registros

- **Ubicación:** `logs/` del proyecto, `/var/log/nginx` en el contenedor, con un `access_log` y un `error_log` por sitio: `nautica.*.log`, `tienda.*.log`, `default.*.log`.
- **Informe:** GoAccess (`logs/informe.html`).
- **Qué se vigila:** picos de 401 y 404, códigos 5xx, accesos al sitio por defecto (444), IP con muchas peticiones, y en SFTP los `Failed ...` y `Accepted publickey` de `docker compose logs sftp`.
- **Frecuencia:** informe de GoAccess diario, revisión de alertas en tiempo real y revisión semanal de los logs de SFTP.

## 6. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| `openssl req` y `docker run` fallaban con rutas tipo `C:/Program Files/Git/...` | Git Bash convierte los argumentos que empiezan por `/` en rutas de Windows | `MSYS_NO_PATHCONV=1` delante del comando o `export MSYS_NO_PATHCONV=1` |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` al usar `sftp` | El contenedor genera una clave de host nueva al recrearse y `known_hosts` guardaba la antigua | `ssh-keygen -R "[localhost]:2222"` y reconectar |

## 7. Qué haría falta para producción

- **Certificado de una CA** en lugar del autofirmado, con renovación automática y HSTS.
- **Dominio y DNS** reales apuntando a la IP del servidor, y puertos estándar 80/443.
- **Cortafuegos:** abrir solo 80, 443 y 22 y restringir el SFTP por IP si es posible, limitando intentos de acceso.
- **Copias de seguridad:** de los sitios, `nginx/conf.d`, certificados y `htpasswd`, almacenadas fuera del servidor y con pruebas de restauración.
- **Mantenimiento:** actualizar las imágenes con frecuencia, monitorización y una cuenta SFTP y una clave por persona.