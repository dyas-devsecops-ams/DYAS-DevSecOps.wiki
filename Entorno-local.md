# Entorno local

Antes de configurar GitHub se verificó en una máquina del equipo que la rama `main` compila, pasa las pruebas y levanta con un solo comando, siguiendo el README desde un clon limpio. Responsable: Santiago Escobar.

## Herramientas

| Herramienta | Versión |
|---|---|
| Sistema operativo | Windows 11, terminal Git Bash |
| JDK | Eclipse Temurin 21.0.12 |
| Maven | 3.9.16 |
| Docker | Engine 29.7.2, Compose v5.5.1 (Docker Desktop) |
| Git / GitHub CLI | 2.45.1 / 2.101.0 |

Trivy, Gitleaks y k6 no se instalaron: los scripts de `scripts/` los ejecutan como contenedores con versión fija.

## 1. Compilación, pruebas y cobertura

```sh
mvn -B verify
```

```text
[INFO] Tests run: 60, Failures: 0, Errors: 0, Skipped: 0      <- unitarias (surefire)
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0       <- integración con PostgreSQL real (failsafe + Testcontainers)
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

La cobertura de líneas del paquete `dominio` en el reporte de JaCoCo (`target/site/jacoco/index.html`) es de 100 %; el umbral del `pom.xml` es 80 %.

## 2. Reglas de arquitectura

```sh
mvn -B test -Dtest=ArquitecturaTest -Dsurefire.failIfNoSpecifiedTests=false
```

```text
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0 -- in edu.unisabana.dyas.reservas.ArquitecturaTest
[INFO] BUILD SUCCESS
```

El detalle de las cuatro reglas está en [Arquitectura verificada](Arquitectura-verificada).

## 3. Sistema con Docker Compose

El archivo `.env` se creó a partir de `.env.example`, con claves aleatorias de 30 caracteres (el mínimo de la aplicación es 12). El `.env` está en `.gitignore` y no se subió al repositorio; sus valores no se muestran aquí.

```sh
cp .env.example .env
docker compose up -d --build
docker compose ps
```

```text
NAME                  IMAGE                  SERVICE    STATUS                    PORTS
reservas-app-1        reservas:local         app        Up 20 seconds (healthy)   0.0.0.0:8090->8080/tcp
reservas-postgres-1   postgres:18.6-alpine   postgres   Up 26 seconds (healthy)   127.0.0.1:5433->5432/tcp
```

Los dos contenedores quedan sanos. PostgreSQL solo se publica en `127.0.0.1` (amenaza A8 de `docs/seguridad.md`).

El proceso de la aplicación no corre como root:

```sh
docker compose exec app id
```

```text
uid=10001(reservas) gid=10001(reservas) groups=10001(reservas)
```

## 4. Prueba de humo

```sh
scripts/smoke-test.sh local
```

```text
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión local
  ok  sin credenciales responde 401
  ok  reserva creada (64611e70-9687-4834-804b-de69b801c013)
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
```

Al terminar se apagó el sistema con `docker compose down` (sin `-v`, para conservar el volumen de datos).

## Incidencias

| Incidencia | Causa | Solución |
|---|---|---|
| `mvn -B verify` falló en `ReservasApiIT` con `Could not find a valid Docker environment`. | Docker Desktop estaba detenido; Testcontainers necesita Docker para levantar PostgreSQL. | Encender Docker Desktop y repetir. Las 60 pruebas unitarias sí pasaban: el fallo era del entorno, no del código. |
| La terminal mostraba Java 17 después de instalar el JDK 21. | La terminal se abrió antes de que `JAVA_HOME` apuntara al JDK 21. | Abrir una terminal nueva (o exportar `JAVA_HOME` a la carpeta del JDK 21). |
