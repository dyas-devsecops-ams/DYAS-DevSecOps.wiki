# Métricas DORA

*Página a cargo de Antonio Benítez.*

Las métricas DORA miden el desempeño de entrega de un equipo con cuatro números: dos de velocidad (frecuencia de despliegue y tiempo de espera de los cambios) y dos de estabilidad (tasa de fallos y tiempo de restauración). El workflow `dora.yml` las calcula a partir del historial de ejecuciones de `cd.yml`; no despliega ni modifica nada, solo lee Actions con permiso `actions: read`.

## Cómo se calculan

El cálculo lo hace `scripts/metricas-dora.sh`:

- **Qué cuenta como despliegue.** Cada ejecución de `cd.yml` disparada por un push (a `main` o un tag `vX.Y.Z`) en la que el job "Desplegar y verificar" terminó en éxito o en fallo. Si ese job quedó omitido (la variable `DESPLIEGUE` no valía `activo`), no cuenta.
- **Qué no cuenta.** Las ejecuciones manuales (`workflow_dispatch`). Por eso no entran la reversión manual ni la prueba de la imagen sin firma del ejercicio 6, aunque esta última haya terminado en rojo.
- **Frecuencia de despliegue.** Despliegues exitosos por semana. Si todos ocurrieron dentro de una semana, se divide entre una semana.
- **Tiempo de espera de los cambios.** Mediana del tiempo entre el commit y el final del job de despliegue exitoso, es decir, hasta que la versión quedó desplegada y verificada (humo y SLO).
- **Tasa de fallos.** Porcentaje de despliegues cuyo job terminó en fallo, ya sea por el despliegue, la prueba de humo o el SLO.
- **Tiempo de restauración.** Mediana del tiempo entre un despliegue fallido y el siguiente despliegue exitoso.

## Ejecución

Se lanzó a mano después de terminar los ejercicios 5 y 6, con el valor por defecto de 50 ejecuciones:

```sh
gh workflow run dora.yml -R dyas-devsecops-ams/DYAS-DevSecOps
```

[Ejecución 41566989330](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41566989330), en verde. El resultado queda en el resumen de la ejecución y en el artefacto `metricas-dora`:

| Métrica | Valor |
|---|---|
| Frecuencia de despliegue | 4 despliegues exitosos por semana |
| Tiempo de espera de los cambios (mediana) | 10 min |
| Tasa de fallos de los cambios | 20 % |
| Tiempo de restauración (mediana) | 2.5 h |

Despliegues revisados: 5 (exitosos: 4, fallidos: 1).

### Los despliegues detrás de los números

