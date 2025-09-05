# Save The World from Godzilla

Un juego de terminal desarrollado en TypeScript donde debes defender la ciudad del ataque de Godzilla.

## 🎮 Descripción del Juego

Eres el comandante de un tanque que debe proteger la ciudad de los ataques de Godzilla. Tu misión es:

- Defender la ciudad de la destrucción
- Atacar a Godzilla para debilitarlo
- Sobrevivir el mayor tiempo posible

## 🚀 Instalación y Ejecución

### Prerrequisitos
- Node.js (versión 16 o superior)
- npm o yarn

### Instalación
```bash
# Instalar dependencias
npm install

# Compilar el proyecto
npm run build

# Ejecutar el juego
npm start
```

### Desarrollo
```bash
# Ejecutar en modo desarrollo
npm run dev

# Compilar en modo watch
npm run watch
```

## 🎯 Controles

- **Flechas**: Navegar por el menú
- **Enter**: Seleccionar opción
- **1-3**: Selección rápida en menú principal

## 📁 Estructura del Proyecto

```
src/
├── core/                 # Núcleo del motor del juego
│   ├── Game.ts          # Clase principal del juego
│   ├── Scene.ts         # Clase base para escenas
│   ├── Renderer.ts      # Sistema de renderizado
│   └── Input.ts         # Manejo de entrada
├── scenes/              # Escenas del juego
│   ├── MainMenuScene.ts # Menú principal
│   └── GameScene.ts     # Escena de juego
├── entities/            # Entidades del juego
│   ├── Player.ts        # Jugador (tanque)
│   ├── Godzilla.ts      # Godzilla (enemigo)
│   └── City.ts          # Ciudad a proteger
├── utils/               # Utilidades
│   ├── Colors.ts        # Códigos de color ANSI
│   └── ASCIIArt.ts      # Arte ASCII
├── config/              # Configuración
│   └── GameConfig.ts    # Configuración del juego
└── index.ts             # Punto de entrada
```

## 🎨 Características

- **Arte ASCII**: Gráficos coloridos usando caracteres ASCII
- **Colores ANSI**: Interfaz colorida en terminal
- **Sistema de escenas**: Arquitectura modular para diferentes pantallas
- **Entidades**: Sistema de objetos del juego (jugador, enemigo, ciudad)
- **TypeScript**: Código tipado y mantenible

## 🛠️ Tecnologías Utilizadas

- **TypeScript**: Lenguaje de programación
- **Node.js**: Runtime de JavaScript
- **readline-sync**: Manejo de entrada del usuario
- **ANSI Colors**: Colores en terminal

## 📝 Scripts Disponibles

- `npm run build`: Compila el proyecto TypeScript
- `npm start`: Ejecuta el juego compilado
- `npm run dev`: Ejecuta en modo desarrollo con ts-node
- `npm run watch`: Compila automáticamente al detectar cambios

## 🎮 Cómo Jugar

1. Ejecuta el juego con `npm start`
2. Selecciona "Start Game" en el menú principal
3. Usa las teclas para controlar tu tanque
4. Ataca a Godzilla para proteger la ciudad
5. ¡Sobrevive el mayor tiempo posible!

## 🤝 Contribuciones

Este es un proyecto educativo. Las contribuciones son bienvenidas para mejorar el juego.

## 📄 Licencia

MIT License - Ver archivo LICENSE para más detalles.
