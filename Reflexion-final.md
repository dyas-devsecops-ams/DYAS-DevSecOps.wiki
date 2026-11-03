# Reflexión final

*Página a cargo de Antonio Benítez. Las respuestas 1 a 3 son de Santiago Escobar (versión completa en [Reflexión de Santiago](Reflexion-Santiago)); las respuestas 4 a 6, de Antonio, con evidencia de las páginas de Mateo Ramírez.*

Cada respuesta parte de lo que pasó en el taller y termina en nuestro proyecto del curso, **Pet Finder**: Spring Boot con arquitectura hexagonal, base de datos H2, una PWA, desplegado en Render, y un asistente con Claude que convierte en reporte de mascota lo que la persona cuenta por voz o por texto. Su secreto más importante es `ANTHROPIC_API_KEY`.

## 1. ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

Los tres buscan vulnerabilidades, pero en capas distintas del mismo artefacto, y eso cambia quién puede corregirlas:

| | SAST | SCA | Escaneo de imagen |
|---|---|---|---|
| Qué mira | El código que escribimos, sin ejecutarlo. | Las librerías de terceros que declaramos. | Todo lo que quedó dentro de la imagen: paquetes del sistema operativo, el JRE y el `.jar`. |
| Cómo se corrige | Cambiando nuestro código, o registrando una excepción justificada. | Subiendo la versión en el `pom.xml`. | Actualizando la imagen base o la librería. |
| En el taller | Ejercicio 4: CSRF desactivado en `SeguridadConfig` (8.8). | Ejercicio 1: `commons-text` 1.9, CVE-2022-42889. | Ejercicio 1: la misma librería, dentro de `app.jar`. |

El ejercicio 1 mostró que SCA e imagen se cruzan, porque la dependencia del `pom.xml` termina empaquetada en la imagen. Pero el escaneo de la imagen ve además lo que no está en el `pom.xml`, como los paquetes de Ubuntu de la imagen base.

**En Pet Finder:**
- **SAST.** `spring.h2.console.enabled=true` dejaría la consola de la base de datos expuesta en Render. Además, si el texto libre que se envía al asistente se escribe en un log o se usa para armar una consulta sin parámetros, CodeQL lo marcaría como inyección.
- **SCA.** `com.anthropic:anthropic-java`, fijada a mano, o H2, que ha tenido vulnerabilidades críticas en su consola: ninguna de las dos la gestiona el BOM de Spring Boot.
- **Imagen.** Un CVE de `openssl` o `glibc` en `eclipse-temurin:17` aparecería aunque nuestro código y nuestras dependencias estuvieran limpios.

## 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque en Git borrar no es borrar. El commit que quita la línea es un cambio nuevo, y el commit anterior, con el secreto, sigue disponible para cualquiera que clone el repositorio. En un repositorio público, el secreto quedó publicado desde el push.

El ejercicio 2 lo demostró. Después de borrar la llave en un segundo commit, el contenido de la rama era idéntico a `main` y Gitleaks siguió fallando, porque encontró la llave en el commit `20560ed`. Además, mientras esa rama existió, el job de secretos falló también en los PRs de los ejercicios 3 y 4: el checkout con `fetch-depth: 0` descarga todas las ramas. Ante un secreto real, la respuesta es **rotarlo**, no solo borrarlo.

**En Pet Finder:** `ANTHROPIC_API_KEY` está en `.env`, que está en `.gitignore`, pero basta un `git add -f` para subirla. Si eso pasa una vez, la llave queda en el historial del repositorio público, cualquiera puede gastar nuestro saldo de la API, y solo un escaneo de todo el historial lo detecta después del "arreglo". El caso contrario también existe: la clave de CARTO para el mapa es pública por diseño, porque viaja en cada petición del navegador. Si Gitleaks la marcara, se registraría como falso positivo en `.gitleaksignore`, con su justificación en `docs/seguridad.md`, sin desactivar el control.

## 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían?

SCA detiene el pipeline con HIGH o CRITICAL con corrección; la imagen, solo con CRITICAL con corrección. La razón es quién controla la corrección:
- En las dependencias, el equipo elige la versión del `pom.xml`, como se hizo con Tomcat y Jackson (H-03 y H-04).
- En la imagen, la mayoría de los paquetes vienen de la imagen base. La corrección llega cuando se publica una nueva versión de la imagen base, no cuando el equipo quiere.

