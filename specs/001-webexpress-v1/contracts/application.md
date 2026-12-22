# Contratos de aplicación

Versión de diseño 1. Fuente: [spec](../spec.md), [modelo](../data-model.md). HTTPS, JSON UTF-8 y mensajes visibles en español de México. Clave publicable no concede acceso administrativo. No incluir claves secretas en el navegador.

## Rutas y experiencia

| Ruta | Actor | Comportamiento |
| --- | --- | --- |
| `/ingresar` | Administrador/dueño | Auth correo/contraseña; errores genéricos, cerrar sesión y atención de enlace de alta/recuperación. Sin registro público. |
| `/acceso` | Invitado por administrador | Canjear enlace Auth y establecer contraseña; no guardar token en logs. Si está vencido, es inválido o ya fue utilizado, explicar que no puede usarse y remitir al administrador para uno nuevo, sin revelar datos de cuentas. |
| `/admin/negocios` | Administrador | Listar/registrar, autorizar/suspender/reactivar, asignar perfil/plantilla/módulos y publicar/despublicar. |
| `/panel` | Dueño o administrador autorizado | Información, apariencia, catálogo, importación, horarios, solicitudes y estado de avisos. |
| `/panel/vista-previa` | Dueño propio/administrador | Mismo renderizador público con cambios locales no guardados; nunca publica por sí solo. |
| `/n/:slug` | Público | Sitio del negocio autorizado/publicado; otra condición muestra mensaje genérico. |
| `/n/:slug/catalogo` | Público | Categorías y artículos visibles del catálogo habilitado. |
| `/n/:slug/agenda` | Público | Disponibilidad y solicitud según modo; reservación exige personas. |

Escritura exitosa invalida datos locales y muestra contenido guardado; no requiere un despliegue. Estado de carga explícito, botón de envío deshabilitado durante solicitud, acuse pendiente tras guardado. Fechas en zona del negocio, precios MXN. Navegación por teclado, etiquetas de formulario y errores junto al campo; pruebas móvil 390px y escritorio 1366px, sin scroll horizontal.

En formularios del dueño, intentar salir con cambios sin guardar abre la advertencia «Seguir editando» / «Salir sin guardar». Continuar conserva el formulario; salir descarta los cambios locales sin modificar datos guardados. La vista previa conserva el formulario abierto. Para recarga o cierre de pestaña se usa la advertencia nativa cuando el navegador la permita; no hay autoguardado ni recuperación garantizada tras cierre forzado.

## Convenciones

Respuesta de éxito: `data` y, cuando aplica, `page`/`next_cursor`. Error: `error.code`, `error.message`, `error.fields` opcional, `request_id` sin datos personales. UUID opacos; tiempos ISO 8601 con zona; precio como cadena decimal. Campos desconocidos o administrativos en formularios de dueño se rechazan. Paginación máxima 50 registros. `expected_version` controla conflictos de edición.

| Código | HTTP Edge | Resultado visible |
| --- | --- | --- |
| VALIDATION_ERROR | 422 | Corregir campos señalados; no escribir datos inválidos. |
| UNAUTHENTICATED | 401 | Iniciar sesión. |
| FORBIDDEN | 403 | No tienes permiso; sin datos del negocio ajeno. |
| SITE_UNAVAILABLE | 404 | Sitio no disponible, sin revelar estado privado. |
| SLOT_UNAVAILABLE | 409 | Horario/cupo no disponible; actualizar disponibilidad. |
| VERSION_CONFLICT / INVALID_TRANSITION | 409 | Recargar antes de continuar. |
| RATE_LIMITED | 429 | Intentar más tarde, con `Retry-After`. |
| INTERNAL_ERROR | 500 | Mensaje genérico y referencia de soporte; nunca SQL/tokens. |

Las RPC de PostgREST usan sus códigos y envelope propios; el adaptador del cliente los convierte a estos códigos de dominio. No asumir que una RPC responde idéntico a una Edge Function.

## Interfaces públicas: Supabase Edge Functions

Base `/functions/v1`. Sin sesión obligatoria; no exponer tablas privadas ni RPC internas al rol anon.

| Operación | Entrada | Salida y reglas |
| --- | --- | --- |
| `GET public-site?slug=...` | slug | Contenido y configuración visual permitidos; sin owner_id, ajustes privados, roles ni teléfonos de solicitantes. Validar publicado/autorizado en cada lectura. |
| `GET public-site/catalog?slug=...&category=...&cursor=...` | slug, categoría/cursor opcionales | Artículos visibles, categorías del negocio, precios, referencias a medios autorizados. Catálogo deshabilitado no devuelve artículos. |
| `GET public-site/availability?slug=...&from=YYYY-MM-DD&to=YYYY-MM-DD&party_size=...` | rango ≤31 días; personas para reservaciones, 1 para citas | slot_id, inicio, fin, zona y lugares disponibles. Si hay personas, filtrar slots capaces de recibir al grupo. Sin detalles de solicitudes. |
| `GET public-site/media/{media_id}?slug=...` | identificador | Bytes y Content-Type; autorizar negocio, módulo, visibilidad de artículo y pertenencia. 404 si no visible. Sin redirección a URL firmada. |
| `POST submit-request` | business_slug, slot_id, customer_name, customer_phone, party_size si reservación, submission_key UUID | 201: request_id, state=pending, horario, personas y acuse. El servidor deriva negocio, modalidad y vencimiento; nunca confía en state/capacity del cliente. Repetición idéntica de clave devuelve el mismo acuse; payload distinto con la misma clave da 409. |

