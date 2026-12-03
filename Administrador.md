# Administrador

Para quien instala y mantiene SV-Cobranza. Guía completa: [`docs/guia-administrador.md`](https://github.com/TECMI-ESAU/SV-Cobranza/blob/develop/docs/guia-administrador.md).

## Dónde viven los datos

| Qué | Dónde |
|---|---|
| Programa | Carpeta `SV-Cobranza`, por ejemplo `C:\SV-Cobranza` |
| Datos | `C:\Users\<usuario>\SV-Cobranza-datos` |
| Base de datos | Archivo `.mv.db`, cifrado con AES |
| Clave de cifrado | `clave.key`, en la carpeta de datos |

- Cada usuario de Windows tiene su propia carpeta de datos.
- Actualizar o mover el programa no borra los datos.
- **Sin `clave.key` la base no se puede abrir.** Por eso importa el respaldo.

## Respaldo y restauración

- Archivo `.svr`, cifrado con una contraseña de al menos 4 caracteres. **No se puede recuperar.**
- Genera un respaldo cada semana y antes de actualizar. Guárdalo fuera del equipo.
- **Generar:** pestaña Respaldo, *Generar respaldo...*.
- **Restaurar:** pestaña Respaldo, *Restaurar respaldo...*. Reemplaza todos los datos actuales.

## Llevar los datos a otro equipo

1. Genera un respaldo y copia el `.svr`.
2. En el equipo nuevo, copia la carpeta del programa y ábrelo: empieza vacío.
3. Restaura el respaldo con su contraseña y revisa usuarios, movimientos, cobros, calendario y bitácora.

## Configuración que se administra

| Ajuste | Dónde | Por defecto |
|---|---|---|
| Días de aviso de experiencia | Usuarios, Recordatorios/Experiencia | 7 |
| Días de aviso de cobros mensuales | Usuarios, Recordatorios/Experiencia | 3 |
| Calendario de experiencia | Usuarios, Recordatorios/Experiencia | Vacío hasta capturar la primera fecha |

## Recuperación ante fallas

| Situación | Qué hacer |
|---|---|
| Se abre vacía | Revisa que sea el mismo usuario de Windows. En un equipo nuevo, restaura un respaldo |
| «No se pudo abrir la base de datos...» | Falta o cambió `clave.key`. Restaura el original; si no existe, restaura el último respaldo |
| Se borró un usuario por error | Restaura el último respaldo |
| Contraseña de respaldo olvidada | No se recupera. Genera uno nuevo |

## Seguridad

Base cifrada con AES. Respaldo cifrado con AES-GCM y una clave derivada de la contraseña con PBKDF2. La app no usa internet. Todo cambio queda en la bitácora. No hay usuarios ni roles dentro de la app ([roadmap](https://github.com/TECMI-ESAU/SV-Cobranza/issues/33)).

Ver también: [Instalación](Instalacion) · [Usuario final](Usuario-final) · [Inicio](Home)
