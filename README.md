# Atlas del ojo 3D

Atlas interactivo de oftalmología para estudiar para el final: un ojo en 3D (Three.js) con corte sagital, órbita, músculos y vía óptica, donde cada parte se puede tocar, ocultar o aislar.

- **Fichas por estructura** con lo de cuatro materiales: el resumen de Vitellini como base, más los aportes de Caballero–Bustamante, del «Resumen de Oftalmo» (con sus preguntas de examen) y las referencias de página del manual CTO.
- **Tarjetas al pasar el mouse** con qué es cada parte, datos clave, una perla de examen y en qué páginas de cada resumen aparece.
- **Panel «Piezas»** para ocultar, aislar, deshacer y filtrar partes del modelo (atajos `H`, `I`, `U`, `M`).
- **Buscador** (tecla `/`) en fichas, patologías, aportes y preguntas, y en el texto de las páginas de los tres resúmenes.
- **Lector** con las páginas de los tres resúmenes y búsqueda en todos a la vez.

Sitio estático: abrir `index.html` con cualquier servidor (por ejemplo `python -m http.server`).

## Archivos
- `index.html`: página, estilos y escena 3D.
- `contenido.js`: fichas basadas en Vitellini.
- `extra_c*.js`, `extra_r*.js`, `extra_o.js`: aportes de los otros materiales (el manual CTO solo se cita por página).
- `tips.js`: contenido de las tarjetas de cada parte.
- `p/`, `p_c/`, `p_r/` y `texto*.json`: páginas y texto de los resúmenes para el lector y la búsqueda.
