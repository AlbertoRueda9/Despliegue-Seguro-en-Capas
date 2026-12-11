# Despliegue seguro en capas con Docker Compose – DAW 0614

Infraestructura de producción para el microservicio `app.daw.local` en dos capas: un proxy inverso Nginx con HTTPS como único punto de entrada y un servidor de aplicaciones Node.js/Express aislado en una red interna de Docker.

## Arquitectura y flujo de red

```text
                    Host (Windows + Docker Desktop)
                    puertos publicados: 80, 443
                              │
Cliente ── HTTP (80) ──► ┌─────────────────────────┐
         301 a HTTPS ◄── │   proxy (Nginx 1.27)    │  frontend_net
Cliente ── HTTPS (443) ─►│   TLS 1.2/1.3 + HTTP/2  │
                         │   cabeceras seguridad   │
                         │   logs JSON             │
                         └────────────┬────────────┘
                                      │ HTTP + X-Forwarded-*
                                      ▼  backend_net (internal: true)
                         ┌─────────────────────────┐
                         │   app (Node 20/Express) │
                         │   puerto 3000 (no publ.)│
                         │   usuario: node         │
                         │   HEALTHCHECK           │
                         └─────────────────────────┘
```

Resumen: `Cliente -> HTTPS (443) -> Proxy (Nginx) -> Internal Net -> Backend (Node:3000)`

- **proxy**: está en `frontend_net` y en `backend_net`. Es el único contenedor con puertos publicados (80 y 443).
- **app**: está solo en `backend_net`, sin puertos publicados y sin salida a Internet.

## Estructura del proyecto

```text
lab-0614-despliegue/
├── .gitignore
├── docker-compose.yml
├── README.md
├── app/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── nginx/
│   ├── certs/
│   │   ├── app.daw.local.crt
│   │   └── app.daw.local.key   (NO versionado)
│   └── conf.d/
│       └── app.conf
└── logs/
    └── nginx/
        └── app_access.json.log (NO versionado)
```

## Requisitos

- Docker Desktop o Docker Engine con Compose v2
- Git y OpenSSL (incluidos en Git Bash)
- Puertos 80 y 443 libres en el host

## Despliegue paso a paso

### 1. Clonar el repositorio

```bash
git clone https://github.com/AlbertoRueda9/Despliegue-Seguro-en-Capas-con-Docker-Compose-Proxy-Inverso-HTTPS-y-Servidor-de-Aplicaciones-
cd lab-0614-despliegue
```

### 2. Generar el certificado TLS autofirmado

La clave privada no está en el repositorio, así que cada entorno debe generar la suya. En Git Bash hace falta `MSYS_NO_PATHCONV=1` para que no convierta `/CN=...` en una ruta de Windows:

```bash
MSYS_NO_PATHCONV=1 openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nginx/certs/app.daw.local.key \
  -out nginx/certs/app.daw.local.crt \
  -subj "/CN=app.daw.local/O=DAW/OU=DAW0614" \
  -addext "subjectAltName=DNS:app.daw.local,DNS:localhost,IP:127.0.0.1"
```

Verificación del certificado:

```bash
openssl x509 -in nginx/certs/app.daw.local.crt -noout -subject -dates -ext subjectAltName
```

```text
subject=CN=app.daw.local, O=DAW, OU=DAW0614
notBefore=Dec 11 07:54:32 2026 GMT
notAfter=Dec 11 07:54:32 2027 GMT
X509v3 Subject Alternative Name:
    DNS:app.daw.local, DNS:localhost, IP Address:127.0.0.1
```

RSA de 2048 bits, 365 días de validez y extensión SAN con el dominio, `localhost` y `127.0.0.1`.

### 3. Levantar el entorno

```bash
docker compose up -d --build
docker compose ps
```

El proxy no arranca hasta que la app está `healthy` (`depends_on` con `condition: service_healthy`).

### 4. (Opcional) Resolver el dominio en el navegador

Añadir al fichero hosts (`C:\Windows\System32\drivers\etc\hosts` en Windows, `/etc/hosts` en Linux/Mac):

```text
127.0.0.1 app.daw.local
```

## Resumen de las pruebas de verificación

