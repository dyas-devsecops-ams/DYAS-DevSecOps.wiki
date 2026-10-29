# Reflexión de Santiago

Respuestas a las preguntas 1, 2 y 3 de la reflexión final, a partir de los ejercicios 1 a 4 y aplicadas a nuestro proyecto del curso, Pet Finder (Spring Boot con arquitectura hexagonal, H2, PWA y un asistente con Claude que convierte en reporte lo que la persona cuenta por voz o por texto). Antonio consolida las respuestas del grupo en [Reflexión final](Reflexion-final).

## 1. ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

Los tres buscan vulnerabilidades, pero en capas distintas del mismo artefacto, y eso cambia quién puede corregirlas.

| | SAST | SCA | Escaneo de imagen |
|---|---|---|---|
| Qué mira | El código que escribimos nosotros, sin ejecutarlo. | Las librerías de terceros que declaramos y sus versiones. | Todo lo que quedó dentro de la imagen: paquetes del sistema operativo, el JRE y el `.jar`. |
| Pregunta que responde | ¿Escribimos algo inseguro? | ¿Usamos una versión con un CVE conocido? | ¿Lo que vamos a ejecutar en producción tiene un CVE conocido? |
| Cómo se corrige | Cambiando nuestro código o registrando la excepción justificada. | Subiendo la versión en el `pom.xml`. | Cambiando o actualizando la imagen base, o subiendo la librería. |
| En el taller | Ejercicio 4: CSRF desactivado en `SeguridadConfig` (8.8). | Ejercicio 1: `commons-text` 1.9, CVE-2022-42889. | Ejercicio 1 también: la misma librería dentro de `app.jar`. |

El ejercicio 1 mostró que SCA e imagen se cruzan: la misma dependencia hizo fallar los dos jobs, porque la librería del `pom.xml` termina empaquetada en la imagen. La diferencia es que el escaneo de la imagen además ve lo que no está en el `pom.xml`, como los paquetes de Ubuntu de la imagen base.

**En Pet Finder:**

- **SAST.** Pet Finder tiene `spring.h2.console.enabled=true` en su `application.properties`, y si no se desactiva para el despliegue en Render, la consola web de la base de datos queda expuesta en Internet. Además, el texto libre que escribe o dicta la persona se envía al asistente y se usa para armar el reporte; si en algún punto ese texto se escribe en un log o se usa para construir una consulta sin parámetros, CodeQL lo marcaría como inyección (de logs o de SQL). Son hallazgos de nuestro propio código y configuración.
- **SCA.** Las dependencias que no gestiona Spring Boot con su BOM, como `com.anthropic:anthropic-java` (fijada a mano en 2.65.0) o la base de datos H2, que ha tenido vulnerabilidades críticas en su consola web, son las primeras candidatas: nadie las actualiza si no lo hace el equipo o Dependabot.
- **Imagen.** El `Dockerfile` de Pet Finder parte de `eclipse-temurin:17`, que trae una distribución de Ubuntu. Un CVE en `openssl` o en `glibc` de esa imagen aparecería en el escaneo aunque nuestro código y nuestras dependencias estuvieran perfectos.

## 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque en Git borrar no es borrar. Un commit que borra una línea agrega un cambio nuevo, pero el commit anterior, con el secreto, sigue en el repositorio, y cualquiera que lo clone lo puede leer con `git log -p` o `git show`. En un repositorio público, como el nuestro, eso significa que el secreto quedó publicado desde el momento del push, aunque el archivo actual esté limpio.

El ejercicio 2 lo demostró: después de borrar la llave en un segundo commit, el contenido de la rama era idéntico a `main` y Gitleaks siguió fallando, porque encontró la llave en el commit `20560ed`. Además encontramos algo que no esperábamos: mientras esa rama existía en GitHub, el job de secretos falló también en los Pull Requests de los ejercicios 3 y 4, porque el checkout con `fetch-depth: 0` descarga todas las ramas. Un secreto en una rama cualquiera bloquea a todo el equipo hasta que se elimina, y aun así GitHub conserva los commits del Pull Request.

Por eso la respuesta correcta ante un secreto real no es borrar la línea, sino **rotarlo**: invalidarlo en el proveedor, generar uno nuevo y guardarlo donde corresponde (GitHub Secrets o el `.env` local).

**En Pet Finder:** el secreto que más importa es `ANTHROPIC_API_KEY`. Está en `.env` y `.env` está en el `.gitignore`, pero basta un `git add -f` o una copia a otro archivo para subirla. Si eso pasa una vez, la clave queda en el historial del repositorio público y cualquiera podría consumir nuestro saldo de la API. Un Gitleaks que revisa solo los archivos actuales no lo vería después de "arreglarlo"; uno que revisa todo el historial sí. El caso contrario también existe en Pet Finder: la clave de CARTO para las teselas del mapa es pública por diseño, porque viaja en cada petición del navegador. Si Gitleaks la detectara, sería un falso positivo, y lo correcto sería registrarlo en `.gitleaksignore` con su justificación en `docs/seguridad.md`, no desactivar el control.

## 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían?

El umbral de SCA detiene el pipeline con HIGH o CRITICAL con corrección; el de la imagen, solo con CRITICAL con corrección. La razón es quién controla la corrección:

- En las dependencias, el equipo decide la versión en el `pom.xml`. Si existe una versión corregida, subirla es responsabilidad nuestra, como se hizo con Tomcat y Jackson (H-03 y H-04).
- En la imagen, la mayoría de los paquetes vienen de la imagen base (Ubuntu, a través de `eclipse-temurin`). Aunque una corrección exista en los repositorios de Ubuntu, llega a nosotros cuando se publica una nueva versión de la imagen base. Con un umbral HIGH, el pipeline podría quedar bloqueado días por algo que el equipo no puede arreglar en su código, y la tentación sería agregar excepciones a `.trivyignore` sin pensar, que es peor que un umbral honesto. Lo que queda por debajo del umbral no se ignora: está en el reporte `reporte-imagen` y registrado como riesgo aceptado (H-05).

**¿Lo endureceríamos en Pet Finder?** Sí, a HIGH con corrección, por tres razones:

1. Pet Finder ya está en Internet (Render) y recibe texto libre de cualquier persona; un servicio expuesto justifica un umbral más estricto que este servicio de reservas, que corre en la red del equipo.
2. La imagen final solo necesita el JRE: se puede usar una base más pequeña (la variante JRE, o una imagen *distroless*), con muchos menos paquetes, y así un umbral HIGH rara vez bloquea por cosas ajenas.
3. Dependabot ya propone las nuevas versiones de la imagen base cada semana (`.github/dependabot.yml`), así que el tiempo hasta tener la corrección es corto.

Lo haríamos con una condición: cada excepción en `.trivyignore` tendría una fila en `docs/seguridad.md` con su justificación y una fecha de revisión, para que endurecer el umbral no termine en una lista de excepciones que nadie vuelve a mirar.
