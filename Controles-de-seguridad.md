# Controles de seguridad

El pipeline tiene cuatro controles de análisis que funcionan como *quality gates*: si encuentran un problema por encima del umbral, el job falla y el ruleset `proteger-main` impide fusionar el Pull Request. Los umbrales viven en los scripts del repositorio, no en la configuración de GitHub, así que el resultado es el mismo en local y en el pipeline. Responsable de esta página y de los ejercicios: Santiago Escobar.

## Los cuatro controles

| Control | Qué analiza | Herramienta | Script / job | Umbral que detiene el pipeline |
|---|---|---|---|---|
| SAST (análisis estático) | El código fuente propio, sin ejecutarlo: flujos de datos inseguros, configuraciones peligrosas de Spring, inyecciones. | CodeQL (`github/codeql-action` v4) | `scripts/umbral-sast.sh` / `SAST (CodeQL)` | Un hallazgo con `security-severity` ≥ 7.0 (alto o crítico) que no esté registrado en `.github/codeql/excepciones-sast.txt` y en `docs/seguridad.md`. |
| SCA (composición) | Las librerías de terceros declaradas en el `pom.xml` y sus versiones. | Trivy 0.76.0 (`fs`), más Dependabot | `scripts/sca.sh` / `SCA (dependencias con Trivy)` | Una vulnerabilidad HIGH o CRITICAL con corrección disponible (`--severity HIGH,CRITICAL --ignore-unfixed`). |
| Detección de secretos | El código y todos los commits del historial de Git. | Gitleaks 8.30.1 | `scripts/secretos.sh` / `Secretos (Gitleaks)` | Un solo secreto en cualquier commit. |
| Escaneo de la imagen | El sistema operativo y las librerías dentro de la imagen Docker ya construida, incluido `app.jar`. | Trivy 0.76.0 (`image`) | `scripts/escaneo-imagen.sh` / `Imagen Docker y escaneo (Trivy)` | Una vulnerabilidad CRITICAL con corrección disponible (`--severity CRITICAL --ignore-unfixed`). |

Los cinco checks (estos cuatro más `Build, pruebas, cobertura y arquitectura`) son obligatorios en el ruleset `proteger-main`, junto con un Pull Request y una aprobación de otro integrante. Nadie está en la lista de omisión (*bypass*).

## Dependabot

| Función | Estado |
|---|---|
| Dependabot alerts | Activo. Al momento de escribir esta página no hay alertas abiertas: las versiones vulnerables de Tomcat y Jackson ya están corregidas en el `pom.xml` (H-03 y H-04). |
| Dependabot security updates | Activo. Abre un Pull Request con la versión corregida cuando aparece una alerta. |
| Actualizaciones de versión | Configuradas en `.github/dependabot.yml` (Maven, Docker, Docker Compose y GitHub Actions, cada semana). En la primera ejecución abrió los Pull Requests #1, #2 y #3. |
| CodeQL *Default setup* | Desactivado a propósito. El repositorio usa la configuración avanzada (el job `sast` de `ci.yml`); si las dos estuvieran activas, la subida de resultados del workflow fallaría. |

Los Pull Requests #1 y #2 proponen cambiar las imágenes base a Java 24 y 26. No se fusionan sin revisión: el proyecto está fijado en Java 21 y cualquier fusión a `main` dispara un despliegue.

## Demostración: Pull Requests bloqueados

Cada ejercicio se hizo en una rama nueva creada desde `main`, se probó primero en local con el mismo script del pipeline, se abrió el Pull Request, se guardó el log del job que falló y se cerró **sin fusionar**, borrando la rama.

### Ejercicio 1: dependencia con una vulnerabilidad conocida (SCA)