| ID | Prueba | Resultado obtenido | Estado |
|----|--------|--------------------|--------|
| 1 | Estado y salud de contenedores | app `Up (healthy)` sin puertos publicados; proxy solo en 80 y 443 | ✅ |
| 2 | Redirección HTTP → HTTPS | `301 Moved Permanently` + `Location: https://...` | ✅ |
| 3 | TLS, certificado y cabeceras | TLSv1.3, `CN=app.daw.local`, ALPN `h2`, HSTS, nosniff, DENY, `Server: nginx` sin versión | ✅ |
| 4 | Cooperación proxy → app | `protocolo_recibido: https`, `x-forwarded-proto: https` | ✅ |
| 5 | Aislamiento y usuario sin privilegios | Puerto 3000 inaccesible desde el host; `whoami` → `node` | ✅ |
| 6 | Logs estructurados JSON | Líneas JSON válidas con `request_time`, `upstream_addr`, `status`... | ✅ |

---

## Pruebas de verificación detalladas

### Prueba 1 – Estado y salud de contenedores

**Comando:** `docker compose up -d --build` y `docker compose ps`

```text
NAME            IMAGE                     COMMAND                  SERVICE   CREATED          STATUS                    PORTS
daw0614_app     lab-0614-despliegue-app   "docker-entrypoint.s…"   app       56 seconds ago   Up 55 seconds (healthy)   3000/tcp
daw0614_proxy   nginx:1.27-alpine         "/docker-entrypoint.…"   proxy     56 seconds ago   Up 50 seconds             0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp
```

**Interpretación:** `daw0614_app` está `healthy` gracias al HEALTHCHECK del Dockerfile y solo muestra `3000/tcp`, sin `0.0.0.0`: el puerto existe dentro de Docker pero no está publicado en el host. El proxy es el único contenedor expuesto, por el 80 y el 443 (las entradas `[::]` son los mismos puertos en IPv6). Compose avisa de que el atributo `version` está obsoleto en Compose v2; es solo informativo.

### Prueba 2 – Redirección HTTP → HTTPS

**Comando:** `curl -I --resolve app.daw.local:80:127.0.0.1 http://app.daw.local/api/health`

```text
HTTP/1.1 301 Moved Permanently
Server: nginx
Date: Fri, 11 Dec 2026 08:05:59 GMT
Content-Type: text/html
Content-Length: 162
Connection: keep-alive
Location: https://app.daw.local/api/health
```

**Interpretación:** Nginx responde `301 Moved Permanently` con `Location: https://app.daw.local/api/health`. No se sirve nada en claro: cualquier petición HTTP se redirige al mismo recurso por HTTPS, conservando la ruta original (`$request_uri`). El código 301 indica una redirección permanente. Los 162 bytes corresponden a la pequeña página HTML de redirección que genera Nginx; la petición nunca llega al backend.

### Prueba 3 – Handshake TLS, certificado y cabeceras de seguridad

**Comando:** `curl -kIv --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health`

```text
* Added app.daw.local:443:127.0.0.1 to DNS cache
* Hostname app.daw.local was found in DNS cache
* Host app.daw.local:443 was resolved.
* IPv6: (none)
* IPv4: 127.0.0.1
*   Trying 127.0.0.1:443...
* schannel: disabled automatic use of client certificate
* ALPN: curl offers http/1.1
* ALPN: server accepted http/1.1
* Established connection to app.daw.local (127.0.0.1 port 443) from 127.0.0.1 port 53458 
* using HTTP/1.x
> HEAD /api/health HTTP/1.1
> Host: app.daw.local
> User-Agent: curl/8.21.0
> Accept: */*
> 
* Request completely sent off
* schannel: remote party requests renegotiation
* schannel: renegotiating SSL/TLS connection
* schannel: SSL/TLS connection renegotiated
* schannel: remote party requests renegotiation
* schannel: renegotiating SSL/TLS connection
* schannel: SSL/TLS connection renegotiated
< HTTP/1.1 200 OK
HTTP/1.1 200 OK
< Server: nginx
Server: nginx
< Date: Fri, 11 Dec 2026 08:06:59 GMT
Date: Fri, 11 Dec 2026 08:06:59 GMT
< Content-Type: application/json; charset=utf-8
Content-Type: application/json; charset=utf-8
< Content-Length: 76
Content-Length: 76
< Connection: keep-alive
Connection: keep-alive
< X-Powered-By: Express
X-Powered-By: Express
< ETag: W/"4c-TnhSd489YWgYhHiIu8TmNwR9dSw"
ETag: W/"4c-TnhSd489YWgYhHiIu8TmNwR9dSw"
< Strict-Transport-Security: max-age=31536000; includeSubDomains
Strict-Transport-Security: max-age=31536000; includeSubDomains
< X-Content-Type-Options: nosniff
X-Content-Type-Options: nosniff
< X-Frame-Options: DENY
X-Frame-Options: DENY
< 

* Connection #0 to host app.daw.local:443 left intact
```

