![](https://github.com/aigora/twIQ_2021-interrail-europe/blob/master/images/logo.png)


Bienvenido a nuestro buscador de trenes, AVEU, el cual se adapta a todas las necesidades del usuario.
En primer lugar, el usuario tendrá acceso a un menú que consta de cinco opciones:
```
    printf("\nMENU");
    printf("\n1. Mostrar todos los recorridos");
    printf("\n2. Compra de billetes de tren de ida y vuelta");
    printf("\n3. Compra de billetes de tren de ida");
    printf("\n4. Ver precio del equipaje.");
    printf("\n5. Salir\n");
```
### 1. MOSTRAR TODOS LOS RECORRIDOS:
En esta opción el usuario tiene la posibilidad de ver los distintos destinos disponibles. Para hemos usado un fichero llamado `destinos.txt`

![](https://github.com/aigora/twIQ_2021-interrail-europe/blob/master/images/Destinos.png)

### 2. COMPRA DE BILLETES DE TREN DE IDA Y VUELTA:
En esta opción, el usuario primeramente debe registrarse introduciendo un nombre de usuario, y en caso de tener números o signos serán eliminados, esto lo realiza la función `char EliminarCaracteres(char str[])`
![](https://github.com/aigora/twIQ_2021-interrail-europe/blob/master/images/eliminar%20caracteres.png)

##### **Código Utilizado**
