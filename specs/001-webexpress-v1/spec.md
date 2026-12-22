# Feature Specification: WebExpress v1

**Feature Branch**: Sin rama asociada; el proyecto actual no tiene repositorio Git.

**Created**: 2026-12-21

**Status**: Lista para planificación

**Input**: Documento «Especificación: WebExpress v1» y aclaraciones del responsable del producto sobre permisos, agenda y perfiles con diseños diferentes.

WebExpress ofrece a pequeñas empresas presencia en Internet rápida, económica, personalizable y configurable. El administrador registra el negocio, asigna su perfil, configura su sitio, lo autoriza y publica su dirección. El dueño mantiene su contenido y atiende solicitudes; el visitante consulta y contacta al negocio sin utilizar el panel administrativo.

## Clarifications

### Session 2026-12-21

- Q: ¿Qué debe contar el cupo de cada horario en las reservaciones de restaurantes y antros? → A: En reservaciones se captura el número de personas y cada persona consume un lugar al confirmar; en citas, cada solicitud confirmada consume un lugar.

- Q: Cuando el dueño guarda cambios de contenido, apariencia o catálogo en un sitio ya publicado, ¿deben aparecer inmediatamente o esperar aprobación del administrador? → A: Deben aparecer inmediatamente al guardar, sin autorización del administrador.

- Q: ¿Cuánto tiempo debe conservar WebExpress el nombre y teléfono del cliente después de la fecha de su cita o reservación? → A: Borrarlos automáticamente después de 90 días desde la fecha solicitada del servicio, para solicitudes pendientes, confirmadas, rechazadas o canceladas; conservar fecha, cupo y estado sin identificar al cliente.

- Q: Si falla el aviso de WhatsApp de una solicitud, ¿qué debe hacer WebExpress además de conservarla en el panel? → A: Mostrar el aviso como pendiente, reintentar automáticamente hasta tres veces después del intento inicial y marcarlo como fallido si no se logra enviar; la solicitud sigue disponible para gestionarla.

- Q: Si el administrador deshabilita la agenda de un negocio, ¿qué podrá hacer el dueño con las solicitudes que ya recibió? → A: Consultar, confirmar, rechazar y cancelar solicitudes existentes, respetando horarios y cupo; no recibir nuevas solicitudes. Referencia: review.md CHK024.

- Q: Si el dueño intenta salir de un formulario con cambios sin guardar, ¿qué debe hacer WebExpress? → A: Advertir y ofrecer «Seguir editando» o «Salir sin guardar». La vista previa conserva los cambios mientras el formulario siga abierto, sin guardarlos. Referencia: review.md CHK026.

- Q: Si el enlace de alta o recuperación del dueño está vencido, es inválido o ya fue utilizado, ¿cómo debe obtener uno nuevo? → A: Mostrar una explicación e indicar que contacte al administrador, quien genera y entrega un enlace nuevo; sin envío automático de correos. Referencia: review.md CHK022.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Registrar y publicar un negocio (Priority: P1)

Como administrador, quiero registrar, configurar y publicar negocios para entregarles una presencia pública propia.

**Why this priority**: Es el servicio central y permite entregar un sitio útil aun sin catálogo ni agenda.

**Independent Test**: Registrar un negocio, completar su información, autorizarlo y abrir su dirección desde una ventana sin sesión.

**Acceptance Scenarios**:

1. **Given** el panel del administrador, **When** registra un negocio y asigna dueño y perfil, **Then** aparece en el listado con su perfil y se propone la plantilla correspondiente.
2. **Given** cada perfil inicial, **When** se selecciona su plantilla, **Then** aparece su diseño diferenciado y los módulos iniciales de la tabla de perfiles.
3. **Given** un negocio autorizado con los datos mínimos, **When** el administrador revisa la vista previa y publica, **Then** obtiene una dirección pública independiente que muestra la configuración revisada.
4. **Given** un negocio incompleto o suspendido, **When** intenta publicarlo, **Then** se impide la acción y se indica qué falta o qué estado la impide.
5. **Given** un sitio publicado, **When** el administrador lo despublica o suspende el negocio, **Then** su dirección deja de mostrar el contenido comercial y de recibir solicitudes.
6. **Given** un negocio suspendido, **When** el administrador lo reactiva, **Then** el dueño recupera acceso y el sitio permanece sin publicar hasta una nueva publicación explícita.
7. **Given** un negocio con catálogo e identidad propios, **When** el administrador cambia la plantilla o deshabilita un módulo, **Then** conserva los datos; el módulo deshabilitado deja de estar disponible al público.

