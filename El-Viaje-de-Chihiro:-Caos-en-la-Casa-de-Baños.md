**Trabajo final — Laboratorio y Programación (6to año)**
Integrantes: Santiago Guerra Milhem, Alejandro Almazan, Julián Olaizola

## 1. Introducción

### 1.1 Objetivo
Diseñar y desarrollar un videojuego multijugador cooperativo en red local, con vista
aérea 2D (top-down), inspirado en las mecánicas de gestión de tiempo de juegos como
Overcooked. Está ambientado en la Casa de Baños (Aburaya) de "El viaje de Chihiro".
La idea es que dos jugadores cooperen en tiempo real para atender a los clientes
espirituales que visitan la casa de baños, gestionando recursos contra reloj.

- Lenguaje: Java SE 17 (LTS)
- Framework: LibGDX 1.14.2
- IDE: IntelliJ IDEA / Eclipse

### 1.2 Alcance
El proyecto abarca la lógica del juego en 2D, el sistema de colisiones top-down, el
renderizado por capas y —de forma obligatoria— la arquitectura de red para dos
terminales en simultáneo. A nivel funcional incluye:

- **Menú principal:** Iniciar servidor (hostear), conectarse a una partida (cliente +
  ingreso de IP), configuración de audio/controles, logros y créditos.
- **Niveles:** 3 niveles distintos, cada uno una sección de la casa de baños, con
  dificultad progresiva y mecánicas propias (ej. tuberías más complejas o más clientes).
- **Cooperación:** interacción y transferencia de ítems entre los jugadores para cumplir
  los pedidos.

## 2. Descripción de la propuesta
El juego se construye sobre LibGDX. La lógica se separa usando patrones pensados para
videojuegos: State Pattern para las pantallas y un enfoque Entity-Component-System (o
derivado) para los actores. No se usan bases de datos para el estado en red, cumpliendo
con la pauta.

### 2.1 Tácticas de trabajo (red y gameplay)

**Arquitectura de red (obligatoria).** Modelo cliente-servidor híbrido:
- TCP para eventos críticos que no pueden perderse (conexión inicial, inicio de partida,
  fin del juego, spawn de clientes).
- UDP para lo que se transmite todo el tiempo (posición de los jugadores y actualización
  de los temporizadores de los pedidos).

**Ciclo de gestión (gameplay).**
1. Recepción: los espíritus entran a las tinas y piden combinaciones de agua termal y esencias.
2. Preparación: los jugadores buscan las sales en el almacén, activan las palancas de
   caldera correctas y llevan el agua caliente en cubos.
3. Limpieza: cuando el espíritu se va, hay que juntar la suciedad y fregar la tina para el
   próximo cliente.

**Mecánicas especiales.** Eventos temporales de peligro, como el "Espíritu del Hedor",
que ralentiza a los jugadores cercanos y ensucia los pasillos a su paso, obligando a
limpiar antes de seguir atendiendo.

### 2.2 Gráficos y bocetos
Todo el apartado visual es 2D:
- **Mapas (tilesets):** hechos con Tiled Map Editor en formato .tmx, separando capas
  visuales (fondo, decoración) de las capas lógicas de colisión (paredes, muebles).
- **Personajes (spritesheets):** los trabajadores (Chihiro, Lin) y los clientes tienen
  animaciones de caminata en las 4 direcciones, usando el componente Animation de LibGDX.

### 2.3 Otros aspectos
- **Manejo de hilos:** el hilo de renderizado va sincronizado con hilos aparte que
  escuchan los sockets de red, para que la pantalla no se congele al transmitir paquetes.
- **Audio:** música ambiental (relajada o tensa según el tiempo restante) y efectos de
  sonido (vaciar cubos, caídas, alarmas de tiempo).

## 3. Aportes
- **Tema original:** llevar las mecánicas frenéticas de cocina a un entorno de mitología
  y folklore asiático, cambiando "recetas" por "servicios de baño y purificación".
- **Redes:** implementación de sockets de Java puros con manejo consciente de latencia y
  pérdida de paquetes (híbrido TCP/UDP), sin librerías externas que lo simplifiquen.
- **Optimización:** uso de TextureAtlas y AssetManager para un uso eficiente de memoria y
  texturas, buscando buen rendimiento incluso en las máquinas de la escuela.

## 4. Roadmap
- Pre-entrega N°1: base del proyecto, repositorio, documentación y propuesta. [HECHO]
- Menú principal + State Pattern de pantallas.
- Movimiento top-down, colisiones y mapa con Tiled.
- Conexión en red (cliente-servidor TCP/UDP) para 2 jugadores.
- Ciclo de gestión completo (recepción, preparación, limpieza) y pedidos.
- Niveles, eventos especiales, audio y pulido.