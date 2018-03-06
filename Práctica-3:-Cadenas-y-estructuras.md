El programa sólo debe permitir acceder a usuarios autenticados mediante un usuario y una contraseña. Es decir, el programa debe inicialmente pedir un username y un password ya establecidos en el código, de modo que si el usuario no introduce correctamente los datos no debe mostrar el menú de opciones. Hay un máximo de tres intentos, es decir, si el cliente introduce tres veces mal los datos de acceso, el programa debe finalizar su ejecución.

Toda la información relativa a una plaza de aparcamiento puede agruparse como una estructura en C que tenga su estado (libre / ocupada), su tipo (moto / coche) y su número de matrícula. Implementa este cambio y modifica todo el código para adaptarlo al uso de estructuras.

```
#include <stdio.h>

struct plaza {
  int estado; // 0 - Libre / 1 - Ocupada
  char tipo; // M - Moto / C - Coche
  char matricula[8]; // Formato de la matrícula: NNNNLLL
};

void main() {
  char usuario[50]="admin", password[50]="1234";
  struct plaza plaza1 = {0, ’C’}, plaza2 = {0, ’M’};
  ...
}
```

## 3.1. Avanzado

* Implementa el usuario como una estructura que contenga su nombre de usuario y su contraseña.