### User Story 2 - Mantener identidad y consultar el sitio (Priority: P1)

Como dueño, quiero actualizar mi información y apariencia mediante opciones predefinidas; como visitante, quiero conocer y contactar al negocio desde mi teléfono o computadora.

**Why this priority**: Hace que el sitio publicado sea útil y pueda mantenerse sin programación.

**Independent Test**: Con dos negocios de prueba, editar uno, revisar su vista previa y sitio público, y verificar que el segundo permanece igual.

**Acceptance Scenarios**:

1. **Given** el dueño de un negocio, **When** guarda nombre, descripción, logotipo, fotografías, colores, ubicación, contactos, redes y secciones permitidas, **Then** la vista previa refleja los cambios y, si el sitio ya está publicado, estos aparecen inmediatamente al guardar sin autorización del administrador; otro negocio no cambia.
2. **Given** un dueño autenticado, **When** intenta administrar otro negocio o cambiar plantilla, módulos o publicación, **Then** se impide la operación.
3. **Given** un sitio publicado, **When** un visitante lo abre en móvil o computadora sin cuenta, **Then** puede leer la información, navegar sus secciones y abrir los medios de contacto y redes configurados.
4. **Given** un sitio sin logotipo ni catálogo, **When** se consulta, **Then** muestra la identidad predeterminada de su plantilla y oculta la sección vacía del catálogo.
5. **Given** un negocio suspendido, **When** su dueño intenta acceder al panel, **Then** se informa la suspensión y se impide administrar el negocio.

6. **Given** un formulario del dueño con cambios sin guardar, **When** intenta salir de él, **Then** se advierte la posible pérdida y se ofrecen «Seguir editando» y «Salir sin guardar»; la primera opción conserva los cambios en el formulario y la segunda los descarta sin modificar los datos guardados. Abrir y cerrar la vista previa conserva los cambios mientras el formulario siga abierto, sin guardarlos.

7. **Given** un enlace de alta o recuperación vencido, inválido o ya utilizado, **When** el dueño intenta usarlo, **Then** se explica que el enlace no puede utilizarse y se indica contactar al administrador. El administrador puede generar y entregar uno nuevo, que permite completar el acceso sin crear otra cuenta para el mismo dueño; no se envía correo automáticamente.

### User Story 3 - Administrar e importar el catálogo (Priority: P2)

Como dueño, quiero mantener productos y servicios, individualmente o mediante CSV y Excel, para mostrar mi oferta sin capturar cada elemento repetidamente.

**Why this priority**: Agrega valor comercial al sitio; puede verificarse con un negocio de prueba sin agenda.

**Independent Test**: Crear, editar, categorizar, ocultar e importar artículos y comprobar el catálogo público.

**Acceptance Scenarios**:

1. **Given** un catálogo habilitado, **When** el dueño crea o edita un producto o servicio con nombre, descripción, precio e imágenes, **Then** el sitio publicado refleja inmediatamente los datos guardados y el precio en MXN, sin autorización del administrador.
2. **Given** artículos en distintas categorías, **When** el visitante recorre las categorías, **Then** encuentra los artículos visibles correspondientes.
3. **Given** un artículo visible, **When** el dueño lo oculta o elimina, **Then** deja de aparecer públicamente; ocultarlo conserva sus datos en el panel.
4. **Given** archivos CSV y Excel válidos, **When** el dueño los importa, **Then** se crean los registros válidos y se informa cuántos se agregaron, omitieron o rechazaron y por qué.
5. **Given** un archivo con columnas incorrectas, **When** se importa, **Then** no se agrega ningún registro y se muestran las columnas requeridas.
6. **Given** un artículo existente, **When** se reimporta el mismo tipo y nombre, **Then** se omite como duplicado sin sobrescribirlo.

### User Story 4 - Solicitar y gestionar citas o reservaciones (Priority: P2)

Como visitante, quiero consultar disponibilidad y enviar una solicitud; como dueño, quiero decidir cuáles aceptar y recibir avisos por WhatsApp.

**Why this priority**: Permite coordinar visitas en los negocios que habilitan agenda, sin gestión avanzada de recursos.

**Independent Test**: Configurar un negocio con agenda, enviar solicitudes desde su sitio y gestionarlas desde el panel, incluyendo dos solicitudes para el último lugar disponible.

