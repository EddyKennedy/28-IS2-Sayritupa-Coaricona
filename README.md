# Préstamos de equipos - Ingeniería de Software II

Aplicación web estática desarrollada para la actividad individual de aseguramiento de calidad de software del curso de Ingeniería de Software II.

El sistema permite gestionar préstamos de equipos tecnológicos mediante una interfaz sencilla. La aplicación funciona completamente del lado del cliente utilizando HTML5, CSS3 y JavaScript, sin requerir servidor ni base de datos. La información se almacena temporalmente en el navegador mediante `localStorage`.

---

# Funcionalidad del sistema

La aplicación permite:

- Registrar préstamos de equipos tecnológicos.
- Validar campos obligatorios del formulario.
- Validar que la fecha de devolución no sea anterior a la fecha de préstamo.
- Controlar la disponibilidad de equipos para evitar préstamos simultáneos.
- Registrar devoluciones de equipos.
- Visualizar los préstamos registrados.
- Mantener la información almacenada en el navegador mediante `localStorage`.

---

# Mejora implementada - Ficha 28

## Nombre de la mejora

**Exportación CSV de préstamos registrados**

---

## Descripción

Se implementó una nueva funcionalidad que permite exportar los registros de préstamos almacenados en el sistema mediante un archivo con formato CSV.

La mejora incorpora un botón denominado **"Exportar CSV"**, ubicado en la sección de préstamos registrados, el cual permite descargar la información de los préstamos existentes.

El archivo generado contiene los siguientes encabezados:

- Equipo.
- Solicitante.
- Fecha de préstamo.
- Fecha de devolución.
- Estado.

Cuando existen registros, el sistema genera automáticamente el archivo:



Si no existen préstamos registrados, el sistema informa al usuario que no existen datos disponibles para exportar y evita generar archivos vacíos.

---

# Tecnologías utilizadas

- HTML5
- CSS3
- JavaScript ES6
- LocalStorage
- Formato CSV

---

# Archivos principales

| Archivo | Descripción |
|---|---|
| index.html | Contiene la estructura de la aplicación y el botón de exportación CSV. |
| style.css | Define el diseño visual y estilos de la interfaz. |
| app.js | Contiene la lógica del sistema, validaciones, almacenamiento local y generación del archivo CSV. |
| README.md | Documentación del proyecto. |

---

# Criterios de aceptación cumplidos

✅ El sistema permite descargar los préstamos registrados en formato CSV.

✅ El archivo exportado contiene encabezados descriptivos.

✅ La exportación incluye la información principal de cada préstamo.

✅ Cuando existen registros, se genera correctamente el archivo `prestamos.csv`.

✅ Cuando no existen registros, el sistema muestra un mensaje indicando que no hay datos disponibles para exportar.

---

# Casos de prueba de la mejora

## CP-01: Caso válido - Exportación con registros

| Campo | Descripción |
|---|---|
| Datos de entrada | Registrar un préstamo con los siguientes datos: Equipo: Laptop Lenovo (EQ-01). Solicitante: Edison Antony Sayritupa. Fecha de préstamo: 30/07/2026. Fecha de devolución: 31/07/2026. |
| Acción realizada | Presionar el botón "Exportar CSV". |
| Resultado esperado | El sistema genera un archivo llamado `prestamos.csv` con los encabezados correspondientes y la información del préstamo registrado. |
| Resultado obtenido | El sistema descargó correctamente el archivo `prestamos.csv` mostrando los datos del préstamo registrado. |
| Estado | Aprobado |

---

## CP-02: Caso inválido - Exportación sin registros

| Campo | Descripción |
|---|---|
| Datos de entrada | No existen préstamos registrados en el sistema. |
| Acción realizada | Presionar el botón "Exportar CSV". |
| Resultado esperado | El sistema debe informar que no existen datos disponibles y no debe generar ningún archivo CSV vacío. |
| Resultado obtenido | El sistema mostró el mensaje: "No hay datos disponibles para exportar." y no realizó ninguna descarga. |
| Estado | Aprobado |

---

# Evidencias

Se incluyen capturas de pantalla correspondientes a:

- CP-01: Exportación correcta del archivo CSV con registros.
- CP-02: Validación cuando no existen datos para exportar.

---

# Autor

**Edison Antony Sayritupa Coaricona**

Curso:

**Ingeniería de Software II**

Actividad:

**Actividad Final Individual**

Ficha asignada:

**Ficha 28 - Exportación CSV**

---

# Entrega

Repositorio GitHub:
