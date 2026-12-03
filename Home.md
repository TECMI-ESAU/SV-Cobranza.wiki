# SV-Cobranza

Sistema de cobranza y control financiero de escritorio para **Soplando Vida A.C.**, desarrollado en Java. Sustituye la bitácora en papel, el grupo de WhatsApp y el Excel por un registro único de usuarios atendidos, cobros, ingresos, egresos, balance y respaldo.

![Arquitectura de SV-Cobranza](https://raw.githubusercontent.com/TECMI-ESAU/SV-Cobranza/develop/docs/arquitectura.png)

## Índice de la wiki

| Página | Para quién | Contenido |
|---|---|---|
| [Instalación](Instalacion) | Administrador, desarrollador | Instalar el ejecutable, generarlo desde el código, ambiente de desarrollo |
| [Administrador](Administrador) | Administrador | Datos, respaldo, restauración, recuperación ante fallas |
| [Usuario final](Usuario-final) | Personal administrativo | Tareas habituales, aviso diario |
| [Gestión del proyecto y CI](Gestion-del-proyecto-y-CI) | Evaluador, contribuidor | Issues, milestones, ramas, releases, Zube y GitHub Actions |

## Enlaces rápidos

- [Repositorio y README](https://github.com/TECMI-ESAU/SV-Cobranza)
- [Releases](https://github.com/TECMI-ESAU/SV-Cobranza/releases)
- [Issues](https://github.com/TECMI-ESAU/SV-Cobranza/issues) y [milestones](https://github.com/TECMI-ESAU/SV-Cobranza/milestones)
- [Guía de contribución](https://github.com/TECMI-ESAU/SV-Cobranza/blob/develop/CONTRIBUTING.md)
- [Historial de cambios](https://github.com/TECMI-ESAU/SV-Cobranza/blob/develop/CHANGELOG.md)
- [Manual de usuario (PDF)](https://github.com/TECMI-ESAU/SV-Cobranza/blob/develop/docs/manual-de-usuario.pdf)

## Resumen

- **Problema:** los cobros llegaban a tres personas distintas, se avisaban por WhatsApp, pasaban a una bitácora en papel y de ahí a un Excel. Los cortes semanales nunca cuadraban y hubo cobros que no se realizaron.
- **Solución:** una aplicación local que parte del registro de cada usuario atendido, genera sola sus cobros de los próximos 30 días, avisa de los que vencen y calcula el balance.
- **Producto:** carpeta con `SV-Cobranza.exe` para Windows de 64 bits, con Java incluido. No necesita internet.
- **Versión actual:** 2.0.1. En preparación: 2.1.0, con la documentación de la Fase 4.