**Interpretación (curl):** la conexión HTTPS se establece y el backend responde `200 OK` a través del proxy. Aparecen las tres cabeceras de seguridad (`Strict-Transport-Security`, `X-Content-Type-Options: nosniff` y `X-Frame-Options: DENY`) y `Server: nginx` sin versión gracias a `server_tokens off`.

El curl incluido en Git Bash para Windows usa **schannel** (el motor TLS de Windows), que no muestra la versión TLS ni el certificado y solo ofrece `http/1.1` en ALPN. Por eso la respuesta sale como HTTP/1.1 aunque Nginx tenga `http2 on`. Se trata de una limitación del cliente, no del servidor. Para verificar el handshake TLS, el certificado y HTTP/2 se usa OpenSSL directamente:

**Comando:** `openssl s_client -connect 127.0.0.1:443 -servername app.daw.local -alpn h2 </dev/null 2>/dev/null | grep -a -E "subject=|Protocol|ALPN|Cipher is"`

```text
subject=CN=app.daw.local, O=DAW, OU=DAW0614
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Protocol: TLSv1.3
ALPN protocol: h2
    Protocol  : TLSv1.3
    Protocol  : TLSv1.3
```

**Interpretación (OpenSSL):**
- `subject=CN=app.daw.local`: Nginx presenta el certificado generado para el virtual host, gracias a la indicación de nombre del servidor (SNI, `-servername`).
- `TLSv1.3` con `TLS_AES_256_GCM_SHA384`: se negocia la versión más moderna de TLS con un cifrado AES de 256 bits, de acuerdo con `ssl_protocols TLSv1.2 TLSv1.3` y `ssl_ciphers HIGH:!aNULL:!MD5`.
- `ALPN protocol: h2`: el servidor acepta HTTP/2 cuando el cliente lo ofrece, lo que confirma que `http2 on` funciona.
- Las dos líneas `Protocol : TLSv1.3` con sangría corresponden a los dos tickets de sesión que envía el servidor tras el handshake de TLS 1.3. Son los mismos mensajes que schannel mostraba como "renegotiation".

### Prueba 4 – Cooperación proxy → app

**Comando:** `curl -ks --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/info`

```json
{"modulo":"0614 - Despliegue de Aplicaciones Web","entorno":"Laboratorio Integrador","hostname":"8011f7148e95","protocolo_recibido":"https","ip_cliente_propagada":"172.23.0.1","headers":{"host":"app.daw.local","x-forwarded-for":"172.23.0.1","x-forwarded-proto":"https"}}
```

**Interpretación:** `protocolo_recibido: "https"` confirma que Express, gracias a `trust proxy`, interpreta la cabecera `X-Forwarded-Proto` que envía Nginx, aunque internamente la petición le llegue por HTTP. La IP `172.23.0.1` es la pasarela de la red de Docker: Docker Desktop hace NAT entre Windows y los contenedores. `host` conserva `app.daw.local` gracias a `proxy_set_header Host $host`, y `hostname` es el ID del contenedor `daw0614_app` que ha respondido.

### Prueba 5 – Aislamiento de red y usuario sin privilegios

**Comando:** `curl -I http://127.0.0.1:3000/api/health`

```text
curl: (7) Failed to connect to 127.0.0.1:3000 after 2034 ms: Could not connect to server
```

**Comando:** `docker exec daw0614_app whoami`

```text
node
```

**Comando extra:** `docker exec daw0614_app wget -q -T 3 -O- http://example.com`

```text
wget: bad address 'example.com'
```

**Interpretación:** el puerto 3000 no es accesible desde el host porque el servicio `app` no tiene `ports:` en el compose. En Windows el error aparece tras unos 2 segundos de reintentos, en lugar del `Connection refused` inmediato de Linux. La aplicación corre como `node` (gracias a `USER node`), no como root. Además, como `backend_net` es `internal: true`, el DNS interno de Docker no reenvía consultas externas y el contenedor no puede resolver nombres ni salir a Internet.

