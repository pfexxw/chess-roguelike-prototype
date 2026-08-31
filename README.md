# Chess Roguelike Prototype

Demo inicial en Phaser 3: tablero 8x8, unidades con HP/daño, IA básica, tienda con 3 ofertas aleatorias y reroll.

Características implementadas en esta primera versión:
- Tablero 8x8 con interacción.
- Unidades (jugador/enemigo) con HP, daño y tipos básicos (king, rook, pawn, archer, guardian).
- Movimiento y ataque básicos (ataques cuerpo a cuerpo o rango según unidad).
- Sistema de oleadas: al despejar enemigos aparece la tienda y se otorga oro.
- Tienda con 3 ofertas aleatorias (común/raro/épico), posibilidad de comprar y de reroll por 30g.
- Affixes simples que pueden aplicarse a unidades (doubleMove, resistOnce, +2hp).

Limitaciones importantes (por ahora):
- La "anti-mate inteligente" y validación completa de sub-acciones está simplificada: la demo permite affixes y acciones dobles a nivel básico, pero la simulación completa de defensas entre sub-acciones queda limitada en esta primera iteración.
- IA muy simple (mover hacia jugador o atacar si puede).
- Arte placeholder (rectángulos y texto). Recomendado reemplazar por sprites cuando se avance.

Cómo ejecutar
1. Abrir `index.html` en un navegador moderno. Si hay problemas con recursos bloqueados vía `file://`, sirve el directorio con un servidor estático (por ejemplo `npx http-server` o `python -m http.server`).
2. Alternativamente, habilitar GitHub Pages en el repositorio para servir `index.html`.

Siguientes pasos sugeridos
- Completar la validación "anti-mate inteligente": simular defensas (movimiento del rey, intervención de aliados) antes de permitir sub-acciones que puedan causar mate sin respuesta.
- Añadir sistema de guardado de mejoras permanentes entre runs.
- Mejorar IA y añadir más tipos de affixes y raridades.
- Sustituir placeholders por pixel-art y añadir audio.

Licencia: MIT