Un umbral HIGH podría bloquear el pipeline durante días por algo que el equipo no puede arreglar, y la tentación sería llenar `.trivyignore` de excepciones. Lo que queda por debajo del umbral no se ignora: está en el reporte `reporte-imagen` y registrado como riesgo aceptado (H-05).

**En Pet Finder sí lo endureceríamos, a HIGH con corrección**, por tres razones:
1. Pet Finder ya está en Internet y recibe texto libre de cualquier persona.
2. La imagen solo necesita el JRE: una base JRE o *distroless* trae muchos menos paquetes.
3. Dependabot ya propone cada semana las actualizaciones de la imagen base.

La condición es que cada excepción tenga su justificación y una fecha de revisión en `docs/seguridad.md`.

## 4. ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigaron?

**El riesgo.** El runner ejecuta en nuestra máquina lo que diga el workflow, con acceso a lo que esa máquina ve: Docker, la red local del equipo y los secretos del environment `produccion` mientras corre un job. En un repositorio público, cualquiera puede abrir un Pull Request. Si ese PR pudiera cambiar un workflow para que use `runs-on: self-hosted`, ejecutaría comandos en la máquina de un integrante: podría leer archivos, robar credenciales, instalar algo persistente o usar el equipo para atacar la red. Es la amenaza A7 de `docs/seguridad.md`.

**Cómo lo mitigamos** (detalle en [Despliegue](Despliegue)):

| Mitigación | Cómo está configurada | Qué evita |
|---|---|---|
| El runner nunca atiende Pull Requests | `ci.yml` corre en runners de GitHub; `cd.yml` no se dispara con `pull_request`, y solo `desplegar` y `revertir` usan `[self-hosted, linux, dyas]`. | Que un PR ejecute código en la máquina. |
| Aprobación para colaboradores externos | Política de Actions en `all_external_contributors`. | Que un fork ejecute workflows sin que alguien del equipo lo revise. |
| Environment `produccion` restringido | Solo acepta `main` y tags `v*`. | Que una rama cualquiera reciba los secretos de producción. |
| `main` protegida | Ruleset `proteger-main`: PR, una aprobación y los cinco checks. | Que un cambio a `cd.yml` llegue a `main` sin revisión humana. |
| Aislamiento de la máquina | El runner `dyas-mateo-vm` corre en una máquina virtual con el usuario `runner`, sin sudo. | Que comprometer el runner sea comprometer el computador de Mateo. |

Hay un límite que dejamos escrito: el usuario `runner` pertenece al grupo `docker`, y eso en la práctica equivale a ser administrador de la máquina virtual. La frontera real es la máquina virtual, no el usuario. Por eso es importante que esa máquina no tenga nada más que el runner y el sistema desplegado.

**En Pet Finder** no usaríamos un runner propio: el despliegue seguiría en Render, que construye y ejecuta en su propia infraestructura. Así no hay que exponer ni mantener prendido un computador del equipo, y un PR malicioso no tiene una máquina nuestra donde ejecutar comandos, ni un `.env` con `ANTHROPIC_API_KEY` que leer. El riesgo no desaparece del todo: se traslada a lo que dispara el despliegue en Render (el *deploy hook* o la llave de su API, guardados en GitHub Secrets). Si algún día usáramos un runner propio, aplicaríamos las mismas reglas del taller: nunca en Pull Requests, solo `main` y tags, aprobación para colaboradores externos, y un usuario sin privilegios en una máquina dedicada.

## 5. ¿Qué tendrían que cambiar para pasar de despliegue continuo a entrega continua?

Hoy cada cambio que se fusiona a `main` y pasa CI se despliega solo. Para pasar a entrega continua, el cambio tiene que quedar listo, publicado, firmado y con su SBOM, pero el despliegue debe esperar a que una persona lo autorice. En el taller se hace sin tocar el código:

1. En *Settings → Environments → produccion*, activar **Required reviewers** con al menos un integrante y marcar *Prevent self-review*, para que quien fusiona no apruebe su propio despliegue.
2. Nada más cambia en `cd.yml`: `ci` y `publicar` siguen corriendo solos, y el job `desplegar` queda en espera hasta la aprobación, porque usa el environment `produccion`. La imagen que se aprueba es la misma que se publicó y firmó, y se despliega por digest.
3. Opcionalmente, *Wait timer*, para dar unos minutos antes de desplegar.

