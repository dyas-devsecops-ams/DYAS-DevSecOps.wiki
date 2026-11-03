# Despliegue

Cada cambio que llega a `main`, y cada tag `vX.Y.Z`, se despliega de forma automática en un runner autohospedado, sin intervención manual. El job **Desplegar y verificar** de `cd.yml` solo da por buena una versión si su firma es válida, si el sistema queda sano, si pasa la prueba de humo y si cumple el SLO.

Responsable de esta parte: Mateo Ramírez.

## La máquina

El taller pide una máquina Linux o WSL2. El equipo disponible es una MacBook con chip Apple M5, y un runner nativo de macOS no sirve por dos razones:

- `cd.yml` exige las etiquetas `[self-hosted, linux, dyas]`, y un runner de macOS no tiene la etiqueta `linux`.
- macOS trae bash 3.2, con el que fallan `${GITHUB_REPOSITORY,,}` en el job de reversión manual y el arreglo vacío de `scripts/verificar-firma.sh`.

Por eso el runner corre en una máquina virtual Linux creada con Lima. No se modificó `cd.yml`.

| Elemento | Valor |
|---|---|
| Máquina virtual | Lima 2.2.1, `vmType: vz`, instancia `dyas` |
| Sistema | Ubuntu 24.04 ARM64, 4 CPU, 8 GiB de RAM, 30 GiB de disco |
| Contenedores | Docker Engine 29.9 y Docker Compose 5.7 |
| Carpetas compartidas con la Mac | Ninguna (`mounts: []`) |
| Puertos publicados en la red | Solo 8090 (aplicación) |

### Imagen x64 en una máquina ARM64

`publicar` construye la imagen en `ubuntu-latest`, así que es `linux/amd64`, y la máquina virtual es ARM64. La imagen corre traducida con Rosetta, habilitada en la máquina virtual. En el archivo `.env` del runner está `DOCKER_DEFAULT_PLATFORM=linux/amd64`, para que Docker descargue siempre esa plataforma sin cambiar el workflow.

Antes de registrar el runner se comprobó que la traducción no afectara el SLO: con Java y PostgreSQL bajo Rosetta, el p95 fue de 14,86 ms frente al límite de 500 ms.

Esto tiene una limitación: los tiempos medidos corresponden a una imagen traducida en un equipo de desarrollo. Sirven para verificar el SLO del taller, pero no son una medición de un servidor de producción.

## Runner registrado

| Elemento | Valor |
|---|---|
| Nombre | `dyas-mateo-vm` |
| Versión | 2.338.2 (instalador verificado con el SHA-256 de la release oficial) |
| Etiquetas | `self-hosted`, `Linux`, `ARM64`, `dyas` |
| Usuario | `runner`, sin sudo, dentro del grupo `docker` |
| Ejecución | Servicio de systemd, arranca con la máquina virtual |

![Runner dyas-mateo-vm en estado Idle en Settings > Actions > Runners](imagenes/runner-idle.png)

### Mitigación del riesgo del runner

El runner ejecuta lo que diga el workflow (amenaza A7 de `docs/seguridad.md`). En este repositorio público se mitiga así:

- `cd.yml` no se dispara con `pull_request`: los trabajos de un PR corren en runners de GitHub.
- La aprobación de workflows de forks está en `all_external_contributors`.
- El runner corre en una máquina virtual que no ve los archivos de la Mac.
- El usuario `runner` no tiene sudo. Pertenecer al grupo `docker` equivale en la práctica a ser administrador de la máquina virtual, por eso el límite real de aislamiento es la máquina virtual y no el usuario.

## Environment `produccion`

El job toma su configuración del environment, que solo acepta `main` y tags `v*`. Los valores de los secretos no se muestran ni se guardan en el repositorio.

| Tipo | Nombres |
|---|---|
| Secretos | `POSTGRES_PASSWORD`, `GESTOR_CLAVE`, `CONSULTA_CLAVE` |
| Variables | `POSTGRES_DB`, `POSTGRES_USER`, `GESTOR_USUARIO`, `CONSULTA_USUARIO`, `APP_URL` |
| Variable del repositorio | `DESPLIEGUE=activo` |

