<p align="center">
  <img src="assets/logo.svg" alt="BloodPDF" width="560">
</p>

<p align="center">
  Un lector de PDF escrito en <a href="https://blood-lang.org">Blood</a>.<br>
  Abre el fichero, interpreta cada página y la dibuja píxel a píxel.
</p>

BloodPDF nació para competir en [PDF arena](https://pdf-arena.com/), donde los lectores se miden con
PDFs pensados para tumbarlos. Es un único binario de 1,3 MB que en macOS solo enlaza con la librería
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
{"paso":"motor","nombre":"BloodPDF","version":"0.1.0"}
{"paso":"abrir","s":0.000044,"paginas":1}
{"paso":"pagina","n":1,"s":0.001510,"pt":[810.000,180.000],"px":[1000,222]}
```

Para tus propios PDFs, pide las páginas que quieras de una vez:

```sh
./bloodpdf fichero.pdf LADO_PX PREFIJO PAGINA [PAGINA...]
```

Si una página falla, su línea trae un campo `error` y el resto se dibuja igual.

## Resultados en la arena

Medidos en local con el adaptador de la arena, en un Apple M3 Pro con 18 GB:

| Prueba | Qué mide | Resultado |
|---|---|---|
| Conformidad | Funciones del estándar que dibuja bien | 56 de 56 |
| Estabilidad | PDFs maliciosos que aguanta sin caerse | 37 de 37 |
| Fuzzing | Ficheros corruptos al azar que aguanta | 150 de 150 |
| Monstruos | Sesiones extremas que termina a tiempo | 16 de 16 |

La conformidad corresponde al corpus del 22 de diciembre de 2026. El día 23 la arena añadió doce
pruebas, siete de ellas de JBIG2, que BloodPDF todavía no lee.

Terminar no es ganar: en casi todos los monstruos hay lectores más rápidos. Los tiempos, la memoria y
la comparación con el resto están en [BENCHMARKS.md](BENCHMARKS.md).

## Qué entiende

- **Compresión:** Flate, LZW, RunLength, ASCIIHex, ASCII85, CCITT G3 y G4, y JPEG.
- **Color:** Gray, RGB, CMYK, Lab, Indexed, Separation y DeviceN.
- **Dibujo:** sombreados de los tipos 1 a 7, patrones, guiones, recortes, transparencia, modos de
  fusión y máscaras suaves.
- **Texto:** TrueType y Type0 con sus contornos reales, Type3 y CMaps embebidos.
- **Documento:** capas opcionales, anotaciones con apariencia propia, CropBox y cifrado RC4 y AES-128.

## Qué le falta

- **Tipografía fina:** las fuentes CFF, Type1 y las 14 estándar se dibujan como cajas, no como letras.
  Un PDF que dependa de ellas no se podrá leer.
- **Filtros:** JPEG 2000 (JPX) y JBIG2.
- **Contraseñas:** no abre documentos que pidan contraseña de usuario.
- **Transparencia:** los grupos no aislados con mezclas complejas pueden salir mal.
- **Memoria:** `gigapixel`, una imagen de más de 6 GB sin comprimir, necesita unos 6 GB de RAM.
- **Extracción de texto:** solo dibuja, no copia ni busca.

## Cómo está hecho

Un PDF recorre el código en este orden:

| Fichero | Qué hace |
|---|---|
| [`main.blood`](main.blood) | Lee los argumentos, emite el JSON y escribe los PPM |
| [`pdfsrc/`](pdfsrc) | Analiza el fichero: objetos, tablas xref, páginas y descifrado |
| [`pdfutil.blood`](pdfutil.blood), [`ccitt.blood`](ccitt.blood) | Descomprimen los streams |
| [`interp.blood`](interp.blood) | Ejecuta el contenido de la página: estado gráfico, texto, imágenes y capas |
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

[MIT](LICENSE). `pdfsrc/` deriva de `pkg/pdf`, © 2026 Anomaly, también con licencia MIT.
