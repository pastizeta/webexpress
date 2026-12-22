# Lineamientos UI/UX de WebExpress v1

Complemento del [plan existente](./plan.md), 2026-12-21. Define presentación e interacción de las funcionalidades de [spec.md](./spec.md); conserva roles, permisos, estados, campos, rutas, contratos y arquitectura. Es una propuesta de diseño para implementar posteriormente, no una interfaz ya construida.

## 1. Identidad visual

**Idea rectora: «Tu negocio, claro y cercano».** WebExpress debe comunicar orden y facilidad para mantener un negocio en Internet. La marca del negocio ocupa el primer plano en los sitios públicos; WebExpress identifica el panel administrativo.

- Logotipo propuesto: nombre «WebExpress» en una sola línea, peso 700, sin inclinación ni efectos. «Web» en tinta oscura y «Express» en azul sobre fondo claro; versión blanca sobre fondo oscuro. Una marca tipográfica evita incorporar un paquete de iconos o ilustraciones.
- Voz: directa, cordial y en español de México. Usar «Guardar cambios», «Ver mi sitio», «Solicitudes» y «Número de personas». Evitar «tenant», «payload», «deploy» o términos internos.
- Estética: superficies claras, espacio suficiente entre grupos, fotografía real del negocio y una acción principal por área. Bordes discretos y sombras solo para elementos superpuestos.
- Sin carruseles automáticos, gradientes decorativos dominantes, fondos animados, contadores ficticios, testimonios inventados ni indicadores comerciales no definidos en la spec.

## 2. Paleta y tipografía

### Colores de WebExpress

| Rol visual | Color | Aplicación |
| --- | --- | --- |
| Fondo | #F8FAFC | Fondo del panel y espacios entre secciones. |
| Superficie | #FFFFFF | Formularios, tarjetas y diálogos. |
| Texto principal | #0F172A | Títulos, etiquetas y contenido. |
| Texto secundario | #475569 | Ayuda y metadatos; nunca sustituir etiquetas por placeholders. |
| Marca / acción | #1D4ED8 | Botón principal con texto blanco, enlaces y selección. |
| Acción presionada | #1E40AF | Estado activo/hover del botón principal. |
| Selección suave | #EFF6FF | Fondo de elemento seleccionado, con texto azul y marca adicional. |
| Separador | #E2E8F0 | Divisiones decorativas; no usar como único límite de un campo. |
| Borde de campo | #64748B | Controles sobre blanco. |
| Éxito | #166534 sobre #F0FDF4 | Confirmada, guardado correcto. |
| Advertencia | #92400E sobre #FFFBEB | Pendiente, atención necesaria. |
| Error | #B91C1C sobre #FEF2F2 | Error de campo, fallido y acción destructiva. |
| Neutral | #475569 sobre #F1F5F9 | Cancelada, oculto, sin configurar. |

El color siempre acompaña una palabra o indicador de selección. Enlaces de texto subrayados. Focus visible con contorno azul y separación clara en superficies claras; usar contorno blanco sobre superficies oscuras y verificar contraste local. Botón destructivo rojo con texto blanco; separarlo de «Guardar» y explicar la consecuencia.

### Tipografía

- Base del panel y cuerpo de todos los sitios: `system-ui`, `Segoe UI`, Arial, sans-serif. Sin descarga de fuentes externas.
- Cuerpo y campos: 16 px / interlínea 1.5; ayudas 14 px / 1.5; botones 16 px, peso 600. Nunca reducir campos para hacer caber más información.
- Título de pantalla: 28 px móvil, 32 px escritorio; subtítulo 20/24 px. Portadas públicas: 32 px móvil y hasta 48 px escritorio, con salto de línea natural.
- Pesos 400, 600 y 700. Evitar mayúsculas en párrafos; se admiten etiquetas cortas de giro. Texto de lectura de hasta 65 caracteres por línea.
- Boutique y restaurante usan Georgia como serif de sistema solo en títulos; el resto mantiene sans-serif. Esta diferencia pertenece a la plantilla, no agrega un selector de fuentes al dueño.
- Precios legibles como «$250.00 MXN», alineados de manera consistente; fechas como «21 de diciembre» y hora con zona del negocio visible en agenda.

## 3. Sistema de diseño reutilizable

Los siguientes valores serán convenciones de CSS propio y componentes React ya previstos. No implican nuevos paquetes, campos persistidos ni un constructor visual.

