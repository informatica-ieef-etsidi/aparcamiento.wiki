Implementa las siguientes funciones e invócalas en el programa principal modificando el código correspondiente:

```
void recuento(struct plaza aparcamiento[], int dim, int *nLibresCoches, int *nLibresMotos);
void inicializar(struct plaza aparcamiento[], int dim);
int buscarPlazaLibre(struct plaza aparcamiento[], int dim, char tipo);
int buscarVehiculo(struct plaza aparcamiento[], int dim, char matricula []);
```

* La función recuento() calcula el número de plazas libres de coches y motos que hay disponibles. Devuelve los dos datos en los dos parámetros recibidos por referencia. Esta función debe ser llamada cuando se selecciona la opción ’E’ para ver el estado del aparcamiento y así imprimir los recuentos de plazas libres.

* La función inicializar() se encarga de dar un valor inicial al aparcamiento, en la cual se inicialicen los estados como libres y los tipos de cada una de las plazas.

* La función buscarPlazaLibre() devuelve el número de plaza libre del aparcamiento para un determinado tipo de vehículo (Moto/Coche) pasado como parámetro. Si no hay ninguna plaza libre, la función devuelve -1. Esta función debe ser utilizada en la opción ’R’ del menú para buscar el número de plaza libre.

* La función buscarVehiculo() permite buscar un vehículo por número de matrícula. La función devuelve el número de plaza donde se encuentra aparcado el vehículo cuya matrícula es la que se le pasa como parámetro. Si no encuentra ningún vehículo con dicha matrícula, la función devuelve -1. Esta función debe ser utilizada en la opción ’B’ para buscar el vehículo
según la matrícula.

## 6.1. Avanzado
Implementa una función que ordene las plazas de aparcamiento por orden alfabético de matrícula. Añade en el menú una opción para ello.