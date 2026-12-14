# Sistema de Control del Laboratorio de Informática

## Descripción del caso

Este proyecto consiste en desarrollar un programa de consola en C++ para
administrar las computadoras del laboratorio de informática del Centro
Educativo Los Sabios.

El sistema permite registrar computadoras, consultar su información y
controlar su disponibilidad y estado físico, evitando asignar equipos
que estén ocupados o dañados.

## Datos de entrada

Durante la ejecución, el usuario introduce los siguientes datos:

-   Cantidad de computadoras que desea registrar (mínimo 3).
-   Código de cada computadora.
-   Marca de cada computadora.
-   Memoria RAM de cada computadora, expresada en GB (debe ser mayor que
    cero).
-   Opción del menú que desea ejecutar.
-   Código de la computadora que desea administrar.

## Proceso

1.  El programa solicita la cantidad de computadoras que se van a
    registrar y valida que sean al menos tres.
2.  Solicita el código, la marca y la memoria RAM de cada equipo.
3.  Crea los objetos de la clase `Computadora` y los agrega al
    `vector<Computadora>` mediante `push_back()`.
4.  Muestra un menú principal desde el que se pueden consultar todos los
    equipos o seleccionar uno por su código.
5.  Al seleccionar un equipo, permite asignarlo, liberarlo, reportar un
    daño o repararlo.
6.  Antes de ejecutar cada operación, comprueba si el estado del equipo
    permite realizarla.
7.  Muestra mensajes de confirmación o de error según el resultado de la
    operación.

## Salida

El programa muestra:

-   La información de cada computadora: código, marca, memoria RAM y
    estado.
-   Si el equipo está disponible, ocupado o dañado.
-   Mensajes cuando una computadora se asigna, se libera, se reporta
    como dañada o se repara.
-   Mensajes de advertencia cuando una operación no puede realizarse o
    cuando se introduce un código inexistente.

## Clase `Computadora`

La clase contiene los siguientes atributos privados:

-   `codigo`
-   `marca`
-   `memoriaRAM`
-   `disponible`
-   `danada`

También incluye un constructor, métodos `get` y `set`, y los métodos
para asignar, liberar, reportar daños, reparar y mostrar la información
del equipo. La memoria RAM se valida para que su valor sea mayor que
cero.

## Tecnologías y conceptos utilizados

-   Lenguaje de programación C++.
-   Clases y objetos.
-   Encapsulamiento.
-   Atributos privados.
-   Constructor.
-   Métodos getters y setters.
-   Biblioteca `<vector>`.
-   Método `push_back()`.

## Capturas de pantalla

Agrega aquí al menos dos capturas reales del programa funcionando.
Guarda las imágenes en una carpeta llamada `capturas` dentro del
repositorio y utiliza estos nombres:

### Captura 1: Registro y listado de computadoras

![Registro y listado de computadoras](capturas/registro-y-listado.png)

### Captura 2: Operaciones de administración

![Asignación, reporte de daño o reparación](capturas/operaciones.png)

> **Importante:** reemplaza las imágenes de ejemplo por capturas tomadas
> al ejecutar tu propio programa. Las imágenes deben estar guardadas en
> la carpeta `capturas` con los nombres indicados.

## Autor

Chris Rymer

## Archivo principal

`main.cpp`
