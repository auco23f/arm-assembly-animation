[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/VsnOOl0p)
# Lab Org. y Arq. de Computadoras

* Configuración de pantalla: `640x480` pixels, formato `ARGB` 32 bits.
* El registro `X0` contiene la dirección base del FrameBuffer (Pixel 1).
* Cada variante tiene su propio `app.s`, que se ejecuta después de inicializar el framebuffer.

## Estructura

| Carpeta | Contenido |
| --- | --- |
| [`imagen/`](imagen/) | Ejercicio 1. Imagen estática. |
| [`movimiento/`](movimiento/) | Ejercicio 2. Animación de una esfera y dibujo del dragón. |
| [`comun/`](comun/) | Rutinas de dibujo compartidas, inicialización del hardware, mapa de memoria y reglas de compilación. |

El [informe](INFORME.md) describe ambas consignas.

## Uso

Desde la raíz del repositorio, compilá la variante que quieras con su Makefile.

```bash
make -C imagen
make -C movimiento
```

Para compilar y ejecutar una variante en QEMU, usá uno de estos comandos.

```bash
make -C imagen runQEMU
make -C movimiento runQEMU
```

## Como correr qemu y gcc usando Docker containers

Los containers son maquinas virtuales livianas que permiten correr procesos individuales como el qemu y gcc.

Para seguir esta guia primero tienen que instala docker y asegurarse que el usuario que vayan a usar tenga permiso para correr docker (ie dockergrp) o ser root

### Linux
 * Para construir el container hacer
```bash
docker build -t famaf/rpi-qemu .
```
 * Para arrancarlo
```bash
xhost +
docker run -dt --name rpi-qemu --rm -v $(pwd):/local --privileged -e "DISPLAY=${DISPLAY:-:0.0}" -v /tmp/.X11-unix:/tmp/.X11-unix -v "$HOME/.Xauthority:/root/.Xauthority:rw" famaf/rpi-qemu
```
 * Para correr una variante en el emulador, usá uno de estos comandos
```bash
docker exec -d rpi-qemu make -C imagen runQEMU
docker exec -d rpi-qemu make -C movimiento runQEMU
```
 * Para terminar el container
```bash
docker kill rpi-qemu
```

### MacOS
En MacOS primero tienen que [instalar un X server](https://medium.com/@mreichelt/how-to-show-x11-windows-within-docker-on-mac-50759f4b65cb) (i.e. XQuartz)
 * Para construir el container hacer
```bash
docker build -t famaf/rpi-qemu .
```
 * Para arrancarlo
```bash
xhost +
docker run -dt --name rpi-qemu --rm -v $(pwd):/local --privileged -e "DISPLAY=host.docker.internal:0" -v /tmp/.X11-unix:/tmp/.X11-unix -v "$HOME/.Xauthority:/root/.Xauthority:rw" famaf/rpi-qemu
```
 * Para correr una variante en el emulador, usá uno de estos comandos
```bash
docker exec -d rpi-qemu make -C imagen runQEMU
docker exec -d rpi-qemu make -C movimiento runQEMU
```
 * Para terminar el container
```bash
docker kill rpi-qemu
```
----------------------------------
### Otros comandos utiles
```bash
# Correr el container en modo interactivo
docker run -it --rm -v $(pwd):/local --privileged -e "DISPLAY=${DISPLAY:-:0.0}" -v /tmp/.X11-unix:/tmp/.X11-unix -v "$HOME/.Xauthority:/root/.Xauthority:rw" famaf/rpi-qemu
# Correr un shell en el container
docker exec -it rpi-qemu /bin/bash
```