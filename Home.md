# Taller de DevSecOps y Despliegue Continuo con GitHub Actions

Diseño y Arquitectura de Software, Universidad de La Sabana, 2026-2. Profesor: César Vega. Enunciado original: [CesarAVegaF312/DYAS-DevSecOps](https://github.com/CesarAVegaF312/DYAS-DevSecOps).

Esta Wiki es la entrega oficial del taller.

## Integrantes

| Integrante | Usuario de GitHub | Correo institucional |
|---|---|---|
| Santiago Escobar | [SantiEsco29113](https://github.com/SantiEsco29113) / [DrearSanti](https://github.com/DrearSanti) | santiagoesga@unisabana.edu.co |
| Mateo Ramírez | [technologybyteo](https://github.com/technologybyteo) | mateoraca@unisabana.edu.co |
| Antonio Benítez | [antobeni07](https://github.com/antobeni07) | antonioberu@unisabana.edu.co |

## Propósito del taller

El repositorio trae un servicio de reservas de salas de estudio (Java 21, Spring Boot 4.1, PostgreSQL) con arquitectura hexagonal. El trabajo no fue programar la aplicación, sino ponerle alrededor un pipeline que solo deje llegar a producción lo que se construyó, se probó, respeta la arquitectura y pasa cuatro controles de seguridad, y que después del despliegue compruebe que funciona y revierta si no.

Lo hicimos en un repositorio propio dentro de la organización [dyas-devsecops-ams](https://github.com/dyas-devsecops-ams), con `main` protegida, y demostramos cada control con un Pull Request que el pipeline bloquea. El objetivo de fondo es llevar estas prácticas a nuestro proyecto del curso, Pet Finder.

- Repositorio: [dyas-devsecops-ams/DYAS-DevSecOps](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps)
- Ejecuciones: [pestaña Actions](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions)
- Imagen publicada: [paquete en GHCR](https://github.com/orgs/dyas-devsecops-ams/packages)

## Contenido

1. [Entorno local](Entorno-local): verificación en una máquina del equipo antes de configurar GitHub.
2. [El pipeline](El-pipeline): cada job de `ci.yml`, `cd.yml` y `dora.yml`, sus permisos y sus umbrales.
3. [Arquitectura verificada](Arquitectura-verificada): reglas de ArchUnit y SLO con k6, con ejecuciones en verde y en rojo.
4. [Controles de seguridad](Controles-de-seguridad): los Pull Requests bloqueados por SCA, secretos, ArchUnit y SAST.
5. [Despliegue](Despliegue): runner autohospedado, environment `produccion` y despliegue continuo.
6. [Reversión](Reversion): reversión automática por SLO y reversión manual.
7. [Cadena de suministro](Cadena-de-suministro): SBOM, firma de la imagen y su verificación.
8. [Métricas DORA](Metricas-DORA): desempeño de entrega del equipo.
9. [Reflexión de Santiago](Reflexion-Santiago) y [Reflexión final](Reflexion-final).

## Quién hizo qué

| Integrante | Responsabilidad | Pull Requests | Ejecuciones de Actions | Páginas de la Wiki |
|---|---|---|---|---|
| Santiago Escobar | Fundación del repositorio (pasos 1, 2, 7, 8 y 10): organización, repositorio, Dependabot, ruleset `proteger-main`, environment `produccion` con sus secretos. Ejercicios 1 a 4. | [#4](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/4) (fusionado); [#5](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/5), [#6](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/6), [#7](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/7), [#8](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/8) (bloqueados, cerrados sin fusionar) | [CI del PR #4](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40905560694); [CD tras fusionar #4](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/40907636260); ejecuciones en rojo enlazadas en [Controles de seguridad](Controles-de-seguridad) | [Entorno local](Entorno-local), [Controles de seguridad](Controles-de-seguridad), [Arquitectura verificada](Arquitectura-verificada) (ArchUnit), [Reflexión de Santiago](Reflexion-Santiago) |
| Mateo Ramírez | Despliegue y reversión (pasos 9, 11 y 12): runner autohospedado `dyas`, variables `APP_URL` y `DESPLIEGUE`, primer despliegue, tag de versión, ejercicio 5 y reversión manual. | [#9](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/9) (fusionado), [#10](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/10) (versión 1.1.0), [#11](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/11) (ejercicio 5), [#12](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/12) (reversión de la demora) | [Primer despliegue en verde (CD tras fusionar #9, intento 2)](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41505872020); [tag `v1.1.0`](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41524737706); [reversión automática, en rojo a propósito (ejercicio 5)](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41537563727); [CD en verde tras fusionar #12](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41557323497); [reversión manual](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41558127551); [imagen sin firma rechazada, en rojo a propósito (ejercicio 6)](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41563211984) | [Despliegue](Despliegue), [Reversión](Reversion), [Cadena de suministro](Cadena-de-suministro) |
| Antonio Benítez | Revisión e integración: aprobación de los Pull Requests que se fusionan, páginas integradoras de la Wiki, SLO y métricas DORA (paso 13). | Aprobó [#10](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/10), [#11](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/11) y [#12](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/pull/12) | [Métricas DORA](https://github.com/dyas-devsecops-ams/DYAS-DevSecOps/actions/runs/41566989330) | [Inicio](Home), [El pipeline](El-pipeline), [Arquitectura verificada](Arquitectura-verificada) (SLO), [Métricas DORA](Metricas-DORA), [Reflexión final](Reflexion-final) |