| Elemento | Decisión |
| --- | --- |
| Espaciado | Escala 4, 8, 12, 16, 24, 32, 48 y 64 px; 8 entre etiqueta/campo, 24 entre grupos. |
| Bordes | 1 px; radio 8 px en controles y 12 px en tarjetas. Etiquetas de estado compactas y redondeadas. |
| Ancho | Contenido general máximo 1200 px; formulario de lectura máximo 720 px; márgenes 16/24/32 según espacio. |
| Controles | Altura mínima 44 px, separación mínima 8 px entre acciones táctiles. Botón principal móvil de ancho completo cuando cierra un formulario. |
| Movimiento | Transiciones de 120–180 ms solo para foco/estado; respetar reducción de movimiento. Sin animación indispensable para entender una acción. |
| Imágenes | Logo completo con ajuste interior; foto de producto 1:1, galería 4:3, portada amplia en escritorio. Adaptar encuadre sin estirar; sin editor de recorte nuevo. |

### Catálogo mínimo de componentes

| Componente | Uso y estados |
| --- | --- |
| Encabezado y navegación | Nombre de negocio activo, sección actual y acciones permitidas; no mostrar cambio de negocio al dueño. |
| Botón y enlace | Primario, secundario, texto y peligro; normal, foco, presionado, procesando y deshabilitado con explicación cuando aplica. |
| Campo / selector / área de texto | Etiqueta permanente, ayuda, obligatorio/opcional, error específico; valores conservados ante error. Usar controles nativos donde resuelvan la tarea. |
| Selector de color | Muestras predefinidas y valor permitido por configuración actual; muestra, nombre y selección visible. |
| Carga de imagen | Botón «Elegir imagen», vista previa, formatos/límite existentes y error. Arrastrar no es obligatorio. |
| Etiqueta de estado | Texto explícito: Publicado, Sin publicar, Suspendido, Pendiente, Confirmada, etc.; no mezclar estado del negocio con publicación. |
| Aviso contextual | Error o resultado junto a la acción; mensajes importantes persistentes, sin depender de un aviso que desaparece. |
| Lista / tabla / tarjeta | Misma información y acciones por rol; tarjeta apilada en móvil, tabla semántica cuando hay ancho suficiente. |
| Diálogo de confirmación | Solo acciones con pérdida o impacto: eliminar, suspender, despublicar, rechazar/cancelar solicitud o salir de un formulario con cambios sin guardar. Explicar consecuencia y poner foco en opción segura. |
| Categorías y artículo | Navegación por categorías existentes; foto opcional, nombre completo, descripción y precio; sin favoritos ni carrito. |
| Selector de fecha y horario | Fecha, zona y horarios disponibles como botones con selección explícita; número de personas antes de disponibilidad en reservaciones. |
| Estado vacío / carga / fallo | Título concreto, explicación y acción pertinente; distinguir «sin registros» de «no pudimos cargar». |

Los iconos, si se necesitan, serán pocos SVG locales de interfaz con etiqueta visible o nombre accesible; no un paquete externo. No se admitirán SVG subidos por el negocio, conforme al contrato de medios.

## 4. Diseño móvil y accesibilidad

Diseñar primero la composición de 320–390 px. Los puntos de cambio son orientativos de disposición, no detección del dispositivo:

| Ancho | Panel | Sitio público |
| --- | --- | --- |
| Menos de 640 px | Una columna; encabezado con botón «Menú»; listas en tarjetas y edición de ancho completo. | Portada apilada, una columna de artículos, acción principal después de la información esencial. |
| 640–1023 px | Menú compacto; dos columnas solo para campos cortos relacionados. | Hasta dos columnas de catálogo si tarjetas conservan legibilidad. |
| Desde 1024 px | Navegación lateral de 240 px y área de trabajo; vista previa al lado si hay espacio. | Composición propia por giro; hasta tres columnas de productos, contenido máximo 1200 px. |