**Acceptance Scenarios**:

1. **Given** una agenda habilitada, **When** el dueño define días, horarios, duración fija y cupo por horario, **Then** el visitante ve únicamente horarios futuros dentro de la atención configurada y con cupo confirmado disponible.
2. **Given** un horario disponible, **When** el visitante envía nombre, teléfono y horario, además del número de personas si es reservación, sin crear una cuenta, **Then** ve un acuse que indica «pendiente de confirmación» y el dueño encuentra la solicitud en su agenda.
3. **Given** varias solicitudes pendientes para un horario de cupo uno, **When** el dueño confirma una, **Then** se ocupa el único lugar; intentar confirmar otra se impide e informa falta de disponibilidad, incluso ante confirmaciones simultáneas.
4. **Given** una solicitud pendiente, **When** el dueño la rechaza o cancela, **Then** cambia al estado elegido sin ocupar cupo; cancelar una confirmada libera su lugar.
5. **Given** un horario fuera de atención, pasado o sin cupo, **When** se intenta enviar una solicitud, **Then** se rechaza con una explicación y no se registra una solicitud válida.
6. **Given** un número de WhatsApp de avisos configurado, **When** se registra una solicitud, **Then** el dueño recibe un aviso con negocio, horario, número de personas si es reservación y datos mínimos de contacto del solicitante.
7. **Given** un negocio sin número de avisos o una falla de entrega, **When** se registra una solicitud, **Then** permanece visible en el panel y el visitante obtiene el acuse; sin número no se intenta enviar un aviso.
8. **Given** solicitudes de varios negocios, **When** un dueño consulta su agenda o un visitante consulta disponibilidad, **Then** el dueño solo ve las de su negocio y el visitante no ve nombres, teléfonos ni detalles de otros solicitantes.

9. **Given** un horario de reservaciones con cupo seis, **When** se confirma una solicitud para cuatro personas, **Then** quedan dos lugares; una solicitud para tres personas no puede confirmarse y una para dos sí.

10. **Given** solicitudes en cualquiera de los cuatro estados cuya fecha de servicio fue hace más de 90 días, **When** el dueño consulta su historial, **Then** puede ver fecha, cupo y estado, pero no recuperar el nombre ni teléfono del solicitante; solicitudes dentro del plazo conservan esos datos.

11. **Given** una solicitud cuyo envío inicial de WhatsApp falla, **When** se procesa el aviso, **Then** el panel muestra pendiente y se realizan hasta tres reintentos automáticos; un envío exitoso lo marca como enviado y detiene los reintentos. Si todos fallan, se marca fallido. En todos los casos la solicitud permanece gestionable y no se duplica.

12. **Given** un negocio autorizado cuya agenda fue deshabilitada y conserva solicitudes, **When** el dueño consulta su panel, **Then** puede consultar, confirmar, rechazar y cancelar las solicitudes existentes; confirmar exige horario futuro válido y cupo disponible. El público no puede enviar nuevas solicitudes.

### Edge Cases

- Enlace de alta o recuperación vencido, inválido o utilizado: no conceder acceso, mostrar una explicación e indicar que se contacte al administrador para recibir uno nuevo. No revelar datos de cuentas a quien presente un enlace inválido ni crear una cuenta duplicada al regenerarlo.

- Salida de formulario con cambios sin guardar: advertir antes de abandonarlo; conservar los cambios con «Seguir editando» y descartarlos únicamente al elegir «Salir sin guardar». No agregar autoguardado ni borradores persistentes. La advertencia de cierre o recarga de la pestaña depende de las capacidades del navegador y puede usar su texto nativo; no se garantiza recuperar cambios tras cierre forzado o caída del navegador.

