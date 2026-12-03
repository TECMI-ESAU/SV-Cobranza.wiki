# Gestión del proyecto y CI

Cómo se organizó el trabajo de SV-Cobranza: issues, milestones, ramas, releases, tablero en Zube e integración continua.

## Resumen en cifras

Datos del repositorio al 3 de diciembre de 2026.

| Concepto | Cantidad |
|---|---|
| Issues | 54 (10 abiertos: 6 fuera de alcance y 4 de la Fase 4) |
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

Ver también: [Inicio](Home) · [Instalación](Instalacion)