### Prueba 6 – Registros estructurados en JSON

**Comando:** `tail -n 5 logs/nginx/app_access.json.log`

```json
{"time":"2026-12-11T08:06:59+00:00","remote_addr":"172.23.0.1","request_method":"HEAD","request_uri":"/api/health","status":200,"body_bytes_sent":0,"request_time":0.002,"http_referrer":"","http_user_agent":"curl/8.21.0","upstream_addr":"172.22.0.2:3000","upstream_response_time":"0.002","upstream_status":"200"}
{"time":"2026-12-11T08:07:38+00:00","remote_addr":"172.23.0.1","request_method":"HEAD","request_uri":"/api/health","status":200,"body_bytes_sent":0,"request_time":0.001,"http_referrer":"","http_user_agent":"curl/8.21.0","upstream_addr":"172.22.0.2:3000","upstream_response_time":"0.002","upstream_status":"200"}
{"time":"2026-12-11T08:09:24+00:00","remote_addr":"172.23.0.1","request_method":"GET","request_uri":"/api/info","status":200,"body_bytes_sent":270,"request_time":0.003,"http_referrer":"","http_user_agent":"curl/8.21.0","upstream_addr":"172.22.0.2:3000","upstream_response_time":"0.003","upstream_status":"200"}
```

**Interpretación:** cada línea es un objeto JSON válido (`escape=json`), así que el log se puede ingerir en Loki o ELK. `remote_addr` (172.23.x, `frontend_net`) y `upstream_addr` (172.22.x, `backend_net`) están en subredes distintas, lo que demuestra la segmentación. `request_time` y `upstream_response_time` permiten medir la latencia del backend frente al total. Las peticiones HEAD tienen `body_bytes_sent: 0`. Los accesos se registran en `app_access.json.log` y los errores, por separado, en `error.log` con nivel `warn`. El log solo recoge las peticiones HTTPS porque el `access_log` en JSON está definido en el bloque 443.

---

## Incidencias detectadas durante la verificación

- **Versión de Nginx expuesta en el puerto 80.** La primera ejecución de la prueba 2 devolvía `Server: nginx/1.27.5`, porque `server_tokens off` solo estaba en el bloque 443. Se movió al contexto global de `app.conf` y se aplicó con `nginx -t` y `nginx -s reload`, sin parar el servicio.
- **curl de Git Bash (schannel).** No muestra el handshake TLS ni negocia HTTP/2. Es una limitación del cliente en Windows, no de la configuración del servidor. Se verificó con `openssl s_client`.

## Recomendaciones para producción real

### Certificados
- Sustituir el certificado autofirmado por uno de **Let's Encrypt** con **certbot**, usando el desafío HTTP-01 o DNS-01.
- Automatizar la renovación (los certificados de Let's Encrypt duran 90 días), por ejemplo con un contenedor `certbot` y una tarea programada, y recargar Nginx tras cada renovación.

### Gestión de secretos
- No montar la clave privada desde una carpeta del host. Usar **Docker Secrets** (`secrets:` en Compose o Swarm) o un gestor como **HashiCorp Vault**.
- Restringir los permisos de la clave (`chmod 600`) y no incluirla nunca en imágenes ni en el repositorio.

### Logs y monitorización
- Enviar `app_access.json.log` a **Grafana Loki** con **Promtail**, o a **ELK** con **Filebeat**. Como el formato ya es JSON, no hacen falta expresiones regulares para extraer los campos.
- Crear alertas sobre `status` 5xx y sobre valores altos de `upstream_response_time`.
- Configurar rotación de logs para que no llenen el disco.

### Endurecimiento adicional
- Ocultar `X-Powered-By: Express` (`app.disable('x-powered-by')` o `proxy_hide_header X-Powered-By`).
- Añadir `Content-Security-Policy` y `Referrer-Policy`.
- Limitar la tasa de peticiones en Nginx (`limit_req`) y fijar límites de CPU y memoria a los contenedores.
- Fijar versiones exactas de las imágenes (o su digest) y usar `npm ci` con `package-lock.json` para que las builds sean reproducibles.