- Sin nombre, descripción, perfil, plantilla o medio de contacto: impedir publicar y señalar cada dato faltante.
- Sin logotipo: usar identidad predeterminada; sin artículos visibles: ocultar el catálogo público.
- Agenda deshabilitada: no mostrar disponibilidad pública ni permitir nuevas solicitudes; conservar los datos anteriores y el acceso del dueño a las solicitudes existentes para consultarlas, confirmarlas, rechazarlas o cancelarlas. Confirmar exige horario futuro válido y cupo disponible; la suspensión del negocio sigue bloqueando al dueño.
- Archivo ilegible o columnas obligatorias ausentes: no importar e indicar el problema. Filas inválidas en un archivo legible: rechazarlas individualmente e informar la fila y el motivo.
- Duplicados dentro del archivo o contra el catálogo: conservar el primer registro válido y omitir los posteriores con el mismo tipo y nombre normalizado.
- Cupo o duración nulos, negativos o no enteros: impedir guardar. Un intervalo que exceda el cierre del negocio no se ofrece.
- Número de personas vacío, cero, negativo o no entero en una reservación: impedir enviarla e indicar que se necesita un entero positivo. Si el grupo supera los lugares disponibles, rechazar la solicitud; volver a validar al confirmar.
- Solicitudes pendientes concurrentes: no reservan cupo. Toda confirmación vuelve a comprobar horario y capacidad.
- Cambio de horarios o cupo: no cancelar confirmaciones existentes; impedir configuraciones que las dejen fuera de atención o excedan la capacidad hasta que el dueño resuelva esas solicitudes.
- Suspensión o despublicación: conservar información y solicitudes; impedir consulta pública y nuevas solicitudes. La suspensión también bloquea al dueño.
- Cambio de plantilla: conservar información y catálogo; mostrar únicamente los contenidos admitidos por la nueva plantilla.
- Retención vencida: eliminar nombre y teléfono aunque la solicitud siga pendiente; aplicar el mismo plazo a confirmadas, rechazadas y canceladas. Conservar únicamente información de la solicitud que no identifique al cliente.
- Fallo de WhatsApp: conservar la solicitud y mostrar el aviso pendiente durante un máximo de tres reintentos posteriores al intento inicial (cuatro intentos en total). Detener los reintentos al enviar con éxito; si todos fallan, mostrar fallido. No crear solicitudes adicionales por reintentar. Sin número configurado, mostrar sin configurar y no intentar enviar.
- Dirección pública inexistente o no publicada: mostrar un mensaje genérico de sitio no disponible, sin datos privados.

## Requirements *(mandatory)*

### Functional Requirements

Los identificadores RF01–RF32 conservan la correspondencia con el documento de entrada.

