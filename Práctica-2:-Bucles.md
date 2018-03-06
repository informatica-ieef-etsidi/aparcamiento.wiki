El programa debe incluir dos nuevas opciones:

* Opción S para salir del mismo (eliminar el bucle infinito de la práctica 1). No debe terminar su ejecución hasta que el usuario seleccione la opción de salir.
* Opción B para buscar si existe un vehículo con una matrícula introducida por teclado. El programa debe decir si el vehículo está aparcado o no en el aparcamiento.

```
Seleccione una de estas opciones:
R - Reservar plaza
A - Abandonar plaza
E - Estado del aparcamiento
B - Buscar vehículo por matrícula
S - Salir del programa
```

A partir de este momento, las plazas de aparcamiento pueden ser de dos tipos de vehículos: moto o coche. Se debe añadir al programa las variables necesarias para incluir esta funcionalidad. Cuando el cliente reserve una plaza de aparcamiento debe indicar primero de qué tipo es su vehículo para que le busque una plaza libre acorde a su tipo.

El alumno tiene que modificar la opción E para que cuando muestre el estado de cada una de las plazas también se indique qué tipo de plaza es.

_Nota: Sí se permite el uso de la librería string.h_

## 2.1. Avanzado
* El programa debe comprobar que la matrícula del vehículo es válida, es decir, que sigue el patrón NNNNLLL (cuatro números y tres letras).
* Realice la comparación de cadenas sin utilizar la librería string.h para el caso de las matrículas.