# Arquitectura verificada

Las decisiones de arquitectura del servicio se verifican en el pipeline con dos tipos de funciones de aptitud: reglas de dependencias con ArchUnit (en cada Pull Request) y el SLO con k6 (después de cada despliegue).

## ArchUnit

*Sección a cargo de Santiago Escobar.*

El servicio sigue la arquitectura hexagonal de `docs/adr/ADR-001-arquitectura-hexagonal.md`. Sus fronteras están escritas como pruebas en `src/test/java/edu/unisabana/dyas/reservas/ArquitecturaTest.java`, que analiza las clases de producción (sin las de prueba). Las corre el paso *Reglas de arquitectura* del job `Build, pruebas, cobertura y arquitectura`, antes de las pruebas unitarias. Si una regla falla, el job falla y el ruleset impide fusionar: se cambia el diseño del código, nunca la regla (`AGENTS.md`).

### Las cuatro reglas

| # | Regla (`@ArchTest`) | Qué verifica | Por qué |
|---|---|---|---|
| 1 | `dominioNoDependeDeCapasExternas` | Ninguna clase de `..dominio..` depende de `..aplicacion..`, `..adaptadores..` ni `..configuracion..`. | El dominio es el centro del hexágono y no debe cambiar cuando cambian las capas externas. |
| 2 | `dominioNoDependeDeFrameworks` | Ninguna clase de `..dominio..` depende de `org.springframework..`, `jakarta.persistence..`, `org.hibernate..`, `jakarta.validation..`, `tools.jackson..` ni `com.fasterxml.jackson..`. | Las reglas de negocio deben poder probarse y reutilizarse sin Spring ni JPA. |
| 3 | `aplicacionSoloDependeDelDominioYDeSusPuertos` | Las clases de `..aplicacion..` solo dependen de `..dominio..`, `..aplicacion..` y `java..`. | Los casos de uso hablan con el exterior solo a través de los puertos (`RepositorioReservas`, `GestionarReservas`). |
| 4 | `adaptadoresAisladosEntreSi` | `onionArchitecture()`: los adaptadores `web` y `persistencia` dependen hacia adentro y no se conocen entre sí. `configuracion` queda exenta porque es la raíz de composición. | Cambiar la base de datos o la forma de entrada no debe tocar el otro adaptador ni el núcleo. |

### Ejecución en verde