| ID | Comportamiento requerido | Aceptación |
| --- | --- | --- |
| RF01 | El administrador registra negocios y les asigna un dueño. | Historia 1.1 |
| RF02 | El administrador asigna uno de los perfiles iniciales a cada negocio. | Historia 1.1–2 |
| RF03 | El administrador autoriza, suspende y reactiva negocios. Solo los autorizados pueden publicarse. | Historia 1.4–6 |
| RF04 | El administrador consulta el listado de negocios con nombre, perfil y estado. | Historia 1.1 |
| RF05 | Al asignar el perfil se propone su plantilla inicial, con un diseño diferente para cada perfil. Solo el administrador cambia la plantilla. | Historia 1.2, 1.7 |
| RF06 | Solo el administrador habilita o deshabilita los módulos disponibles por negocio; los datos de módulos deshabilitados se conservan. Deshabilitar la agenda solo detiene la recepción de nuevas solicitudes; el dueño conserva la gestión de las existentes. | Historia 1.7, 2.2, 4.12 |
| RF07 | El administrador y el dueño editan nombre, descripción, logotipo y fotografías del negocio. | Historia 2.1 |
| RF08 | El administrador y el dueño eligen colores y opciones visuales predefinidas en la plantilla. | Historia 2.1 |
| RF09 | El administrador y el dueño configuran ubicación y medios de contacto. | Historia 2.1, 2.3 |
| RF10 | El administrador y el dueño registran enlaces a las redes sociales del negocio. | Historia 2.1, 2.3 |
| RF11 | El administrador y el dueño editan contenido y visibilidad de las secciones permitidas, sin cambiar plantilla ni habilitar módulos desde las opciones del dueño. En un sitio publicado, los cambios de contenido, apariencia y catálogo aparecen inmediatamente al guardar, sin autorización del administrador. | Historia 2.1–2, 3.1 |
| RF12 | El administrador y el dueño consultan una vista previa que no publica un sitio despublicado. | Historia 1.3, 2.1 |
| RF13 | Solo el administrador publica y despublica el sitio; se valida autorización e información mínima. | Historia 1.3–5, 2.2 |
| RF14 | Cada negocio tiene una dirección pública única e independiente. | Historia 1.3 |
| RF15 | El dueño registra, edita y elimina productos y servicios de su negocio. | Historia 3.1, 3.3 |
| RF16 | El dueño organiza productos y servicios por categorías; el público consulta esa organización. | Historia 3.2 |
| RF17 | Cada artículo permite nombre, descripción, precio en MXN e imágenes; el nombre y un precio no negativo son obligatorios. | Historia 3.1 |
| RF18 | El dueño importa productos y servicios desde CSV o Excel, con validación de columnas, filas y duplicados y un resumen del resultado. | Historia 3.4–6 |
| RF19 | El dueño muestra u oculta artículos sin eliminar los que oculta. | Historia 3.3 |
| RF20 | El dueño configura días y horarios de atención de su negocio. | Historia 4.1 |
| RF21 | El dueño configura duración fija por negocio y cupo por horario, ambos enteros positivos; el cupo se consume únicamente al confirmar: un lugar por cita y un lugar por persona en reservaciones. | Historia 4.1, 4.3–4, 4.9 |
| RF22 | El público consulta días y horarios disponibles, sin datos de otros solicitantes. | Historia 4.1, 4.8 |
| RF23 | El visitante solicita una cita o reservación sin cuenta, con nombre, teléfono y horario; para reservaciones también indica un número entero positivo de personas que no exceda el cupo disponible. Recibe acuse de solicitud pendiente. | Historia 4.2, 4.5 |
| RF24 | El dueño consulta solicitudes de su negocio, con fecha, horario, solicitante, teléfono, estado y número de personas cuando sea reservación. | Historia 4.2, 4.8 |
| RF25 | El dueño confirma, rechaza o cancela conforme a los estados y capacidad definidos; ninguna confirmación puede superar el cupo: se comprueba la cantidad de personas en reservaciones y un lugar en citas. Cancelar libera exactamente los lugares consumidos. Con agenda deshabilitada se permiten estas mismas acciones sobre solicitudes existentes si el negocio sigue autorizado. | Historia 4.3–4, 4.9, 4.12 |
| RF26 | El dueño configura el número de WhatsApp que recibe avisos; es independiente del contacto público y puede quedar vacío. | Historia 4.6–7 |
| RF27 | Cada solicitud registrada genera un aviso automático al WhatsApp configurado. El panel muestra su estado: pendiente, enviado, fallido o sin configurar. Ante un fallo, se realizan hasta tres reintentos automáticos después del intento inicial; un éxito detiene los reintentos y agotar los cuatro intentos marca fallido. La solicitud nunca se elimina, invalida ni duplica por el resultado del aviso. | Historia 4.6–7, 4.11; SC-011 |
| RF28 | Cualquier visitante consulta sitios publicados y autorizados sin tener cuenta. | Historia 2.3 |
| RF29 | El sitio muestra únicamente la información comercial y oferta visibles del negocio correspondiente. | Historia 2.1, 3.1–3 |
| RF30 | El visitante puede utilizar los enlaces y medios de contacto configurados por el negocio. | Historia 2.3 |
| RF31 | El visitante explora el catálogo y sus categorías sin realizar compras o pagos dentro de WebExpress. | Historia 3.2 |
| RF32 | El sitio público permite leer, navegar, contactar y solicitar desde móvil y computadora sin desplazamiento horizontal de la página. | Historia 2.3, 4.2 |
| RF33 | El panel exige identificarse y restringe al dueño a su único negocio; el administrador administra todos los negocios. | Historia 2.2, 2.5, 4.8 |
| RF34 | Toda la interfaz, mensajes y ayuda se presentan en español de México y los precios en pesos mexicanos identificados como MXN. | Historias 2–4; SC-007 |
| RF35 | WebExpress elimina automáticamente nombre y teléfono del solicitante después de 90 días desde la fecha solicitada del servicio, independientemente del estado. Conserva fecha, cupo y estado sin identificar al cliente; los datos eliminados no pueden consultarse ni recuperarse desde la app. | Historia 4.10; SC-010 |

| RF36 | Ante el intento de salir de un formulario del dueño con cambios sin guardar, advertir y ofrecer «Seguir editando» o «Salir sin guardar». Conservar los cambios en la primera opción y descartarlos en la segunda, sin alterar datos guardados. La vista previa no guarda ni descarta el formulario abierto. | Historia 2.6 |
| RF37 | Ante un enlace de alta o recuperación vencido, inválido o utilizado, explicar que no puede usarse e indicar contactar al administrador. Solo el administrador genera y entrega el nuevo enlace al dueño correspondiente, sin duplicar cuentas ni enviar correos automáticamente. | Historia 2.7 |

