# Bajar Subtítulos ESP (app): instrucciones para agentes

App de escritorio para Windows y Linux, en Python y PySide6, que baja subtítulos en castellano. La estructura, las
pruebas y cómo se publica están explicadas en la sección «Desarrollo» de `README.md`: léela antes de cambiar código.

## Órdenes

En WSL no existe la orden `python`, y el `python3` del sistema no tiene las dependencias. Se usan estos entornos:

```bash
scripts/linux.sh entorno          # una vez: crea .venv
scripts/linux.sh pruebas          # pruebas en Linux, sin ventanas
scripts/linux.sh python -I -m unittest discover -s tests -p test_nucleo.py -k <nombre>   # solo algunas
scripts/linux.sh python -I bajar_subs.py "<carpeta o vídeo>" --dry-run                   # línea de comandos
scripts/windows.sh entorno        # una vez: entorno de Windows, desde WSL
scripts/windows.sh app --demo     # la app con resultados inventados, sin red
scripts/windows.sh python -I -m unittest discover -s tests   # todas las pruebas
```

## Reglas

- **Núcleo compartido con la skill:** `subtitulos/`, `tests/esperado/`, `test_nucleo.py`, `test_seguridad.py` y
  `test_traducir.py` se cambian aquí y se copian tal cual al repositorio de la skill (`bajar-subtitulos-esp`).
  `bajar_subs.py` es distinto en cada uno. El remoto `upstream` es la skill: no se le hace push.
- **La salida de la línea de comandos no cambia:** `tests/test_nucleo.py` exige que sea exactamente la de
  `tests/esperado/`.
- **Capas:** `app/` es la interfaz (Qt); `subtitulos/`, el núcleo, sin Qt y, salvo `nucleo.py`, solo con la biblioteca
  estándar. Lo que depende del sistema va en `app/plataforma/`.
- **Textos:** en castellano dentro de `tr('…')` o `N_()`, con `{campos}` y no f-strings, y su traducción en
  `subtitulos/en.py`.
- **Actualizador:** no cambies la clave pública de `app/firma.py`: las apps instaladas dejarían de actualizarse.
- **CHANGELOG:** cada versión va en `CHANGELOG.md` y en `CHANGELOG.en.md`, con `[Windows]` o `[Linux]` delante de lo que
  solo afecta a un sistema.
- **Repositorio público:** sin datos personales, rutas del equipo ni títulos de vídeos reales. `privado/` no se sube.
- **Commits, etiquetas y push,** solo si el usuario los pide. Una etiqueta `vX.Y.Z` publica una versión.