- Pull Request: [#5](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/5), cerrado sin fusionar.
- Cambio: se agregó `org.apache.commons:commons-text:1.9` al `pom.xml`.
- Jobs que fallaron: [SCA (dependencias con Trivy)](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40913638725/job/123587952140) e [Imagen Docker y escaneo (Trivy)](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40913629329/job/123588719556).

```text
Total: 1 (HIGH: 0, CRITICAL: 1)
│ org.apache.commons:commons-text │ CVE-2022-42889 │ CRITICAL │ fixed │ 1.9 │ 1.10.0 │ apache-commons-text: variable interpolation RCE │
##[error]Process completed with exit code 1.
```

Por qué falló: `commons-text` 1.9 tiene CVE-2022-42889 ("Text4Shell"), una ejecución remota de código por interpolación de variables, de severidad CRITICAL y con corrección en 1.10.0; el umbral de SCA no admite HIGH ni CRITICAL con corrección. El job de imagen falló por la misma razón: la librería quedó empaquetada dentro de `app/app.jar` en la imagen. En local, `scripts/sca.sh` terminó con código 1 y el mismo hallazgo antes de abrir el Pull Request.

### Ejercicio 2: una llave en un archivo de configuración (secretos)

- Pull Request: [#6](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/6), cerrado sin fusionar.
- Cambio: un primer commit agregó al final de `application.properties` una llave **inventada** (`notificaciones.api-key=` seguida de 32 caracteres de `openssl rand -hex 16`); un segundo commit borró esa línea. El contenido final de la rama era idéntico a `main` (`git diff main` vacío).
- Job que falló: [Secretos (Gitleaks)](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40913762898/job/123588395176).

```text
Secret:      REDACTED
RuleID:      generic-api-key
File:        src/main/resources/application.properties
Commit:      20560eda9451697a6fe53c13eec015280e647288
WRN leaks found: 1
```

Por qué falló: Gitleaks revisa todos los commits (`fetch-depth: 0`), no solo los archivos actuales, y el umbral es cero secretos. Borrar la línea en otro commit no basta porque el commit `20560ed` sigue en el historial: cualquiera que clone el repositorio puede leer la llave con `git show`. Con un secreto real, lo correcto es **rotarlo** (invalidarlo y emitir uno nuevo) y, si hace falta, reescribir el historial. En local, `scripts/secretos.sh` falló igual después de cada uno de los dos commits.

**Hallazgo adicional.** Mientras la rama del ejercicio 2 existía en GitHub, el job de secretos también falló en los Pull Requests #7 y #8, que no tenían nada que ver con secretos ([ejemplo en #7](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40913861750/job/123588748308): mismo commit `20560ed`). La causa es que `actions/checkout` con `fetch-depth: 0` descarga todas las ramas del repositorio y Gitleaks revisa todos esos commits. Se borró la rama del ejercicio 2, se volvió a ejecutar el job en #7 y #8 y pasó. Conclusión: un secreto subido a **cualquier** rama bloquea a todo el equipo, incluido el despliegue desde `main`, hasta que se elimina; y aunque la rama se borre, GitHub conserva los commits del Pull Request, así que con un secreto real la rotación es obligatoria.

### Ejercicio 3: una regla de arquitectura rota (ArchUnit)

- Pull Request: [#7](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/7), cerrado sin fusionar.
- Cambio: en `dominio/Reserva.java` la validación de `registradaPor` se reemplazó por `org.springframework.util.StringUtils.hasText`.
- Job que falló: [Build, pruebas, cobertura y arquitectura](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40913878610/job/123588806452). El job `Imagen Docker y escaneo (Trivy)` quedó omitido porque depende del build.

```text
[ERROR] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0 <<< FAILURE! -- in edu.unisabana.dyas.reservas.ArquitecturaTest
Rule 'no classes that reside in a package '..dominio..' should depend on classes that reside in any package
['org.springframework..', ...], because las reglas de negocio deben poder probarse y reutilizarse sin Spring ni JPA' was violated (1 times):
Method <...dominio.Reserva.nueva(...)> calls method <org.springframework.util.StringUtils.hasText(java.lang.String)> in (Reserva.java:62)
```

Por qué falló: el código compila y las pruebas de negocio pasan, pero la regla `dominioNoDependeDeFrameworks` prohíbe que el dominio dependa de Spring; una sola llamada ya acopla las reglas de negocio al framework. El análisis completo está en [Arquitectura verificada](Arquitectura-verificada).

### Ejercicio 4: un hallazgo de SAST sin tratar

- Pull Request: [#8](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/8), cerrado sin fusionar.
- Cambio: se borró de `.github/codeql/excepciones-sast.txt` la línea del hallazgo H-01.
- Job que falló: [SAST (CodeQL)](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40913949597/job/123589063393).

```text
==> Hallazgos de SAST con severidad >= 7.0
  [PENDIENTE] 8.8 java/spring-disabled-csrf-protection src/main/java/edu/unisabana/dyas/reservas/configuracion/SeguridadConfig.java:47 CSRF vulnerability due to protection being disabled.
==> 1 hallazgo(s) altos o críticos, 1 sin tratar
QUALITY GATE DE SAST FALLIDO: corrija los hallazgos o regístrelos en docs/seguridad.md
```

Por qué falló: CodeQL sigue encontrando la protección CSRF desactivada (severidad 8.8), y sin la línea de excepción `scripts/umbral-sast.sh` ya no la cuenta como tratada. La excepción solo es válida si está registrada con su justificación en `docs/seguridad.md` (H-01, riesgo aceptado porque la API es *stateless*, sin cookies y solo acepta JSON). Este control no se puede ejecutar en local: CodeQL corre en GitHub.

## Resumen

| Ejercicio | Pull Request | Control | Job que falló | Resultado |
|---|---|---|---|---|
| 1 | [#5](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/5) | SCA e imagen | `SCA (dependencias con Trivy)`, `Imagen Docker y escaneo (Trivy)` | Bloqueado, cerrado sin fusionar |
| 2 | [#6](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/6) | Secretos | `Secretos (Gitleaks)` | Bloqueado, cerrado sin fusionar |
| 3 | [#7](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/7) | Arquitectura | `Build, pruebas, cobertura y arquitectura` | Bloqueado, cerrado sin fusionar |
| 4 | [#8](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/8) | SAST | `SAST (CodeQL)` | Bloqueado, cerrado sin fusionar |

Ningún umbral se relajó y no se agregó ninguna excepción para hacer pasar un cambio.
