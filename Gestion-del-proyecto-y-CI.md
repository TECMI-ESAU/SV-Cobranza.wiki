# Gestión del proyecto y CI

Cómo se organizó el trabajo de SV-Cobranza: issues, milestones, ramas, releases, tablero en Zube e integración continua.

## Resumen en cifras

Datos del repositorio al 3 de diciembre de 2026.

| Concepto | Cantidad |
|---|---|
| Issues | 54 (9 abiertos: 6 fuera de alcance y 3 de la Fase 4) |
| Pull requests | 30, todos fusionados |
| Commits | 55 |
| Releases y tags | 5: v0.9.0-beta, v1.0.0, v1.0.1, v2.0.0, v2.0.1 |
| Milestones | 4: Beta, GA, v2.0 y v2.1 - Resultados |
| Pruebas JUnit en el CI | 198 |

## Issues

Cada issue lleva cinco secciones: **Descripción, Análisis, Solución propuesta, Criterios de aceptación y Rama de trabajo**. Se organizan con etiquetas:

| Grupo | Etiquetas |
|---|---|
| Tipo | `tipo: funcional`, `tipo: base`, `tipo: seguridad`, `tipo: cambio de cliente` |
| Prioridad | `prioridad: imprescindible`, `prioridad: importante`, `prioridad: deseable` |
| Módulo | `modulo: usuarios`, `ingresos`, `egresos`, `pendientes`, `balance`, `respaldo`, `bitacora`, `seguridad`, `interfaz`, `recordatorios`, `base` |
| Estimación | `estimacion: 1h` a `estimacion: 12h` |
| Alcance | `fuera-de-alcance` |