- Orden del contenido y del teclado coinciden; reacomodar columnas no cambia la secuencia lógica. Nunca resolver desbordamientos ocultando datos o acciones.
- Menú móvil se abre con un botón con texto; al cerrar devuelve el foco. Diálogo cierra con Escape, contiene el foco mientras está abierto y lo devuelve al activador.
- No fijar múltiples barras: la acción de guardar queda después del formulario en móvil. Si el diseño futuro fija una acción, debe reservar espacio y no tapar campos, errores ni el teclado virtual.
- Objetivo de diseño: texto con contraste mínimo 4.5:1; texto grande 3:1. Campos, indicadores de selección y foco deben distinguirse del entorno. Verificar cada combinación final, también en colores elegidos por el negocio.
- Reflujo a 320 px y zoom 400 % en 1280 px sin desplazamiento horizontal ni pérdida de tareas. A 200 % de texto, etiquetas y botones admiten varias líneas.
- Objetivo táctil propio 44×44 px para botones/controles, mayor que el mínimo de 24×24 px definido con excepciones por WCAG 2.2. No se afirma certificación de accesibilidad por redactar esta guía.
- Etiquetas de campos asociadas, errores anunciados y foco al primer error tras enviar. Resultado de guardado anunciado sin mover el foco inesperadamente. Imágenes informativas usan el nombre/descripción existentes; decorativas sin descripción redundante.

