# Cadena de suministro

El pipeline solo despliega imágenes que él mismo construyó, escaneó y firmó. Esto responde a la amenaza A3 de `docs/seguridad.md`: alguien con acceso al registro podría subir una imagen propia con una etiqueta que parece legítima, y el escaneo no lo detectaría, porque esa imagen nunca pasó por el pipeline.

Responsable de esta parte: Mateo Ramírez.

## Cómo funciona la firma

1. El job `publicar` firma el digest de la imagen con cosign, sin llaves: pide a Sigstore un certificado de corta duración usando el token OIDC del job. El certificado dice qué workflow, de qué repositorio y desde qué referencia firmó.
2. La firma queda en Rekor, un registro de transparencia público. Por eso la firma solo se hace en repositorios públicos.
3. `scripts/verificar-firma.sh` exige esta identidad antes de desplegar:

```text
^https://github\.com/dyas-devsecops-ams/DYAS-DevSecOps/\.github/workflows/cd\.yml@refs/(heads/main|tags/v[0-9]+\.[0-9]+\.[0-9]+)$
```

4. El script devuelve la referencia fijada por digest, y esa es la que se despliega. Así se despliega exactamente la imagen cuya firma se verificó.

## Verificación de la firma

Se ejecutó `scripts/verificar-firma.sh` desde la máquina virtual del runner sobre la imagen `sha-f3836c3`, primero con el repositorio correcto y luego con otro.

Con `GITHUB_REPOSITORY=dyas-devsecops-ams/DYAS-DevSecOps`, la verificación termina con código 0:

```text
==> Firma válida: ghcr.io/dyas-devsecops-ams/dyas-devsecops@sha256:774db1a216e30b20380a8e8b4c0faf197f9ca1b2f09bca14bbd98611c8874e52
```

Con `GITHUB_REPOSITORY=CesarAVegaF312/DYAS-DevSecOps`, la verificación termina con código 1:

```text
no matching CertificateIdentity found
FIRMA NO VÁLIDA: ghcr.io/dyas-devsecops-ams/dyas-devsecops:sha-f3836c3 no fue firmada por el workflow cd.yml de CesarAVegaF312/DYAS-DevSecOps. No se despliega.
```

La imagen es la misma en los dos casos. Lo que cambia es la identidad exigida, y eso muestra que no basta con que exista una firma: tiene que ser del workflow de este repositorio.

## SBOM

`publicar` genera el SBOM de la imagen en formato CycloneDX, lo adjunta como atestación firmada y lo publica como artefacto `sbom-imagen`. Sirve para revisar después si una vulnerabilidad nueva afecta a una versión ya desplegada.

- Artefacto de la imagen `sha-f3836c3`: CycloneDX 1.7, 222 componentes.
- `cosign verify-attestation --type cyclonedx` con la identidad de este repositorio terminó con código 0.

## Un fallo real: el primer despliegue

El intento 1 de la [ejecución 41505872020](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41505872020) falló en el paso *Verificar la firma de la imagen*, y los pasos de desplegar, humo y SLO se omitieron. No se levantó ningún contenedor.

```text
Error: GET https://ghcr.io/token?scope=repository%3Adyas-devsecops-ams%2Fdyas-devsecops%3Apull&service=ghcr.io: UNAUTHORIZED: authentication required
FIRMA NO VÁLIDA: ghcr.io/dyas-devsecops-ams/dyas-devsecops:sha-f3836c3 no fue firmada por el workflow cd.yml de dyas-devsecops-ams/DYAS-DevSecOps. No se despliega.
```

**El mensaje engaña.** La firma no era inválida: nunca se llegó a comprobar, porque cosign no pudo leer el paquete, que estaba privado. El script muestra el mismo mensaje para cualquier fallo de `cosign verify`, incluidos los de acceso.

**Causa.** El script monta `~/.docker` dentro del contenedor de cosign. `docker login` deja `config.json` con permisos 600 y la carpeta con 700, y en esas condiciones cosign no envió credenciales. Se comprobó con credenciales falsas:

| Permisos | ¿Cosign envía credenciales? | Respuesta de GHCR |
|---|---|---|
| Archivo 600, carpeta 700 (como en el runner) | No | `UNAUTHORIZED` |
| Archivo 644, carpeta 755 | Sí | `DENIED`, por ser falsas |

**Solución.** Hacer público el paquete, como prevé el taller. Fue necesario habilitar los paquetes públicos en la organización, y lo hizo Santiago. No se tocaron permisos de archivos ni el script: abrir `config.json` habría expuesto el token a otros usuarios de la máquina. La decisión no se puede deshacer en GitHub, pero el repositorio ya es público y la imagen no contiene claves, que llegan por variables de entorno.

Con el paquete público, el intento 2 pasó todos los pasos.

## Ejercicio 6: una imagen que no pasó por el pipeline

Este ejercicio reproduce la amenaza A3. Se subió a mano al paquete una imagen con la etiqueta `sha-manual`, construida a partir de `sha-e35a2c0` con una etiqueta `LABEL` adicional. Su contenido es prácticamente el mismo, pero su digest es otro (`sha256:0efadce6...`), y ese digest nunca se firmó. Las credenciales para subirla eran válidas: tener acceso al registro no basta para desplegar.

La [ejecución 41563211984](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41563211984) quedó en rojo, como se esperaba, en el job [Reversión manual](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41563211984/job/125678938194). Falló el paso *Verificar la firma de la imagen* y se omitió el paso de despliegue:

```text
==> Verificando la firma de ghcr.io/dyas-devsecops-ams/dyas-devsecops@sha256:0efadce6...
Error: no signatures found
FIRMA NO VÁLIDA: ghcr.io/dyas-devsecops-ams/dyas-devsecops:sha-manual no fue firmada por el workflow cd.yml de dyas-devsecops-ams/DYAS-DevSecOps. No se despliega.
##[error]Process completed with exit code 1.
```

El sistema siguió con la versión que tenía, sin reiniciar la aplicación:

```text
$ curl -s http://192.168.1.8:8090/actuator/info
{"app":{"version":"1.1.0+sha.e35a2c0"}}
```

Al terminar, esa versión se borró del paquete, y la etiqueta `sha-manual` ya no aparece en el registro. También se eliminó la copia descargada en la máquina del runner.

Esta ejecución en rojo dejó el badge de CD del README en `failing`, porque el badge muestra la última ejecución sin importar qué la disparó. Para devolverlo a verde se repitió la reversión manual a `sha-e35a2c0`, la misma imagen ya desplegada: [ejecución 41563794720](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41563794720).
