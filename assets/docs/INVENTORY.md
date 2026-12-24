# Inventario documental

## Resumen

El repositorio contiene **15 archivos documentales originales**: 13 imágenes PNG y 2 documentos PDF. Los PNG originales se encuentran en `assets/img/raw/` y los PDF en `assets/docs/`.

La revisión visual permite agruparlos provisionalmente en 12 unidades documentales. Las fechas visibles abarcan el período 1998–2026. Se distingue entre fechas de formación, examen, aprobación y emisión cuando la documentación permite hacerlo.

Los PNG son archivos de imagen individuales. Algunos documentos físicos pueden estar representados por más de una imagen: en particular, el certificado parcial de Ingeniería en Telecomunicaciones de la UNRC está dividido en dos fragmentos porque el original tiene tamaño Carta y fue escaneado con un equipo que admite hasta A4.

Además de los originales, el repositorio contiene una imagen derivada en formato WebP que reúne esos dos fragmentos del analítico. Los archivos derivados no reemplazan ni modifican las fuentes originales.

## Inventario por archivo

Las rutas son relativas a la raíz del repositorio. Cada fila representa un archivo original. Los títulos, instituciones y fechas proceden de la lectura visual, salvo las inferencias expresamente indicadas. La temática es una clasificación editorial preliminar.

| Ruta | Documento y tipo | Institución indicada | Fecha o período | Área | Calidad y observaciones |
|---|---|---|---|---|---|
| `assets/img/raw/scan_0001.png` | Curso de Desarrollo de Sitios Web y Plataformas Ecommerce con IA, constancia de asistencia | Universidad Popular de General Levalle | Septiembre–diciembre de 2024; 24 h; emisión 13/12/2024 | Desarrollo web, comercio electrónico, IA | Buena, texto claro; aparentemente una página |
| `assets/img/raw/scan_0002.png` | Taller de Empleabilidad, constancia de asistencia | Universidad Popular de General Levalle | Julio de 2024; 2 h; emisión 30/07/2024 | Empleabilidad | Buena; aparentemente una página |
| `assets/img/raw/scan_0003.png` | Curso de Programación Backend con PHP y Bases de Datos, constancia de aprobación | Universidad Popular de General Levalle | Mayo–noviembre de 2026; 60 h; emisión 30/11/2026 | Programación backend, bases de datos | Buena, incluye QR sin verificar; aparentemente una página |
| `assets/img/raw/scan_0004.png` | Curso de Programación Full Stack – Desarrollo Web Front-End, constancia de aprobación | Universidad Popular de General Levalle | Mayo–noviembre de 2025; 72 h; emisión 27/11/2025 | Desarrollo web, frontend | Buena; aparentemente una página |
| `assets/img/raw/scan_0005.png` | Curso de Programación en Python, constancia de aprobación | Universidad Popular de General Levalle | Agosto–octubre de 2024; 24 h; emisión 04/11/2024 | Programación | Buena; aparentemente una página |
| `assets/img/raw/scan_0006.png` | Inteligencia Artificial y Chat GPT, constancia de asistencia | Universidad Popular de General Levalle | Abril de 2024; 4 h; emisión 17/04/2024 | Inteligencia artificial | Buena; aparentemente una página |
| `assets/img/raw/scan_0007.png` | Preliminary English Test, certificado «Pass with Merit» | University of Cambridge Local Examinations Syndicate | Examen de noviembre de 1999; emisión no indicada | Inglés | Buena; probable anverso del conjunto relacionado con `scan_0008.png` |
| `assets/img/raw/scan_0008.png` | Información sobre exámenes Cambridge CPE, CAE, FCE, PET y KET; hoja informativa | University of Cambridge Local Examinations Syndicate, mencionada en el texto | Sin fecha visible | Inglés | Buena, letra pequeña; posible reverso de `scan_0007.png`, relación física no confirmada |
| `assets/img/raw/scan_0009.png` | Seminario «El sistema de telefonía celular en la Argentina», constancia de asistencia | Universidad Nacional de Río Cuarto, Facultad de Ingeniería; organizador C.E.I. | Seminario 13/06/2002; emisión 01/07/2002 | Telecomunicaciones | Buena, tipografía cursiva; aparentemente una página |
| `assets/img/raw/scan_0010.png` | Master Informática, certificado de curso | C.I.P., Centro Informático Privado | 120 h teórico-prácticas; emisión 22/09/1998 | Informática, ofimática y redes | Buena, firmas sobre texto inferior; aparentemente una página |
| `assets/img/raw/scan_0011.png` | Primer fragmento del certificado parcial de Ingeniería en Telecomunicaciones; incluye encabezado y parte de la tabla académica | Universidad Nacional de Río Cuarto, Facultad de Ingeniería | Asignaturas fechadas entre 2000 y 2007; emisión no visible en el fragmento | Formación universitaria, telecomunicaciones | Calidad media a buena; fragmento de una hoja física de tamaño Carta |
| `assets/img/raw/scan_0012.png` | Segundo fragmento del mismo certificado parcial; contiene la continuación de la tabla y el promedio general 7,31 | Universidad Nacional de Río Cuarto, Facultad de Ingeniería | Asignaturas fechadas entre 2000 y 2007; emisión no visible en el fragmento | Formación universitaria, telecomunicaciones | Calidad media; fragmento complementario de la misma hoja física de `scan_0011.png` |
| `assets/img/raw/scan_0013.png` | Hoja de certificación de firma y sellos, probablemente vinculada al certificado parcial | Universidad Nacional de Río Cuarto, Secretaría Académica | 26/02/2016 | Trámite académico | Calidad media, fondo intenso; asociación con el analítico inferida |