### Reglas de negocio y perfiles iniciales

| Perfil | Diseño inicial | Catálogo | Agenda inicial |
| --- | --- | --- | --- |
| Boutique | Propio de boutique | Productos | Desactivada |
| Tienda | Propio de tienda | Productos | Desactivada |
| Comerciante independiente | Propio de comerciante independiente | Productos | Desactivada |
| Barbería | Propio de barbería | Servicios | Citas |
| Restaurante | Propio de restaurante | Productos o menú | Reservaciones |
| Antro | Propio de antro | Productos o menú | Reservaciones |

Cada perfil tiene una plantilla inicial con composición visual diferenciada; cambiar solo el nombre del negocio no constituye un diseño distinto. El administrador puede ajustar los módulos disponibles usando únicamente catálogo, citas y reservaciones definidos en esta versión. Un negocio usa como máximo una modalidad de agenda a la vez.

| ID | Regla y ejemplo verificable |
| --- | --- |
| RN01 | Todo negocio tiene un perfil. Ejemplo: no se completa el alta sin seleccionarlo. |
| RN02 | Todo negocio tiene una plantilla inicial asociada al perfil. Ejemplo: Restaurante propone el diseño de restaurante. |
| RN03 | Solo los módulos habilitados admiten nuevas operaciones públicas. La agenda deshabilitada conserva la gestión interna de solicitudes existentes. Ejemplo: no permite enviar solicitudes nuevas, pero el dueño puede confirmar una pendiente con horario y cupo válidos. |
| RN04 | Los datos están separados por negocio. Ejemplo: editar el teléfono de A no cambia el de B. |
| RN05 | Un negocio suspendido no mantiene sitio público ni puede publicarlo. Ejemplo: su dirección muestra sitio no disponible. |
| RN06 | Publicar requiere nombre, descripción, perfil, plantilla y al menos un medio de contacto. Ejemplo: sin contacto se explica el faltante. |
| RN07 | Personalizar un negocio no altera otros. Ejemplo: cambiar colores en A conserva los colores de B. |
| RN08 | Las direcciones públicas son independientes. Ejemplo: la dirección de A nunca muestra el sitio de B. |
| RN09 | Los artículos pertenecen a un solo negocio. Ejemplo: el dueño de A no puede editar un artículo de B. |
| RN10 | Los artículos ocultos no aparecen públicamente. Ejemplo: ocultar un servicio lo retira de su categoría pública. |
| RN11 | Cada solicitud pertenece al negocio visitado. Ejemplo: reservar en A no aparece en la agenda de B. |
| RN12 | El dueño solo administra su negocio. Ejemplo: una dirección directa al panel de otro negocio no permite verlo ni editarlo. |
| RN13 | La disponibilidad respeta atención, duración y cupo. Ejemplo: si cierra a las 18:00 y la duración es 60 minutos, no se ofrece iniciar a las 17:30. |
| RN14 | Una solicitud solo queda confirmada cuando el dueño la acepta con cupo disponible. Ejemplo: dos pendientes no ocupan lugares; con cupo uno solo una puede confirmarse. |
| RN15 | La personalización usa opciones predefinidas sin programación por negocio. Ejemplo: el dueño cambia logotipo y colores desde el panel. |

Estados de solicitud: pendiente → confirmada, rechazada o cancelada; confirmada → cancelada. Rechazada y cancelada son estados finales. Una cita confirmada ocupa un lugar. Una reservación confirmada ocupa tantos lugares como personas indicadas; las pendientes no ocupan cupo. Cancelar una confirmada libera la misma cantidad que consumió. La agenda pública muestra disponibilidad, no una lista de clientes. No se asignan mesas, empleados ni recursos.

### Key Entities *(include if feature involves data)*

