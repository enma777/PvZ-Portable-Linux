# PvZ Portable en Linux

Este es uno de mis primeros proyectos pequeños trabajando con código C++.

Partí del proyecto PvZ Portable y quise hacer un cambio concreto: conseguir que la página Limbo estuviera desbloqueada desde el comienzo, sin tener que cumplir los requisitos habituales del juego.

No desarrollé el juego desde cero. Trabajé sobre su código fuente, hice la modificación y después preparé todo lo necesario para compilarlo y ejecutarlo en Linux Mint.

## ¿Qué modifiqué?

El cambio está en:

`src/Lawn/Widget/ChallengeScreen.cpp`

Encontré esta línea dentro del constructor de `ChallengeScreen`:

Antes:
`mLimboPageUnlocked = false;`

Después:
`mLimboPageUnlocked = true;`

Básicamente, cambié el valor inicial de la variable que indica si la página Limbo está desbloqueada. Así, al abrir la pantalla de desafíos, Limbo ya aparece disponible.

## ¿Qué tuve que hacer para conseguirlo?

Además de cambiar esa línea, tuve que preparar el entorno de compilación.

Durante el proceso:
- Revisé el código para encontrar dónde se controlaba el desbloqueo de Limbo.
- Preparé las dependencias SDL3 y SDL3_mixer.
- Configuré el proyecto con CMake.
- Utilicé Ninja para compilarlo.
- Tuve que resolver un problema con los recursos que necesitaba el juego para iniciar.
- Finalmente conseguí ejecutar la versión modificada y comprobar que Limbo estaba desbloqueado.

También creé un acceso directo para abrir el juego desde la categoría Juegos de Linux Mint.

## Herramientas utilizadas

- C++
- GCC 13.3.0
- CMake 3.28.3
- Ninja 1.11.1
- SDL3 y SDL3_mixer
- Linux Mint 22.3 Cinnamon

## Resultado

La versión compilada funciona en mi equipo con Linux Mint y tiene la página Limbo desbloqueada desde el inicio.

### Limbo desbloqueado

![Limbo desbloqueado](capturas/limbo%20page.png)

### Acceso directo en el menú de Juegos

![Acceso directo en el menú de Juegos](capturas/acceso%20directo%20en%20el%20menu%20de%20juegos.png)

## Código modificado

Guardé una copia del cambio en `codigo/cambio-limbo.patch`. Ahí se puede comparar la línea original con la que modifiqué.

## Proyecto original

El código fuente que utilicé pertenece a este proyecto:

https://github.com/wszqkzqk/PvZ-Portable

Esta es una modificación personal de ese proyecto. No estoy atribuyéndome el desarrollo original del juego ni incluyendo sus recursos para distribuirlos.
