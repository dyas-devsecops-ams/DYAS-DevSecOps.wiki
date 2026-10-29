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

Pendiente: Antonio.