El costo se ve en las [métricas DORA](Metricas-DORA): el tiempo de espera de los cambios (hoy 10 min de mediana) pasaría a incluir el tiempo que alguien tarda en aprobar. La reversión automática por SLO sigue funcionando igual después de la aprobación.

**En Pet Finder** no lo haríamos para todo, sino según el riesgo del cambio:
- **Automático:** interfaz, mapa y textos. Un error ahí es visible y se revierte rápido.
- **Con aprobación manual:**
  - **Cambios en el asistente de Claude** (el prompt, el modelo o cómo se arma la tarjeta del reporte). Una respuesta mal formada puede llenar mal un reporte de mascota perdida, y las pruebas automáticas no lo detectan del todo, porque la salida del modelo no es determinista. Alguien tiene que probar unos cuantos casos reales antes de publicar.
  - **Cambios en la base de datos** (el esquema de H2 o las migraciones). Un error puede perder reportes, y revertir la imagen no recupera datos: la reversión que probamos en el taller solo cambia el código desplegado.

En GitHub Actions esto se hace con dos environments, uno sin revisores y otro con *Required reviewers*. Un paso previo compara los archivos cambiados (`git diff` contra el commit anterior) y decide a cuál va el despliegue, porque el nombre del environment de un job puede salir de una expresión.

## 6. ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

**El ataque:** desplegar una imagen que no construyó nuestro pipeline. Por ejemplo, alguien con una credencial del registro filtrada sube una imagen propia o mueve una etiqueta para que apunte a ella (amenaza A3).

El escaneo no lo detecta, porque responde a otra pregunta: **qué hay dentro** de la imagen. Busca CVE conocidos en paquetes y librerías. Una imagen maliciosa hecha con dependencias actualizadas pasa limpia: el código que roba variables de entorno no es un CVE. Además, el escaneo corre sobre la imagen que construyó el pipeline, no sobre una que alguien subió después.

La firma responde a **quién la construyó**. `desplegar` y `revertir` solo aceptan un digest firmado por `cd.yml` de este repositorio, desde `main` o desde un tag `vX.Y.Z`, y despliegan por digest, no por etiqueta.

El [ejercicio 6](Cadena-de-suministro) lo demostró con credenciales válidas:
- Mateo subió a mano la imagen `sha-manual`, con prácticamente el mismo contenido que una versión buena pero otro digest.
- El escaneo no la habría detenido, porque no tenía nada que reportar.
- La verificación sí: `Error: no signatures found`, `FIRMA NO VÁLIDA`, el despliegue se omitió y el sistema siguió con `1.1.0+sha.e35a2c0` ([ejecución 41563211984](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41563211984)).

Tener acceso al registro no basta para desplegar.

**En Pet Finder** el escenario concreto es este. Alguien con acceso al registro o a la cuenta de Render reemplaza la imagen por otra con la misma etiqueta. Trivy podría aprobarla porque no tiene vulnerabilidades conocidas, pero esa imagen lee las variables de entorno y envía `ANTHROPIC_API_KEY` afuera. El resultado sería:
- la llave comprometida y gasto en nuestra cuenta de Anthropic;
- la posibilidad de guardar o filtrar los datos de contacto de quienes reportan mascotas.

Para evitarlo tendríamos que cambiar cómo desplegamos. Hoy Render construye la imagen desde el repositorio, y Render no verifica firmas de cosign. La imagen la construiría y firmaría GitHub Actions; un job verificaría la firma con la identidad de nuestro workflow, y solo entonces le pediría a Render desplegar esa imagen por digest. En resumen: **el escaneo revisa qué hay dentro de la imagen; la firma revisa quién la construyó.** Se necesitan las dos.

## Lo que nos llevamos al proyecto

- **Los controles se demuestran en rojo, no en verde.** Cada control del taller tiene un PR o una ejecución que falló a propósito. Un pipeline siempre en verde no prueba que detenga algo.
- **Las excepciones se escriben, no se esconden.** Bajar un umbral o desactivar una regla habría hecho pasar cada ejercicio; registrar la excepción con su justificación deja la decisión a la vista del equipo.
- **El despliegue también se verifica.** Prueba de humo, SLO, reversión y firma convierten "se desplegó" en "funciona, es lo que construimos y, si no, vuelve atrás solo".
