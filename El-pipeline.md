# El pipeline

El pipeline del servicio de reservas tiene tres workflows en `.github/workflows/`. `ci.yml` decide si un cambio puede entrar a `main`; `cd.yml` toma lo que ya entró, lo publica como imagen firmada y lo despliega en la máquina del equipo; `dora.yml` mide cómo le va al equipo entregando cambios. Responsable de esta página: Antonio Benítez.

Una idea recorre todo el pipeline: **los umbrales viven en el repositorio** (`pom.xml`, `perf/slo.js` y `scripts/`), no en la configuración de GitHub. Los jobs llaman a los mismos scripts que cualquiera de nosotros puede ejecutar en su máquina, así que si un control falla en local también va a fallar en GitHub, y cambiar un umbral exige un Pull Request que queda en el historial.

## Cuándo corre cada workflow

```mermaid
flowchart LR
    pr["Push a una rama<br/>o Pull Request a main"] --> ci
    main["Push a main<br/>o tag vX.Y.Z"] --> cdci

    subgraph ci["ci.yml"]
        direction TB
        build["build-pruebas"] --> img["imagen"]
        sast["sast"]
        sca["sca"]
        sec["secretos"]
    end

    subgraph cd["cd.yml"]
        direction TB
        cdci["ci (llama a ci.yml)"] --> pub["publicar"]
        pub --> dep["desplegar<br/>(runner dyas)"]
        dep -->|"si falla"| rb["reversión automática"]
        manual["Run workflow + tag"] --> rev["revertir<br/>(runner dyas)"]
    end

    lunes["Lunes 7:00 o<br/>Run workflow"] --> dora["dora.yml"]
```

| Workflow | Se dispara con | Para qué |
|---|---|---|
| `ci.yml` | `push` a cualquier rama **distinta** de `main`; `pull_request` hacia `main`; `workflow_call` (lo llama `cd.yml`); `workflow_dispatch` (a mano). | Es la puerta de entrada a `main`. Sus cinco jobs son los cinco checks obligatorios del ruleset `proteger-main`. |
| `cd.yml` | `push` a `main`; `push` de un tag `v*.*.*`; `workflow_dispatch` con un tag de imagen (reversión manual). | Volver a verificar, publicar, firmar, desplegar y comprobar. No se dispara con `pull_request`: el código de un Pull Request nunca llega al runner autohospedado. |
| `dora.yml` | `schedule` cada lunes a las 12:00 UTC (7:00 en Colombia); `workflow_dispatch`. | Calcular las cuatro métricas DORA a partir del historial de `cd.yml`. Solo lee. |

Dos decisiones sobre los disparadores:

- `ci.yml` ignora los push a `main` (`branches-ignore: [main]`) porque en `main` lo ejecuta `cd.yml` como primera etapa. Así cada cambio que entra a `main` pasa la CI una sola vez, y lo que se publica es exactamente lo que se acaba de verificar sobre el commit fusionado.
- `cd.yml` tiene `concurrency: despliegue-produccion` con `cancel-in-progress: false`: si se fusionan dos Pull Requests seguidos, el segundo despliegue espera a que termine el primero en lugar de cancelarlo a la mitad. Cancelar un despliegue en curso podría dejar el sistema entre dos versiones.

## Permisos: mínimo privilegio

Cada ejecución recibe un `GITHUB_TOKEN` temporal. Los tres workflows declaran `permissions: contents: read` al inicio, así que por defecto un job solo puede leer el código. Cada job que necesita más lo pide de forma explícita, y solo para él:

| Job | Permisos adicionales | Por qué los necesita |
|---|---|---|
| `sast` | `security-events: write`, `actions: read` | Subir los hallazgos de CodeQL a la pestaña *Security > Code scanning* y leer los metadatos de la ejecución. |
| `ci` (en `cd.yml`) | `security-events: write`, `actions: read` | Un workflow llamado con `workflow_call` no puede tener más permisos que quien lo llama; `cd.yml` le pasa los que necesita el job `sast`. |
| `publicar` | `packages: write`, `id-token: write` | `packages: write` para subir la imagen a GHCR. `id-token: write` para pedir el token OIDC con el que cosign obtiene el certificado de firma. **Es el único job con cualquiera de los dos.** |
| `desplegar`, `revertir` | `packages: read` | Descargar la imagen de GHCR. No pueden escribir en el registro. |
| `dora` | `actions: read` | Leer el historial de ejecuciones y jobs de `cd.yml`. |

