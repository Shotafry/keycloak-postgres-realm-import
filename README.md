# Keycloak + PostgreSQL — importación declarativa de un realm

Stack de Docker Compose que levanta **Keycloak** respaldado por **PostgreSQL** e importa
automáticamente un realm completo (roles, usuarios y un cliente) desde un archivo JSON en el
arranque, usando la flag nativa `--import-realm` de Keycloak. Sin pasos manuales tras el `docker
compose up`: base de datos, esquema y realm quedan listos en un solo comando.

## Arquitectura

```
docker-compose.yml
├── postgres   → PostgreSQL 16, credenciales por variables de entorno, volumen persistente
└── keycloak   → Keycloak 25, conectado a postgres vía JDBC, importa ./realm-import/*.json
```

- **`postgres`** usa la imagen oficial `postgres:16-alpine`, define `POSTGRES_DB` /
  `POSTGRES_USER` / `POSTGRES_PASSWORD` por entorno, y persiste los datos en un volumen con nombre
  (`postgres_data`) para que sobrevivan a un `docker compose down` sin `-v`.
- **`keycloak`** usa la imagen oficial `quay.io/keycloak/keycloak:25.0`. Se conecta a Postgres con
  `KC_DB=postgres` y `KC_DB_URL=jdbc:postgresql://postgres:5432/keycloak`, y monta la carpeta
  `./realm-import` en `/opt/keycloak/data/import` para que `--import-realm` la procese al arrancar.
- `depends_on` con `condition: service_healthy` obliga a Keycloak a esperar a que Postgres pase su
  `healthcheck` (`pg_isready`) antes de arrancar, evitando fallos de conexión por arranque en
  carrera.
- Ambos servicios llevan `restart: unless-stopped`, para que se recuperen solos ante un fallo o un
  reinicio del host.

## Cómo ejecutarlo

```bash
docker compose up -d
docker compose logs -f keycloak   # comprobar que no hay errores de importación
```

En los logs de Keycloak debe aparecer:

```
Realm 'example-realm' imported
Import finished successfully
```

Consola de administración: <http://localhost:8080/admin/> — usuario `admin`, contraseña
`admin_2025!` (ver `docker-compose.yml`).

## El realm importado (`realm-import/example-realm.json`)

Configuración mínima pero funcional:

- Realm `example-realm`.
- Roles: `user`, `admin`.
- Usuario `demo` / `Demo_2025!`, con el rol `user`.
- Cliente público `example-client` (OpenID Connect, Standard Flow + Direct Access Grants).

## Verificación

1. **Realm importado y accesible desde la consola:**

   ![Realm example-realm importado](screenshots/01-realm-example-realm-importado.png)

2. **Usuario `demo` presente tras la importación:**

   ![Usuario demo importado](screenshots/02-usuario-demo-importado.png)

3. **Login end-to-end funcionando** (usuario `demo` autenticándose contra el realm importado, a
   través de Keycloak conectado a PostgreSQL):

   ![Login de demo exitoso](screenshots/03-login-usuario-demo-exitoso.png)

## Notas

- Pensado para desarrollo/evaluación (`start-dev`): sin TLS ni base de datos externa gestionada.
  Para producción habría que usar `start`, certificados, y externalizar `KC_DB_URL` /
  `KC_DB_PASSWORD` a secretos en lugar de variables en claro en el compose.
- El puerto de Postgres se expone en `5433` en el host (`5433:5432`) para no chocar con otras
  instancias de Postgres que puedan estar corriendo en el mismo equipo; internamente Keycloak sigue
  hablando con Postgres por el puerto `5432` de la red interna de Docker.