Idempotencia conserva un fingerprint técnico del payload solo durante 24 horas; borrarlo después y no guardar contenido identificable adicional. La clave de solicitud se conserva sin contacto. Después de ese plazo la repetición solo devuelve acuse genérico existente, nunca datos del solicitante. No existe consulta pública de solicitudes por ID ni actualización pública de estado.

Límites iniciales contra envíos accidentales/abuso: 5 solicitudes por 10 minutos por origen y negocio, más 60 por hora por origen. Aplicarlos en PostgreSQL antes de insertar; contadores efímeros en esquema privado, eliminar en 24 horas. Identificador del origen minimizado con funciones estándar disponibles en backend; no registrar IP completa ni usarlo como identidad de negocio. Estos límites son configuración operativa y se validan contra uso real. CORS permite orígenes del frontend configurados, pero nunca sustituye autorización ni límites.

## Operaciones autenticadas: Supabase Auth y RPC

El cliente inicia sesión con Supabase Auth y adjunta el token de usuario. Las RPC verifican rol real y asociación actual antes de leer/escribir; no aceptan un rol enviado por React. RLS y permisos complementan esa verificación.

| RPC/función | Actor | Entrada principal | Resultado/invariantes |
| --- | --- | --- | --- |
| `manage-owner` Edge | Admin | action create/invite/recovery, business_id, email cuando aplica | Valida usuario admin antes de usar Auth Admin. Alta idempotente, asociación única; enlace nativo de un solo uso entregado solo al admin y sin persistencia/logs. En fallo parcial, reintentar asociación sin crear dueño duplicado. Ante enlace vencido, inválido o utilizado, el administrador genera y entrega uno nuevo para la misma cuenta; no hay envío automático de correos. |
| `list_businesses` | Admin | cursor | Listado con nombre, perfil, estado y publicación. |
| `register_business` | Admin | owner_id, slug, profile_code, timezone, name | Negocio pending, sin publicar, plantilla y módulos iniciales. |
| `configure_business` | Admin | business_id, profile_code/template_key/modules/timezone, expected_version | Configuración válida; conserva contenido. Deshabilitar agenda conserva solicitudes y su gestión interna. Los cambios de modalidad u horarios incompatibles con confirmadas se rechazan. |
| `change_business_status` | Admin | business_id, authorize/suspend/reactivate | Suspender despublica atómicamente. Reactivar no publica. |
| `set_publication` | Admin | business_id, published | Valida mínimos y autorización; false oculta sin borrar. |
| `get_editor_business` | Propio/admin | business_id | Contenido y configuración autorizados para panel, no secretos. |
| `save_business_content` | Propio/admin | campos permitidos, expected_version | Validar plantilla y mínimos de sitio publicado; guardar sin aprobación. |
| `save_notification_settings` | Propio/admin | whatsapp_recipient opcional, consentimiento | Datos privados; no enviar avisos históricos si antes faltaba número. |
| `list_catalog` / `save_catalog_item` / `delete_catalog_item` | Propio/admin | paginación o artículo/categoría/version | Validación monetaria, pertenencia y visibilidad; no borrar datos ajenos. |
| `save_category` | Propio/admin | nombre, business_id | Categoría del negocio; normalización y unicidad. |
| `import_catalog_batch` | Propio/admin | import_key, filas normalizadas, row_number | Resultados por fila y conteos; máximo 100 filas por llamada, hasta 1,000 por archivo. |
| `save_schedule` | Propio/admin | atención, duración, cupo, overrides de horarios, expected_version | Bloqueo transaccional; protege confirmadas futuras. |
| `list_requests` | Propio/admin | business_id, rango, estado, cursor | Datos de solicitud y aviso; contactos solo antes del vencimiento. |
| `transition_request` | Propio/admin | request_id, target_state, expected_version | Confirmación atómica con recálculo de cupo y horario futuro válido; cancelación libera consumo. Estas acciones siguen disponibles sobre solicitudes existentes con agenda deshabilitada y negocio autorizado. |

La carga de medios utiliza Storage SDK con RLS por propietario, MIME/tamaño y negocio. Una RPC de registro asocia el objeto al contenido/artículo del mismo negocio; no basta conocer una ruta. Vista previa descarga medios con sesión autenticada. Administración de roles solo mediante proceso privilegiado, sin endpoint público de autoasignación.

## Compatibilidad y aceptación

Los endpoints internos para crear solicitudes, reclamar avisos y purgar PII tienen ejecución revocada a anon/authenticated; solo funciones backend/trabajos autorizados pueden invocarlos. Sin lecturas públicas de tabla ni bypass por un endpoint alternativo.

Validar este contrato con dos dueños, un administrador, un visitante sin sesión y un dueño suspendido. Incluir invocación directa a operaciones sin usar controles visuales: ocultar un botón no constituye control de permisos. Probar concurrencia real de confirmaciones y ajuste de capacidad, además de los recorridos de UI.
