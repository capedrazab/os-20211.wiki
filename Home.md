# Sistemas Operativos 

##2021-1

[César Pedraza Bonilla](http://dis.unal.edu.co/~capedrazab/)

[enlace para ingresar a la clase]()

## Contenido

### Introducción
*  Revisión de Arquitectura de Computadores
*  Sistemas operativos. Introducción
*  Sistemas operativos. Objetivos, funciones, evolución
*  Estructura de los sistemas operativos
*  Servicios de los sistemas operativos
*  Llamadas de sistema.

### Procesos
*  Procesos. Descripción y control 
    * [fork-test](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos/fork_test.c)

*  Comunicación de procesos
    * Archivos
    * Tuberías - procesos emparentados [src](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos/pipes_parented.c)
    * Memoria Compartida 
        * Procesos emparentados [src](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos/sharedMem.c)
        * Procesos no Emparentados RD [src](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos/sharedMem_nonParented_reader.c)
        * Procesos no emparentados WR [src](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos/sharedMem_nonParented_writer.c)
    * Paso de mensajes

*  Hilos - [pdf](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos//hilos.pdf)
    [src](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos//hilosTest.c)

*  Sincronización entre procesos. Transacciones atómicas
    * Taller de concurrencia - semáforos [pdf](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos//taller-concurrencia.pdf)
    * Taller de mutex [pdf](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos//guia_mutex.pdf)
    * Taller de mutex condicional - semáforos [pdf](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos//guia_mutex_cond.pdf)

*  Scheduling
    * Scheduling [pdf](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos//scheduling.pdf)



### Memoria
*  Asignación dinámica de memoria
*  Memoria principal
*  Memoria virtual. Memoria de usuario. Memoria de kernel
    * Memoria [pdf](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos//tema3_memoria.pdf)



### Almacenamiento masivo
*  Servidor de sistema de archivos
*  Servicios del sistema operativo para almacenamiento
*  Sistema de archivos UNIX y WINDOWS

### Controladores
* Estructura del Kernel
* Módulos
* Controladores _block_ y _char_


## Bibliografía
 * Operating system concepts, Abraham Silberchatz. Editorial John Wiley. 2012.
 * Sistemas operativos diseño e implementación, Tanenbaum, Andrew S. Editorial Prentice Hall. 1995.
 * Operating Systems: Internals and design principle. William Stallings. Prentice Hall. 2012.
 * Linux Device Drivers [LDD](https://lwn.net/Kernel/LDD3/)
 
## Evaluación
* Primer parcial 35%
* Segundo parcial  35%
* Prácticas 30%

## Prácticas

* Práctica 1 - [pdf]()
    

* Práctica 2 - [pdf]()


* Práctica 2 - [pdf]()


## Material adcicional

* Instrucciones para instalar kernel de c para jupyter [text](https://github.com/capedrazab/pc-20201/blob/master/jupyter_ckernel_docker_install) (previamente instalar jupyter)
* Notebook repaso C - pi [ipynb](https://dis.unal.edu.co/~capedrazab/material_cursos/2021/os/procesos//c%20review.ipynb) 

* [Curso de comandos en Linux](https://www.codecademy.com/learn/learn-the-command-line)



***
