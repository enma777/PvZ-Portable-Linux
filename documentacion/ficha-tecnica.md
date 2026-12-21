# PvZ Portable — Modificación y compilación en Linux

## Información general

**Autor:** [Tu nombre o alias]  
**Tipo de proyecto:** Modificación de software existente  
**Estado:** Funcionando  
**Sistema operativo:** Linux Mint 22.3 Cinnamon

## Descripción

Modificación del código fuente de PvZ Portable para desbloquear permanentemente la página Limbo del juego. Después del cambio, configuré las dependencias necesarias y compilé una versión ejecutable en Linux.

## Proyecto original

- **Repositorio:** https://github.com/wszqkzqk/PvZ-Portable
- **Archivo modificado:** `src/Lawn/Widget/ChallengeScreen.cpp`
- **Cambio principal:** `mLimboPageUnlocked` pasó de `false` a `true` en el constructor de `ChallengeScreen`.

## Herramientas y tecnologías

- C++
- GCC 13.3.0
- CMake 3.28.3
- Ninja 1.11.1
- SDL3 y SDL3_mixer
- Linux Mint 22.3 Cinnamon

## Trabajo realizado

1. Inspección del código fuente del proyecto.
2. Modificación de la variable que controla el desbloqueo de Limbo.
3. Preparación de las dependencias de compilación.
4. Configuración del proyecto con CMake y Ninja.
5. Compilación del ejecutable para Linux.
6. Resolución de problemas relacionados con los recursos necesarios para iniciar el juego.
7. Creación de un acceso directo en el menú de aplicaciones de Linux Mint.

## Resultado

Se obtuvo un ejecutable funcional de PvZ Portable para Linux con la página Limbo desbloqueada desde el inicio.

## Alcance y atribución

Este trabajo es una modificación personal de un proyecto existente. El desarrollo original de PvZ Portable pertenece a sus respectivos autores.

Antes de publicar código modificado o distribuir archivos, se debe revisar la licencia del proyecto original. No incluir archivos de recursos, datos del juego ni materiales que no se tenga permiso para redistribuir.

## Evidencias pendientes

- Captura del juego mostrando la página Limbo desbloqueada.
- Captura del menú de Linux Mint con el acceso directo.
- Comparación del fragmento de código original y el modificado.