`DESPLIEGUE` se activó solo cuando el runner ya estaba en Idle. Con la variable activa y sin runner, el job `desplegar` quedaría en cola y, por el grupo de `concurrency`, los despliegues siguientes quedarían esperando.

`APP_URL` es `http://192.168.1.8:8090`, la IP de la Mac en la red local. Esa IP depende de la red: si cambia, hay que actualizar la variable. La URL solo se usa como enlace, porque las pruebas del job corren contra `localhost`.

![Environment produccion con 1 regla de protección, 3 secretos y 5 variables](imagenes/environment-produccion.png)

## Primer despliegue

El despliegue se disparó al fusionar el [PR #9](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/9), con aprobación de otro integrante.

- Ejecución de CD: [41505872020](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41505872020)
- Job en verde: [Desplegar y verificar](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41505872020/job/125506718937)

El primer intento falló en la verificación de la firma y no desplegó nada. La causa y la solución están en [Cadena de suministro](Cadena-de-suministro). El segundo intento terminó en verde:

```text
==> Firma válida: ghcr.io/dyas-devsecops-ams/dyas-devsecops@sha256:774db1a2...
==> Desplegando ghcr.io/dyas-devsecops-ams/dyas-devsecops:sha-f3836c3@sha256:774db1a2...
  ok  health UP
  ok  versión 1.0.0+sha.f3836c3
  ok  sin credenciales responde 401
  ok  reserva creada
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
```

Resultado de la prueba de carga del SLO (artefacto `reporte-slo`):

```text
✓ 'p(95)<500' p(95)=13.97ms
✓ 'rate<0.01' rate=0.00%
checks_succeeded: 100.00% 837 out of 837
```

Comprobación desde la red local:

```text
$ curl -s http://192.168.1.8:8090/actuator/info
{"app":{"version":"1.0.0+sha.f3836c3"}}
```

## Imagen en GHCR

La imagen se publica en `ghcr.io/dyas-devsecops-ams/dyas-devsecops` con una etiqueta de versión y otra de commit. La que se despliega es la de commit, fijada por digest, de modo que no cambia aunque alguien mueva la etiqueta. Nunca se despliega `latest`.

Etiquetas al momento del primer despliegue: `1.0.0`, `sha-60bf8bf`, `sha-e4eaa99` y `sha-f3836c3`.

## Versión 1.1.0

El [PR #10](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/10) cambió `<version>` del `pom.xml` a 1.1.0, con aprobación de otro integrante. Hubo dos ejecuciones de CD en verde:

- Por el merge a `main`: [ejecución 41523620669](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41523620669).
- Por el tag [`v1.1.0`](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/releases/tag/v1.1.0): [ejecución 41524737706](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41524737706), con el job [Desplegar y verificar](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41524737706/job/125551945960) en verde.

```text
==> Firma válida: ghcr.io/dyas-devsecops-ams/dyas-devsecops@sha256:fce04681...
  ok  versión 1.1.0+sha.2c2761a
✓ 'p(95)<500' p(95)=15.1ms
✓ 'rate<0.01' rate=0.00%

$ curl -s http://192.168.1.8:8090/actuator/info
{"app":{"version":"1.1.0+sha.2c2761a"}}
```

Etiquetas en el paquete después del tag: `1.0.0`, `1.1.0`, `sha-60bf8bf`, `sha-e4eaa99`, `sha-f3836c3` y `sha-2c2761a`.

Las dos ejecuciones corresponden al mismo commit y cada una construyó su imagen, por eso `sha-2c2761a` apuntó a dos digests distintos: primero `sha256:0b04ea25...` y luego `sha256:fce04681...`. Una etiqueta se puede mover aunque el commit sea el mismo. Por eso el despliegue se fija por digest, que es lo que se firma y se verifica.

La etiqueta `1.1.0` también se movió: cada publicación con esa versión en el `pom.xml` la reasigna, y hoy apunta a la misma imagen que `sha-e35a2c0`, la versión desplegada. El tag `v1.1.0` de Git sigue en el commit `2c2761a`.

![Versiones recientes del paquete, con las etiquetas sha-e35a2c0, 1.1.0 y sha-a6cc753](imagenes/paquete-etiquetas.png)
