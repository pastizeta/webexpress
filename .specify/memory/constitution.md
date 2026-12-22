<!--
Informe de cambios
Versión: plantilla sin versión → 1.0.0 (adopción inicial).
Principios definidos: simplicidad; idioma y mercado; alcance explícito;
verificación sin conocimientos técnicos; respeto a los datos del usuario.
Secciones añadidas: propósito y mercado; revisión del trabajo; gobernanza.
Secciones eliminadas: ninguna.
Pendientes: ninguno. Retirar este informe antes del commit.
-->
# Constitución de WebExpress

## Principios fundamentales

### I. Simplicidad ante todo

Entre dos soluciones que cumplen la especificación, elegir siempre la más simple.
Esta es la versión 1: no agregar complejidad para necesidades futuras.

### II. Idioma y mercado

Todo el producto debe estar en español de México, incluidos mensajes, errores y ayuda.
Los importes deben expresarse en pesos mexicanos (MXN).

### III. Cero alcance fantasma

Solo implementar funcionalidades escritas en la especificación (spec).
Las ideas nuevas se proponen y solo se construyen después de aprobarlas e incorporarlas a la spec.

### IV. Verificable por una persona no técnica

Cada criterio de éxito debe indicar acciones y resultados observables en la app.
Una persona sin conocimientos técnicos debe poder comprobarlo sin leer código.

### V. Datos del usuario con respeto

Pedir y guardar solo los datos imprescindibles para la funcionalidad especificada.
Cada dato solicitado debe tener un propósito claro. Nunca incluir claves, contraseñas
ni otros secretos en el código; configurarlos fuera de él.

## Propósito y mercado

WebExpress permite a pequeñas empresas y comerciantes independientes tener presencia
en Internet de forma rápida, económica, personalizable y configurable. Está dirigido a
boutiques, barberías, restaurantes, antros, tiendas y negocios similares en México.
Este propósito orienta las decisiones; cada funcionalidad debe definirse en la spec.

## Revisión del trabajo

Antes de implementar, comprobar que la spec respeta estos principios.
Antes de dar un cambio por terminado, revisar su alcance, los datos que solicita y su
cumplimiento de la constitución; comprobar los criterios de éxito usando la app.

## Gobernanza

Esta constitución rige las especificaciones, los planes y la implementación.
Para modificarla, documentar el cambio y su motivo, obtener la aprobación del responsable
del producto y actualizar la versión y la fecha. Usar MAJOR para cambios incompatibles,
MINOR para principios o reglas nuevos y PATCH para aclaraciones sin cambio de significado.
Toda revisión debe comprobar su cumplimiento y corregir las desviaciones antes de cerrar el trabajo.

**Versión**: 1.0.0 | **Ratificación**: 2026-12-21 | **Última modificación**: 2026-12-21
