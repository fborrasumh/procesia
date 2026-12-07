# ProcesIA

Convierte un proceso de oficina en una app propia, probada y sin IA al usarla. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/procesia/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24949851.svg)](https://doi.org/10.5281/zenodo.24949851)

**Idiomas:** español (por defecto), inglés y portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

1. **Proceso.** Describes un proceso que repites y pegas unas filas de cada tabla que usa (desde Excel o un CSV). Trae seis encargos de ejemplo con datos ficticios: facturas vencidas y recordatorios, certificados de asistencia, cruce de facturas con cobros, cartas a clientes, inscripciones duplicadas y pedido por stock mínimo.
2. **Ficha.** La IA propone, en lenguaje normal, las reglas, los datos que pedirá la app, los resultados (tablas o documentos) y de 2 a 4 casos de prueba con lo que debe salir. Todo es editable. El código comprueba que las tablas de los casos tienen las columnas de tus muestras y que cada resultado se prueba en algún caso.
3. **Prueba.** La IA escribe la función `procesar(entrada)`. El código la rechaza si usa la red, la página, el almacenamiento o ejecuta texto como código; si no, la ejecuta con cada caso en un marco aislado (sin mismo origen ni conexiones, con 5 s de límite) y compara el resultado con lo esperado celda a celda. Si algún caso falla, se pide un arreglo a la IA con las diferencias; quien decide si un caso pasa es la comparación, no la IA.
4. **Tu app.** Descargas un único HTML que funciona con doble clic, sin internet y sin IA (su política de seguridad impide cualquier conexión). Se usa pegando celdas desde Excel o abriendo un CSV; saca tablas (CSV o copiar a Excel) y documentos (Word). También se guarda la ficha (JSON, para cambiar la app más adelante) y una ficha en Word para documentar el proceso.

El ejemplo (facturas vencidas) funciona sin clave: trae ficha, casos y código, y las pruebas se ejecutan de verdad.

## Cómo se usa la IA

Con una clave de OpenAI, Google Gemini o Anthropic Claude (en el curso PymIA la facilita la empresa). Se guarda solo en el navegador. Una ficha son una llamada; cada versión del código, una (y una más si hace falta un arreglo automático).

## Privacidad

Se guarda en el navegador: el proceso, las tablas de muestra, la ficha, el código y las pruebas. Sale hacia el proveedor de IA: la descripción, las cabeceras y hasta seis filas de cada tabla, y después la ficha con los casos, con correos, DNI y teléfonos enmascarados (los nombres no). Antes del primer envío se muestra lo que sale. Mejor con datos inventados. La app descargada no envía nada.

## Límites

- Solo procesos de reglas que se pueden calcular: no interpreta texto libre ni decide con criterio.
- No lee ficheros .xlsx: hay que pegar las celdas o guardar como CSV.
- Pasar los casos de prueba no garantiza que acierte en todo: los casos los propone la IA y los revisa la persona; conviene comprobar los resultados las primeras veces.
- Probado con IA simulada (incluido un código que intenta usar la red y otro con un error de límite); no probado aún con una clave real.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche) · ORCID [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573) · Licencia MIT


## Cómo citar

Borrás Rocher, F. (2026). *ProcesIA* (versión 1.0.0) [Software]. Universidad Miguel Hernández de Elche. https://doi.org/10.5281/zenodo.24949851

El DOI es el de concepto: apunta siempre a la última versión.
