En esta última práctica se va a trabajar con la persistencia de los datos en ficheros, de modo que se guarde la información del programa y se pueda arrancar/cerrar el mismo sin afectar a los datos.

Los datos del aparcamiento se van a almacenar en un fichero con un formato que podría ser el siguiente:

```
1 M 9999KKK
0 M -------
1 C 1234BBB
0 C -------
0 M -------
0 C -------
0 C -------
```

donde el primer número representa el estado de la plaza (libre/ocupada), el tipo de plaza (moto/coche) y el número de matrícula en el caso de que esté ocupada.

Se pide programar estas dos funciones:

```
void leerFichero(char nombreFichero[], struct plaza aparcamiento[], int * dim);
void salvarFichero(char nombreFichero[], struct plaza aparcamiento[], int dim);
```

donde cada una de las funciones recibe el nombre del fichero del que tiene que leer o escribir los datos. En cada una de las funciones se tiene que abrir el fichero, trabajar con él y cerrar el fichero:

* La función leerFichero() abre el fichero en modo lectura y carga los datos del fichero en el vector aparcamiento. El parámetro dim pasado por referencia se actualizará con el número de plazas total del aparcamiento.

* La función salvarFichero() abre el fichero en modo escritura y salva los datos del vector aparcamiento en el fichero. El parámetro dim es el número total de plazas.

## 7.1. Avanzado

Añade en el menú una opción para generar un ticket de pago. Esto generará un fichero que tenga como nombre la hora de salida (para ello el alumno debe utilizar la librería time.h. El ticket generado tendrá los datos de la empresa, la matrícula del vehículo, la hora de entrada y de salida y el importe total con el desglose del precio (precio base e IVA). Impleméntalo con una función.