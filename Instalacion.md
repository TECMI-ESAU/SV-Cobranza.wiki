# Instalación

Hay dos caminos: usar el ejecutable ya generado (lo habitual) o generarlo desde el código. La guía completa está en [`docs/instalacion.md`](https://github.com/TECMI-ESAU/SV-Cobranza/blob/develop/docs/instalacion.md).

## Requisitos

| | Usuario final | Desarrollo y empaquetado |
|---|---|---|
| Sistema | Windows de 64 bits | Windows para generar el `.exe` |
| Java | No se instala (viene incluido) | JDK 17 o superior, con `jpackage` |
| Otros | 200 MB libres, sin internet | Apache Maven y Git |

Paquetes que Maven descarga solo: JavaFX 21.0.12, H2 2.3.232, Apache POI 5.3.0 y JUnit Jupiter 5.10.2.

## Instalar el ejecutable

1. Descarga el `.zip` del release [v2.1.0](https://github.com/TECMI-ESAU/SV-Cobranza/releases/tag/v2.1.0).
2. Descomprímelo en un disco local, por ejemplo `C:\SV-Cobranza`. Copia siempre la carpeta completa.
3. Abre `SV-Cobranza.exe`.

Si Windows muestra «Windows protegió tu PC», pulsa **Más información** y luego **Ejecutar de todas formas**. Solo sale la primera vez.

## Generar el ejecutable desde el código

```powershell
git clone https://github.com/TECMI-ESAU/SV-Cobranza.git
cd SV-Cobranza
powershell -ExecutionPolicy Bypass -File .\empaquetar.ps1
```

El script busca el JDK solo, compila, corre las pruebas y deja el resultado en `dist\SV-Cobranza\SV-Cobranza.exe`.

## Ambiente de desarrollo y pruebas

```powershell
git clone https://github.com/TECMI-ESAU/SV-Cobranza.git
cd SV-Cobranza
git checkout develop
mvn -B package                       # compila, prueba y genera target\sv-cobranza.jar
mvn test                             # solo las pruebas JUnit
mvn test -Dtest=CobroServiceTest     # una clase de pruebas
```

Los reportes quedan en `target\surefire-reports`.

## Actualizar

1. Genera un respaldo desde la pestaña **Respaldo**.
2. Cierra la app y descomprime la versión nueva en otra carpeta.
3. Abre el `.exe` nuevo. Los datos se conservan en `SV-Cobranza-datos`.

Los respaldos de la versión 1 no se pueden restaurar en la versión 2.

Ver también: [Administrador](Administrador) · [Usuario final](Usuario-final) · [Inicio](Home)
