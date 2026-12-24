<p align="center">
  <img src="assets/logo.svg" alt="BloodPDF" width="560">
</p>

<p align="center">
  Un lector de PDF escrito en <a href="https://blood-lang.org">Blood</a>.<br>
  Abre el fichero, interpreta cada página y la dibuja píxel a píxel.
</p>

BloodPDF nació para competir en [PDF arena](https://pdf-arena.com/), donde los lectores se miden con
PDFs pensados para tumbarlos. Es un único binario de 2,2 MB que en macOS solo enlaza con la librería
del sistema.

El logo también es suyo: la mitad derecha de la gota y las letras «pdf» son los píxeles que devuelve
`bloodpdf` al dibujar [`assets/logo.pdf`](assets/logo.pdf) a 81 px de ancho.

## Pruébalo

Necesitas [Blood](https://github.com/anomalyco/blood) 0.0.19.

```sh
git clone https://github.com/ikurotime/blood-pdf.git
cd blood-pdf
blood build -o bloodpdf
./bloodpdf assets/logo.pdf 1000 /tmp/salida 1
```

El último comando dibuja la página 1 del logo, con el lado mayor a 1000 px, en `/tmp/salida_p1.ppm`.
Por la salida estándar va contando lo que hace, un JSON por línea:

```json
{"paso":"motor","nombre":"BloodPDF","version":"0.2.0"}
{"paso":"abrir","s":0.000044,"paginas":1}
{"paso":"pagina","n":1,"s":0.001510,"pt":[810.000,180.000],"px":[1000,222]}
```

Para tus propios PDFs, pide las páginas que quieras de una vez:

```sh
./bloodpdf fichero.pdf LADO_PX PREFIJO PAGINA [PAGINA...]
```

Si un elemento de la página está dañado (una imagen, una fuente, una orden), se salta y el resto se
dibuja. La línea lo cuenta: `"omitidos":1,"motivo":"JBIG2Decode failed"`. Si falla la página entera,
trae un campo `error` y las demás páginas se dibujan igual.

## Resultados en la arena

Medidos en local con el adaptador de la arena, en un Apple M3 Pro con 18 GB:

| Prueba | Qué mide | Resultado |
|---|---|---|
| Conformidad | Funciones del estándar que dibuja bien | 68 de 68 |
| Estabilidad | PDFs maliciosos que aguanta sin caerse | 74 de 74 |
| Fuzzing | Ficheros corruptos al azar que aguanta | 150 de 150 |
| Páginas corrientes | Páginas normales que salen como en los lectores de referencia | 176 de 224 |
| Monstruos | Sesiones extremas que termina a tiempo | 16 de 16, con una mediana de 0,27 s |

Medido el 24 de diciembre de 2026, con las pruebas de la arena en el commit `3edd24f`.

Terminar no es ganar: en casi todos los monstruos hay lectores más rápidos. Los tiempos, la memoria y
la comparación con el resto están en [BENCHMARKS.md](BENCHMARKS.md).

## Qué entiende

- **Compresión:** Flate, LZW, RunLength, ASCIIHex, ASCII85, CCITT G3 y G4, JBIG2, JPEG y JPEG 2000 (JPX/JP2).
- **Color:** Gray, RGB, CMYK, Lab, Indexed, Separation y DeviceN.
- **Dibujo:** sombreados de los tipos 1 a 7, patrones, guiones, recortes, transparencia, todos los
  modos de fusión ISO 32000 y máscaras suaves; imágenes de 1 bit con relleno de fila correcto.
- **Texto:** TrueType, CFF/Type1 incrustadas y Type0 con contornos reales, Type3 y CMaps embebidos;
  las letras acentuadas compuestas, los mapas de caracteres de TrueType y las 14 fuentes estándar.
- **Fuentes sin incrustar:** se dibujan con las del sistema (Helvetica, Times, Courier, Symbol y
  ZapfDingbats en macOS; Liberation en Linux), que solo se leen si la página las usa. También el chino,
  el japonés y el coreano, en horizontal y en vertical (en Linux, con Noto CJK o WenQuanYi).
- **Documento:** capas opcionales, anotaciones con apariencia propia, CropBox y cifrado RC4 y AES-128.

## Qué le falta

- **Páginas corrientes:** salen mal las líneas de puntos redondos, los degradados que usan solo un tramo de su
  función y parte de las mallas recortadas y de los escaneos enormes. Es lo que más puntos cuesta en la arena.
- **Fuentes de reserva:** si el sistema no tiene la fuente, el texto sale como cajas. Pasa lo mismo con
  las fuentes asiáticas sin incrustar que usan códigos antiguos (GBK, Shift-JIS…) o no traen `ToUnicode`.
- **Linux:** las rutas de fuentes de Linux están puestas, pero sin probar.
- **Tipografía fina:** algunos detalles avanzados de CFF/Type1 (seac, flex de Type1) son aproximados.
- **JPEG 2000:** casos avanzados como múltiples tiles/partes, órdenes de progresión distintos de LRCP o `COC`.
- **Contraseñas:** no abre documentos que pidan contraseña de usuario.
- **Transparencia:** los grupos no aislados con mezclas complejas pueden salir mal.
- **Memoria:** los PDFs más extremos pasan de 2 GB de memoria residente, aunque las imágenes Flate enormes
  se reducen por zonas sin materializar los gigabytes descomprimidos.
- **Extracción de texto:** solo dibuja, no copia ni busca.

## Cómo está hecho

Un PDF recorre el código en este orden:

| Fichero | Qué hace |
|---|---|
| [`main.blood`](main.blood) | Lee los argumentos, emite el JSON y escribe los PPM |
| [`pdfsrc/`](pdfsrc) | Analiza el fichero: objetos, tablas xref, páginas y descifrado |
| [`pdfutil.blood`](pdfutil.blood), [`parflate.blood`](parflate.blood), [`ccitt.blood`](ccitt.blood) | Descomprimen los streams; `parflate` infla los grandes en paralelo |
| [`interp.blood`](interp.blood) | Ejecuta el contenido de la página: estado gráfico, texto, imágenes y capas |
| [`vecrun.blood`](vecrun.blood), [`dots.blood`](dots.blood), [`bigimage.blood`](bigimage.blood) | Atajos en paralelo para el contenido vectorial muy largo, los puntos sueltos y las imágenes gigantes |
| [`sysfonts.blood`](sysfonts.blood), [`glyphnames.blood`](glyphnames.blood) | Buscan en el sistema las fuentes que el PDF no trae |
| [`func.blood`](func.blood), [`fastfunc.blood`](fastfunc.blood) | Evalúan funciones PDF, colores y sombreados; `fastfunc` acelera con SIMD las PostScript más pesadas |
| [`raster.blood`](raster.blood) | Convierte los trazados en píxeles, en bandas paralelas, y compone la transparencia |

`pdfsrc/` parte de `pkg/pdf`, el paquete de PDF de Blood, con el cifrado añadido. La única dependencia
es `pkg/image`, también de Blood, para los JPEG.

## Desarrollo

```sh
blood check
blood test
```

`blood lint` sin argumentos también revisa `pkg/image`. Para ver solo los avisos de este repo:

```sh
blood lint *.blood pdfsrc/*.blood pdfsrc/parse/*.blood
```

<details>
<summary><strong>Añadirlo a una copia local de PDF arena</strong></summary>

<br>

1. Clona este repo en `lectores/blood-pdf`, dentro del de la arena.
2. Crea `medir/contrincantes/bloodpdf.json`:

   ```json
   {
     "id": "bloodpdf",
     "orden": 99,
     "nota": "motor propio en Blood",
     "autor": "ikurotime",
     "repo": "https://github.com/ikurotime/blood-pdf",
     "comando": "estandar"
   }
   ```

3. Añade la receta a `compilar()`, en `medir/arena.py`:

   ```python
   trabajos.append(('bloodpdf', ['sh', '-c',
       shlex.join(['cd', os.path.join(LECT, 'blood-pdf')]) + ' && ' +
       shlex.join(['blood', 'build', '-o', os.path.join(BIN, 'bloodpdf')])]))
   ```

</details>

## Licencia

[MIT](LICENSE). Hay partes que vienen de `pkg/pdf` (MIT), pdf.js (Apache-2.0) y Anacleto (MIT): están
en [TERCEROS.md](TERCEROS.md).
