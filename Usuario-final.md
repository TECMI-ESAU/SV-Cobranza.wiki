# Usuario final

Resumen para el personal administrativo. La referencia completa, con capturas, es el [manual de usuario (PDF)](https://github.com/TECMI-ESAU/SV-Cobranza/blob/develop/docs/manual-de-usuario.pdf). Guía: [`docs/guia-usuario.md`](https://github.com/TECMI-ESAU/SV-Cobranza/blob/develop/docs/guia-usuario.md).

## Primer uso en seis pasos

1. Abre `SV-Cobranza.exe`. Verás ocho pestañas.
2. **Nuevo Usuario:** registra a cada persona atendida y pulsa *Guardar usuario*.
3. **Usuarios:** captura **una sola vez** la primera fecha de experiencia. Sin ella no hay cobros de experiencia.
4. **Cobros pendientes:** revisa lo que se debe en los próximos 30 días y lo vencido.
5. **Cobros pendientes:** cuando alguien pague, elige el cobro y pulsa *Pagar*. La app crea el ingreso.
6. **Respaldo:** genera una copia cada semana.

## Qué pestaña uso

| Quiero... | Pestaña |
|---|---|
| Dar de alta a una persona | Nuevo Usuario |
| Editar o borrar un usuario, cambiar días de aviso | Usuarios |
| Registrar un ingreso o un egreso | Ingresos / Egresos |
| Ver, pagar o condonar un cobro | Cobros pendientes |
| Calcular el balance, exportar a Excel, reporte por usuario | Balance |
| Guardar o restaurar una copia | Respaldo |
| Saber quién hizo qué y cuándo | Bitácora |

## Qué cobra la app

| Concepto | Cómo |
|---|---|
| Estancia | Semanal (cada 7 días) o mensual (día del mes elegido) |
| Experiencia | Fechas del calendario común, cada 28 días |
| Médico y Psicólogo | Con fecha de inicio y recurrencia. Sin fecha no se cobra |
| Tiendita | Nunca genera cobro; se registra a mano en Ingresos |
| Becado | No paga estancia, servicios ni experiencia |

## Aviso diario

Una vez al día, al abrir la app, aparece **Cobros por atender**. Se puede volver a ver con *Ver el aviso de hoy*.

| Color | Qué avisa |
|---|---|
| Rojo | Vencido |
| Dorado | Experiencia, 7 días o menos |
| Azul | Estancia semanal, el día que vence |
| Verde | Estancia mensual, 3 días o menos |
| Morado | Médico / Psicólogo |

## Consejos

- Fechas como `dd/mm/aaaa`; montos solo con números, por ejemplo `800.50`.
- Un movimiento registrado por error se **edita** o se **cancela**; la cancelación queda en la bitácora.
- Borrar un usuario no se deshace: solo un respaldo lo recupera.

Ver también: [Instalación](Instalacion) · [Administrador](Administrador) · [Inicio](Home)
