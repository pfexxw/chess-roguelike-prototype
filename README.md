# Chess Roguelike Prototype (v2)

Actualización: interfaz mejorada, menú principal, tienda permanente, y setup completo de ajedrez.

Novedades implementadas:
- Menú con opciones: Jugar y Tienda (permanentes).
- Gold y Wave mostrados en la barra superior.
- Tablero completo con la formación inicial estándar: peones en fila, torres, caballos, alfiles, reina y rey.
- Piezas renderizadas usando caracteres Unicode de ajedrez para aspecto 2D más cercano al real.
- Después de limpiar una oleada aparece un modal que permite: ir a Tienda permanente, continuar a la siguiente oleada o volver al menú.
- Tienda permanente guarda mejoras en localStorage: +1 HP base para todas las unidades, +20% oro por oleada (placeholder), y una opción para mejorar una pieza aleatoria un nivel (sin saltos en la escala).
- Implementación de escala de mejoras por niveles: pawn -> knight -> bishop -> rook -> queen. La mejora avanza solo un nivel a la vez.

Cómo probar
- Abrir `index.html` en un navegador moderno o servir con un servidor estatico.

Limitaciones y próximos pasos
- Aún queda por integrar completamente la anti-mate 'inteligente' entre subacciones; esta versión prioriza la UI, flujo y persistencia de permanentes.
- IA y balance son básicos.
- Arte aún es placeholder (unicode glyphs). Podemos reemplazar por sprites SVG o PNG si quieres un look más consistente.


