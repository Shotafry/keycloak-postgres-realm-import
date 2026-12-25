![Keycloak](assets/banner.svg)

# Keycloak con importación automática de realm

Entorno de desarrollo con Keycloak y PostgreSQL en Docker Compose. Al arrancar por primera vez importa un realm completo, con sus roles, usuarios y clientes, desde un fichero JSON. Permite tener el mismo proveedor de identidad en cualquier equipo sin configurarlo a mano.

## Servicios

| Servicio | Imagen | Función |
| --- | --- | --- |
| `keycloak` | `quay.io/keycloak/keycloak:26.8` | Servidor de identidad. Importa los ficheros de `realm-import/` |
| `postgres` | `postgres:17-alpine` | Base de datos, con un volumen persistente |

Keycloak arranca cuando PostgreSQL ya acepta conexiones. Solo es accesible desde el propio equipo, y la base de datos no publica ningún puerto.

## Instalación

Requiere [Docker](https://docs.docker.com/engine/install/) con Compose.

```bash
git clone https://github.com/Shotafry/keycloak-postgres-realm-import.git
cd keycloak-postgres-realm-import
cp .env.example .env      # cambia las contraseñas
docker compose up -d
```

El registro confirma la importación:

```bash
docker compose logs keycloak | grep -i import
```

## Uso

| Página | Dirección | Usuario |
| --- | --- | --- |
| Administración | <http://localhost:8080/admin/> | El de `.env` |
| Cuenta de usuario | <http://localhost:8080/realms/example-realm/account/> | `demo` |

La contraseña del usuario `demo` es `Demo_2025!`. El puerto se cambia con `KEYCLOAK_PORT` en `.env`.

## Realm de ejemplo

El fichero [`realm-import/example-realm-realm.json`](realm-import/example-realm-realm.json) contiene:

| Elemento | Valor |
| --- | --- |
| Realm | `example-realm` |
| Roles | `user` y `admin` |
| Usuario | `demo`, con el rol `user` |
| Cliente | `example-client`, público, con OpenID Connect |

Para usar un realm propio, sustituye ese fichero por el tuyo. El nombre tiene que ser `<realm>-realm.json`: si no coincide con el realm que contiene, Keycloak no arranca.

Keycloak solo importa los realms que todavía no existen, así que para repetir la importación hay que borrar los datos:

```bash
docker compose down -v
docker compose up -d
```

## Capturas

| Realm importado | Usuario importado | Inicio de sesión |
| --- | --- | --- |
| ![Realm en la consola de administración](screenshots/01-realm-example-realm-importado.png) | ![Usuario demo en la consola](screenshots/02-usuario-demo-importado.png) | ![Cuenta del usuario demo](screenshots/03-login-usuario-demo-exitoso.png) |

## Producción

Este entorno usa el modo de desarrollo de Keycloak, sin TLS. Para producción hacen falta la orden `start`, un certificado, un nombre de dominio fijo y las contraseñas en un gestor de secretos.

---

La actualización de diciembre de 2026 y este README están hechos con ayuda de IA y revisados por mí.

Bray Lozano - [braylozano.com](https://braylozano.com)
