# El viaje de Chihiro: Caos en la Casa de Baños

**Escuela Técnica N.° 35 “Ing. E. Latzina”** · Laboratorio y Programación - 6.° año

**Propuesta de tema** - *Videojuego cooperativo de gestión en red*

**Integrantes del grupo de trabajo:** Santiago Guerra Milhem - Alejandro Almazan - Julián Olaizola

**Fecha de presentación:** 29/06/2026

---

## Tabla de contenidos

**[1. Introducción](#1-introducción)**

- [1.1 Objetivo](#11-objetivo)
- [1.2 Alcance](#12-alcance)
  - [1.2.1 Alcance mínimo](#121-alcance-mínimo)
  - [1.2.2 Alcance deseable](#122-alcance-deseable)
- [1.3 Modalidad en red](#13-modalidad-en-red)
- [1.4 Temas a investigar](#14-temas-a-investigar)

**[2. Descripción de la propuesta](#2-descripción-de-la-propuesta)**

- [2.1 Mecánicas del juego](#21-mecánicas-del-juego)
- [2.2 Tácticas de trabajo](#22-tácticas-de-trabajo)
- [2.3 Gráficos o bocetos ilustrativos](#23-gráficos-o-bocetos-ilustrativos)
- [2.4 Otros aspectos a tener en cuenta](#24-otros-aspectos-a-tener-en-cuenta)

**[3. Aportes](#3-aportes)**

**[4. Aprobación](#4-aprobación)**

[Registro de actualizaciones de la propuesta](#registro-de-actualizaciones-de-la-propuesta)

---

# 1. Introducción

El viaje de Chihiro: Caos en la Casa de Baños será un videojuego cooperativo 2D con vista top-down, centrado en la gestión de tiempo y la coordinación entre dos jugadores. Inspirado en dinámicas de juegos como Overcooked, los jugadores deberán atender espíritus dentro de una casa de baños, preparar combinaciones de agua termal y esencias, transportar baldes, activar calderas y limpiar tinas antes de que se agote el tiempo. La experiencia estará pensada para jugarse en red local (LAN), obligando a ambos jugadores a comunicarse y dividir tareas para superar cada nivel.

## 1.1 Objetivo

El objetivo principal de este trabajo final es el diseño y desarrollo de un videojuego multijugador cooperativo en red local, con perspectiva aérea bidimensional (“top-down”), fuertemente inspirado en las mecánicas de gestión de tiempo dinámicas de títulos como Overcooked. El juego estará ambientado temáticamente en la icónica Casa de Baños (“Aburaya”) de la película animada El viaje de Chihiro.

El propósito fundamental del software es sumergir a dos jugadores en una experiencia coordinada donde deben cooperar en tiempo real para atender a los exigentes y variados clientes espirituales que visitan las instalaciones, gestionando recursos bajo presión cronometrada.

Asimismo, el proyecto tiene como propósito académico aplicar los contenidos de Programación sobre Redes mediante una arquitectura cliente-servidor en red local, donde dos instancias cliente participen simultáneamente en una misma partida sincronizada a través de los protocolos TCP y UDP.

| | |
| --- | --- |
| **Lenguaje** | Java SE 17 (LTS) |
| **Framework** | libGDX 1.14.2 |
| **Entorno de desarrollo** | IntelliJ IDEA / Eclipse |

> **Nota:** la propuesta presentada el 29/06/2026 indicaba libGDX v1.12.1. El proyecto se generó finalmente con **libGDX 1.14.2**, que es la versión en uso y la documentada en el README del repositorio. Ver el [registro de actualizaciones](#registro-de-actualizaciones-de-la-propuesta) al final de esta página.

## 1.2 Alcance

El alcance del videojuego abarca el desarrollo integral de la lógica del juego en 2D, el sistema de físicas y colisiones top-down, el pipeline de renderizado gráfico por capas y, de forma obligatoria, la arquitectura de red multijugador para dos terminales en simultáneo. El alcance se organiza en dos categorías: lo que el equipo se compromete a entregar de manera garantizada (mínimo) y lo que se aspira a incluir si los tiempos lo permiten (deseable).

### 1.2.1 Alcance mínimo

El alcance mínimo representa la versión funcional y cerrada del juego que el equipo se compromete a entregar para aprobar el proyecto:

- Menú principal con opción para iniciar servidor (hostear) y opción para conectarse ingresando la IP del servidor.
- Un nivel jugable completo con diseño de mapa en Tiled Map Editor.
- Dos jugadores conectados simultáneamente en red local (LAN).
- Movimiento top-down de los personajes en las cuatro direcciones cardinales.
- Interacción con objetos del escenario: tomar, soltar y pasar ítems entre jugadores.
- Al menos un tipo de cliente espiritual con pedido asignable.
- Sistema básico de pedidos: aparición, visualización en el HUD y cumplimiento.
- Preparación de agua termal o ítem principal del pedido.
- Transporte de baldes o recursos de un punto a otro del mapa.
- Limpieza de tina luego de cada atención para habilitar el espacio al siguiente espíritu.
- Temporizador de nivel visible en pantalla para ambos jugadores.
- Puntaje o conteo de pedidos completados durante el nivel.
- Condición de victoria: completar una cantidad mínima de pedidos antes de que finalice el tiempo (por ejemplo, 8 pedidos).
- Condición de derrota: que el tiempo llegue a cero sin haber alcanzado la cantidad mínima de pedidos requeridos.
- Sincronización de posiciones, objetos y acciones entre ambos jugadores.
- Pantalla de resultado final con el puntaje obtenido.

### 1.2.2 Alcance deseable

El alcance deseable incluye las mejoras y los contenidos adicionales que se incorporarán en caso de que el equipo cuente con tiempo suficiente tras completar el mínimo:

- Tres niveles completos con dificultad progresiva y distribución diferente de tuberías y tinas.
- Mayor variedad de clientes espirituales con pedidos distintos.
- Más recetas o combinaciones de agua termal y esencias.
- Eventos especiales: llegada del Espíritu del Hedor, que ralentiza a los jugadores y ensucia los pasillos.
- Obstáculos adicionales por nivel (tuberías complejas, zonas restringidas).
- Sistema de logros desbloqueables.
- Pantalla de configuración de audio y controles.
- Animaciones más elaboradas y efectos de sonido más trabajados.
- Mayor variedad de tareas cooperativas.

## 1.3 Modalidad en red

El juego utilizará una arquitectura cliente-servidor. Una aplicación servidor será la responsable de administrar el estado del nivel, los pedidos de los espíritus, los temporizadores, los objetos, el puntaje y el resultado de la partida. Cada jugador ejecutará una instancia cliente conectada al servidor dentro de la red local.

El servidor es un componente explícito y separado del cliente. Aunque puede ejecutarse en una de las computadoras participantes, no debe confundirse con una sesión de juego informal: es el nodo central que coordina la partida y arbitra el estado compartido.

El funcionamiento general de la modalidad en red se resume en los siguientes puntos:

- Habrá un servidor explícito, como componente separado.
- Dos jugadores operarán como clientes.
- El funcionamiento mínimo será en red local (LAN).
- El servidor coordinará el estado de la partida.
- Los clientes enviarán sus acciones al servidor.
- El servidor sincronizará el estado del nivel y lo enviará a ambos clientes.
- Ambos jugadores verán la misma partida en tiempo real.

La división entre los protocolos TCP y UDP se organizará según la naturaleza de cada tipo de dato:

| **Datos por TCP (transmisión confiable)** | **Datos por UDP (tiempo real)** |
| --- | --- |
| Conexión inicial del cliente al servidor. | Posición y movimiento de los jugadores. |
| Inicio de partida (ambos jugadores listos). | Posición de objetos transportados (balde, sales). |
| Fin de partida (victoria o derrota). | Actualización continua de los temporizadores visibles. |
| Creación y asignación de pedidos de espíritus. | Estado rápido de acciones: cargar, soltar, mover. |
| Aparición de nuevos clientes espirituales. | Notificaciones de suciedad o limpieza de tinas. |
| Entrega correcta o incorrecta de un pedido. | |
| Resultado final y puntaje. | |
| Desconexión de un jugador. | |

## 1.4 Temas a investigar

A continuación se listan los temas que el equipo deberá investigar y dominar para el desarrollo del proyecto:

- Java SE 17: características del lenguaje, manejo de hilos (threads), concurrencia y sincronización.
- libGDX: ciclo de vida del juego, SpriteBatch, TextureAtlas, AssetManager y Animation.
- Manejo de pantallas en libGDX (Screen y Game, patrón State).
- Renderizado 2D top-down por capas.
- Tiled Map Editor: diseño de mapas en formato .tmx, con capas de fondo, decoración y colisión.
- Lectura de mapas TMX en libGDX con TmxMapLoader y OrthogonalTiledMapRenderer.
- Sistema de colisiones top-down y detección de superposición entre actores.
- Entity-Component-System (ECS) o derivado para la gestión de los actores del juego.
- Sistema de pedidos: creación, asignación, temporizadores y cumplimiento.
- Programación de sockets TCP en Java: ServerSocket, Socket y flujos de entrada y salida.
- Programación de sockets UDP en Java: DatagramSocket y DatagramPacket.
- Hilos dedicados a la escucha de sockets (network threads) sin bloquear el render thread.
- Sincronización del estado compartido entre cliente y servidor.
- Manejo de latencia y de pérdida de paquetes en UDP.
- Manejo de la desconexión de un cliente y recuperación del servidor.
- Serialización de datos de red: formato propio o JSON ligero.
- Control de versiones con Git y GitHub (ramas, pull requests y resolución de conflictos).
- Gestión de tareas con GitHub Projects, Trello o Notion (tablero Kanban).

---

# 2. Descripción de la propuesta

El desarrollo se abordará construyendo el motor de juego sobre la biblioteca libGDX. La arquitectura lógica del software se dividirá de forma limpia mediante patrones de diseño orientados a videojuegos: el patrón State para la gestión de pantallas y un sistema Entity-Component o derivado para los actores del juego. No se utilizarán bases de datos para la persistencia del estado en red.

Al comenzar una partida, ambos jugadores inician sus respectivas instancias cliente. El jugador que actúa como anfitrión ejecuta, además, la aplicación servidor. Una vez establecida la conexión TCP, ambos clientes ven la misma pantalla de juego en tiempo real: el mapa de la casa de baños desde arriba, las tinas disponibles, el almacén de recursos, las calderas, el HUD con los pedidos activos, el temporizador del nivel y el puntaje actual.

Cada jugador controla su propio personaje de forma independiente con el teclado. Los dos personajes se desplazan libremente por el mapa y pueden tomar objetos del escenario: sales del almacén, baldes de agua caliente de la caldera y utensilios de limpieza. Los jugadores también pueden pasarse ítems entre sí para dividir las tareas de forma eficiente.

Cuando aparece un espíritu en una tina, se genera un pedido visible en el HUD para ambos jugadores. El pedido indica qué combinación de agua y esencias necesita el espíritu. Para completarlo, uno de los jugadores debe activar la palanca de caldera correcta mientras el otro busca las sales en el almacén. Luego, el agua caliente se carga en un balde y se transporta hasta la tina. Si la entrega es correcta, el espíritu se retira y suma al puntaje; si el pedido falla o el tiempo individual expira, se registra como pedidos fallido.

Tras atender a cada espíritu, la tina queda sucia y debe limpiarse antes de recibir a un nuevo cliente. La limpieza también es una tarea compartida: un jugador puede estar limpiando mientras el otro atiende otro pedido. La dificultad aumenta progresivamente con cada nivel, incorporando más tinas, más tipos de espíritus y eventos especiales que alteran el flujo habitual de trabajo. Todos los estados relevantes (posiciones, pedidos, temporizadores y puntaje) son sincronizados por el servidor y transmitidos a ambos clientes en tiempo real.

## 2.1 Mecánicas del juego

A continuación se describen los módulos y componentes principales del juego:

| **Módulo / Componente** | **Descripción técnica e implementación** |
| --- | --- |
| **Ciclo de gestión - Recepción** | Los espíritus ingresan a las tinas y solicitan combinaciones específicas de agua termal y esencias. Aparece una orden visible en pantalla con íconos del pedido y un temporizador de atención individual. |
| **Ciclo de gestión - Preparación** | Los jugadores buscan las sales del almacén, activan las palancas de caldera correctas y transportan el agua caliente en baldes hasta la tina correspondiente. Un jugador puede buscar recursos mientras el otro prepara la mezcla. |
| **Ciclo de gestión - Limpieza** | Una vez que el espíritu es atendido y se retira, los jugadores deben recoger los residuos y fregar la tina para habilitarla para el próximo cliente. Si la tina queda sin limpiar, no podrá asignársele un nuevo espíritu. |
| **Mecánicas especiales** | Eventos climáticos o de peligro temporales, como la llegada del Espíritu del Hedor, que ralentiza a los jugadores cercanos y ensucia los pasillos a su paso, lo que exige una limpieza inmediata antes de poder seguir atendiendo nuevos pedidos. (Alcance deseable.) |

## 2.2 Tácticas de trabajo

El desarrollo se organizará en etapas iterativas, priorizando siempre el alcance mínimo funcional antes de avanzar hacia el contenido deseable. Se utilizará GitHub para el control de versiones y un tablero Kanban (GitHub Projects o Trello) para el seguimiento de las tareas.

### Etapas de desarrollo

1. Crear el proyecto base en Java con libGDX y configurar el entorno en IntelliJ IDEA / Eclipse.
2. Implementar el mapa top-down con Tiled Map Editor y cargarlo en libGDX (TmxMapLoader).
3. Implementar el movimiento del personaje y las colisiones con paredes y objetos del mapa.
4. Implementar la interacción con objetos: tomar, soltar y pasar ítems entre jugadores.
5. Implementar el sistema básico de pedidos: aparición, visualización en el HUD y cumplimiento.
6. Implementar el transporte de baldes y recursos de un punto a otro del mapa.
7. Implementar el ciclo de limpieza de tinas luego de cada atención.
8. Crear la aplicación servidor: gestión del estado del nivel, los pedidos y el temporizador.
9. Conectar dos clientes en LAN mediante sockets TCP (conexión, inicio y fin de partida).
10. Sincronizar las posiciones de los jugadores y los objetos transportados con UDP.
11. Sincronizar los pedidos, los temporizadores y el puntaje entre el servidor y los clientes.
12. Implementar la condición de victoria y la condición de derrota.
13. Crear el primer nivel completo y probarlo en red local.
14. Realizar pruebas de integración, balance de dificultad y corrección de errores.
15. Agregar contenido del alcance deseable si los tiempos lo permiten.

### División de tareas por integrante

| **Integrante** | **Responsabilidades principales** |
| --- | --- |
| **Santiago Guerra Milhem** | Mecánicas de juego: pedidos, interacción con objetos, transporte de recursos, limpieza de tinas, sistema de puntuación y condición de victoria/derrota. |
| **Alejandro Almazan** | Arquitectura de red: servidor, sockets TCP y UDP, sincronización de estado, manejo de latencia, hilos de red y manejo de desconexiones. |
| **Julián Olaizola** | Arte y presentación: mapas en Tiled, tilesets, spritesheets, animaciones, HUD, pantallas de menú, efectos de sonido y música ambiental. |

*Esta división es organizativa y orientativa: las tareas podrán reasignarse o compartirse según las necesidades de cada etapa del desarrollo.*

## 2.3 Gráficos o bocetos ilustrativos

El apartado visual del proyecto se desarrollará íntegramente bajo una estética bidimensional estructurada en dos elementos clave:

- **Mapas de juego (tilesets):** diseñados y estructurados con Tiled Map Editor en formato .tmx, separando las capas de fondo, decoración y colisión sólida para las paredes y los muebles de la casa de baños.
- **Animaciones de personajes (spritesheets):** los trabajadores y los clientes espirituales contarán con animaciones de caminado en las cuatro direcciones cardinales, controladas mediante el componente Animation de libGDX con recorte dinámico de las hojas de sprites.

A continuación se presentan las referencias visuales y los bocetos preliminares del proyecto. Debajo de cada imagen se aclara si se trata de una referencia externa, un boceto propio, un recurso generado por IA o un placeholder provisional, así como el aspecto que se toma como inspiración.

![Figura 1. Referencia de estilo de juego top-down cooperativo](https://raw.githubusercontent.com/JulianOlaizola/Juego-ElViajeDeChihiro/main/docs/propuesta/imagenes/figura-01-referencia-estilo-top-down.jpg)

*Figura 1. Referencia de estilo de juego (imagen conceptual generada por IA, inspirada en la jugabilidad top-down cooperativa de gestión de tiempo de títulos como Overcooked). Muestra la vista superior, las estaciones de trabajo y el panel de pedidos con temporizador.*

![Figura 2. Referencia estética de la ambientación](https://raw.githubusercontent.com/JulianOlaizola/Juego-ElViajeDeChihiro/main/docs/propuesta/imagenes/figura-02-referencia-ambientacion.jpg)

*Figura 2. Referencia estética de la ambientación (imagen conceptual generada por IA, inspirada en las casas de baño japonesas y en la Casa de Baños de El viaje de Chihiro). Guía la paleta de color, la iluminación cálida y la atmósfera de folklore.*

![Figura 3. Plano del primer nivel](https://raw.githubusercontent.com/JulianOlaizola/Juego-ElViajeDeChihiro/main/docs/propuesta/imagenes/figura-03-plano-primer-nivel.jpg)

*Figura 3. Boceto propio: plano del primer nivel con la distribución de tinas, almacén, calderas, vestuarios y corredores de paso. Placeholder de diseño sujeto a ajustes de balance.*

![Figura 4. Mockup de la pantalla de juego con el HUD](https://raw.githubusercontent.com/JulianOlaizola/Juego-ElViajeDeChihiro/main/docs/propuesta/imagenes/figura-04-mockup-pantalla-hud.jpg)

*Figura 4. Boceto propio: mockup de la pantalla de juego con el HUD (panel de pedidos a la izquierda, temporizador en el centro y puntaje a la derecha), con los dos jugadores y las tinas. Recurso generado por IA a modo de placeholder visual.*

![Figura 5. Spritesheet del personaje trabajador](https://raw.githubusercontent.com/JulianOlaizola/Juego-ElViajeDeChihiro/main/docs/propuesta/imagenes/figura-05-spritesheet-trabajador.jpg)

*Figura 5. Placeholder de arte: spritesheet del personaje trabajador en vista top-down, con cuadros de animación de caminado en las cuatro direcciones (arriba, abajo, izquierda, derecha). Recurso generado por IA, será reemplazado por arte final propio.*

![Figura 6. Bocetos de clientes espirituales](https://raw.githubusercontent.com/JulianOlaizola/Juego-ElViajeDeChihiro/main/docs/propuesta/imagenes/figura-06-clientes-espirituales.jpg)

*Figura 6. Placeholder de arte: bocetos de distintos clientes espirituales (yokai) inspirados en el folklore japonés. Recurso generado por IA a modo de referencia de diseño.*

![Figura 7. Elementos del escenario](https://raw.githubusercontent.com/JulianOlaizola/Juego-ElViajeDeChihiro/main/docs/propuesta/imagenes/figura-07-elementos-escenario.jpg)

*Figura 7. Placeholder de arte: elementos del escenario (tina, caldera, balde y estantería de almacén) en vista top-down. Recurso generado por IA, referencia para los assets definitivos.*

> *Nota: las figuras 1 y 2 son referencias de estilo y ambientación; las figuras 3 y 4 son bocetos de diseño propios del equipo; las figuras 5, 6 y 7 son placeholders generados por IA que serán sustituidos por arte final de elaboración propia o de recursos de libre uso.*

## 2.4 Otros aspectos a tener en cuenta

**Administración de hilos:** el hilo principal de renderizado (render thread) de libGDX no debe bloquearse mientras se esperan paquetes de red. Por ello, la escucha de los sockets TCP y UDP se gestionará en hilos secundarios dedicados (network threads), que depositarán los eventos recibidos en una cola segura para que el hilo de renderizado los consuma en el siguiente ciclo.

**Sistema de audio:** se implementarán pistas de música ambiental oriental, relajante o tensa según el tiempo restante del nivel, junto con efectos de sonido estéreo para acciones como vaciar baldes, caídas o alarmas de tiempo límite. El audio será completamente local en cada cliente: el servidor sincroniza los eventos de juego y cada cliente reproduce los sonidos correspondientes de forma independiente, sin transmitir audio por la red.

**Nota aclaratoria sobre la propiedad intelectual:** el proyecto utiliza el universo de El viaje de Chihiro únicamente como inspiración temática con fines académicos. No constituye un producto comercial ni reproduce material con derechos de autor protegidos. Los recursos visuales y sonoros serán de elaboración propia o de libre uso.

---

# 3. Aportes

El proyecto propone los siguientes aportes técnicos, metodológicos y de diseño en el marco de la materia:

- **Innovación temática:** traslada las mecánicas frenéticas de la cocina cooperativa a un entorno de mitología y folklore fantástico asiático, adaptando la lógica de “recetas” por “servicios de baño y purificación”. Esta combinación produce una experiencia temáticamente original dentro del género de gestión de tiempo.
- **Robustez en redes:** implementación práctica de sockets Java puros, con un manejo consciente de la latencia y la pérdida de paquetes mediante la hibridación TCP/UDP, sin depender de librerías externas simplificadas de red.
- **Optimización de recursos:** demostración del uso eficiente de memoria y texturas en libGDX mediante TextureAtlas y AssetManager, para garantizar tasas de refresco estables en equipos escolares convencionales.
- **Diseño cooperativo:** el proyecto aporta una experiencia en la que cada jugador depende del otro para completar los pedidos a tiempo, lo que obliga a coordinar roles, compartir objetos y resolver tareas simultáneas dentro de un entorno sincronizado en red. La presión de tiempo y la interdependencia entre los jugadores constituyen el núcleo del diseño del juego.
---

# Documentación de red

[[Documentacion de red]]