Si un atacante lograra ejecutar código en un job de pruebas, el token de ese job no le serviría para publicar una imagen ni para firmarla.

## ci.yml: integración continua

Cinco jobs. Cuatro corren en paralelo desde el inicio; `imagen` espera a `build-pruebas` (`needs`), porque no tiene sentido construir y escanear la imagen de un código que no compila o no pasa las pruebas. Todos corren en runners de GitHub (`ubuntu-latest`), nunca en el runner del equipo.

### Build, pruebas, cobertura y arquitectura (`build-pruebas`)

Es el job que responde "¿el código funciona y respeta la arquitectura?".

1. **Construcción** (`mvn -B -ntp compile`). Instala Java 21 (Temurin) con `setup-java`, que guarda la caché de dependencias Maven entre ejecuciones; por eso el job tarda pocos minutos.
2. **Reglas de arquitectura** (`mvn test -Dtest=ArquitecturaTest`). Corre las cuatro reglas de ArchUnit de ADR-001 antes que el resto de las pruebas: si alguien metió Spring en el dominio, el pipeline lo dice primero y de forma explícita. El detalle está en [Arquitectura verificada](Arquitectura-verificada).
3. **Pruebas unitarias, de integración y cobertura** (`mvn -B -ntp verify`). En un solo comando corren las pruebas unitarias (surefire), las de integración contra un PostgreSQL real levantado con Testcontainers (failsafe) y la verificación de JaCoCo: si la cobertura de líneas del paquete `dominio` baja de 80 % (`jacoco.cobertura.dominio` en `pom.xml`), el build falla.
4. **Resumen de cobertura.** Calcula el porcentaje del dominio a partir de `jacoco.csv` y lo escribe en el resumen de la ejecución. Corre con `if: always()`, para verlo también cuando algo falló.
5. **Artefacto `reportes-pruebas`** con los reportes de surefire, failsafe y JaCoCo.

Permisos: solo `contents: read`.

### SAST (CodeQL) (`sast`)

Analiza el código Java que escribimos nosotros sin ejecutarlo, buscando patrones inseguros (inyecciones, configuraciones peligrosas de Spring).

1. `github/codeql-action/init` con `build-mode: none`: CodeQL analiza las fuentes sin compilar el proyecto.
2. `github/codeql-action/analyze` deja el resultado en formato SARIF en `reportes/codeql` y lo sube a la pestaña *Security* (en un repositorio privado de cuenta personal no se sube, pero el análisis corre igual).
3. **Quality gate:** `scripts/umbral-sast.sh`. CodeQL por sí solo reporta, pero no detiene nada; este script lee el SARIF, toma la `security-severity` de cada regla y falla si hay algún hallazgo **≥ 7.0** que no esté en `.github/codeql/excepciones-sast.txt`. Hoy hay uno tratado: H-01 (CSRF desactivado en una API sin sesiones), registrado en `docs/seguridad.md`.
4. Artefacto `reporte-sast`.

Permisos: `security-events: write` y `actions: read`, explicados arriba.

### SCA (dependencias con Trivy) (`sca`)

Revisa las librerías de terceros declaradas en el `pom.xml`, incluidas las transitivas, contra bases de vulnerabilidades conocidas (CVE).

- Llama a `scripts/sca.sh`, que primero descarga las dependencias a la caché de Maven (`dependency:go-offline`) y luego ejecuta `aquasec/trivy:0.76.0 fs` como contenedor, montando esa caché para no golpear Maven Central en cada ejecución.
- Genera dos salidas: el reporte completo con todas las severidades (`reportes/trivy-dependencias.json`, artefacto `reporte-sca`) y el quality gate: `--severity HIGH,CRITICAL --ignore-unfixed --exit-code 1`. Falla si hay una vulnerabilidad **alta o crítica que ya tiene versión corregida**.

Por qué "con corrección": si existe la versión corregida, actualizarla es trabajo del equipo y no hay excusa. Si todavía no existe, bloquear el pipeline no arregla nada; queda en el reporte y lo cubre Dependabot. Permisos: solo `contents: read`.

### Secretos (Gitleaks) (`secretos`)

Busca contraseñas, llaves y tokens en el repositorio.

