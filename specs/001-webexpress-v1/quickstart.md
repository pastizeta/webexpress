# Guía de validación: WebExpress v1

Esta guía se ejecutará después de implementar. Hoy solo existen documentos: no se afirma que `npm run`, migraciones o funciones estén disponibles. La implementación deberá proporcionar los scripts y fixtures descritos. No incluye cuerpos de aplicación ni migraciones.

## Requisitos

- Node 22.12+ de la línea 22, npm y Supabase CLI fijada como dependencia de desarrollo.
- Motor de contenedores compatible para Supabase local. No es infraestructura de producción.
- Para validación desplegada: proyecto Supabase de pruebas, sitio Netlify de pruebas y cuenta/remitente Meta habilitados. Credenciales mediante configuración segura; ningún secreto en esta guía.
- Datos ficticios: administrador, dos dueños independientes, seis negocios/perfiles, fotos y dos archivos de 50 artículos distintos. Acceso a cinco personas de prueba no técnicas para SC-002.
- Teléfono autorizado para recibir avisos reales. Pruebas simuladas no sustituyen SC-008.

## Preparar el entorno local después de implementar

Desde la raíz del repositorio, instalar según lockfile:

```powershell
npm ci
npx supabase start
npx supabase db reset --local
```

`db reset --local` elimina exclusivamente la base de desarrollo; no ejecutarlo sobre un proyecto remoto. Las migraciones habilitarán RLS, RPC y trabajos; seed generará datos ficticios. Las cuentas Auth se crearán mediante un script de fixtures local con comprobación de entorno, sin contraseñas reales en archivos.

Configurar `.env.local` con URL y clave publicable del Supabase local. Configurar los secretos de funciones en un archivo local ignorado y protegido, sin imprimir valores. El fixture local tendrá un proveedor simulado de WhatsApp; esta opción no debe poder activarse mediante una petición pública ni en producción.

```powershell
npm run fixtures:local
npx supabase functions serve --env-file .env.functions.local
```

En otra terminal:

```powershell
npm run dev
```

Abrir la URL que indique Vite. Canjear los enlaces de alta de cuentas ficticias desde la app; definir sus contraseñas sin publicarlas. En local el fixture obtiene configuración del entorno; ningún secreto se incorpora a `VITE_*`.

## Comprobaciones técnicas

Los scripts previstos son `test` (Vitest), `test:e2e` (Playwright), `fixtures:local` y `typecheck`. Los fixtures incluirán datos de hace 89 y 91 días y escenarios de falla/recuperación del proveedor, solo en entorno local/de pruebas.

```powershell
npm run typecheck
npm test -- --run
npx supabase test db
npx playwright install chromium
npm run test:e2e
npm run build
npm run preview
```

Resultados esperados: reglas monetarias/importación/horarios correctas; RLS deniega acceso ajeno, tablas internas y cambios de rol; dos confirmaciones concurrentes no exceden capacidad; reintentos no duplican solicitudes; contactos vencidos no aparecen aunque Cron se retrase. `npm run build` genera `dist`. Esta fase de planificación no ejecuta ni declara aprobadas estas pruebas.

## Recorridos observables

| Prueba | Acción en la app | Resultado esperado |
| --- | --- | --- |
| SC-001 | Crear negocio de cada perfil con contenido preparado; autorizar, previsualizar y publicar. Medir tiempo. | Seis composiciones diferentes, URL independiente y ≤20 min por negocio. |
| SC-002 | Cinco personas editan logo, color, contacto y artículo. Abrir sitio publicado en otra ventana. | Al menos cuatro terminan ≤10 min; cambios visibles al recargar sin aprobación administrativa. |
| SC-003 | En 390px y 1366px, consultar negocio/categoría, abrir contacto y solicitar horario. | Sin cuenta pública ni scroll horizontal; solicitud ≤2 min con datos preparados. |
| SC-004 | Importar CSV de 50 filas y XLSX de otras 50; repetir; probar columna faltante y filas inválidas. | 100 artículos, cero duplicados al repetir; errores por fila y cero cambios cuando faltan columnas. |
| SC-005 | Citas con cupo dos; reservaciones con cupo seis y grupos de cuatro, tres y dos. Usar dos sesiones para confirmar. | Pendientes no ocupan; máximo dos citas; confirmar cuatro impide tres y permite dos. Cancelar cuatro libera cuatro. |
| SC-006 | Dueños A/B intentan abrir y editar recursos del otro; cambiar A. | Acceso bloqueado y B sin cambios. La prueba técnica también invoca operaciones directamente. |
| SC-007 | Recorrer altas, validaciones, errores, catálogo, agenda y mensajes. | Textos en español de México; precios MXN. |
| SC-008 | En entorno conectado con Meta, enviar cinco solicitudes con número configurado; después probar sin número. | Cinco avisos recibidos ≤2 min con canal disponible; sin número las solicitudes siguen gestionables. |
| SC-009 | Con sitio abierto, suspender/despublicar, recargar y volver a intentar solicitud y descarga de imagen. Reactivar. | Sitio/medios nuevos no disponibles y solicitud impedida. Reactivar no publica automáticamente. |
| SC-010 | Consultar fixtures con solicitudes de todos los estados de hace 89 y 91 días; ejecutar Cron de purga en entorno de prueba y repetir. | Datos de 89 días disponibles; de 91 no aparecen, incluso antes de purga física. Fecha/cupo/estado permanecen. |
| SC-011 | Usar fallo persistente simulado y después un caso que se recupera. Observar panel y contador. | Pendiente durante reintentos; fallo persistente termina en Fallido/4; recuperación detiene contador en Enviado. Una sola solicitud. |

