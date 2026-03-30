# Inventario de Cocina — PWA Móvil Adaptada

App PWA para control de stock de alimentos en cocinas de colectividades, diseñada específicamente para personas con discapacidad.

## El problema que resuelve

El control de stock se hacía con AppSheet y requería formación. Los operarios con discapacidad tenían dificultades con la interfaz estándar. No había informe exportable para proveedores.

## La solución

Interfaz adaptada (botones grandes, texto legible, flujo simple) que cualquier operario puede usar sin formación. Registra entradas y salidas por nevera y genera el informe PDF para proveedores en un toque.

## Funcionalidades

- Registro de movimientos (entradas y salidas) por producto y ubicación
- 6 ubicaciones: C1-Servicio, C2-Servicio, C2-Stock, C3-Stock, C4-Stock, Seco-Stock
- Selector de producto con búsqueda en tiempo real (45+ productos)
- Stepper táctil para cantidad (botones grandes − / +)
- Inventario actual en tiempo real por nevera, con filtros
- Historial completo de movimientos
- Generación de informes PDF para proveedores con snapshot del inventario

## Diseño accesible

- Botones mínimo 56px de alto (WCAG 2.1 AA)
- Tipografía mínima 17px
- Contraste alto en todos los elementos interactivos
- Flujo de registro en máximo 4 pasos
- Sin necesidad de formación previa

## Stack técnico

- Vanilla JavaScript (sin frameworks)
- HTML5 / CSS3
- localStorage (persistencia de datos)
- PWA (instalable, funciona sin conexión)
- Sin dependencias externas

## Uso

Abrir `inventario-cocina.html` directamente en el navegador. No requiere servidor ni instalación.

## Estado

En producción. Usado en cocina de colectividades de centro de servicios sociales.