En el Pull Request [#4](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/4) (fusionado), [job Build, pruebas, cobertura y arquitectura](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40905560694/job/123559226092). El mismo resultado se obtuvo en local:

```sh
mvn -B test -Dtest=ArquitecturaTest -Dsurefire.failIfNoSpecifiedTests=false
```

```text
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0 -- in edu.unisabana.dyas.reservas.ArquitecturaTest
[INFO] BUILD SUCCESS
```

### Ejecución en rojo (ejercicio 3)

En el Pull Request [#7](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/7) se reemplazó, dentro de `dominio/Reserva.java`, la validación de quién registró la reserva por una utilidad de Spring:

```java
import org.springframework.util.StringUtils;
...
if (!StringUtils.hasText(registradaPor)) {
```

El cambio compila y no rompe ninguna regla de negocio, pero el [job Build, pruebas, cobertura y arquitectura](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40913878610/job/123588806452) falló en el paso de reglas de arquitectura:

```text
[ERROR] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0 <<< FAILURE! -- in edu.unisabana.dyas.reservas.ArquitecturaTest
Architecture Violation [Priority: MEDIUM] - Rule 'no classes that reside in a package '..dominio..' should depend on classes
that reside in any package ['org.springframework..', 'jakarta.persistence..', 'org.hibernate..', 'jakarta.validation..',
'tools.jackson..', 'com.fasterxml.jackson..'], because las reglas de negocio deben poder probarse y reutilizarse sin Spring ni JPA'
was violated (1 times):
Method <edu.unisabana.dyas.reservas.dominio.Reserva.nueva(...)> calls method
<org.springframework.util.StringUtils.hasText(java.lang.String)> in (Reserva.java:62)
[ERROR]   ArquitecturaTest.dominioNoDependeDeFrameworks
```

Se violó la regla 2. El job `Imagen Docker y escaneo (Trivy)` no llegó a ejecutarse porque depende del build, y el Pull Request quedó bloqueado por el ruleset.

### Recuperación

El Pull Request #7 se cerró sin fusionar y su rama se borró, así que `main` nunca tuvo la violación. La corrección es la que ya tenía el código: validar con Java estándar (`registradaPor == null || registradaPor.isBlank()`), que no depende de ningún framework. Las siguientes ejecuciones sobre `main` y sobre los Pull Requests posteriores muestran las cuatro reglas en verde.

### Límite de estas reglas

ArchUnit solo detecta lo que alguien escribió como regla. Si el dominio usara `java.net.http.HttpClient` para consultar un servicio externo, ninguna de las cuatro reglas fallaría, aunque el dominio quedaría acoplado a la red (ejercicio 7 del README). Por eso las reglas se complementan con la revisión humana del Pull Request.

## SLO

*Sección a cargo de Antonio Benítez.*

ArchUnit verifica la estructura del código antes de fusionar; el SLO verifica el comportamiento del sistema ya desplegado. Una versión puede respetar todas las reglas de dependencias y aun así ser demasiado lenta para usarse. Por eso el SLO se comprueba en cada despliegue, contra el entorno real, y si no se cumple la versión se revierte.

### Cómo está escrito

El SLO es código versionado en `perf/slo.js`, un script de k6. Los umbrales (*thresholds*) son el SLO:

```js
thresholds: {
  http_req_duration: ['p(95)<500'], // el 95 % de las peticiones responde en menos de 500 ms
  http_req_failed: ['rate<0.01'],   // menos del 1 % de las peticiones falla
  checks: ['rate>0.99'],
},
```

| Elemento | Valor | Por qué |
|---|---|---|
| Latencia | p95 < 500 ms | Se mide el percentil 95 y no el promedio: un promedio bajo puede esconder que una de cada veinte peticiones tarda varios segundos. 500 ms es el límite para que una consulta de reservas se sienta inmediata. |
| Errores | < 1 % de peticiones fallidas | Un servicio rápido que falla no cumple. Un `409` (sala ocupada) se declara como respuesta esperada (`http.expectedStatuses`): es una regla de negocio, no una falla. |
| *Checks* | > 99 % | Comprueba el contenido de las respuestas (200 al consultar, 201 o 409 al crear, 200 al cancelar), no solo que el servidor contestó. |
| Carga | 20 iteraciones por segundo durante 30 s (`constant-arrival-rate`, hasta 50 usuarios virtuales) | Llegan peticiones a ritmo constante aunque el servicio se ponga lento, así que la lentitud se nota en la latencia en vez de esconderse. La prueba es corta para no alargar el pipeline; una más larga se lanza a mano con `SLO_DURACION` y `SLO_TASA`. |
| Mezcla | 4 de cada 5 iteraciones solo consultan; 1 de cada 5 además crea y cancela una reserva | Imita el uso real: se consulta más de lo que se reserva. Lo que se crea se cancela para no dejar salas ocupadas con datos de prueba. |

La consulta usa el usuario CONSULTA y la creación el usuario GESTOR; las credenciales llegan por variables de entorno desde el environment `produccion` y no aparecen en el script.

### Dónde corre

En el job **Desplegar y verificar** de `cd.yml`, después de la prueba de humo: `scripts/slo.sh` ejecuta k6 como contenedor de Docker Compose (`grafana/k6:2.3.0`) en la misma red que la aplicación, y guarda el resumen en `reportes/slo.txt`. Si algún umbral no se cumple, k6 termina con código 99, el paso falla, se ejecuta la **reversión automática** a la imagen anterior y el pipeline queda en rojo. El resumen se publica como artefacto `reporte-slo` aunque el paso falle.

### Ejecución en verde

[CD tras fusionar el PR #9](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41505872020), [job Desplegar y verificar del intento 2](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41505872020/job/125506718937), en el runner `dyas-mateo-vm`. Artefacto `reporte-slo`:

```text
  █ THRESHOLDS

    checks
    ✓ 'rate>0.99' rate=100.00%

    http_req_duration
    ✓ 'p(95)<500' p(95)=13.97ms

    http_req_failed
    ✓ 'rate<0.01' rate=0.00%

    http_req_duration..............: avg=8.08ms  min=2.35ms med=6.98ms max=126.07ms p(90)=12.2ms  p(95)=13.97ms
    http_req_failed................: 0.00%  0 out of 837
    iterations.....................: 601    20.10985/s

slo  ✓ [ 100% ] 00/10 VUs  30s  20.00 iters/s
```

| Umbral | Resultado | ¿Cumple? |
|---|---|---|
| p95 < 500 ms | 13,97 ms | Sí |
| Errores < 1 % | 0,00 % (0 de 837 peticiones) | Sí |
| *Checks* > 99 % | 100 % (837 de 837) | Sí |

Cómo se lee:

- **601 iteraciones en 30 s** (20,1 por segundo): la carga fue la que se pidió. Hicieron 837 peticiones: 601 consultas y 118 iteraciones que además crearon y cancelaron una reserva (601 + 2 × 118 = 837), cerca del 20 % que define el script. Ninguna creación chocó con otra reserva: no hubo 409.
- **El p95 quedó más de 35 veces por debajo del umbral.** La mediana fue de 6,98 ms y la petición más lenta, de 126 ms. Bastó un solo usuario virtual a la vez (`vus max=1`): cada iteración terminó antes de que llegara la siguiente.
- Que el margen sea tan grande no significa que el umbral sobre: protege contra regresiones como la del ejercicio 5, donde una sola consulta lenta lo rompe. El valor bajo se explica por lo que se mide: la consulta de un solo día usa índice y el BCrypt de costo 4 hace barata la autenticación de cada petición (H-02 en `docs/seguridad.md`).

**Sobre el intento 1 de esa ejecución.** El [primer intento](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41505872020/job/125487536291) falló en *Verificar la firma de la imagen*, antes de desplegar: el paquete de GHCR era privado y cosign no podía leerlo. La firma no estaba mal. Los pasos de despliegue, prueba de humo y SLO quedaron omitidos, así que no hubo nada que revertir. Se hizo público el paquete y el intento 2 pasó completo. No cuenta como ejecución en rojo del SLO: la prueba de carga no llegó a correr.

### Ejecución en rojo (ejercicio 5)

El [Pull Request #11](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/11) agregó a propósito una demora de 600 ms en `listar` de `ReservaController`, la consulta de reservas por fecha:

```java
public List<ReservaRespuesta> listar(
        @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fecha) throws InterruptedException {
    Thread.sleep(600); // simula una consulta lenta
```

Este problema no lo ve la CI: el Pull Request pasó los cinco checks, porque ninguna prueba mide el tiempo de respuesta y el código respeta la arquitectura. Se aprobó y se fusionó para demostrar el control que viene después.

En la [ejecución de CD 41537563727](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41537563727), el [job Desplegar y verificar](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41537563727/job/125595837845) verificó la firma, desplegó `1.1.0+sha.a6cc753` y la prueba de humo pasó: el servicio respondía bien, solo que lento. Entonces falló la prueba de carga. Artefacto `reporte-slo`:

```text
  █ THRESHOLDS

    checks
    ✓ 'rate>0.99' rate=100.00%

    http_req_duration
    ✗ 'p(95)<500' p(95)=615.42ms

    http_req_failed
    ✓ 'rate<0.01' rate=0.00%

    http_req_duration..............: avg=422.63ms min=3.72ms med=607.62ms max=704.19ms p(90)=613.2ms p(95)=615.42ms
    dropped_iterations.............: 4      0.131665/s
    vus............................: 12     min=9        max=13

level=error msg="thresholds on metrics 'http_req_duration' have been crossed"
##[error]Process completed with exit code 99.
```

| Umbral | Despliegue sano (1.0.0) | Ejercicio 5 | ¿Cumple? |
|---|---|---|---|
| p95 < 500 ms | 13,97 ms | **615,42 ms** | No |
| Errores < 1 % | 0,00 % | 0,00 % (0 de 863) | Sí |
| *Checks* > 99 % | 100 % | 100 % (863 de 863) | Sí |

Cómo se lee:

- **Solo falló la latencia.** Todas las respuestas fueron correctas; una prueba que solo mirara errores habría dado por buena esta versión. Por eso el SLO tiene un umbral de latencia y no solo de errores.
- **El p95 delata la demora; el promedio la disimula.** El promedio fue de 422 ms, por debajo de 500 ms, porque las creaciones y cancelaciones (sin demora) bajan la cuenta. La mediana (607 ms) y el p95 (615 ms) muestran que la mayoría de las peticiones, las consultas, tardaban más de 600 ms.
- **La lentitud se acumula.** Con un ritmo constante de llegada, k6 necesitó hasta 13 usuarios virtuales simultáneos (en el despliegue sano bastó uno) y 4 iteraciones no alcanzaron a lanzarse (`dropped_iterations`). Con más tráfico, la cola habría crecido.

El paso **Reversión automática** se ejecutó y volvió a la versión anterior, por digest, con su prueba de humo:

```text
==> Reversión a ghcr.io/dyas-devsecops-ams/dyas-devsecops:sha-2c2761a@sha256:fce04681e9312e201ae65914ed0d2771df6bbfe86b8f27ce7c9d1dffad710599
==> ghcr.io/dyas-devsecops-ams/dyas-devsecops:sha-2c2761a@sha256:fce0... desplegada y saludable
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión desplegada: {"app":{"version":"1.1.0+sha.2c2761a"}}
  ok  sin credenciales responde 401
  ok  reserva creada (b4dcf00a-e817-454f-aa34-e8fb37acb6d3)
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
```

`sha-2c2761a` es la versión 1.1.0 del tag `v1.1.0`. La ejecución quedó en rojo aunque la reversión funcionó: la versión nueva no pasó la verificación y el equipo tenía que enterarse. Durante el despliegue y la prueba de carga (menos de un minuto) los usuarios sí recibieron la versión lenta: la reversión automática acorta el problema, no lo evita.

### Recuperación

La reversión cambió lo que estaba desplegado, pero `main` seguía con la demora: el siguiente cambio que se fusionara volvería a desplegarla. Por eso el commit se revirtió con `git revert` en el [Pull Request #12](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/12).

Al fusionarlo, CD volvió a construir, publicar y desplegar, y el SLO pasó otra vez ([ejecución 41557323497](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41557323497), artefacto `reporte-slo`):

```text
  █ THRESHOLDS

    checks
    ✓ 'rate>0.99' rate=100.00%

    http_req_duration
    ✓ 'p(95)<500' p(95)=16.13ms

    http_req_failed
    ✓ 'rate<0.01' rate=0.00%

    http_req_duration..............: avg=9.86ms  min=3.07ms med=9.11ms max=54.84ms  p(90)=14.26ms p(95)=16.13ms
    iterations.....................: 601    20.097793/s
```

| Ejecución | p95 | Errores | Checks | Resultado |
|---|---|---|---|---|
| Primer despliegue (#9) | 13.97 ms | 0 % | 100 % | En verde |
| Ejercicio 5 (#11) | 615.42 ms | 0 % | 100 % | En rojo, revertida |
| Recuperación (#12) | 16.13 ms | 0 % | 100 % | En verde |

El p95 vuelve al mismo orden que antes del ejercicio (13.97 ms frente a 16.13 ms), y las 601 iteraciones se completaron sin que k6 tuviera que acumular usuarios virtuales ocupados, como pasó con la demora. La reversión manual que hizo Mateo después de esta ejecución está documentada en [Reversión](Reversion).

### Límite de esta verificación

La prueba corre contra el entorno de producción, porque es el único que tenemos (ADR-002): deja reservas canceladas en la base de datos y, mientras dura, le suma carga al servicio real. Con dos entornos se correría contra el de pruebas. Además, 30 s a 20 iteraciones por segundo detecta una regresión evidente, como la demora del ejercicio 5, pero no una fuga de memoria o una degradación que aparece después de horas; para eso está la prueba larga manual.