- El checkout usa `fetch-depth: 0`, que descarga **todo el historial** (y todas las ramas), no solo el último commit.
- `scripts/secretos.sh` ejecuta `zricethezav/gitleaks:v8.30.1 git` con `--redact` (el reporte oculta el valor encontrado) y `--exit-code 1`.
- Umbral: **cero** secretos en cualquier commit. Borrar la línea en un commit nuevo no basta, porque el commit anterior sigue en el historial; el ejercicio 2 lo demostró (ver [Controles de seguridad](Controles-de-seguridad)).
- Artefacto `reporte-secretos`. Permisos: solo `contents: read`.

### Imagen Docker y escaneo (Trivy) (`imagen`)

Construye la imagen tal como se va a ejecutar y revisa lo que quedó dentro: el sistema operativo de la imagen base, el JRE y el `app.jar` con sus librerías.

1. **Valida `docker-compose.yml`** con `docker compose --env-file .env.example config --quiet`, para que un error de sintaxis en el archivo de despliegue se detecte en el Pull Request y no en el servidor.
2. **Construye** la imagen `reservas:ci` con la versión `ci-<sha>`.
3. **Quality gate:** `scripts/escaneo-imagen.sh` (Trivy `image`) falla si hay una vulnerabilidad **CRITICAL con corrección**. Es menos estricto que SCA porque la mayoría de los paquetes vienen de la imagen base (Ubuntu en `eclipse-temurin`) y su corrección no depende del equipo (H-05).
4. **SBOM:** `scripts/sbom.sh` genera la lista de componentes de la imagen en formato CycloneDX. No detiene el pipeline: es un inventario.
5. Artefacto `reporte-imagen` con el reporte de Trivy y el SBOM.

Permisos: solo `contents: read`. Esta imagen no se publica: solo sirve para verificar el Pull Request.

## cd.yml: despliegue continuo

Cuatro jobs. En un push a `main` o a un tag corren `ci`, `publicar` y `desplegar`, en ese orden; `revertir` solo corre con *Run workflow*.

Los jobs que usan el runner autohospedado (`desplegar` y `revertir`) tienen además la condición `vars.DESPLIEGUE == 'activo'`. Mientras la variable no exista, aparecen como omitidos en lugar de quedar esperando un runner que no existe; así pasó en las primeras ejecuciones de CD, antes de que Mateo registrara el runner.

### CI (`ci`)

Llama a `ci.yml` completo (`uses: ./.github/workflows/ci.yml`), solo cuando el evento es `push`. Si cualquiera de los cinco jobs falla, no se publica nada. Que `main` esté protegida no basta: el commit de fusión es un commit nuevo que nadie probó, y este job lo prueba antes de convertirlo en imagen.

### Publicar la imagen en GHCR (`publicar`)

Convierte el commit verificado en una imagen versionada, escaneada y firmada. Corre en un runner de GitHub.

1. **Calcula las etiquetas.** La versión sale del `pom.xml` (o del nombre del tag, sin la `v`) y el SHA corto del commit. La imagen lleva dos: `ghcr.io/dyas-devsecops-ams/dyas-devsecops:<versión>` y `:sha-<commit>`. Nunca solo `latest`: `sha-...` identifica un único commit y es la que se despliega. La versión completa (`1.0.0+sha.1a2b3c4`) se graba en la imagen y la expone `/actuator/info`.
2. **Construye** con etiquetas OCI que apuntan al repositorio y al commit de origen.
3. **Quality gate de la imagen** (`scripts/escaneo-imagen.sh`) sobre exactamente la imagen que se va a publicar, no sobre la del job `imagen` de la CI.
4. **Inicia sesión en GHCR** con el `GITHUB_TOKEN` del job (por `--password-stdin`, nunca en la línea de comandos).
5. **SBOM** (`scripts/sbom.sh`) de esa misma imagen.
6. **Publica** las dos etiquetas y obtiene el **digest** (`sha256:...`), el identificador del contenido. Una etiqueta se puede mover a otra imagen; el digest no.
7. **Firma** el digest con cosign 3.1.3, firma sin llaves (Sigstore): cosign usa el token OIDC del job para pedir un certificado de corta duración que dice qué workflow, de qué repositorio y desde qué rama o tag firmó. Luego **adjunta el SBOM** a la imagen como atestación firmada. No hay llave privada que guardar ni que se pueda filtrar. Solo se hace en repositorios públicos (el nuestro lo es), porque la firma queda en Rekor, un registro de transparencia público (H-08).
8. Artefacto `sbom-imagen` y cierre de sesión en GHCR (`if: always()`).

