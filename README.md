# Ranking de Go de Chile

Calcula y publica el ranking de Go (Baduk, Weiqi) de Chile. Está en
**[kamelotusky.github.io/Ranking-Go-Chile](https://kamelotusky.github.io/Ranking-Go-Chile/)**.

Aquí están los resultados de torneos y ligas desde 2009 y el programa que los procesa. Con cada cambio en `main`, GitHub
calcula el rating con la fórmula de la Federación Europea de Go (EGF, versión 2021) y publica la página. Sin servidor ni
base de datos.

Hay una copia de la página en [Cloudflare](https://ranking-go-chile-v2.kamelotusky.workers.dev/), que se arma con estos mismos
archivos.

La página incluye el ranking, el progreso de cada jugador, comparación, calculadora, torneos, ligas, 9x9, otros
campeonatos, fotos y descargas en PDF.

¿Encontraste un error o falta un torneo? Escribe a kamelotusky@gmail.com.

## Cargar un torneo

1. Descarga `plantillas/partidas.csv`, ábrelo en Excel y escribe una fila por partida:

   ```
   torneo;fecha;blancas;negras;handicap;ganador;rango_blancas;rango_negras
   Copa Apertura;2027-03-13;Ana Rojas;Luis Soto;0;B;1k;3k
   Copa Apertura;2027-03-13;Luis Soto;Eva Diaz;0;N;3k;2k
   ```

   `B` = ganó Blancas, `N` = ganó Negras, `E` = empate. **Ojo:** B es Blancas, no *Black*.
2. Guárdalo como «CSV UTF-8», con otro nombre, por ejemplo `2027-03-13_copa-apertura.csv`.
3. En GitHub, entra a la carpeta `torneos/`, pulsa **Add file → Upload files**, arrastra el archivo y guarda.
4. En un par de minutos la página está actualizada.

Si algo está mal, la ejecución queda en rojo, el error dice el archivo y la línea, y **la página sigue como estaba**.

Las posiciones finales, ligas, países, fotos y correcciones se explican en [docs/archivos.md](docs/archivos.md).

### ¿Usas OpenGotha?

Es más fácil: exporta el torneo en el formato de la EGD (`.h9`) y sube ese archivo a `torneos/`. Trae las partidas, las
posiciones y los rangos, así que no hay que llenar ninguna planilla. Los detalles están en
[docs/archivos.md](docs/archivos.md#torneos-en-formato-egd-h9).

## Usarlo en un computador

No es obligatorio, pero sirve para revisar antes de subir. Solo necesita Python 3.10 o superior; para achicar
fotos, además, `python -m pip install pillow`.

En Windows basta con abrir **`actualizar.bat`** con doble clic. En Mac o Linux, `./actualizar.sh`.

| Comando | Qué hace |
|---|---|
| `python main.py revisar` | Busca errores sin guardar nada |
| `python main.py actualizar --abrir` | Calcula todo, arma la página y la abre |
| `python main.py ranking --nacionales --meses 24` | Muestra el ranking en la terminal |
| `python main.py jugador "Ana Rojas"` | Muestra el progreso de un jugador |
| `python main.py exportar "Copa Apertura"` | Guarda un torneo en el formato de la EGD (`.h9`) |
| `python main.py renombrar "Ana Roja" "Ana Rojas"` | Cambia un nombre en todos los archivos |
| `python main.py --carpeta ejemplo actualizar --abrir` | Lo mismo, con el país de ejemplo |

## Ten en cuenta

- **Todo lo que se sube es público**, también los archivos CSV. No escribas documentos de identidad, teléfonos,
  correos ni direcciones de jugadores, y publica solo fotos de personas que lo autorizaron.
- El nivel inicial de cada jugador es el rango que declaró en su primer torneo cargado, salvo los corregidos en
  `ajustes.csv`.
- La carpeta `ejemplo/` tiene un país inventado. La usan las pruebas automáticas.
- Para otro alojamiento (Cloudflare Pages, Netlify), ejecuta `actualizar` y sube la carpeta `publicar/`.

## Documentación

- [docs/archivos.md](docs/archivos.md): cada archivo, sus columnas y ejemplos.
- [docs/funcionamiento.md](docs/funcionamiento.md): cómo se calcula, qué torneos cuentan, avisos y problemas frecuentes.

## Autoría y licencia

Creado por Francisco González (Kamelotusky). Licencia [MIT](LICENSE): se puede usar, copiar y modificar, conservando el
aviso de autoría.
