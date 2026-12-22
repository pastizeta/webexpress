# Modelo de datos: WebExpress v1

Diseño PostgreSQL administrado por Supabase. Los nombres técnicos son internos; la interfaz usa español. UUID para identidades, `timestamptz` para instantes, `date`/`time` para calendario local y `numeric(12,2)` para MXN. Todas las tablas de negocio incluyen `created_at`/`updated_at` y claves foráneas. RLS habilitada; permisos denegados salvo concesión explícita.

## Entidades

| Entidad | Campos principales | Relaciones y validaciones |
| --- | --- | --- |
| `auth.users` | id, email, credenciales administradas por Auth | No duplicar contraseñas ni modificar desde cliente. Email identifica al operador; público sin cuenta. |
| `operator_roles` | user_id, role: admin/owner | user_id único; tabla privada, modificable solo por operación privilegiada. No derivar rol de user_metadata. |
| `commercial_profiles` | code, label, template_key, default_catalog, default_agenda | Seis registros: boutique, tienda, comerciante, barbería, restaurante, antro. Catálogo y agenda predeterminados según spec. |
| `businesses` | id, owner_id, slug, profile_code, template_key, status, published, catalog_enabled, agenda_mode, timezone, version | owner_id único FK Auth; slug único normalizado e inmutable en v1. status pending/authorized/suspended. agenda_mode off/appointment/reservation. Solo administrador cambia estos campos. |
| `business_content` | business_id, name, description, phone, email, location_text, logo_media_id, colors, social_links, sections, version | Uno por negocio. Nombre no vacío; borrador admite resto incompleto. JSON acotado por esquema de plantilla, sin HTML/CSS/JS libre. Si ya está publicado, impedir borrar los mínimos de publicación. |
| `business_private_settings` | business_id, whatsapp_recipient, recipient_consent_at | Datos no públicos. Teléfono opcional normalizado; consentimiento operativo del receptor al habilitar avisos. |
| `categories` | id, business_id, name, normalized_name | Nombre único normalizado por negocio. Cada artículo referencia categoría del mismo negocio. |
| `catalog_items` | id, business_id, kind, name, normalized_name, description, price_mxn, category_id, visible, version | kind product/service; nombre y precio ≥0 requeridos. Unique(business_id, kind, normalized_name). Categoría opcional. Eliminación física del artículo y sus vínculos de medios. |
| `media_assets` | id, business_id, storage_path, mime_type, byte_size, purpose, item_id, display_order | Ruta única en bucket privado; purpose logo/gallery/item. item_id del mismo negocio si es imagen de artículo. Restricciones de MIME/tamaño; no almacenar URL firmada. |
| `schedule_settings` | business_id, duration_minutes, default_capacity, version | Una duración fija y entero positivo. Capacidad predeterminada positiva; no modifica cupo confirmado sin validar. |
| `opening_periods` | id, business_id, weekday, start_time, end_time, ends_next_day | Uno o varios intervalos semanales sin superposición. Un horario nocturno se representa con cierre al día siguiente; duración máxima 24 h. |
| `booking_slots` | id, business_id, starts_at, ends_at, capacity, enabled | Unique(business_id, starts_at); capacity entero positivo. Intervalos no superpuestos y alineados con atención/duración. Puede fijarse cupo particular por horario. |
| `booking_requests` | id, business_id, slot_id, mode, party_size, state, requested_service_date, pii_expires_at, submission_key, submission_fingerprint, fingerprint_expires_at, version | mode snapshot; party_size=1 en cita, entero positivo en reservación. state pending/confirmed/rejected/cancelled. Unique(business_id, submission_key). Fecha local del servicio, no fecha de captura, define vencimiento. Fingerprint solo para idempotencia durante 24 h; eliminarlo al vencer. |
| `request_contacts` | request_id, business_id, customer_name, customer_phone | Uno por solicitud; obligatorios en captura. Solo panel autorizado y worker antes de vencer. Se elimina la fila, conservando booking_requests. |
| `whatsapp_notifications` | id, request_id, business_id, state, attempt_count, next_attempt_at, lease_until, provider_message_id, last_error_code | Un aviso por solicitud. state pending/sent/failed/unconfigured; 0–4 intentos. Sin copia de nombre, teléfono del solicitante ni cuerpo del mensaje. |
| `import_batches` | id, business_id, owner_id, import_key, created_count, skipped_count, rejected_count, created_at | Unique(business_id, import_key). Resultado técnico de una importación; no archivo original. |
| `import_rows` | batch_id, row_number, result, error_code, item_id | Unique(batch_id,row_number); estados created/skipped/rejected. Permite reanudar y responder idempotentemente sin duplicar conteos. No guardar contenido bruto del archivo. |

Las FK compuestas con `business_id` impiden vincular categorías, medios, horarios o solicitudes de otro negocio. Crear índices sobre propietario, slug, negocio/categoría, negocio/horario/estado, `pii_expires_at` y avisos pendientes/próximo intento. Roles y contactos nunca se proyectan públicamente.

Contadores técnicos de límites de envío se guardan en esquema privado por negocio/origen minimizado/ventana, con expiración máxima de 24 h; no almacenan IP completa ni se convierten en perfil de cliente. No son entidades visibles del producto.

Los datos de plantilla son un registro versionado en código con seis claves válidas; no se construye un editor de plantillas. Colores y secciones se validan por lista de opciones de cada clave. Cambiar plantilla conserva contenido y catálogo aunque algunas secciones dejen de mostrarse.

## Permisos