Permisos: `packages: write` e `id-token: write`, los únicos del pipeline.

### Desplegar y verificar (`desplegar`)

Lleva la imagen al servidor del equipo y no da el despliegue por bueno hasta comprobar que funciona. Corre en el runner autohospedado (`runs-on: [self-hosted, linux, dyas]`), dentro del environment `produccion`, que solo acepta `main` y tags `v*`.

- **Configuración:** las variables `POSTGRES_DB`, `POSTGRES_USER`, `GESTOR_USUARIO` y `CONSULTA_USUARIO` y los secretos `POSTGRES_PASSWORD`, `GESTOR_CLAVE` y `CONSULTA_CLAVE` llegan como variables de entorno del job, desde el environment. En los logs los secretos aparecen como `***`. La URL del environment (`APP_URL`) aparece en el resumen de la ejecución.

Pasos:

1. **Verificar la firma de la imagen** (`scripts/verificar-firma.sh`). Descarga la imagen, obtiene su digest y comprueba con cosign que la firma la hizo `cd.yml` de **este** repositorio desde `main` o desde un tag `vX.Y.Z`. Si no, imprime `FIRMA NO VÁLIDA` y el job se detiene sin desplegar. Devuelve la referencia fijada por digest (`imagen:sha-...@sha256:...`).
2. **Desplegar con Docker Compose** (`scripts/deploy.sh`) con esa referencia por digest: aunque alguien moviera la etiqueta después de la verificación, Docker usa el contenido verificado. El script guarda en `~/.reservas-despliegue/` qué imagen estaba antes y ejecuta `docker compose up -d --wait --wait-timeout 180`, que falla si el contenedor no queda *healthy* en 180 s.
3. **Prueba de humo** (`scripts/smoke-test.sh <versión>`): health en `UP`, `/actuator/info` responde la versión que se acaba de desplegar, la API sin credenciales responde 401, y el flujo crear, consultar y cancelar una reserva funciona contra la base de datos.
4. **Prueba de carga del SLO** (`scripts/slo.sh`): k6 con `perf/slo.js`, 20 iteraciones por segundo durante 30 s. Falla si el p95 es ≥ 500 ms, si fallan 1 % o más de las peticiones o si pasan menos del 99 % de los *checks*. El detalle y los resultados están en [Arquitectura verificada](Arquitectura-verificada#slo).
5. **Artefacto `reporte-slo`** con el resumen de k6 (`if: always()`, también cuando falla).
6. **Reversión automática** (`scripts/rollback.sh`), solo si un paso anterior falló y el despliegue alcanzó a ejecutarse (`failure() && steps.desplegar.outcome != 'skipped'`). Vuelve a la imagen anterior y repite la prueba de humo. **El pipeline queda en rojo de todas formas**: la versión nueva no pasó la verificación y el equipo tiene que enterarse. Si lo que falló fue la firma, no hay nada que revertir, porque nunca se desplegó.

Permisos: `packages: read`.

### Reversión manual (`revertir`)

Para volver a una versión anterior cuando el problema se descubre después del despliegue. Se lanza desde *Actions > CD > Run workflow* con el tag de la imagen (`sha-1a2b3c4` o `1.0.0`). Corre en el runner autohospedado y en el environment `produccion`, con los mismos secretos que `desplegar`.

1. **Valida el tag** con la expresión `^[A-Za-z0-9._-]+$`. El valor del formulario llega por variable de entorno (`TAG`) y no se inserta directamente en el script, para que un texto malicioso no se ejecute como comando en el runner.
2. **Verifica la firma** de esa imagen, igual que `desplegar`: una reversión también es un despliegue y solo se vuelve a una imagen que firmó el pipeline (ejercicio 6).
3. **Despliega y ejecuta la prueba de humo** con `scripts/rollback.sh <referencia>`.

Permisos: `packages: read`. La evidencia está en [Reversión](Reversion).

## dora.yml: métricas DORA

Un job, `Calcular las métricas DORA`, en un runner de GitHub. Ejecuta `scripts/metricas-dora.sh`, que consulta con la API de GitHub las últimas ejecuciones de `cd.yml` (50 por defecto, configurable al lanzarlo a mano) y calcula la frecuencia de despliegue, el tiempo de espera de los cambios, la tasa de fallos y el tiempo de restauración, contando el job *Desplegar y verificar*. Escribe la tabla en el resumen de la ejecución y en el artefacto `metricas-dora`. No despliega ni modifica nada; por eso solo tiene `contents: read` y `actions: read`. Los resultados y su interpretación están en [Métricas DORA](Metricas-DORA).

## Umbrales

| Etapa | Job / paso | Herramienta | Detiene el pipeline cuando... | Dónde está el umbral | Por qué ese valor |
|---|---|---|---|---|---|
| Construcción | `build-pruebas` / Construcción | Maven | No compila. | — | Sin código que compile no tiene sentido seguir. |
| Arquitectura | `build-pruebas` / Reglas de arquitectura | ArchUnit | Se viola una de las 4 reglas. | `ArquitecturaTest.java` | Una sola violación ya acopla el dominio a un framework. |
| Pruebas unitarias | `build-pruebas` / Pruebas... | JUnit 5 + Mockito | Falla una prueba. | — | Una regla de negocio rota no se publica. |
| Cobertura | `build-pruebas` / Pruebas... | JaCoCo | Cobertura de líneas del paquete `dominio` < **80 %**. | `pom.xml` (`jacoco.cobertura.dominio`) | El enunciado pide 70 %; el dominio es pequeño y concentra las reglas de negocio, así que se exige más. |
| Pruebas de integración | `build-pruebas` / Pruebas... | Testcontainers + PostgreSQL 18.6 | Falla una prueba. | — | Prueba la frontera con la misma base de datos del despliegue. |
| SAST | `sast` | CodeQL + `umbral-sast.sh` | Hallazgo con severidad **≥ 7.0** sin tratar. | `scripts/umbral-sast.sh` | Alto o crítico, mínimo del enunciado. |
| SCA | `sca` | Trivy `fs` | Vulnerabilidad **HIGH o CRITICAL con corrección**. | `scripts/sca.sh` | Mínimo del enunciado; si hay versión corregida, actualizar es trabajo del equipo. |
| Secretos | `secretos` | Gitleaks | **Un** secreto en cualquier commit. | `scripts/secretos.sh` | Un secreto en el historial ya está publicado. |
| Imagen | `imagen` y `publicar` | Trivy `image` | Vulnerabilidad **CRITICAL con corrección**. | `scripts/escaneo-imagen.sh` | La imagen base trae paquetes cuya corrección no controla el equipo (H-05). |
| SBOM | `imagen` y `publicar` | Trivy CycloneDX | No detiene. | — | Es un inventario para revisar después. |
| Firma | `desplegar` y `revertir` / Verificar la firma | cosign | La imagen no la firmó `cd.yml` de este repositorio desde `main` o un tag. | `scripts/verificar-firma.sh` | Solo se despliega lo que construyó y escaneó el pipeline (amenaza A3). |
| Despliegue | `desplegar` / Desplegar con Docker Compose | Docker Compose | El contenedor no queda *healthy* en **180 s**. | `scripts/deploy.sh` | Tiempo holgado para que arranque la JVM y se conecte a PostgreSQL. |
| Prueba de humo | `desplegar` / Prueba de humo | `curl` | Health no `UP`, versión distinta, la API no pide autenticación o falla crear, consultar y cancelar. | `scripts/smoke-test.sh` | Lo mínimo para decir que la versión nueva funciona. |
| SLO | `desplegar` / Prueba de carga del SLO | k6 | p95 **≥ 500 ms**, errores **≥ 1 %** o *checks* < 99 %, a 20 iteraciones/s durante 30 s. | `perf/slo.js` | Una consulta de reservas debe sentirse inmediata; la prueba es corta para no alargar el pipeline. |

Ningún umbral se relajó durante el taller. Endurecerlos se puede; relajarlos sin un registro en `docs/seguridad.md` equivale a desactivar el control.

## Evidencia

| Qué | Enlace |
|---|---|
| CI en verde en un Pull Request (los cinco checks) | [PR #4, ejecución 40905560694](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40905560694) |
| CI en rojo por cada control | PR [#5](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/5), [#6](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/6), [#7](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/7) y [#8](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/8), detallados en [Controles de seguridad](Controles-de-seguridad) |
| CD antes de registrar el runner: CI y publicación en verde, despliegue omitido | [Ejecución 40907636260](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40907636260) |
| CD con despliegue en el runner `dyas` | Ver [Despliegue](Despliegue) |
