# Contratos de operación e integración

## WhatsApp

Supabase Edge Function `dispatch-whatsapp` llama al endpoint de mensajes de Meta Cloud API usando versión explícita, sender id y token de servidor. Contenido de plantilla: negocio, fecha/hora/zona, modalidad, personas cuando corresponda, nombre y teléfono de contacto del solicitante. Resolverlos al enviar desde filas autorizadas; no persistir el cuerpo ni registrarlo. El destinatario proviene de configuración privada del negocio, no del visitante.

- Crear una fila de aviso por solicitud en el mismo commit. Estado sin configurar y cero intentos si no hay receptor.
- Disparar primer procesamiento tras commit; Cron cada minuto recupera pendientes. La respuesta pública depende del commit de solicitud, no de que Meta responda.
- Reclamar aviso atómicamente con lease de 60 s; timeout HTTP de 15 s. Incrementar intentos antes de llamar. Ningún proceso reclama otro lease activo.
- Máximo cuatro intentos: inicial y tres reintentos con esperas de 1, 5 y 15 min desde fallo anterior. No reintentar después de aceptación. Una caída de worker cuenta el intento reservado y permite recuperar al vencer el lease, respetando el límite.
- Meta acepta y devuelve identificador: sent. Respuesta fallida o timeout: pending hasta el siguiente intento; al cuarto fallo, failed. Persistir código técnico depurado, sin cuerpos del proveedor.
- El panel muestra Pendiente/Enviado/Fallido/Sin configurar y contador. Enviado no significa leído ni garantiza entrega final. SC-008 requiere comprobar recepción real.
- No duplicar la solicitud. Una respuesta ambigua del proveedor puede duplicar un aviso; no afirmar exactly-once. No añadir reenvío manual ni seguimiento de lectura fuera de spec.
- Worker y Cron se autentican mediante secreto de servidor; rotación y almacenamiento en Vault/Edge Secrets. Un visitante no puede ejecutar el worker con la clave publicable. Nunca habilitar un worker público sin verificación interna.

## Retención

SQL programado diariamente elimina contactos con `pii_expires_at <= now()`. Lecturas y worker filtran vencimiento siempre, de modo que no dependen del horario del Cron para dejar de mostrar datos. Mantener fecha, cupo, modo y estado sin identificación. Eliminar también fingerprint efímero de idempotencia a las 24 h; no guardar teléfonos en logs, tabla de salida ni eventos de prueba.

Antes de reabrir un entorno restaurado: ejecutar purga, confirmar que filas vencidas no se exponen y reanudar Cron. Backups del proveedor y mensajes entregados al teléfono del negocio tienen ciclos distintos; el producto no promete borrarlos remotamente.

## Importación CSV/XLSX

UTF-8 para CSV; separador coma, encabezado obligatorio `tipo,nombre,precio`, opcionales `descripcion,categoria`. XLSX: primera hoja, primera fila de encabezados. Encabezados ignorando mayúsculas y espacios extremos. tipo acepta `producto`/`servicio`; precio decimal con punto, sin símbolo ni separador de miles; rechazar negativos, infinitos y más de dos decimales. No ejecutar fórmulas; rechazar celdas con fórmula en columnas importadas. No importar imágenes.

Columna obligatoria ausente o archivo ilegible: cero cambios. Filas con error: rechazar con número y causa; filas válidas nuevas: agregar; duplicado de tipo/nombre normalizado: omitir. Categoría no existente: crear en el negocio para la fila válida, evitando duplicados. Artículo importado queda visible por defecto cuando catálogo y sitio están habilitados.

Límite operativo inicial 5 MiB y 1,000 filas; error en español si se excede, con invitación a dividir el archivo. Procesar lotes de 100 con `import_key` y row_number; repetir un lote devuelve resultados guardados y no altera conteos. Si se corta la conexión, mostrar conteos confirmados y permitir reanudar el mismo lote. No almacenar archivo original. Las restricciones son del importador inicial, no cuotas comerciales de catálogo.

## Medios y caché

Storage privado. JPEG, PNG o WebP hasta 5 MiB; verificar contenido real además de extensión, limitar dimensiones al procesar y rechazar archivos ilegibles. Nombres aleatorios bajo prefijo business_id; no ejecutar SVG ni contenido activo. El dueño solo escribe objetos de su negocio; asociar imágenes a registros mediante validación del servidor.

La Edge pública entrega bytes únicamente si el negocio está autorizado/publicado y el recurso visible. `Cache-Control: no-store` para respuestas públicas de datos y medios; frontend vuelve a consultar después de guardar o cambiar ruta. Los archivos estáticos con hash de Vite sí pueden cachearse. No usar service worker ni caché offline de información comercial.

## Hosting y configuración

Netlify compila `npm run build` y publica `dist`; rewrite SPA `/* /index.html 200` después de archivos estáticos. Backend y trabajos permanecen en Supabase; no Netlify Functions, Netlify DB ni Netlify Forms. Las rutas profundas deben abrir al recargar. Previews usan Supabase de pruebas, nunca credenciales privilegiadas de producción.

| Configuración | Ubicación | Exposición |
| --- | --- | --- |
| VITE_SUPABASE_URL, VITE_SUPABASE_PUBLISHABLE_KEY | Entorno de build Netlify/local | Públicas; seguras solo con permisos correctos |
| Credencial privilegiada Supabase | Secretos Edge proporcionados/configurados en Supabase | Solo backend |
| WHATSAPP_ACCESS_TOKEN, WHATSAPP_PHONE_NUMBER_ID, WHATSAPP_API_VERSION, WHATSAPP_TEMPLATE_NAME, WHATSAPP_TEMPLATE_LANGUAGE | Secretos/configuración Edge | Solo backend |
| Secreto de invocación de worker | Vault y Edge Secrets | Solo Cron/worker |
| APP_ORIGIN y redirecciones Auth autorizadas | Configuración Supabase | Orígenes exactos de desarrollo/producción |

Ningún valor secreto en `VITE_*`, Git, screenshots, reportes o mensajes de error. `.env.example` solo tendrá nombres y valores vacíos. No crear credenciales ni conectarse a cuentas reales durante la planificación.

## Operación mínima

Logs nativos Supabase/Netlify con request_id, duración, código y contador; excluir payloads de contactos, enlaces Auth y tokens. Revisar ejecuciones fallidas de Cron y avisos fallidos mediante herramientas nativas y panel existente. No introducir plataforma de observabilidad.

Validación previa al lanzamiento: flujo de alta con enlaces Auth, RLS entre negocios, suspensión de sesión abierta, carreras de confirmación, ruta profunda en Netlify, cinco avisos reales y purga. Respaldos y restauración se prueban en entorno aislado; verificar política disponible del plan Supabase contratado. No comprometer un SLA ni costo mensual sin medir almacenamiento, transferencia, funciones y mensajes.
