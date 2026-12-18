# Reportabilidad — reporte de turno

Genera el reporte de turno (STG Chile / CCU) a partir de los datos del sistema:
resumen del turno, pasillos y equipos no devueltos, con PDF A4 listo para enviar.

## Correrlo en tu PC (Windows)

1. Descarga el repo: botón verde **Code** → **Download ZIP**, y descomprímelo en una
   carpeta fija (por ejemplo `C:\Reportes`). Si lo dejas en Descargas, se puede borrar.
2. Instala **Python 3** desde <https://www.python.org/downloads/>. En la primera pantalla
   marca la casilla **"Add python.exe to PATH"** antes de continuar.
3. Doble clic en **`Reportes.bat`**. Se abre solo el editor en una ventana sin barra de
   direcciones, como una app.
4. Para el **acceso directo**: clic derecho en `Reportes.bat` → *Enviar a* →
   *Escritorio (crear acceso directo)*. Renómbralo a "Reportes".

Para apagarlo, cierra la ventana negra que queda abierta atrás.

- El **PDF** lo genera Chrome o Edge. Edge viene instalado en Windows 10/11, así que no
  hay que instalar nada más. Si no encuentra ninguno, el botón avisa.
- Los reportes quedan en la carpeta **`reportes\`** y los PDF al lado del JSON.
- Si el puerto 12000 está ocupado, toma el siguiente libre solo.

En macOS o Linux es igual, pero con `iniciar.sh`.

## Uso

```bash
python3 app.py          # http://127.0.0.1:12000
```

| Ruta | Qué hace |
|---|---|
| `/` | Bandeja para subir las capturas del turno |
| `/editor` | Formulario con vista previa en vivo |
| `/historial` | Reportes guardados (ver, PDF, editar) |
| `/reporte?id=<id>` | Reporte final |
| `/reporte.pdf?id=<id>` | PDF A4 generado con Chromium |

Requisitos: Python 3.9+ y Chromium (`/usr/bin/chromium`) para el PDF. Sin dependencias externas.

## Cargar la base del turno

En el editor pegas el rango completo de la solapa **DATOS** del Excel (o subes un CSV).
La app detecta las columnas por su encabezado:

```
Observaciones · Asignacion · Equipo · Serie · codigoInterno · Asignado ·
Empresa · Cargo · Turno · Observacion · Entrega · Recepcion
```

Con eso calcula sola:

- **Equipos de picking**: solo los capturadores **T01 a T60** (cada capturador lleva su impresora).
- **Radios**: todas las filas de tipo Radio / Grúa.
- **Equipos no devueltos**: las filas sin `Recepcion`, con su hora de entrega y la antigüedad.
- Los contadores quedan prellenados pero se pueden corregir a mano.

Quedan manuales solo la **fecha**, la **hora de término del picking** y los **pasillos** (LATA / PETO).

## Explorar el detalle

En el reporte, en pantalla:

- Pincha la tarjeta **Equipos** o **Radios** y se despliega la lista con código, persona,
  empresa, hora de entrega y hora de devolución.
- La **lupa** de arriba busca por código (`RA113`), por TRF (`T04`) o por nombre, y muestra
  todo lo que esa persona pidió, con sus horas.

Ese detalle es solo de pantalla: el PDF sigue siendo el resumen de una página.

## Estructura

```
app.py                     servidor (stdlib) + generación de PDF
editor.html                formulario y vista previa
reporte.html               plantilla del reporte (fuente Inter embebida)
reportes/<id>.json         datos de cada reporte guardado
informeSTG.png             captura de origen (resumen del turno)
noentrega.png              captura de origen (equipos no devueltos)
```

## Datos

Cada reporte queda en `reportes/<fecha>-turno-<x>.json`, así que se puede versionar y
regenerar el PDF cuando haga falta.