## PDF en `assets/docs/`

| Ruta | Documento y tipo | Institución indicada | Fecha | Área | Calidad y páginas |
|---|---|---|---|---|---|
| `assets/docs/Certificado-Guillermo-Cochrane-isldk7vu.pdf` | Certificado de asistencia al Curso de Iniciación al Desarrollo con IA, también denominado «Curso de Desarrollo con IA Gratis - El Nuevo Programador» | mouredev / BIG school | 07/10/2026; 4 h | Desarrollo con IA | Buena, texto claro; una página |
| `assets/docs/Guillermo Alejandro Cochrane.pdf` | Diploma de Programación Web Full Stack, curso completado | Digital House / Digital House Academy | Octubre de 2022 | Programación web full stack | Buena, texto claro; una página |

Ambos PDF se revisaron visualmente y se comprobó su número de páginas con `pdfinfo`. Las fechas se tomaron del contenido visible.

## Clasificación temática preliminar

- **Programación y desarrollo web:** `scan_0001`, `scan_0003`, `scan_0004`, `scan_0005` y el diploma de Digital House.
- **Inteligencia artificial:** `scan_0006`, también `scan_0001` y el certificado de mouredev / BIG school.
- **Empleabilidad:** `scan_0002`.
- **Idiomas:** `scan_0007` y `scan_0008`.
- **Telecomunicaciones y formación universitaria:** `scan_0009` y `scan_0011`–`scan_0013`.
- **Informática general:** `scan_0010`.

Los números abreviados remiten a los nombres completos de los archivos originales.

## Cronología

| Fecha | Formación o hito |
|---|---|
| 22/09/1998 | Master Informática, emisión |
| Noviembre de 1999 | Preliminary English Test, examen |
| 2000–2007 | Fechas de aprobación de asignaturas del certificado parcial de Ingeniería en Telecomunicaciones |
| 13/06/2002 | Seminario de telefonía celular; constancia emitida el 01/07/2002 |
| 26/02/2016 | Fecha de expedición y certificación visible en `scan_0013.png`, probablemente vinculada al analítico parcial |
| Octubre de 2022 | Programación Web Full Stack, Digital House |
| Abril de 2024 | Inteligencia Artificial y Chat GPT |
| Julio de 2024 | Taller de Empleabilidad |
| Agosto–octubre de 2024 | Programación en Python |
| Septiembre–diciembre de 2024 | Desarrollo de Sitios Web y Plataformas Ecommerce con IA |
| Mayo–noviembre de 2025 | Programación Full Stack – Desarrollo Web Front-End |
| Mayo–noviembre de 2026 | Programación Backend con PHP y Bases de Datos |
| 07/10/2026 | Iniciación al Desarrollo con IA, mouredev / BIG school |

## Duplicados y relaciones documentales

- Los 13 PNG originales tienen distintos valores SHA-256. No se detectaron duplicados binarios.
- `scan_0007.png` y `scan_0008.png` comparten institución y temática. La segunda imagen parece contener información complementaria o el reverso del certificado PET. La relación física no está confirmada.
- `scan_0011.png` y `scan_0012.png` **no son documentos independientes ni duplicados**. Son dos fragment