| Ejecución de CD | Cambio | Resultado del despliegue | Commit → desplegado |
|---|---|---|---|
| [41505872020](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41505872020) | #9, badge de CD y URL | Éxito | 42 min |
| [41523620669](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41523620669) | #10, versión 1.1.0 (push a `main`) | Éxito | 6 min |
| [41524737706](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41524737706) | Tag `v1.1.0` (mismo commit que #10) | Éxito | 13 min |
| [41537563727](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41537563727) | #11, ejercicio 5 (demora de 600 ms) | Fallo por SLO, revertido | — |
| [41557323497](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41557323497) | #12, quita la demora | Éxito | 6 min |

Las dos ejecuciones de CD anteriores (tras #4 y tras el ajuste del enlace al taller) no cuentan, porque todavía no había runner ni `DESPLIEGUE=activo` y el job de despliegue quedó omitido. Del despliegue de #9 la API solo devuelve el intento 2; el intento 1 falló en "Verificar la firma", antes de desplegar, porque el paquete de GHCR era privado (ver [Despliegue](Despliegue)).

## Interpretación

- **Frecuencia de despliegue: 4 por semana.** Los cuatro despliegues exitosos ocurrieron el mismo día, el 2 de noviembre, y el script divide entre una semana como mínimo. El número no describe un ritmo sostenido, sino una tarde de taller. Lo que sí muestra es que cada fusión a `main` termina en producción sin ningún paso manual. Además, el tag `v1.1.0` desplegó otra vez el mismo commit de #10, de modo que hay cuatro despliegues pero solo tres cambios distintos.
- **Tiempo de espera: 10 min de mediana.** Es el tiempo que tarda el pipeline completo: las cinco verificaciones de CI, publicar y firmar la imagen, desplegar en el runner y correr humo y SLO. El valor más alto (42 min, #9) no es del pipeline: incluye el intento fallido por el paquete privado y el tiempo que tomó volverlo público y relanzar. Sin ese caso, ningún cambio tardó más de 13 min en llegar a producción.
- **Tasa de fallos: 20 %.** Es 1 fallo de 5 despliegues, y ese fallo es el ejercicio 5, provocado a propósito. Debe contar: la versión sí llegó a producción y estuvo ahí mientras corría la prueba de carga, aunque fueran unos segundos, y el pipeline tuvo que revertirla. Si se descuenta el tag duplicado, serían 1 de 4 (25 %). Con tan pocos despliegues, cada fallo mueve el porcentaje 20 puntos; la métrica empieza a decir algo con decenas de despliegues.
- **Tiempo de restauración: 2.5 h.** Mide desde el despliegue fallido (22:35 UTC) hasta el siguiente despliegue exitoso (01:10 UTC, tras fusionar #12). Pero el servicio no estuvo caído 2.5 h: la reversión automática volvió a dejar `sha-2c2761a` en producción dentro del mismo job (22:35:05 UTC, menos de un minuto después de que fallara el SLO), y la prueba de humo de esa versión pasó (ver [Arquitectura verificada](Arquitectura-verificada#ejecución-en-rojo-ejercicio-5)). Lo que tomó 2.5 h fue corregir `main`: abrir el PR de reversión, esperar los cinco checks y la aprobación, y fusionar. El script mide "hasta el siguiente despliegue exitoso" porque no puede distinguir una reversión de una corrección, así que en este pipeline la cifra sobrestima el tiempo real sin servicio.

En resumen, las dos métricas de velocidad son buenas por construcción: el pipeline es corto y despliega solo. Las de estabilidad están dominadas por el ejercicio 5 y por cómo el script define la restauración, y con cinco despliegues no permiten sacar una tendencia.

## Para discutir

**Si se sube el umbral de cobertura y el pipeline tarda más, ¿qué métrica empeora?**

El tiempo de espera de los cambios, porque mide justamente desde el commit hasta que la versión queda desplegada, y el job de build y pruebas está en ese camino. En la práctica también puede bajar la frecuencia de despliegue: si cada cambio cuesta más, el equipo tiende a juntar varios en un solo PR, y los cambios grandes son más difíciles de revisar y de revertir. Del otro lado, más cobertura del dominio puede bajar la tasa de fallos si detecta errores de lógica antes de fusionar. Por eso no se trata de subir o bajar el umbral sin más, sino de que la prueba adicional detecte fallos que de verdad llegaban a producción. Además, subir el umbral es la única dirección que permite AGENTS.md: bajarlo para recuperar velocidad no es una opción.

**Si la prueba de carga detecta en el pipeline un problema que antes llegaba a producción, ¿qué métrica mejora?**

La tasa de fallos de los cambios: ese cambio deja de contar como un despliegue fallido. Y, con ella, el tiempo de restauración, porque no hay nada que restaurar. En nuestro pipeline el efecto es parcial. El SLO corre después de desplegar, contra producción, porque solo hay un entorno (ADR-002). Por eso el ejercicio 5 sí cuenta como fallo: la versión llegó a producción y el pipeline la revirtió. Comparado con que la lentitud la descubriera un usuario, la mejora está en el tiempo de restauración (minutos, de forma automática, en vez de horas o días). Si la misma prueba corriera en un entorno de pruebas antes de publicar, el cambio de #11 se habría bloqueado como un check más del PR, y la tasa de fallos de este periodo habría sido 0 %.