Los 6 requerimientos que quedaron fuera de alcance están en issues propios (del [#30](https://github.com/TECMI-ESAU/SV-Cobranza/issues/30) al [#35](https://github.com/TECMI-ESAU/SV-Cobranza/issues/35)) y forman el roadmap.

## Milestones y versiones

| Milestone | Versión publicada | Contenido |
|---|---|---|
| Beta | v0.9.0-beta | Ingresos, egresos, pendientes, balance, respaldo, Excel y bitácora, con interfaz Swing |
| GA | v1.0.0 y v1.0.1 | Los 29 requerimientos y empaquetado a `.exe` |
| v2.0 | v2.0.0 y v2.0.1 | Rediseño con JavaFX tras la segunda reunión con el cliente |
| v2.1 - Resultados | v2.1.0 (en preparación) | Documentación, wiki y gestión del proyecto de la Fase 4 |

Historial completo en el [CHANGELOG](https://github.com/TECMI-ESAU/SV-Cobranza/blob/develop/CHANGELOG.md).

## Flujo de ramas

```
master      ──●────────────────●───────────  solo versiones probadas (tags)
               \              /
develop     ────●──●──●──●──●──────────────  integración
                 \  \  /  /
feature/…, fix/…, docs/…                     una rama por issue o bloque
```

1. Se crea una rama desde `develop` (`feature/`, `fix/` o `docs/`).
2. Se abre un pull request a `develop` que enlaza el issue.
3. El CI debe quedar en verde y el responsable hace el merge.
4. Las versiones salen de un pull request de `develop` a `master`, con tag y release.

Pasos detallados: [CONTRIBUTING.md](https://github.com/TECMI-ESAU/SV-Cobranza/blob/develop/CONTRIBUTING.md).

## Tablero en Zube

El repositorio está integrado con [Zube](https://zube.io), porque GitHub Projects no lo sustituye.

- **Tablero Kanban:** <https://zube.io/tecmi-esau/sv/w/workspace-1/kanban>
- **Cómo se sincroniza:** Zube se conecta al repositorio con un webhook de GitHub que escucha los eventos `issues`, `issue_comment`, `pull_request` y `member`. Los issues y pull requests aparecen como tarjetas con su milestone y etiquetas.
- **Numeración:** Zube numera sus tarjetas por su cuenta. La referencia a GitHub (por ejemplo `#75`) aparece junto a cada tarjeta, y es la que se cita en los documentos.
- **Alcance:** Zube refleja issues y pull requests. No muestra GitHub Actions: el estado del CI se ve en GitHub.
- **Primer intento:** al conectar el repositorio por primera vez, Zube no permitió completar la integración. No se guardó el mensaje exacto del error. En un segundo intento la conexión quedó hecha.
- **Columnas del tablero:** Inbox, Backlog, Ready, In Progress, In Review y Done. Los issues cerrados pasan solos a Done, y cada pull request aparece como tarjeta enlazada a su issue.
- **Estado al 4 de diciembre de 2026:** Done con 9 tarjetas (F4-01 a F4-04, F4-06 y los pull requests #83, #84, #85 y #86) e Inbox con 8 (F4-05, F4-07 y los 6 requerimientos fuera de alcance).

## Integración continua con GitHub Actions

Archivo: [`.github/workflows/ci.yml`](https://github.com/TECMI-ESAU/SV-Cobranza/blob/develop/.github/workflows/ci.yml).

| Dato | Valor |
|---|---|
| Se ejecuta en | Cada push y cada pull request a `develop` y `master` |
| Sistema | `ubuntu-latest` |
| Java | Temurin 17, con caché de Maven |
| Comando | `mvn -B test` |
| Resultado guardado | El reporte de pruebas (`target/surefire-reports`) como artefacto |
Los pull requests no se fusionan con el CI en rojo.

## Intento de CI alterno (Travis CI, Drone y Harness)

El profesor pidió documentar el intento con Travis o Drone. Esto es lo que se hizo y lo que pasó, el 3 y 4 de diciembre de 2026.

### Travis CI: descartado

Se revisó su [página de precios](https://www.travis-ci.com/pricing/). Solo muestra planes de pago: un plan por uso desde 15 dólares al mes y un plan ilimitado desde 78 dólares al mes. No hay plan gratuito, así que no se intentó conectar.

### Drone: ahora es parte de Harness

La página de Drone anuncia «Drone.io Joins the Harness Family». Al abrir `cloud.drone.io` la cuenta se redirige a **Harness**, que ofrece el asistente *Create a build pipeline* («Connect your repository and generate a CI pipeline»). Se usó ese camino.

### Pasos del intento

1. Se eligió *Create a build pipeline* en Harness.
2. Se creó el conector de GitHub (Cloud, autenticación OAuth) y se autorizó el repositorio `TECMI-ESAU/SV-Cobranza`.
3. El asistente verificó la conexión (3011 ms), detectó la rama por defecto (`master`) y analizó el código.
4. Harness AI generó el pipeline y lo guardó **directamente en `master`** (commit `2099134`, «Initialize CI pipeline»), sin pasar por pull request. También agregó un webhook al repositorio.
5. Se ejecutó el pipeline a mano desde Harness.

### Qué hace el pipeline generado

Archivo: [`.harness/.../pipeline_TECMI_ESAU_SV_Cobranza_build_e798.yaml`](https://github.com/TECMI-ESAU/SV-Cobranza/blob/develop/.harness/orgs/default/projects/default_project/pipelines/pipeline_TECMI_ESAU_SV_Cobranza_build_e798.yaml).

- Corre en la nube de Harness, sobre Linux.
- Instala OpenJDK 17 y Maven con `apt-get`.
- Ejecuta `mvn -B verify`, que compila y corre las pruebas JUnit.
- Publica los reportes de `target/surefire-reports`.

Es equivalente a `ci.yml`. Se preparó también un `.drone.yml`, pero se descartó porque no se pudo probar; Harness no lo usó.

### Resultado de la ejecución #1

| Dato | Valor |
|---|---|
| Disparador | Manual |
| Commit y rama | `2099134` en `master` |
| Duración total | 2 min 37 s |
| Maven | Terminó en 25 s |
| Pruebas | **198 de 198 pasaron** (`All tests passed`), la misma cifra que GitHub Actions |
| Estado en la pantalla | «Success (Failure Ignored)» |

El estado indica que un paso falló y Harness lo ignoró. En el log no se identificó cuál fue; no se vio un error en la compilación ni en las pruebas.

### Problema y cómo se resolvió

Harness escribió en `master` sin pull request, contra el flujo del proyecto (`master` solo recibe versiones). El commit se conservó como evidencia y el archivo se trajo a `develop` con el [pull request #86](https://github.com/TECMI-ESAU/SV-Cobranza/pull/86), para que las dos ramas quedaran iguales.

### Por qué GitHub Actions sigue como CI principal

- Corre solo, en cada push y pull request. El pipeline de Harness se ejecutó a mano.
- Está en el mismo repositorio y no depende de una cuenta externa.
- Los resultados se ven directamente en cada pull request.
- Ambos CI dan el mismo resultado: 198 pruebas en verde.


Ver también: [Inicio](Home) · [Instalación](Instalacion)
