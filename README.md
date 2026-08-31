# Chess Roguelike Prototype (v2)

Actualización: sprites SVG para piezas (2D look), animaciones de movimiento, resaltado de rangos y tooltips.

Cambios principales:
- Reemplazados los glifos Unicode por sprites SVG generados dinámicamente (white/black variants) y cargados como texturas en Phaser.
- Al seleccionar una pieza, se muestran los tiles de movimiento (verde) y los de ataque (rojo). Se agregó una pequeña animación de movimiento al mover/atacar.
- Tooltip DOM que muestra detalles de la pieza y affixes al pasar el cursor.
- Mejor organización del código y persistencia de mejoras permanentes.

Siguientes pasos recomendados:
- Completar la anti-mate "inteligente" entre sub-acciones (simulación de defensas).
- Añadir assets gráficos más elaborados (sprites en PNG/SVG) si quieres un look más pulido.
- Mejorar IA y balance de oleadas.