- **Usuario administrativo**: persona identificada con rol administrador o dueño; el dueño está asociado a un negocio.
- **Negocio**: nombre, descripción, dueño, perfil, plantilla, módulos, identidad, ubicación, contactos, redes, dirección pública, autorización y estado de publicación.
- **Perfil comercial**: uno de los seis giros iniciales, con su plantilla y módulos predeterminados.
- **Plantilla**: diseño reutilizable de un perfil, secciones y opciones visuales que pueden configurarse sin programación.
- **Artículo de catálogo**: producto o servicio perteneciente al negocio, con nombre, descripción, precio MXN, imágenes, categoría y visibilidad.
- **Categoría**: agrupación de artículos dentro del catálogo de un negocio.
- **Disponibilidad**: días y horarios de atención, duración fija, modalidad y cupo por horario del negocio.
- **Solicitud**: negocio, nombre y teléfono del solicitante, fecha, horario, modalidad, estado y número de personas para reservaciones; nombre y teléfono se eliminan automáticamente después del plazo de 90 días desde la fecha solicitada del servicio; al confirmar consume un lugar si es cita o tantos lugares como personas si es reservación.
- **Aviso de WhatsApp**: asociado a una solicitud, con estado de envío y número de intentos visibles en el panel; admite un intento inicial y hasta tres reintentos. El estado enviado indica aceptación por el servicio de mensajería, no lectura por el dueño. No requiere conservar otra copia permanente del nombre o teléfono del solicitante.
- **Importación**: archivo presentado por el dueño y resultado visible por registros agregados, omitidos y rechazados.

### Fuera de alcance

Quedan excluidos: constructor visual libre; plantillas hechas desde cero por cliente; carrito y pagos en línea; facturación electrónica; inventario avanzado; punto de venta; aplicaciones móviles nativas; CRM avanzado; campañas y automatización comercial; integraciones con plataformas de pago; múltiples sucursales; asignación de mesas, recursos o empleados; edición de código por clientes.

La captación de clientes es contexto del servicio, no un módulo de ventas. Tampoco se incorporan funciones nuevas por inferencia del giro comercial: cualquier ampliación requiere propuesta y actualización de la especificación.

## Success Criteria *(mandatory)*

### Measurable Outcomes

Las siguientes metas se comprueban usando el panel, los sitios públicos y el teléfono receptor de avisos; no requieren leer código. Los tiempos son objetivos iniciales de aceptación, no resultados ya medidos.

- **SC-001**: Con textos, fotos y contactos preparados, el administrador configura y publica un negocio de cada uno de los seis perfiles en un máximo de 20 minutos por negocio, sin programar; los seis muestran diseños diferenciados y direcciones independientes.
- **SC-002**: Al menos 4 de 5 personas no técnicas, con una cuenta de dueño de prueba, cambian logotipo, colores, contacto y un artículo en un máximo de 10 minutos sin ayuda del equipo de desarrollo. En un sitio publicado, al recargarlo después de guardar se ven los cambios sin intervención del administrador. Ante salida de un formulario editado, «Seguir editando» conserva los cambios y «Salir sin guardar» mantiene intacta la versión guardada.
- **SC-003**: En móvil y computadora, el 100 % de los recorridos de consultar información, abrir una categoría, contactar y enviar una solicitud se completa sin cuenta pública ni desplazamiento horizontal de página; enviar la solicitud toma como máximo 2 minutos con los datos preparados.
- **SC-004**: Al importar un archivo CSV y uno Excel de 50 filas válidas cada uno, con nombres distintos, aparecen exactamente 100 artículos. Reimportarlos agrega cero duplicados; las pruebas con columnas o filas inválidas muestran el motivo correspondiente.
- **SC-005**: Para citas, con cupo dos y cinco solicitudes pendientes, se confirman como máximo dos. Para reservaciones, con cupo seis y solicitudes pendientes para cuatro, tres y dos personas, ninguna ocupa cupo inicialmente; confirmar la de cuatro impide confirmar la de tres y permite la de dos. Cancelar la de cuatro libera exactamente cuatro lugares. La agenda pública refleja estos cambios y una reservación sin número entero positivo de personas se rechaza. Después de deshabilitar la agenda, se impiden nuevas solicitudes públicas y el dueño conserva las cuatro acciones sobre las existentes conforme a su estado, horario y cupo.
- **SC-006**: En pruebas con dos negocios y sus dueños, el 100 % de los intentos de consultar o modificar información ajena se bloquea. Editar un negocio, ocultar artículos o suspenderlo no altera el otro.
- **SC-007**: Todos los textos propios de WebExpress revisados en los recorridos de aceptación están en español de México y todos los precios están identificados como MXN.
- **SC-008**: Con WhatsApp configurado y el servicio de mensajería disponible, cinco solicitudes de prueba generan cinco avisos recibidos en un máximo de 2 minutos cada uno. Sin número configurado, las cinco solicitudes permanecen consultables y gestionables en el panel.
- **SC-009**: El administrador suspende o despublica un sitio y, al recargar su dirección sin sesión, deja de verse su contenido y de admitirse solicitudes en todos los casos probados. Reactivar no lo publica automáticamente.

