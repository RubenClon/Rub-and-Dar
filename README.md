# 🎮 Rub & Dar (Puzzle & Agility Retro 3D)

Un videojuego que combina plataformas de agilidad y resolución de puzles en un mundo futurista, desarrollado en **Godot Engine** utilizando técnicas de **Sprite3D** (estética retro 2.5D).

👉 **[¡Juega en Itch.io!](https://rubenclon.itch.io/rub-dar)**
👉 **[⬇️ Descarga para Windows(.exe)](https://github.com/RubenClon/Rub-and-Dar/releases/download/v1.0/Rub%20y%20Dar.exe)**
---

## 🤖 El Concepto

El protagonista es un robot de inteligencia avanzada al que le han arrebatado su cuerpo. Su cabeza alberga dos personalidades opuestas con las que el jugador deberá alternar dinámicamente para superar los obstáculos y recuperar sus piezas:

- **Rub:** Calculador y lógico. Ideal para activar mecanismos, analizar el entorno y resolver acertijos complejos.
- **Dar:** Impulsivo y creativo. Enfocado en la agilidad, la velocidad y la superación de pruebas físicas.

---

## 🚀 Desafíos Técnicos Implementados

- **Máquina de Estados Dinámica (State Machine):** Programación del sistema de cambio de personalidad en tiempo real, alterando las físicas, habilidades y la lógica de interacción del personaje principal según esté activo Rub o Dar.
- **Renderizado 2.5D (Sprite3D):** Uso de nodos `Sprite3D` y técnicas de *billboarding* integradas en un entorno tridimensional para lograr una estética clásica estilo años 90 con rendimiento optimizado.
- **Lógica de Puzles y Físicas:** Desarrollo de sistemas de colisiones complejos, interruptores, plataformas móviles y pruebas de agilidad que requieren precisión matemática en el código.
- **Despliegue Web:** Configuración y exportación optimizada para HTML5/WebAssembly para su ejecución fluida directamente en el navegador a través de Itch.io.

## 🛠️ Tecnologías y Herramientas

- **Motor:** Godot Engine (GDScript).
- **Diseño de Assets:** Gestión e integración de sprites 2D en entornos 3D utilizando herramientas de diseño.
- **Plataforma de Lanzamiento:** Itch.io.