Referencias consultadas: [contraste](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [reflujo](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html), [tamaño de objetivos](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html). Los tamaños de fuente, espaciado y paleta son propuestas de WebExpress, no exigencias atribuidas al estándar.

## 5. Interfaces administrativas

### Administrador de WebExpress

Pantalla inicial «Negocios», sin panel de estadísticas nuevo. En escritorio: nombre, giro, autorización, publicación y acción «Abrir»; en móvil, una tarjeta por negocio con los mismos datos. «Registrar negocio» es la acción principal.

Dentro del negocio, separar «Información y apariencia», «Catálogo», «Agenda» y «Configuración del negocio». Esta última agrupa perfil, plantilla, módulos, autorización y publicación; solo existe para el administrador. Mostrar negocio activo en encabezado para evitar editar el equivocado.

Alta: agrupar los campos ya definidos de negocio, dueño, giro y zona horaria. El giro propone plantilla y módulos; la selección de plantilla muestra una miniatura estática y nombre. El resumen previo a publicar muestra datos faltantes reales y enlaces al grupo que debe corregirse, sin crear un sistema de tareas o progreso persistido.

Publicación: botones «Publicar sitio»/«Despublicar sitio» según estado. Suspender informa «El sitio dejará de estar disponible y el dueño no podrá administrarlo». Reactivar aclara que no publica automáticamente. Nunca confundir autorización, publicación y guardado de contenido.

### Dueño del negocio

Acceso con enlace vencido, inválido o utilizado: mostrar «Este enlace ya no se puede usar. Contacta al administrador de WebExpress para recibir uno nuevo». No mostrar datos de una cuenta ni ofrecer envío automático de correo. El administrador genera y entrega el enlace de reemplazo para la misma cuenta.

Acceso directo a «Mi negocio». Navegación: Información, Apariencia, Catálogo cuando esté habilitado y Agenda cuando esté habilitada o conserve solicitudes; avisos WhatsApp dentro de Agenda. Si la agenda está deshabilitada, mostrar «No se reciben nuevas solicitudes» y conservar consulta y acciones de las solicitudes existentes conforme a su estado, horario y cupo. «Ver mi sitio» y «Vista previa» son acciones secundarias existentes. No presentar permisos administrativos como controles deshabilitados que parezcan una oferta de compra.

Información agrupa nombre/descripción, contacto/ubicación y redes. Apariencia agrupa logo/fotos y colores/secciones permitidos por la plantilla. Guardado explícito con texto «Los cambios se verán en tu sitio al guardar» cuando esté publicado; en otro caso, «Guardado. El sitio sigue sin publicar». Vista previa muestra «Vista previa: incluye cambios sin guardar» cuando corresponda; cerrarla no guarda ni descarta los cambios del formulario abierto. Si el dueño intenta salir del formulario con cambios sin guardar, advertir y ofrecer «Seguir editando» o «Salir sin guardar»; esta última opción descarta solo los cambios no guardados. No existe autoguardado ni borrador persistente. Para cierre o recarga de pestaña se admite la advertencia nativa del navegador cuando esté disponible, sin prometer recuperación tras cierre forzado.

Catálogo: lista de productos/servicios con precio y estado Visible/Oculto. «Agregar producto o servicio» como acción principal e «Importar CSV o Excel» como secundaria. Edición agrupada, categoría opcional y precio en MXN. Importación presenta formato esperado antes de elegir archivo y, después, conteos «Agregados / Omitidos / Rechazados» y filas con motivo; no añadir exportación o editor de hojas de cálculo.

Agenda: días y horarios agrupados por día, duración fija y cupo claramente etiquetados. En citas: «Citas por horario»; en reservaciones: «Personas por horario». Solicitudes como lista cronológica y selector de fecha/estado ya contratado, sin calendario de arrastrar, empleados o mesas.

Cada solicitud muestra fecha/hora, nombre y teléfono si siguen disponibles, personas si es reservación, estado y acciones válidas. El aviso WhatsApp aparece en una línea distinta: «Aviso pendiente · 2 de 4 intentos» o «Aviso enviado». No confundir entrega del aviso con confirmación de la solicitud. Tras la retención, usar «Datos de contacto eliminados por plazo de conservación», no un campo vacío ambiguo.

### Esquema de pantalla, sin implementación

```text
ESCRITORIO — panel
WebExpress     Nombre del negocio               Ver mi sitio
Navegación     Título de sección                Acción principal
               Explicación breve
               Grupo de campos / lista
               Resultado o errores
               Guardar cambios     Vista previa

MÓVIL — panel
WebExpress          Menú
Nombre del negocio
Título y explicación
Campos o tarjetas, una columna
Resultado o errores
Guardar cambios
Vista previa
```

## 6. Sitios públicos por giro

Comparten identidad del negocio, descripción, catálogo cuando esté habilitado, contacto, horarios y agenda disponible. El visitante debe reconocer qué ofrece el negocio y cómo contactarlo sin iniciar sesión. La identidad WebExpress no compite con el logotipo del comerciante.

Las seis plantillas difieren en composición y prioridad, no solo en el color. Todos los elementos usan campos, imágenes y secciones existentes; sin atributos de «destacado», reseñas, promociones o eventos nuevos.

| Giro | Composición visual propia | Paleta inicial y títulos | Acción principal y contenido |
| --- | --- | --- | --- |
| Boutique | Portada editorial con foto amplia, texto breve separado y cuadrícula fotográfica; en móvil foto seguida de presentación. | Marfil #FFFBF5, tinta #292524, acento ciruela #7E2248; Georgia en títulos. | «Ver catálogo»; productos y categorías antes del contacto. |
| Tienda | Encabezado compacto, categorías cerca del comienzo y cuadrícula uniforme de productos; poca altura de portada. | Blanco #FFFFFF, tinta #0F172A, azul #1D4ED8; sans-serif. | «Ver productos»; información práctica y catálogo con precios visibles. |
| Comerciante independiente | Presentación dividida entre nombre/descripción y foto, seguida de bloques de oferta y contacto; en móvil el texto precede a la foto. | Arena #FAF7F2, tinta #292524, terracota #9A3412; sans-serif. | «Contactar» usando un medio configurado; catálogo debajo, sin inventar especialidades o testimonios. |
| Barbería | Portada de alto contraste con nombre y llamada a cita; servicios en filas con nombre/precio, fotografías en bloque secundario. | Carbón #18181B, blanco cálido #FAFAF9, ámbar #FBBF24 con texto oscuro; sans-serif de peso alto. | «Solicitar cita» si agenda habilitada; lista de servicios y horarios. |
| Restaurante | Portada cálida, descripción y acceso a reservación; menú agrupado por categoría en filas, con imágenes opcionales. | Crema #FFFBEB, tinta #292524, verde #166534; Georgia en títulos. | «Solicitar reservación» cuando disponible; menú, ubicación y horarios. |
| Antro | Portada oscura de fotografía amplia con texto en bloque sólido, galería con presencia visual y reserva clara; evitar texto sobre zonas variables de la foto. | Fondo #18181B, texto #FAFAFA, violeta claro #C4B5FD con texto oscuro; sans-serif. | «Solicitar reservación» cuando disponible; horarios y ubicación. Sin venta de boletos ni calendario de eventos. |

Las paletas son valores iniciales reemplazables por las opciones ya autorizadas. El panel de WebExpress conserva su paleta aunque cambie la del negocio. Los estilos de cada plantilla se derivan de `template_key`, colores y contenido existentes; no requieren campos nuevos.

El color de marca elegido se usa en acentos. Para texto de botones se escoge automáticamente blanco o tinta oscura según contraste; si una combinación no resulta legible, el texto y fondo permanecen neutrales y el acento se limita a decoración. Las etiquetas de estado conservan su significado. Previsualizar con los colores efectivos, sin guardar un segundo tema ni bloquear un negocio por su logotipo.

### Recorrido público de cita/reservación

1. En la página del negocio, acción «Solicitar cita» o «Solicitar reservación»; si agenda está deshabilitada, no aparece. Usar «Contactar» o acceso a catálogo según contenido disponible.
2. En reservaciones, pedir número de personas antes de mostrar horarios que puedan recibir al grupo. En citas, no presentar este campo.
3. Seleccionar fecha y horario. Mostrar zona horaria y resumen «4 personas · 21 de diciembre · 7:00 p. m.». La capacidad visible es disponibilidad, no lista de clientes.
4. Pedir nombre y teléfono, explicar que el negocio debe confirmar y ofrecer «Enviar solicitud».
5. Mostrar «Solicitud recibida. Está pendiente de confirmación». No usar «Reservación confirmada» ni prometer aviso automático al visitante.

Si el cupo cambia antes del envío, conservar nombre/teléfono en la pantalla, avisar «Ese horario ya no tiene lugares suficientes» y permitir elegir otro. No reservar cupo por abrir el formulario ni por dejar una solicitud pendiente.

```text
MÓVIL — restaurante (contenido configurado)
Logotipo / Nombre
Foto del negocio
Descripción breve
Solicitar reservación
Menú por categorías
Horarios y ubicación
Contacto y redes
```

## 7. Contenido incompleto y estados

| Situación | Presentación |
| --- | --- |
| Sin logo | Nombre del negocio en tipografía de plantilla, sin exigir un nuevo recurso. |
| Sin foto | Composición de texto y color; eliminar hueco de imagen, sin fotografía ficticia. |
| Sin artículos visibles | Omitir sección y acceso público al catálogo; panel muestra «Agrega tu primer producto o servicio». |
| Sin agenda habilitada | Omitir controles y llamada a agenda; ofrecer solo acciones existentes y útiles. |
| Sin horarios disponibles | «No hay horarios disponibles para esta fecha» y selector de otra fecha. |
| Error de lectura | «No pudimos cargar la información» y «Intentar de nuevo»; no mostrar vacío como si no hubiera datos. |
| Conflicto de edición | «La información cambió. Recarga antes de guardar»; no informar éxito ni sobrescribir silenciosamente. |
| Sitio no disponible | Mensaje genérico, sin revelar suspensión, nombre del dueño ni datos privados. |
| WhatsApp fallido | Mantener solicitud visible y gestionable; no agregar botón de reenvío manual. |

## 8. Decisiones, límites y trazabilidad

**Decisión:** tipografía de sistema, CSS propio y catálogo reducido de componentes. **Motivo:** rapidez de carga y mantenimiento sencillo. **Alternativas descartadas:** fuentes remotas, biblioteca visual y editor libre; no son necesarios para los seis giros.

**Decisión:** panel consistente y composición pública específica por giro. **Motivo:** el dueño aprende una sola interfaz y el visitante reconoce el tipo de negocio. **Alternativa descartada:** una plantilla idéntica con seis colores, porque no satisface los diseños diferenciados acordados.

**Decisión:** guardar explícitamente y reflejar cambios de inmediato. **Motivo:** conserva el comportamiento ya confirmado. **Alternativas descartadas:** autoguardado, aprobación editorial, historial y borradores persistentes adicionales.

| Cobertura | Decisiones de presentación | Validación existente |
| --- | --- | --- |
| RF01–RF06, RF13–RF14 | Administración, estados separados, plantillas y publicación | SC-001, SC-006, SC-009 |
| RF07–RF12, RF28–RF34 | Identidad, apariencia, vista previa, seis diseños, móvil y lenguaje | SC-002, SC-003, SC-007 |
| RF15–RF19 | Catálogo e importación con resultados comprensibles | SC-004 |
| RF20–RF25 | Disponibilidad, personas y acciones de solicitud por estado | SC-005 |
| RF26–RF27, RF35 | Avisos separados y explicación de contactos vencidos | SC-008, SC-010, SC-011 |

Revisión constitucional del complemento: simplicidad mediante componentes acotados; español de México y MXN; ninguna función nueva; recorridos comprobables desde la app; datos personales solo en contexto autorizado. Las comprobaciones visuales se añaden a [quickstart.md](./quickstart.md). No se modifica el modelo, las interfaces de servicio ni el contrato de operación.
