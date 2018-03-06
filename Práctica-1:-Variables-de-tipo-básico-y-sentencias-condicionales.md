Se quiere desarrollar un programa informático en C que gestione en esta primera práctica únicamente dos plazas de aparcamiento de un establecimiento. En esta primera práctica se plantea implementar un menú que muestre las siguientes opciones (emplee la estructura switch-case para la selección de la opción):

```
Seleccione una de estas opciones:
R - Reservar plaza
A - Abandonar plaza
E - Estado del aparcamiento
````

* La opción R ocupa una plaza libre y pide el número de matrícula del coche a aparcar. Si no hubiese plazas libres, el programa indicará de ello mediante un mensaje al usuario.
* La opción A deja una plaza libre de alguna que estuviera ocupada.
* La opción E muestra el estado del aparcamiento, indicando para cada una de las plazas si está libre u ocupada, indicando además el número de matrícula del coche que está aparcado.

```
Plaza 1 - Libre
Plaza 2 - Ocupada - Matricula: 1234ABD
```
Escriba el código dentro de un bucle infinito para que no termine nunca, por ejemplo:

```
while(1) {
// Código
}
```
## 1.1. Opciones de estilo

Utilice las siguientes llamadas a la función system() para borrar la pantalla y para cambiar los colores del texto y del fondo de la pantalla. 

```
system("cls");
system("color <fondo> <texto>");
la tabla de valores hexadecimales para colores es:
0 = Negro
1 = Azul
2 = Verde
3 = Aguamarina
4 = Rojo
5 = Purpura
6 = Amarillo
7 = Blanco
8 = Gris
9 = Azul claro
A = Verde claro
B = Aguamarina claro
C = Rojo claro
D = Purpura claro
E = Amarillo claro
F = Blanco brillante
```

## 1.2. Avanzado
* El programa debe mostrar la hora actual cada vez que se imprime el menú. El alumno tiene que averiguar cómo utilizar la librería time.h.
* En la opción Abandonar aparcamiento el programa tiene que calcular cuál es la cantidad que tiene que pagar el cliente. Para ello se deberá registrar la hora de entrada cuando entra en el aparcamiento y el programa calculará el precio en función de los segundos transcurridos cuando se abandona.