| Recurso/operación | Visitante | Dueño | Administrador | Trabajo interno |
| --- | --- | --- | --- | --- |
| Sitio/catálogo visible | Proyección de negocio publicado y autorizado | Igual o vista previa propia | Vista previa de cualquiera | Sin necesidad |
| Control del negocio | Ninguno | Lectura propia si no suspendido | RPC administrativas | Ninguno |
| Contenido/catálogo/agenda | Ninguno | Lectura/escritura propia si no suspendido | Lectura/escritura | Ninguno |
| Disponibilidad | Solo proyección sin datos personales | Propia | Todas | Ninguno |
| Crear solicitud | Edge pública validada | Mismo flujo público | Mismo flujo público | Ninguno |
| Contactos y estados | Ninguno | Propios antes de expiración | Todos antes de expiración | Envío/purga mínimos |
| Roles/secretos/intentos | Ninguno | Solo lectura de estado de aviso propio | Rol por operación privilegiada | Actualización acotada |

Usar esquema privado para tablas y funciones internas y un esquema expuesto con RPC explícitas. Revocar ejecución por defecto a PUBLIC. RPC autenticadas verifican `auth.uid()`, rol y negocio; funciones con privilegios elevados fijan `search_path` y califican objetos. La aplicación no puede actualizar directamente `state`, `capacity`, `published`, roles ni contactos. Una clave privilegiada no sustituye estos controles en Edge Functions: validar usuario explícitamente antes de usarla.

## Estados y transacciones

### Negocio

- Alta: pending + published=false.
- Autorizar: pending → authorized; no publica por sí solo.
- Suspender: pending/authorized → suspended y published=false en la misma transacción.
- Reactivar: suspended → authorized; mantiene published=false.
- Publicar: exige authorized, nombre, descripción, perfil, plantilla y teléfono o email. Despublicar no elimina datos.
- Guardar contenido de negocio publicado actualiza lo visible inmediatamente; no existe copia pendiente ni aprobación editorial.
- Suspensión bloquea nuevas lecturas y mutaciones del dueño incluso con sesión Auth todavía válida. El administrador conserva acceso para atender el negocio.

### Solicitud y ocupación

- pending → confirmed/rejected/cancelled; confirmed → cancelled. Finales: rejected/cancelled.
- Consumo = suma de party_size de solicitudes confirmed; party_size siempre uno para citas.
- Toda creación/confirmación/cancelación/cambio de horario toma el bloqueo de negocio y horario. Validar permiso, modo, fecha futura, publicación para nuevas solicitudes, atención y capacidad. Confirmación de una solicitud existente requiere negocio autorizado, horario futuro válido y cupo disponible, aunque la agenda esté deshabilitada. Deshabilitar la agenda impide únicamente nuevas solicitudes públicas; conserva consulta, confirmación, rechazo y cancelación de las existentes. Despublicar tampoco impide gestionarlas.
- Al confirmar, comprobar de nuevo consumo + party_size ≤ capacity y escribir estado en la misma transacción. Cancelar cambia estado, no decrementa un contador separado.
- Una repetición del mismo cambio al mismo estado devuelve el resultado actual sin generar efectos nuevos. Transición distinta desde estado final produce conflicto.
- Ajustar duración, horario, zona horaria, modalidad o capacidad no puede invalidar confirmadas futuras; debe resolverse su cancelación antes. Pendientes se conservan, pero no podrán confirmarse si su horario quedó inválido. Cambiar entre citas y reservaciones requiere resolver confirmadas incompatibles; no convertir solicitudes históricas. Deshabilitar la agenda es una excepción: conserva modalidad de cada solicitud, horarios y cupos necesarios para gestionarla; no cancela confirmadas ni impide confirmar pendientes válidas.
- No confirmar horarios pasados. Las pendientes antiguas permanecen pendientes hasta acción del dueño; su retención vence igualmente.

### Horarios

Expandir calendario semanal en intervalos locales y convertir a instantes UTC usando zona IANA del negocio. Materializar horarios de forma idempotente en cada consulta de hasta 31 días. Nunca generar fuera de la jornada ni modificar slots confirmados silenciosamente. Una jornada nocturna se ancla al día de inicio; `requested_service_date` es la fecha local del comienzo del slot. Saltar horas locales inexistentes y distinguir por desplazamiento UTC las repetidas.

### Avisos y retención

La creación pública guarda solicitud + contacto + aviso en una transacción. Sin destinatario: unconfigured, contador cero; configurarlo después no dispara avisos históricos. Con destinatario: pending y primer intento inmediato; Cron recupera pendientes. Reclamo con bloqueo y lease evita dos workers sobre la misma fila. Incrementar intento antes de la llamada, detener al aceptar Meta, fallar al agotar cuatro. Lease vencido permite recuperación sin superar el máximo.

`pii_expires_at` = inicio del día local del servicio + 91 días de calendario convertido a UTC. Todas las proyecciones de contactos filtran `now < pii_expires_at`; purga diaria elimina contactos vencidos. No persistir PII en reintentos, logs ni resultados de importación. Antes de enviar el worker verifica vencimiento; no enviar si faltan contactos. La restauración de respaldo ejecuta purga antes de servir tráfico. Retención del proveedor y mensajes externos se documentan como límites operativos.

## Importación y concurrencia editorial

Nombre normalizado: recortar extremos y convertir a minúsculas; preservar acentos y espacios interiores conforme a la spec. Precio decimal de hasta dos posiciones; no usar flotante monetario. Primera fila válida gana dentro del archivo; duplicados existentes se omiten, no se sobrescriben. Validar columnas completas antes de cualquier alta. Filas válidas se procesan individualmente dentro de lotes de 100 con resultado por fila; transacción e identificador de lote permiten reintentar sin duplicar artículos o conteos.

Contenido, artículos y configuración llevan `version`: guardar requiere versión esperada; si cambió, devolver conflicto y pedir recargar, sin sobrescribir silenciosamente la edición de otro operador. Es un control de integridad, no historial ni nueva función colaborativa.
