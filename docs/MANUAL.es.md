# SINDEN Nesting Optimizer — Manual de usuario

> Guía completa para anidar piezas DXF de forma libre sobre láminas de corte láser y plasma

SINDEN Nesting Optimizer es una aplicación de escritorio para anidar piezas DXF de forma libre sobre láminas metálicas para corte CNC láser o plasma. Funciona 100 % sin conexión, sin inicio de sesión ni telemetría, y genera archivos DXF listos para máquina, reportes PDF de taller, listados de piezas con miniaturas, imágenes PNG/SVG y etiquetas con código QR.

## Tabla de contenido

1. [Primeros pasos y distribución de la pantalla](#getting-started)
2. [Importar y gestionar piezas DXF](#dxf-parts)
3. [Láminas, unidades y pulgadas en fracciones](#sheets-units)
4. [Panel Opciones de anidado (columna izquierda)](#nesting-options)
5. [Ventana Configuración — Pestañas General y Rendimiento](#settings-general)
6. [Ventana Configuración — Pestaña Optimización (reglas y lámina)](#settings-optimization)
7. [Microuniones y corte compartido automático](#microjoints-common-line)
8. [Diagrama interactivo, candados y resumen de resultados](#diagram-summary)
9. [Exportación (DXF, PDF, imágenes y etiquetas QR)](#export-labels)
10. [Proyectos, barra superior, diagnóstico, Acerca de y apoyo](#projects-settings)
11. [Atajos de teclado y solución de problemas](#shortcuts-troubleshooting)

---

<a id="getting-started"></a>
## 1. Primeros pasos y distribución de la pantalla

Conoce el espacio de trabajo en tres columnas, los botones principales y el flujo completo desde DXF hasta corte CNC.

### Espacio de trabajo en tres columnas

La ventana principal se organiza en tres columnas ajustables. Puedes plegar cualquiera de los paneles laterales en cualquier momento para darle todo el espacio al diagrama de láminas.

Arrastra los divisores verticales para ajustar el ancho de cada columna, o haz doble clic sobre un divisor para devolverlo a su ancho original.

- Columna izquierda (Entradas): paneles plegables para piezas DXF, láminas disponibles y opciones de anidado.
- Columna central (Diagrama): vista a escala con contornos reales, agujeros, piezas anidadas dentro de huecos, sobrantes aprovechables, márgenes, cotas, cintas informativas, inspector en vivo, leyenda de colores y barra de herramientas.
- Columna derecha (Resumen): barra gráfica de aprovechamiento, pestañas Total y Configuración, más la lista de Piezas sin colocar con enlaces directos a la tabla.

### Indicador de cambios sin guardar y flujo rápido

Junto al nombre del proyecto arriba a la izquierda aparece un indicador visual siempre que haya cambios sin guardar, y desaparece al guardar. Un trabajo habitual de taller se completa en cuatro pasos:

- Carga archivos DXF o una carpeta completa de DXF (o pulsa «Cargar caso de ejemplo» para explorar el programa con piezas de muestra).
- Revisa cantidades, medidas de lámina, separación, margen al borde y reglas de giro.
- Pulsa Calcular. Mientras el motor busca, verás en vivo los acomodos intermedios; si uno ya te sirve, pulsa «Usar este» para detener antes y quedarte con él.
- Exporta los DXF listos para tu máquina CNC, además de reportes PDF de taller, listados con miniaturas, imágenes PNG/SVG o etiquetas QR.

> **Consejo:** Cada proyecto corresponde a un solo espesor de material. Usa la etiqueta opcional de cada lámina (p. ej. HR 3.0 mm) para identificar material y espesor en pantalla y en el PDF.

---

<a id="dxf-parts"></a>
## 2. Importar y gestionar piezas DXF

Carga archivos DXF, carpetas o datos desde hojas de cálculo, entiende los avisos del lector y domina los menús de tabla y fila.

### Agregar archivos DXF, carpetas y piezas.json

Pulsa «Agregar DXF» para elegir uno o varios archivos DXF, o el icono de carpeta contiguo para leer una carpeta entera de una sola vez. Mientras lee muchos archivos, los botones muestran un indicador de ocupado y una barra para cancelar de forma limpia. El lector admite LINE, ARC, CIRCLE, LWPOLYLINE, POLYLINE, ELLIPSE, SPLINE, INSERT (bloques) y HATCH.

Si ya tienes piezas en la tabla, la ventana «Unir o Reemplazar» pregunta si deseas agregar las nuevas (renumerando IDs automáticamente sin choques) o reemplazar la lista actual. Un reemplazo siempre se puede deshacer con Ctrl+Z.

- Casilla Miniaturas: dibuja una silueta real en miniatura junto al nombre de cada pieza para identificarlas a simple vista.
- Filtro de búsqueda: filtra filas por nombre al escribir, mostrando cuántas coinciden y un botón para limpiar.
- Avisos del lector (icono ámbar): piezas válidas en las que el DXF traía marcas sueltas, líneas internas abiertas o varias figuras sueltas tratadas como una sola pieza rígida. Pasa el cursor sobre el icono para leer el detalle.
- Insignias especiales de geometría: los DXF con varias figuras separadas que viajan juntas muestran la insignia «Figuras sueltas»; los DXF que ya llegan dibujados con líneas internas de corte compartido muestran la insignia «Corte compartido».
- Piezas inválidas (icono rojo): dibujos cuyo contorno exterior no cierra o se cruza consigo mismo; se muestran con el motivo exacto y quedan excluidas del cálculo.
- Colores de estado (verde / ámbar / rojo) e indicador n/total: tras calcular, cada fila activa muestra su estado—verde cuando se colocaron todas las copias pedidas, ámbar cuando solo cupieron algunas (n/total) y rojo cuando no cupo ninguna. Estos colores desaparecen automáticamente en cuanto editas cualquier dato para no confundir resultados viejos con cambios nuevos. Las piezas desactivadas se ven atenuadas y se omiten al calcular.

### Menú de tabla (⋮) y controles por fila

Cada pieza ocupa una sola fila compacta con controles directos y menú propio:

- Menú de tabla (⋮): Importar desde Excel / CSV / pegar, Activar todas, Desactivar todas, Eliminar inactivas y Vaciar lista (pide confirmación).
- Controles en cada fila: casilla activar/desactivar, cantidad editable, etiqueta opcional (visible si «Usar etiquetas» está activo), prioridad 1–99 (visible si «Usar prioridad» está activo), giro individual, espejo individual, microunión individual y corte compartido individual.
- Menú de fila (⋮): Duplicar pieza (inserta una copia debajo), Subir / Bajar en la lista y Quitar pieza.

### Cantidad automática desde el nombre del archivo

Al agregar archivos DXF, si el nombre termina en tu código de cantidad seguido de un número (por ejemplo Brida_C4.dxf, Placa_C.20.dxf o Soporte C 2.dxf), el programa carga esa cantidad exacta en lugar de 1.

Los números en medio del nombre—como fechas, medidas (32x120) o calibres—se ignoran. Puedes personalizar el código (1 a 3 letras, por defecto C) en Configuración → General → Cantidad en el nombre del archivo.

### Ventana Importar datos (Excel, CSV o filas pegadas)

Usa la ventana Importar para actualizar piezas DXF ya cargadas o crear láminas nuevas desde hojas de cálculo:

- Destino: Piezas (empareja piezas DXF ya cargadas por nombre de archivo, sin distinguir mayúsculas, rutas ni extensión .dxf) o Láminas (crea filas de lámina nuevas).
- Unidad de datos (Láminas): Milímetros (mm), Centímetros (cm) o Pulgadas (in, admite fracciones).
- Origen: Subir archivo Excel (.xlsx) o CSV—con selector de hoja si el libro Excel tiene varias pestañas—o Pegar filas directamente desde una hoja de cálculo.
- Encabezados y asignación de columnas: los encabezados se reconocen automáticamente en los 6 idiomas (EN, ES, PT, FR, DE, IT) y cada columna se puede reasignar o ignorar a mano.
- Vista previa y validación: muestra errores fila por fila, filas sin coincidencia y piezas sin fila antes de confirmar. En modo Piezas, las celdas vacías dejan intactos los valores existentes.

---

<a id="sheets-units"></a>
## 3. Láminas, unidades y pulgadas en fracciones

Administra tu inventario de láminas, cambia entre mm, cm y pulgadas, y escribe o importa medidas en fracciones.

### Controles y menús de la tabla de láminas

Cada fila de la tabla de láminas define una medida disponible (largo × ancho), la cantidad de láminas y una etiqueta opcional libre (p. ej. HR 3.0 mm) que aparece en pantalla y en los reportes PDF.

- Agregar lámina: añade una fila con las medidas iniciales configuradas en Configuración → Optimización → Lámina inicial.
- Controles en cada fila: casilla activar/desactivar, largo y ancho editables, cantidad y etiqueta opcional.
- Menú de fila (⋮): Duplicar, Intercambiar largo y ancho, Insertar debajo, Subir / Bajar y Eliminar.
- Menú de tabla (⋮): Importar desde Excel / CSV / pegar, Activar todas, Desactivar todas, Eliminar inactivas y Vaciar.

### Unidades, orden de dimensiones, decimales y memoria

En Configuración → General → Unidades y formato elige entre Milímetros (mm), Centímetros (cm) y Pulgadas (in). Internamente todas las coordenadas y cálculos del motor permanecen siempre en milímetros exactos para no perder precisión al cambiar de unidad.

El programa recuerda automáticamente la última unidad elegida la próxima vez que lo abras (la primera vez arranca en mm). También puedes elegir el Orden de dimensiones (Largo × Ancho o Ancho × Largo) y los Decimales visibles (0, 1, 2 o 3). Los campos editables conservan siempre todos los decimales que escribes.

### Escribir e importar fracciones en pulgadas

Cuando Pulgadas (in) está activo, los campos de longitud (láminas, márgenes, separación, refilado, retazo) y la importación de láminas admiten tanto decimales como fracciones estándar:

- Fracciones mixtas con espacio o guion: 24 1/2, 24-1/2, 96 3/16.
- Fracciones simples: 3/8, 5/16, 1/4.
- Símbolo o sufijo de pulgada opcional: 5/16" o 24 1/2 in.
- Los totales de área en el Resumen, el Reporte PDF y el Listado de piezas se muestran en in² junto con su equivalencia en ft² (pies cuadrados).

---

<a id="nesting-options"></a>
## 4. Panel Opciones de anidado (columna izquierda)

Guía detallada de cada holgura, casilla, modo de giro y tiempo de cálculo del panel Opciones de anidado.

### Holguras y relleno de huecos

Estos campos definen qué tan cerca pueden quedar las piezas entre sí y respecto al borde. Los últimos valores usados se recuerdan automáticamente para nuevos proyectos:

- Separación entre piezas: distancia mínima entre piezas vecinas (por defecto 3 mm).
- Margen al borde: franja libre alrededor de toda la lámina (por defecto 5 mm). Si además configuraste refilado en Configuración → Optimización, el margen al borde se suma al refilado.
- Rellenar huecos: al marcarla, el motor anida piezas pequeñas dentro de los agujeros grandes de otras piezas. Aparecen dos subcampos: Margen al hueco (holgura respecto a la pared del agujero) y Hueco mínimo (área mínima para aprovechar un hueco).

### Casillas generales del proyecto

Activa o desactiva estas funciones para todo el proyecto:

- Espejo en todas las piezas: permite voltear horizontalmente las piezas cuando la geometría y el acabado lo permiten. Puedes excluir piezas una por una en la tabla.
- Usar etiquetas: muestra u oculta la columna editable Etiqueta en las tablas de piezas y láminas.
- Usar prioridad: muestra la columna Prioridad (1 = más alta, hasta 99) para colocar primero las piezas urgentes cuando falta lámina.
- Microuniones: enciende o apaga las microuniones para todas las piezas elegibles. Si pones excepciones en la tabla, la casilla muestra un estado parcial (borde punteado).
- Corte compartido: enciende o apaga los bloques automáticos de corte compartido rectangular para todo el proyecto (con excepciones por pieza).
- Ajustar en una lámina: limita el cálculo a una sola lámina, acomodando el máximo de piezas posible según prioridad. Las sobrantes aparecen en Piezas sin colocar con el motivo «No cabe en una sola lámina».

### Cuatro modos de giro, Quitar giros individuales y tiempo límite

Define cómo pueden girar las piezas y cuánto tiempo busca el motor:

- Sin giro (0°): mantiene las piezas estrictamente en la orientación del DXF.
- 0° / 180° (veta): ideal para acero cepillado, vetas o materiales con sentido visual.
- Cada 90° (recomendada): mejor equilibrio entre velocidad y aprovechamiento en la mayoría de trabajos.
- Libre: permite ángulos arbitrarios, muy útil en piezas inclinadas, triangulares o curvas. El motor también evalúa cada 90° y se queda automáticamente con el mejor resultado.
- Botón «Quitar giros individuales»: quita los giros individuales para que todas las piezas sigan el modo general.
- Tiempo de cálculo (s): duración máxima de búsqueda (60 s es un buen valor habitual para trabajos medianos y grandes). No tienes que esperar al final: pulsa «Usar el mejor» (o «Usar este» si no muestras los acomodos) en cuanto veas un acomodo que te sirva.

---

<a id="settings-general"></a>
## 5. Ventana Configuración — Pestañas General y Rendimiento

Cada opción de Configuración → General (unidades, idioma, tema, código de cantidad, microuniones, ancho de corte) y Rendimiento (núcleos).

### Pestaña General: preferencias de este equipo

Las preferencias de General se guardan en este computador y no alteran proyectos ya abiertos salvo en la visualización en pantalla:

- Unidades y formato: elige Milímetros (mm), Centímetros (cm) o Pulgadas (in); Orden de dimensiones (Largo × Ancho o Ancho × Largo); y Decimales visibles (0 a 3).
- Idioma: casilla desplegable compacta con los 6 idiomas (EN, ES, PT, FR, DE, IT). El cambio se aplica al instante.
- Apariencia: Claro, Oscuro o Seguir Windows (cuando sigue a Windows indica cuál tema está activo ahora).
- Cantidad en el nombre del archivo: código configurable de 1 a 3 letras (por defecto C). Acepta separadores raya al piso (_), espacio, guion o punto, sin distinguir mayúsculas. Debajo verás ejemplos en vivo de cómo se leerán tus archivos.
- Microuniones: define el largo del tramo sin cortar de 0,05 a 10 mm (por defecto 0,5 mm) y la cantidad por pieza: 2 (en las puntas) o 4 (una por lado). Cambiar esto actualiza las marcas al instante sin recalcular.
- Corte compartido: define el ancho de corte del láser de 0,01 a 5 mm (por defecto 0,2 mm), usado como separación exacta entre rectángulos vecinos de un bloque compartido.

### Pestaña Rendimiento y botones Restablecer / Cerrar

En la pestaña Rendimiento ajustas cuánto procesador puede usar el motor:

- Procesador y núcleos: muestra los núcleos disponibles en tu equipo y el valor recomendado, con un deslizador para elegir cuántos núcleos usa el motor. Si eliges todos los núcleos reales, un aviso recomienda bajar en uno para que Windows siga fluido mientras calcula. En proyectos pequeños suelen bastar 1 o 2 núcleos.
- Mostrar los acomodos mientras calcula (activada por defecto): en lugar del diagrama se ve cada acomodo que el motor va terminando, marcado como «Intento del motor» o «Nuevo mejor acomodo», con el mejor resultado hasta el momento. No cambia el cálculo. El motor puede tardar varios segundos entre un intento y otro, y con un solo núcleo solo se ven las mejoras. Con «Por fila», arriba de esa vista, se elige cuántas láminas se muestran a lo ancho (de 1 a 10); las demás quedan debajo, con barra de desplazamiento. La elección se recuerda por separado para láminas acostadas y verticales.
- Mostrar a Octavio, la mascota, mientras calcula (activada por defecto): un pulpo animado aparece abajo a la derecha y reacciona a lo que informa el motor: si encuentra un acomodo mejor, si cupieron todas las piezas o si faltó alguna. Es solo un adorno y no cambia el cálculo. También se oculta con la × que aparece al pasar el ratón sobre él.
- Botón Restablecer (abajo a la izquierda): devuelve toda la configuración a los valores de fábrica (mm, Largo × Ancho, 2 decimales, 60 s, lámina inicial 2400 × 1200 mm, etc.).
- Botón Cerrar (o Esc): cierra la ventana; cada cambio se guarda automáticamente al hacerlo.

---

<a id="settings-optimization"></a>
## 6. Ventana Configuración — Pestaña Optimización (reglas y lámina)

Explicación detallada de Apilar láminas iguales (Automático / Sí / No), Acomodo de piezas, Retazo mínimo, Refilado por lado y Lámina inicial.

### Apilar láminas con el mismo diseño (Automático / Sí / No)

Cuando un pedido grande genera varias láminas con exactamente las mismas piezas, posiciones, giros y espejo (con tolerancia de 0,01 mm), esta opción controla cómo se presentan:

- Automático (por defecto) y Sí: agrupan las láminas idénticas en una sola distribución marcada con «×N» (por ejemplo «×3») en el selector del diagrama y en el reporte PDF, evitando páginas repetidas.
- No: muestra cada lámina física por separado (Lámina 1, Lámina 2, Lámina 3…) aunque tengan el mismo diseño—útil si quieres revisar o anotar cada lámina física una por una.
- Qué no cambia nunca: los totales del Resumen, el conteo de láminas usadas, las etiquetas QR y los archivos DXF físicos siempre cuentan todas las láminas reales. Al fijar con candado una distribución apilada (×3), se fijan las 3 copias de ese grupo.

### Acomodo de piezas (Lado corto / Lado largo)

Controla cómo se arrinconan las piezas en la lámina con más sobrante, sin aumentar el número total de láminas usadas. Al pasar el cursor sobre cada botón verás un dibujo interactivo de vista previa:

- Arrinconar contra el lado corto (por defecto): junta las piezas contra un lado corto para dejar el sobrante como un bloque grande rectangular en el extremo opuesto.
- Arrinconar contra el lado largo: junta las piezas contra un lado largo de la lámina para dejar el sobrante como una franja continua a lo largo del lado opuesto.

### Dimensión mínima de retazo, Refilado y Lámina inicial

Estos ajustes se guardan dentro de cada archivo de proyecto para que al abrirlo en otro computador obtengas exactamente el mismo resultado:

- Dimensión mínima de retazo: cualquier sobrante menor a esta medida se cuenta como Desperdicio en lugar de Sobrante aprovechable (0 = sin mínimo, máximo 5000 mm).
- Refilado de bordes por lado (Superior, Inferior, Izquierdo, Derecho): franja que se recorta y desecha en cada lado de la lámina (hasta 500 mm por lado) cuando los bordes llegan dañados o irregulares. El margen al borde se suma a este refilado.
- Lámina inicial (proyectos nuevos): Largo inicial y Ancho inicial usados al crear un proyecto nuevo o pulsar Agregar lámina (se guarda en este equipo; no modifica el proyecto abierto).

---

<a id="microjoints-common-line"></a>
## 7. Microuniones y corte compartido automático

Cómo funcionan las microuniones y el corte compartido, qué piezas califican y qué revisar antes de cortar en máquina.

### Microuniones

Las microuniones dejan pequeñas interrupciones sin cortar en el contorno para que las piezas pequeñas o angostas queden sujetas al esqueleto y no se vuelquen ni caigan entre los soportes de la mesa.

Actívalas en Opciones de anidado y usa excepciones por pieza en la tabla. Como son un postproceso sobre los contornos, encenderlas, apagarlas o cambiar su largo (0,05–10 mm) o cantidad (2 o 4) actualiza el diagrama y el DXF al instante sin recalcular el anidado.

Reglas de colocación: se equilibran respecto al centro de la pieza sobre tramos rectos, evitando esquinas y orejas delgadas. Cuando una pieza pequeña va dentro de un hueco, el borde del hueco también lleva uniones. No aplican a piezas inválidas, figuras sueltas, piezas con líneas internas ni bloques de corte compartido.

### Corte compartido automático

Al activar «Corte compartido» en Opciones de anidado, las piezas rectangulares idénticas se agrupan en filas o cuadrículas compactas antes de anidar (hasta un 25 % del área de la lámina por bloque), reduciendo perforaciones y metros de corte.

Elegibilidad: piezas rectangulares válidas con lados horizontales y verticales, incluyendo esquinas redondeadas o achaflanadas pequeñas de hasta 5 mm (o 20 % del lado menor). Piezas con curvas largas, figuras sueltas o líneas internas se anidan normalmente por separado.

Otras formas: las piezas cuyo lado se enfrenta recto en al menos un 70 % también se juntan lado con lado (donde no se tocan queda un huequito que se corta aparte), y las que tienen un lado recto en su borde exterior forman parejas con su copia girada 180° (deben tener permitido el giro de 180°). Con microuniones, cada bloque es de una sola fila y cada pieza lleva sus uniones en su propio borde libre; las medidas nunca cambian. En Configuración se puede limitar cuántas piezas lleva un bloque.

Geometría: entre piezas vecinas del bloque queda exactamente el ancho de corte configurado en Configuración → General (0,01–5 mm, por defecto 0,2 mm), con una sola línea compartida en el medio para que cada pieza conserve su medida final exacta.

> **Consejo:** Antes de cortar un lote grande con corte compartido, corta una lámina de prueba y verifica con calibrador que el ancho de corte real de tu máquina coincida con el de Configuración.

---

<a id="diagram-summary"></a>
## 8. Diagrama interactivo, candados y resumen de resultados

Aprovecha cada botón de la barra del diagrama, fija láminas aprobadas con candado e interpreta cada métrica del Resumen.

### Inspector en vivo, resaltado en la tabla y leyenda de colores

Al señalar o hacer clic sobre los elementos de la lámina anidada obtienes información inmediata conectada con la tabla izquierda:

- Inspeccionar una pieza anidada: la barra de inspección muestra la etiqueta/nombre del archivo, identificador y número de copia (p. ej. [P1 #2]), medidas de la caja en la unidad activa, área neta, ángulo de giro (y si está en espejo), y—si quedó dentro de un hueco—en qué pieza, copia y número de hueco se ubicó.
- Sincronización automática con la lista de piezas: al señalar una pieza en el diagrama, su fila correspondiente en la tabla de la izquierda se sombrea y se desplaza automáticamente a la vista para que puedas ubicarla o editarla al instante.
- Inspeccionar un sobrante aprovechable (retazo): al señalar cualquier zona verde punteada de retazo, la barra muestra «Retazo» junto con su largo × ancho exacto en la unidad activa.
- Leyenda de colores debajo del diagrama: identifica visualmente piezas normales, piezas dentro de huecos, líneas de corte compartido, sobrante aprovechable y margen al borde.
- Botones Anterior / Siguiente: ubicados debajo del diagrama para pasar rápido entre láminas o distribuciones apiladas (×N). Cuando el diagrama está vacío, el botón «Cargar caso de ejemplo» permite probar el programa de inmediato.

### Barra del diagrama, progreso en vivo y cintas informativas

Encima del dibujo, la barra de herramientas y las cintas de estado mantienen visibles los controles y avisos clave:

- Selector de lámina, indicador de zoom (%) e insignia de unidad activa (mm / cm / in): muestran de un vistazo el estado actual de la vista.
- Candado de lámina: fija la lámina activa (o el grupo apilado). Si cambias cantidades, agregas piezas o ajustas opciones y pulsas «Recalcular», las láminas con candado se conservan intactas y solo se recalculan las libres.
- Bloquear vista, Ver todas, Justificar y Rotar vista (pasos de 90°): controlan el zoom, el desplazamiento y la orientación visual sin alterar el ángulo real de corte.
- Tamaño de texto, Paleta de colores, Medidas y Etiquetas: ajustan la legibilidad y muestran u ocultan cotas—incluida la tercera cota del largo o alto usado de la última lámina.
- Exportar… y Etiquetas QR…: abren las ventanas de exportación directo desde la barra (en pantallas angostas, los botones extra pasan automáticamente al menú «Más»). Mantén Ctrl + rueda para zoom, desplaza o arrastra para moverte.
- Cinta de microuniones: franja informativa encima del dibujo que indica si las microuniones están activas en todas las piezas o solo en algunas, junto con su largo (mm) y cantidad por pieza.
- Barra de cálculo en vivo: durante el cálculo muestra el avance y los núcleos en uso. Con «Mostrar los acomodos mientras calcula» activada, pulsa «Usar el mejor» para detener antes y conservar el mejor acomodo, aunque en pantalla se esté viendo otro intento; si está apagada, el botón se llama «Usar este». «Cancelar» aborta y descarta la búsqueda.
- Cintas de cálculo desactualizado y piezas sin colocar: si editas cualquier dato tras calcular, una cinta avisa que el resultado quedó desactualizado y deshabilita el candado hasta volver a calcular; si faltaron piezas por caber, otra cinta muestra el conteo exacto.

### Lectura del panel Resumen (Barra gráfica, Total, Configuración y Sin colocar)

La columna derecha resume tanto el rendimiento numérico del anidado como los ajustes exactos con los que se calculó:

- Barra gráfica de aprovechamiento: arriba en la pestaña Total, una barra horizontal de colores muestra de un vistazo la proporción entre área de piezas, sobrante aprovechable y desperdicio.
- Pestaña Total: Láminas usadas, Aprovechamiento general (área neta de piezas ÷ área total de láminas usadas), Aprovechamiento útil (sobre el pedazo realmente usado de la última lámina), Largo o alto usado de la última lámina, Sobrante aprovechable, Desperdicio, Área equivalente (m² en sistema métrico o ft² en pulgadas), Piezas colocadas (colocadas / pedidas), Piezas en huecos, Tiempo de cálculo, Intentos (y procesadores) y Giros del acomodo (si ganó 90° o giro libre).
- Pestaña Configuración: resumen de solo lectura de las opciones activas usadas en el cálculo vigente.
- Piezas sin colocar: lista cada pieza que no cupo con su motivo exacto (Más grande que la lámina, Sin láminas disponibles o No cabe en una sola lámina). Al hacer clic en una pieza, la tabla de la izquierda se desplaza directo hasta su fila y la resalta con un pulso visual.

---

<a id="export-labels"></a>
## 9. Exportación (DXF, PDF, imágenes y etiquetas QR)

Todas las pestañas, opciones y controles de calibración de impresora en las ventanas Exportar y Etiquetas QR.

### Ventana Exportar: DXF, Reporte PDF, Listado, PNG y SVG

Abre Exportar desde la barra del diagrama o el menú principal (⋮). Tus preferencias de exportación se recuerdan automáticamente entre sesiones:

- Exportar DXF (aplicación de escritorio): escribe los contornos de corte en la capa 0 y el borde de la lámina en una capa de referencia sin corte. Casillas: «Un solo archivo DXF» (pone todas las láminas una al lado de la otra en vez de un DXF por lámina) y «Con etiquetas de piezas» (agrega la capa ETIQUETAS sin corte). Nunca sobrescribe archivos existentes: el nuevo juego se numera automáticamente (_2, _3…).
- Reporte PDF de láminas: portada de resumen más una página por lámina (o distribución agrupada ×N). Opciones: nombre con fecha, tamaño de letra (pequeño/normal/grande), encabezado editable y texto adicional, mostrar resumen, tablas por lámina, láminas por hoja, orientación (automática/horizontal/vertical), alineación del dibujo, fecha, medidas, etiquetas, paleta y logo de empresa opcional (PNG/JPG, con Quitar logo).
- Listado de piezas (PDF): catálogo en tabla con miniaturas vectoriales reales de cada pieza (funciona incluso sin haber calculado). Opciones: tamaño de miniatura (pequeña/mediana/grande), orden (tabla/nombre/cantidad/área), solo piezas activas y casillas de columnas.
- Imagen PNG: lámina activa o todas, resolución Normal (1600 px) o Alta (2400 px), paleta, medidas y etiquetas.
- Gráfico SVG: vector editable proporcional de la lámina activa o de todas, con paleta, medidas y etiquetas.

### Ventana Etiquetas QR y calibración de impresora

Abre Etiquetas QR para imprimir etiquetas autoadhesivas de identificación con código QR, nombre de pieza, medidas y número de lámina:

- Formato de hoja o geometría personalizada: elige preajustes comerciales (Avery) o define tamaño de papel, columnas, filas, márgenes y separaciones.
- Orden y «Empezar en etiqueta #»: ordena por lámina o por pieza, y salta las casillas ya usadas para aprovechar hojas parcialmente impresas.
- Contenido de la etiqueta: texto de línea opcional, número de orden de trabajo, casilla Incluir código QR y casilla Mostrar borde guía.
- Alineación de impresora: ajuste fino horizontal y vertical en milímetros (de −30 mm a +30 mm), más el botón «Página de prueba (100 %)» para comprobar la alineación en papel común antes de imprimir en hojas adhesivas.

---

<a id="projects-settings"></a>
## 10. Proyectos, barra superior, diagnóstico, Acerca de y apoyo

Guarda y reabre proyectos con seguridad, busca actualizaciones, exporta registros anónimos y apoya el desarrollo.

### Guardar proyectos y protección contra pérdida de cambios

Pulsa Guardar (o abre su desplegable para Guardar como…) para guardar tu proyecto en un archivo .json ligero con todas las piezas, láminas y opciones del proyecto (incluidos refilado, acomodo y retazo mínimo). Marca «Incluir resultado al guardar» si quieres incluir también el último anidado calculado.

Cualquier cambio en piezas, láminas u opciones se puede deshacer (Ctrl+Z) o rehacer (Ctrl+Y). Al crear un proyecto nuevo, abrir otro o cerrar la ventana con cambios sin guardar, aparece una confirmación para proteger tu trabajo.

### Registro de diagnóstico, Acerca de, actualizaciones y apoyo voluntario

Accesibles desde el menú principal (⋮) arriba a la derecha:

- Registro de diagnóstico: registra eventos técnicos anónimos para diagnosticar fallos, con botones Copiar y Exportar. Nunca guarda rutas ni nombres de archivos.
- Ventana Acerca de: muestra la versión instalada, licencias de código abierto de terceros, enlace para apoyar el proyecto y «Buscar actualizaciones» (solo se conecta a internet cuando pulsas el botón, muestra porcentaje de descarga y recuerda guardar antes de instalar).
- Apoyar el proyecto (PayPal): ventana de donación voluntaria accesible desde el menú y Acerca de, más un recordatorio cordial cada 100 aperturas. Nunca abre el navegador automáticamente ni bloquea tu trabajo.

---

<a id="shortcuts-troubleshooting"></a>
## 11. Atajos de teclado y solución de problemas

Trabaja más rápido con atajos de teclado y resuelve los inconvenientes más comunes con DXF, anidados, unidades o impresión.

### Atajos de teclado

Disponibles en toda la aplicación:

- F1: abrir este Manual de usuario.
- Ctrl + S / Ctrl + Shift + S: guardar proyecto / guardar proyecto como…
- Ctrl + O: abrir un proyecto existente.
- Ctrl + Z / Ctrl + Y: deshacer o rehacer cambios en piezas, láminas y opciones.
- Esc: cerrar la ventana, el menú o el visor del manual activo.
- Ctrl + rueda del ratón: acercar o alejar el diagrama de láminas.
- Doble clic en la cabecera del manual: maximizar o restaurar la ventana del manual.

### Problemas frecuentes y soluciones

Revisa estas comprobaciones rápidas si algo no sale como esperabas:

- Pieza marcada como inválida: abre el DXF en tu programa CAD y verifica que el contorno exterior esté cerrado, sin cruces consigo mismo ni huecos diminutos.
- Aviso de pieza que no cabe: comprueba que la pieza quepa dentro de la lámina tras descontar el refilado (Configuración → Optimización) y el margen al borde (Opciones de anidado), o activa Cada 90° / Giro libre.
- Cálculo lento con giro libre: prueba primero con Cada 90° o asigna Giro libre solo a las piezas inclinadas o curvas en vez de a todas.
- No acepta fracciones: confirma que Pulgadas (in) esté activo en Configuración → General (o en la ventana Importar al cargar láminas).
- Etiquetas QR desalineadas: imprime la «Página de prueba (100 %)» desde Etiquetas QR y ajusta el desplazamiento horizontal/vertical en milímetros hasta que los bordes coincidan con tu hoja adhesiva.
