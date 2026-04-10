# Distribuidora Compralotodo - Generador de Lista de Precios

Herramienta web para generar listas de precios a partir de archivos de stock y precios de Costo Cero.

## Uso

Abrir el link de GitHub Pages o el archivo `index.html` directamente en el navegador.

1. Cargar el archivo de **Stock Disponible** (.xlsx)
2. Cargar la **Plantilla de Precios** (.xlsx)
3. Configurar los márgenes (Bulto / Medio Pallet / Pallet Cerrado)
4. Click en **Generar Lista**

## Funcionalidades

- Tres columnas de precios con márgenes configurables
- Precios y márgenes editables inline
- Persistencia de ediciones en localStorage
- Detección de cambios de costo entre listas
- Búsqueda con resaltado de coincidencias
- Filtros por chips (Ofertas, Editados, Stock, Margen negativo)
- Selección múltiple y bulk actions (aplicar margen/precio a varios)
- Marcado de productos como Oferta
- Exportación a Excel y PDF (oculta costo y margen para el cliente)
