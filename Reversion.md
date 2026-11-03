# Reversión

Si una versión falla después de desplegarse, el sistema vuelve a la anterior. Hay dos caminos: automático, cuando falla la verificación del despliegue, y manual, cuando el problema se detecta después.

Responsable de esta parte: Mateo Ramírez.

## Cómo funciona

`scripts/deploy.sh` guarda en `~/.reservas-despliegue/` la imagen actual y la anterior. `scripts/rollback.sh` vuelve a desplegar una de ellas y repite la prueba de humo.

| Situación | Qué pasa |
|---|---|
| Falla el despliegue, la prueba de humo o el SLO | El paso *Reversión automática* vuelve a la imagen anterior. La ejecución queda en rojo, porque la versión nueva no pasó. |
| Se detecta un problema después | Actions > CD > Run workflow con un tag. El job *Reversión manual* verifica la firma, despliega y ejecuta la prueba de humo. |

La reversión cambia la imagen, no los datos: el esquema de la base de datos debe ser compatible con la versión anterior. En este servicio, `schema.sql` solo crea tablas e índices si no existen.

## Reversión automática (ejercicio 5)

El [PR #11](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/11) agregó `Thread.sleep(600)` en `listar` de `ReservaController`. Las pruebas no lo detectan: los checks del PR pasaron y otro integrante lo aprobó, porque la demora no rompe ningún comportamiento. Eso es lo que justifica verificar después de desplegar.

Al fusionarlo, la [ejecución de CD 41537563727](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41537563727) quedó en rojo en el job [Desplegar y verificar](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41537563727/job/125595837845). La firma, el despliegue y la prueba de humo pasaron con la versión `1.1.0+sha.a6cc753`, y falló el SLO:

```text
✗ 'p(95)<500' p(95)=615.42ms
✓ 'rate<0.01' rate=0.00%
level=error msg="thresholds on metrics 'http_req_duration' have been crossed"
##[error]Process completed with exit code 99.
```

No hubo peticiones fallidas: el servicio respondía, pero lento. Una prueba de humo no puede detectar eso.

El paso *Reversión automática* volvió a la versión anterior en unos 12 segundos, incluida su prueba de humo:

```text
==> Reversión a ghcr.io/dyas-devsecops-ams/dyas-devsecops:sha-2c2761a@sha256:fce04681...
  ok  health UP
  ok  versión desplegada: {"app":{"version":"1.1.0+sha.2c2761a"}}
  ok  sin credenciales responde 401
  ok  reserva creada
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
```

Comprobación desde la red local:

```text
$ curl -s http://192.168.1.8:8090/actuator/info
{"app":{"version":"1.1.0+sha.2c2761a"}}
```

PostgreSQL no se reinició durante la reversión: solo se recreó el contenedor de la aplicación, de modo que los datos se conservan.

La ejecución sigue en rojo aunque la reversión funcionó, porque esa versión no pasó la verificación. Además, la reversión cambia lo desplegado pero no el código: `main` seguía con la demora, y el siguiente despliegue la habría traído de vuelta. Por eso el commit se revirtió con el [PR #12](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/12).

Al fusionarlo, la [ejecución de CD 41557323497](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41557323497) terminó en verde, con la versión `1.1.0+sha.e35a2c0`:

```text
✓ 'p(95)<500' p(95)=16.13ms
✓ 'rate<0.01' rate=0.00%
```

## Reversión manual (paso 12)

Se lanzó desde Actions > CD > Run workflow, con el tag `sha-2c2761a`, la versión estable anterior a `sha-e35a2c0`.

La [ejecución 41558127551](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41558127551) terminó en verde, en el job [Reversión manual](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41558127551/job/125661922371). El job resuelve el tag a su digest, verifica la firma y despliega ese digest:

```text
==> Verificando la firma de ghcr.io/dyas-devsecops-ams/dyas-devsecops@sha256:fce04681...
==> Firma válida: ghcr.io/dyas-devsecops-ams/dyas-devsecops@sha256:fce04681...
==> Reversión a ghcr.io/dyas-devsecops-ams/dyas-devsecops:sha-2c2761a@sha256:fce04681...
  ok  health UP
  ok  versión desplegada: {"app":{"version":"1.1.0+sha.2c2761a"}}
  ok  sin credenciales responde 401
  ok  reserva creada
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
```

Comprobación desde la red local:

```text
$ curl -s http://192.168.1.8:8090/actuator/info
{"app":{"version":"1.1.0+sha.2c2761a"}}
```

Este job ejecuta la prueba de humo, pero no la prueba de carga del SLO.

### Regreso a la versión de `main`

Una reversión manual deja desplegada una versión distinta de la que está en `main`, y el siguiente push la reemplaza. Como aquí se hizo para demostrar el procedimiento y no por un fallo real, se usó el mismo job para volver a `sha-e35a2c0`: [ejecución 41558226319](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41558226319).

```text
$ curl -s http://192.168.1.8:8090/actuator/info
{"app":{"version":"1.1.0+sha.e35a2c0"}}
```

Estas ejecuciones no afectan las métricas DORA, porque `scripts/metricas-dora.sh` solo cuenta las de `push`.