- **SC-010**: Con solicitudes de prueba de los cuatro estados y fechas de servicio de hace 89 y 91 días, el dueño puede consultar nombre y teléfono en las de 89 días; en el 100 % de las de 91 días esos datos ya no están disponibles y permanecen fecha, cupo y estado sin identificar al cliente. La comprobación se realiza desde el panel con datos de prueba preparados.

- **SC-011**: En una prueba de falla de mensajería preparada, el panel muestra pendiente mientras se reintenta, y fallido después de cuatro intentos fallidos en total. En otra prueba donde el servicio se recupera, el aviso cambia a enviado y el contador deja de aumentar. En ambas pruebas existe exactamente una solicitud y el dueño puede gestionarla; sin número configurado se muestran cero intentos y estado sin configurar.

## Assumptions

Estos supuestos concretan detalles no definidos en el documento original y pueden ajustarse durante la revisión sin agregar funcionalidades nuevas.

- Hay un dueño por negocio y un negocio por dueño en v1. El administrador da de alta o asigna su acceso y atiende la renovación de enlaces de alta o recuperación vencidos, inválidos o utilizados; genera y entrega un enlace nuevo sin envío automático de correos. No existe autorregistro público de negocios ni gestión de equipos.
- Los negocios nuevos quedan pendientes de autorización y sin publicar. La autorización y la publicación son decisiones separadas del administrador.
- Decisión confirmada: en un sitio ya publicado, los cambios de contenido, apariencia y catálogo aparecen inmediatamente al guardar, sin autorización del administrador. La configuración guardada de agenda también actualiza la disponibilidad; no existe un flujo de aprobación por edición. La vista previa permite revisar antes de guardar y no publica por sí sola.
- La URL independiente puede pertenecer al espacio de direcciones de WebExpress; no se exige contratar o conectar dominios propios en v1.
- El contacto mínimo para publicar es teléfono o correo electrónico; ubicación, imágenes, redes y logotipo son opcionales. No se exige un catálogo para publicar.
- La agenda utiliza la hora local del negocio, visible al seleccionar horarios. El administrador la establece al configurar el negocio; no se asume una única zona horaria para todo México.
- La duración fija se expresa en minutos. Los horarios se generan dentro de la atención configurada sin superponerse. En citas, cada solicitud confirmada ocupa un lugar. En reservaciones se captura el número de personas y se descuenta esa cantidad del cupo al confirmar, sin asignar mesas ni recursos.
- No se obliga al visitante a seleccionar un servicio para solicitar: solicita un horario al negocio. La duración no depende del artículo del catálogo.
- La confirmación, rechazo o cancelación se administra en el panel. No se agregan avisos automáticos al visitante ni autoservicio para cancelar; el negocio puede contactarlo con los datos proporcionados.
- Para importar se aceptan CSV y Excel .xlsx con columnas tipo, nombre y precio obligatorias; descripción y categoría son opcionales. Los tipos admitidos son producto y servicio. Las imágenes se administran desde el panel y no se importan en v1.
- Un duplicado tiene igual tipo y nombre tras ignorar mayúsculas y espacios al inicio o final, dentro del mismo negocio. Importar no actualiza artículos existentes; las filas válidas nuevas se agregan y las inválidas se reportan individualmente.
- Los avisos de WhatsApp son automáticos, no enlaces que exigen al visitante enviar un mensaje. Dependen de un servicio de envío habilitado para WebExpress y de un número receptor válido; el proveedor se define durante la planificación.
- Solo se solicitan datos necesarios para administrar el negocio y atender solicitudes. No se incluyen claves ni secretos en el código ni en documentos del proyecto. La agenda pública nunca expone datos personales de solicitantes. Por decisión confirmada, WebExpress elimina nombre y teléfono después de 90 días desde la fecha solicitada del servicio en todos los estados. El plazo regula los datos conservados en WebExpress; no elimina mensajes ya entregados al WhatsApp del negocio.
- La evaluación se realiza con conectividad estable, contenido preparado y teléfonos de prueba disponibles. Los objetivos de 20 minutos de configuración, 10 de edición y 2 de solicitud y aviso son metas propuestas para hacer verificable la rapidez de v1.
