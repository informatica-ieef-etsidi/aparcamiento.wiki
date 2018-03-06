El objetivo de esta práctica es reestructurar en funciones el código de la práctica 4, por lo que parte del código que se pide ya está implementado en la función principal.

Implementa las cinco funciones siguientes de acuerdo a los prototipos dados y modifica el programa principal para invocarlas correctamente:

```
char menu();
int esDigitoValido(char caracter);
int esLetraValida(char caracter);
int esMatriculaValida(char matricula[]);
int existeUsuario(struct usuario usuarioValido, char username[], char password[]);
```

* La función menu() muestra el menú de opciones al usuario y pide la opción por pantalla. Devuelve el valor de la opción seleccionada.
* La función esMatriculaValida() comprueba que la matrícula del vehículo tenga el formato correcto: DDDDLLL, siendo D un caracter dígito del 0 al 9 y L una consonante. La función devuelve un booleano que indica verdadero o falso. Esta función tiene que utilizar otras dos funciones, también a implementar:

1. Función esDigitoValido() comprueba que sea un caracter dígito del 0 al 9. Devuelve un booleano.
2. Función esLetraValida() comprueba que sea un caracter consonante. Devuelve un booleano. 

Esta función debe ser invocada cuando se reserva una plaza libre para un vehículo.

* La función existeUsuario() comprueba que el username y password introducidos como parámetros coinciden con los datos de un usuarioValido también pasado como parámetro. Esta función será invocada para comprobar que los datos introducidos por teclado coinciden con el usuario ya registrado en el sistema. Para ello, el usuario debe crear la siguiente estructura y modificar el código necesario:

```
struct usuario {
   char username[20];
   char password[20];
};
struct usuario miUsuario = {"admin", "1234"};
```

## 5.1. Avanzado
El programa debe permitir también vehículos con matrículas con el formato anterior con los distintivos de las provincias, de modo que el programa haga las comprobaciones oportunas.