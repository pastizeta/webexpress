# Investigación técnica: WebExpress v1

Fecha: 2026-12-21. Restricción obligatoria: React + Vite en Netlify; backend, autenticación, archivos y PostgreSQL en Supabase. Decisiones de diseño, no infraestructura ya provisionada.

## 1. Aplicación y despliegue

**Decisión:** una SPA React 19, TypeScript y Vite 8, desplegada como archivos estáticos en Netlify. Node 22.12 o superior de la línea 22 para herramientas; fijar parches compatibles y lockfile al implementar. React Router para navegación; CSS propio, sin biblioteca visual adicional. Panel y sitios comparten aplicación, con módulos públicos y privados cargados bajo demanda.

**Motivo:** seis diseños reutilizables pueden coexistir en un despliegue. Las ediciones leen datos actuales de Supabase y no requieren reconstrucción. Rutas públicas `/n/:slug`; no se necesita un despliegue ni dominio por negocio.

**Alternativas:** se descartan SSR, otro framework, microservicios y funciones Netlify porque no los requiere la spec y duplicarían responsabilidades.

**Fuentes:** [React](https://react.dev/blog/2024/12/05/react-19), [Vite](https://vite.dev/guide/), [Vite en Netlify](https://docs.netlify.com/build/frameworks/framework-setup-guides/vite/), [SPA y rewrites](https://docs.netlify.com/build/configure-builds/javascript-spas/). Netlify ejecutará `npm run build`, publicará `dist` y resolverá las rutas de aplicación mediante `index.html`.

## 2. Identidad y separación entre negocios

**Decisión:** Supabase Auth con correo y contraseña, altas exclusivamente administrativas. Tabla privada de roles; un dueño por negocio. RLS y privilegios mínimos en las tablas; toda operación privilegiada comprueba usuario, negocio y suspensión en servidor. Los cambios administrativos usan funciones específicas, no actualizaciones arbitrarias del registro del negocio.

**Motivo:** RLS separa filas, pero por sí sola no evita que un dueño cambie columnas como autorización o publicación. Separar contenido editable y control administrativo evita ese permiso accidental. La clave publicable se usa en React; las claves secretas quedan en Supabase.

**Alternativas:** no JWT propio, otro proveedor Auth ni permisos basados en campos que el cliente pueda editar. No agregar SMTP por defecto: el administrador genera el enlace nativo de invitación y lo entrega por su canal existente; su uso permite al dueño establecer contraseña. Recuperación asistida con enlace nativo, sin construir otro sistema de identidad. No registrar ni persistir esos enlaces.

**Fuentes:** [RLS](https://supabase.com/docs/guides/database/postgres/row-level-security), [claves de API](https://supabase.com/docs/guides/getting-started/api-keys), [contraseñas](https://supabase.com/docs/guides/auth/passwords), [enlaces administrativos](https://supabase.com/docs/reference/javascript/auth-admin-generatelink).

## 3. Agenda y concurrencia

**Decisión:** operaciones transaccionales PostgreSQL mediante RPC. Bloquear primero la fila del negocio, después horarios afectados en orden estable y finalmente solicitudes. Es una serialización sencilla por negocio: publicación, suspensión, ajustes de agenda, creación, confirmación y cancelación siguen el mismo orden. Confirmar recalcula suma de lugares consumidos por solicitudes confirmadas; pendientes consumen cero.

**Motivo:** garantiza el cupo incluso con dos confirmaciones simultáneas y evita carreras con ajustes de horario. Una reservación consume su número de personas y una cita consume uno. No mantener un contador duplicado de ocupación como fuente de verdad.

**Alternativas:** comprobación solo en React o escritura directa de estados no protege concurrencia. No se necesita bloqueo distribuido ni Redis.

**Fuente:** [bloqueos de PostgreSQL](https://www.postgresql.org/docs/18/explicit-locking.html). La referencia explica la semántica; no obliga a cambiar la versión administrada por Supabase.

## 4. WhatsApp y trabajos programados

**Decisión:** Meta WhatsApp Cloud API directamente desde una Supabase Edge Function; es un canal externo requerido por RF27, no otro backend. Una tabla de salida en PostgreSQL registra cada aviso, con reclamo transaccional y arrendamiento temporal de procesamiento. Supabase Cron invoca la función cada minuto. Primer envío inmediato después de guardar, con el barrido como recuperación; reintentos tras 1, 5 y 15 minutos respecto al intento anterior. Máximo cuatro intentos totales. Secretos en Edge Functions y Vault para la invocación programada.

**Motivo:** aprovecha Supabase y evita proveedor intermediario, servidor de colas y cargos adicionales de intermediación. La solicitud y el aviso se crean en una transacción; el envío ocurre después del commit. Un fallo nunca revierte la solicitud. No usar el canal WhatsApp de Auth para avisos comerciales: sirve a la autenticación.

**Alternativas:** Twilio, automatización del cliente WhatsApp y enlaces manuales no son necesarios o no cumplen el aviso automático. La tabla de salida basta para este volumen; no añadir otra cola.

**Operación:** disponer de cuenta empresarial, remitente habilitado y una plantilla de aviso aceptada por Meta para el idioma y caso de uso aplicables. Verificar condiciones de envío, consentimiento del receptor y tarifas vigentes al habilitar el canal. No se presupone gratuidad ni aprobación de la cuenta. Fijar versión soportada de Graph API mediante configuración al conectar el entorno; no depender de un alias `latest`.

**Límite:** enviado significa aceptado por Meta, no leído. Un timeout posterior a la aceptación puede producir un mensaje duplicado al reintentar; no prometer entrega exactamente una vez. El identificador de solicitud permanece único. No se agregan webhooks de lectura, campañas ni mensajes automáticos al visitante.

**Fuentes:** [Cron](https://supabase.com/docs/guides/cron), [programar Edge Functions](https://supabase.com/docs/guides/functions/schedule-functions), [WhatsApp Business Platform](https://developers.facebook.com/documentation/business-messaging/whatsapp/overview), [colección oficial Meta: envío](https://www.postman.com/meta/whatsapp-business-platform/request/2qbotrb/send-message-template-media). El resumen oficial de Meta no devolvió texto legible durante la consulta; las condiciones operativas deben verificarse en el alta, sin asumir una modalidad nueva de envío.

## 5. Imágenes y publicación inmediata

**Decisión:** Supabase Storage privado, rutas por negocio y registros de medios con propietario. La lectura pública pasa por una Edge Function que verifica autorización, publicación, módulo y visibilidad del artículo antes de devolver bytes con `Cache-Control: no-store`. La vista previa utiliza acceso autenticado. No entregar URL firmada reutilizable al público.

**Motivo:** la descarga directa de un bucket público eludiría la suspensión. Una URL firmada puede seguir funcionando hasta vencer. La elección mantiene coherencia entre sitio, catálogo e imágenes después de ocultarlos. No puede borrar contenido que un visitante ya descargó.

**Alternativas:** bucket público o URLs firmadas de larga duración simplifican el tráfico pero incumplen el control de acceso esperado. Se acepta el costo de transferencia por Edge Functions y se mide antes del lanzamiento.

**Fuentes:** [buckets](https://supabase.com/docs/guides/storage/buckets/fundamentals), [descargas](https://supabase.com/docs/guides/storage/serving/downloads).

## 6. Importación y dependencias

**Decisión:** SheetJS Community Edition, cargada solo al importar, para CSV y XLSX en el navegador. Leer primera hoja, rechazar fórmulas en campos requeridos, convertir a filas normalizadas y enviar lotes al servidor, que vuelve a validar. No almacenar el archivo original. Usar distribución oficial y versión fijada, no asumir que el paquete histórico del registro npm está actualizado.

**Motivo:** una biblioteca resuelve ambos formatos requeridos. Duplicados se identifican por negocio, tipo y nombre normalizado. El servidor valida precios, columnas y permisos; los datos del navegador no son confiables.

**Alternativas:** un parser CSV propio o dos bibliotecas agregan mantenimiento; parsear XLSX en Edge consume recursos innecesarios. Límites de operación propuestos: 5 MiB, 1,000 filas por archivo, lotes de 100; los 50 registros de SC-004 quedan cubiertos.

**Fuente:** [instalación oficial SheetJS](https://docs.sheetjs.com/docs/getting-started/installation/).

## 7. Retención, operación y pruebas

**Decisión:** separar datos identificables de solicitudes. `pii_expires_at` se calcula desde la fecha local del servicio, dejando de exponerlos al comenzar el día 91. Un trabajo SQL diario elimina filas vencidas; todas las lecturas y el worker también aplican el vencimiento, aunque el trabajo se retrase. No incluir nombre, teléfono ni cuerpos de mensajes en logs o tabla de salida. Restaurar un respaldo exige ejecutar purga antes de abrir acceso.

**Motivo:** cumple RF35 sin servicio externo. La retención de respaldos administrados se documenta aparte: no se promete borrado físico inmediato de backups ni de mensajes ya recibidos en WhatsApp.

**Alternativas:** borrar solicitudes completas perdería fecha, cupo y estado; conservar datos personales indefinidamente viola la aclaración.

**Validación:** Vitest para reglas y parsers, pruebas SQL/RLS con Supabase CLI y Playwright para recorridos observables y sesiones separadas. Fixtures locales simulan fallos del proveedor; prueba real controlada con teléfonos autorizados antes de lanzar. Las dependencias de pruebas no son infraestructura de producción.

**Fuente:** [Cron de Supabase](https://supabase.com/docs/guides/cron). El resto son decisiones del proyecto, no garantías del proveedor.

## Resultado

Sin decisiones técnicas bloqueantes pendientes. Se mantienen exclusivamente las plataformas base exigidas. Las credenciales, cuentas y pruebas de entrega son requisitos de configuración de despliegue, no motivos para sustituir el stack. Las versiones exactas y tarifas deben verificarse al instalar y habilitar servicios; no se hicieron compras ni conexiones externas.
