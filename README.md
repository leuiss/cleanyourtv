# TCL G13: limpieza y launcher

Rama reducida de [CleanYourTV](https://github.com/Gathin23/cleanyourtv) para **un solo televisor**. El proyecto
completo sigue en la rama `main`. Para traer algo de allí: `git checkout main -- themes` (o la carpeta que haga falta).

| Dato | Valor |
|---|---|
| Televisor | TCL, dispositivo `G13`, producto `G13_2K_GB`, 1 GB de RAM |
| Sistema | Google TV 14 (SDK 34), `UKN2.241110.001`, compilación `AU13` |
| Mando | Bluetooth `BT_RC813A_B1` |
| Limpieza aplicada | 30 de diciembre de 2026, comprobada tras reiniciar |

## Qué hay aquí

| Ruta | Para qué |
|---|---|
| [`work/tcl-g13/debloat.txt`](work/tcl-g13/debloat.txt) | La lista aplicada a este TV. **No la muevas ni la renombres**: el registro de restauración va ligado a su ruta. |
| [`launcher/`](launcher/) | La pantalla de inicio. Sus ajustes están en [`config.xml`](launcher/app/src/main/res/values/config.xml). |
| [`tools/`](tools/) | Conectar, desactivar, restaurar, comprobar y compilar. |
| [`examples/tcl-43s5k/debloat.txt`](examples/tcl-43s5k/debloat.txt) | Notas de otros TCL G13 con este mismo firmware. Solo referencia. |
| [`docs/devices/tcl-32s5k-g13.md`](docs/devices/tcl-32s5k-g13.md) | Notas sobre encendido, reinicio y teclas en la placa G13. |
| [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md) | Problemas conocidos. Algunos enlaces apuntan a archivos que solo están en `main`. |

**Solo en el PC, nunca en git** (contienen datos privados): `backup/`, `shots/`, `tools/adbkey/` y la carpeta
`.cleanyourtv` de tu usuario de Windows, que guarda el estado original del TV. Haz una copia de `backup/` y
`.cleanyourtv`: sin ese registro la restauración no sabe qué estaba activo antes.

## Preparar el PC (una vez)

Hacen falta Python 3 y Docker Desktop.

```powershell
python -m venv tools\venv
tools\venv\Scripts\python.exe -m pip install -r tools\requirements.txt
```

## Conectar

1. En el TV: Ajustes → Sistema → Opciones para desarrolladores → **Depuración USB**. En este modelo basta para abrir
   el puerto 5555 por Wi-Fi.
2. En el PC, y acepta el aviso que sale en el TV:

```powershell
$env:TV_HOST = '<IP del TV>'
tools\venv\Scripts\python.exe -I tools\tv.py --probe
```

## Tareas habituales

**Después de una actualización de firmware**, mira qué se deshizo (no cambia nada):

```powershell
tools\venv\Scripts\python.exe -I tools\check.py work\tcl-g13\debloat.txt
```

Para volver a aplicarlo, añade `--fix`.

**Cambiar la lista:** edita `work\tcl-g13\debloat.txt` y aplícala:

```powershell
powershell -ExecutionPolicy Bypass -File tools\disable.ps1 -TvHost <IP del TV> work\tcl-g13\debloat.txt
```

**Cambiar el launcher:** edita `config.xml`, compila e instala. Usa siempre `-HomeKeyService`: sin él dejan de
funcionar el engranaje y el botón TV.

```powershell
powershell -ExecutionPolicy Bypass -File tools\docker-build.ps1
$env:SKIP_BUILD = '1'; powershell -ExecutionPolicy Bypass -File launcher\build-and-install.ps1 -TvHost <IP del TV> -HomeKeyService
```

No borres el volumen de Docker `cleanyourtv-gradle`: guarda la clave con la que se firma el launcher, y con otra clave
el TV rechaza la actualización ([detalles](tools/docker-build.md#the-signing-key)).

**Volver al estado original:**

```powershell
powershell -ExecutionPolicy Bypass -File tools\restore.ps1 -TvHost <IP del TV> work\tcl-g13\debloat.txt -Stock com.google.android.apps.tv.launcherx
```

El registro también va ligado a la IP que tenía el TV el día de la limpieza. Si cambió, no restaures a ciegas: el script
avisa y nombra el archivo que corresponde.

**Al terminar, cierra el acceso:** apaga la Depuración USB, reinicia el TV y comprueba que responde `is closed`:

```powershell
tools\venv\Scripts\python.exe tools\adb-closed.py <IP del TV>
```

## Lo que se sabe de este televisor

- **Asistente de voz (`com.google.android.katniss`)**: se puede desactivar, pero `com.mediatek.wwtv.tvcenter` lo
  reactiva en cada arranque. Esa app reproduce HDMI y antena, así que no se toca. Por eso está comentado en la lista.
- **`com.tcl.ttvs`** lleva las actualizaciones de firmware y también analítica de TCL. Se conserva por elección.
- **Volumen:** con el servicio de teclas activo, para subirlo seguido hay que dar un toque y luego mantener pulsado
  (`volume_pauses_filter`).
- **Chromecast** funciona con el asistente de configuración y el Inicio de Google TV desactivados.

| Botón | Tecla | Qué hace ahora |
|---|---|---|
| Engranaje | 83 | Ajustes (`settings_key_keycodes`) |
| TV | 172, scancode 365 | TV en vivo (`app_keys`) |
| Web | 4020, scancode 456 | Nada (`4020:ignore`). Antes abría el navegador de TCL |
| Entradas | 178, scancode 471 | Panel de entradas de TCL (`com.tcl.suspension`) |

## Licencia

MIT, ver [`LICENSE`](LICENSE). Proyecto original de [Gathin23](https://github.com/Gathin23/cleanyourtv). Las licencias de
la tipografía y los iconos están en `launcher/`.