Pruebas adicionales: dueño con sesión abierta después de suspensión; alterar un campo administrativo desde petición directa; cambio de duración incompatible con confirmadas; último cupo solicitado por dos grupos; cambio de plantilla conservando catálogo; visualización de imagen oculta por URL previamente conocida; fallo de red entre lotes de importación y reanudación sin conteos duplicados.

## Preparar validación en Netlify y Supabase de pruebas

Esta fase es futura: requiere cuentas y acceso autorizado. No se despliega desde este documento.

1. Aplicar migraciones y funciones al proyecto de pruebas y configurar secretos según [operación](./contracts/operations.md). Usar `supabase link`, `db push` y `functions deploy` únicamente tras verificar el identificador del proyecto de pruebas; nunca reutilizar un destino por suposición.
2. Crear primer administrador mediante proceso privilegiado de Supabase, no un formulario público. Deshabilitar alta pública en Auth y configurar redirecciones exactas del sitio.
3. Activar Cron y verificar ejecución tanto de purga como de avisos. Configurar el remitente Meta, destinatario consentido y plantilla; comprobar primero una entrega controlada.
4. Netlify: comando `npm run build`, directorio `dist`, versión Node acordada y solo variables públicas para frontend. Aplicar rewrite SPA del contrato.
5. Abrir directamente `/n/negocio-de-prueba` y recargar; debe resolver. Cambiar contenido y comprobar que no se requiere un nuevo build.
6. Ejecutar matriz SC, incluida recepción real y reintentos simulados en un entorno aislado. Registrar tiempos, resultados y defectos sin capturar datos personales reales.

## Validación visual y de uso

Complemento basado en [lineamientos UI/UX](./ui-ux.md), a ejecutar cuando existan las pantallas. No cambia las pruebas SC ni acredita accesibilidad antes de comprobarla. Usar las herramientas de navegador ya disponibles y las pruebas Playwright previstas, sin instalar una nueva dependencia de producto.

| ID | Comprobación | Resultado esperado |
| --- | --- | --- |
| UX-01 | Revisar el panel y cambiar colores de un negocio. | El panel conserva identidad WebExpress; el sitio refleja solo la identidad del negocio editado. |
| UX-02 | Comparar seis sitios con contenido ficticio comparable. | Boutique editorial, tienda centrada en catálogo, comerciante centrado en presentación/contacto, barbería en servicios, restaurante en menú y antro en imagen/reserva. No basta cambiar el color. |
| UX-03 | Abrir panel y sitio a 320, 390, 768, 1024 y 1366 px. | Sin scroll horizontal, pérdida de campos, acciones inaccesibles ni texto cortado; tarjetas móviles conservan datos de las tablas. |
| UX-04 | Ampliar texto al 200 % y usar zoom 400 % en ventana de 1280 px. | Contenido reorganizado, campos y botones legibles; formularios y agenda siguen utilizables. |
| UX-05 | Completar edición y solicitud con teclado; abrir/cerrar menú y confirmación. | Foco visible, orden lógico, etiquetas asociadas y foco devuelto; ninguna acción depende de hover o arrastrar. |
| UX-06 | Medir contraste de texto, botones y estados en las seis paletas y colores extremos elegidos por el dueño. | Texto normal ≥4.5:1 y grande ≥3:1; se aplican colores neutrales cuando el acento elegido no permite lectura. Estado siempre expresado también con texto. |
| UX-07 | Medir controles táctiles y revisar con teclado móvil abierto. | Botones/controles de al menos 44×44 px; sin elementos superpuestos que oculten campos o errores. |
| UX-08 | Guardar una edición en sitio publicado y abrir vista previa con cambios aún no guardados. | Guardar se refleja sin aprobación; la vista previa se identifica y cerrarla no guarda ni publica. |
| UX-09 | Solicitar cita y reservación; simular pérdida del cupo. | Personas solo en reservación; fecha/hora/zona claras; error conserva lo capturado; acuse dice pendiente, nunca confirmada. |
| UX-10 | Comparar solicitud pendiente con aviso enviado/fallido y contactos vencidos. | Estado de solicitud separado del aviso; contador comprensible; explicación del plazo de conservación. |
| UX-11 | Retirar logo/fotos/artículos y provocar error de carga. | Composición sin huecos ni contenido ficticio; vacío y fallo tienen mensajes diferentes y acciones pertinentes. |
| UX-12 | Recorrer formularios como dueño y administrador. | Dueño sin controles de plantilla/módulos/publicación; administrador ve autorización y publicación separadas. Sin métricas, pagos o funciones ajenas al alcance. |

Registrar problemas de lectura y comprensión durante la prueba con cinco personas de SC-002; priorizar correcciones que impidan completar la tarea. Esta revisión valida la propuesta de UI, no agrega nuevos resultados comerciales ni cambia límites de los contratos.

## Criterio de salida

Todas las pruebas relevantes aprobadas, sin acceso cruzado ni sobrecupo, entrega real verificada, secretos ausentes del bundle, Cron operativo y datos vencidos inaccesibles. Si falta habilitación de Meta, la aplicación puede probarse parcialmente, pero SC-008 y la aceptación completa quedan pendientes. No declarar terminado por usar solo un mock.

Referencias: [modelo](./data-model.md), [contratos de aplicación](./contracts/application.md), [operación](./contracts/operations.md), [plan](./plan.md). El siguiente paso del flujo documental es `$speckit-tasks`, no desplegar.
