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

A continuacion,se muestra el diagrama de flujo:
![](https://github.com/aigora/twIQ_2021-interrail-europe/blob/master/images/Destinos.png)

### 2. COMPRA DE BILLETES DE TREN DE IDA Y VUELTA:
En esta opción, el usuario primeramente debe registrarse introduciendo un nombre de usuario, y en caso de tener números o signos serán eliminados, esto lo realiza la función `char EliminarCaracteres(char str[])`
![](https://github.com/aigora/twIQ_2021-interrail-europe/blob/master/images/eliminar%20caracteres.png)

#### **CÓDIGO UTILIZADO**:  La función recibe una cadena de caracteres.En ella se comprueba el rango entre 97 y 122 que son las minúsculas de la tabla ASCII; en caso de que el valor esté entre 65 y 90, nos indica que estamos en el rango de las mayúsculas y las borrará, y en el caso de tener números o signos del tipo asteriscos,suma,multiplicación... también los borrará.

Después de completar el registro, el usuario deberá introducir el número de billetes que desea comprar, a continuación se le muestra la lista de los destinos y deberá marcar uno de ellos. Según el destino seleccionado los billetes tendrán un precio diferente. Al precio inicial de los billetes se le iran añadiendo ciertos complementos como la hora del vuelo, el tipo de asiento etc

La función `float precioBilletes(int ciudad,int billetes)` calcula el precio inicial según el país escogido
#### **CÓDIGO UTILIZADO**: La función recibe el número de billetes y el número de destino (los países están numerados) y calcula el precio inicial.
```
float precioBilletes(int ciudad,int nbilletes){
	float coste;
	
	if(ciudad>=1 && ciudad<=10){
		coste+=(30*nbilletes);
		printf("\nEl viaje tiene un precio de 30 euros por persona.\n");
	}
	else if(ciudad>10 && ciudad<=20){
		coste+=(40*nbilletes);
		printf("\nEl viaje tiene un precio de 40 euros por persona.\n");
	}
	return coste;
}
```
A continuación, se le preguntará la edad al pasajero para poder aplicar tarifas de descuento. 

```
	for(i=0;i<nbilletes;i++){
		printf("Introduzca la edad del pasajero:");
		scanf("%d",&edad);
		
		if (edad>=0 &&edad <=6){
  		printf("\nSe aplica la Tarifa Baby\n");
  		printf("\nSe aplica un descuento del 50 por ciento\n");
  		descuento=(precio2/nbilletes)*0.5;
  		precio -= descuento;
  	 	printf("\nBillete/s de ida: %.2f euros actualmente\n",precio);
  		}else if (edad>=6 && edad<=12){
  		printf("\nSe aplica la Tarifa Children\n");
  		printf("\nSe aplica un descuento del 30 por ciento\n");
  		descuento=(precio2/nbilletes)*0.3;
  		precio-= descuento;
  		printf("\nBillete/s de ida: %.2f euros actualmente\n",precio);
  		}else if(edad>=13 && edad<=60){
  		printf("\nNo se aplican descuentos\n");
  		printf("\nBillete/s de ida: %.2f euros actualmente\n",precio);
  		}else{
  		printf("\nSe aplica la Tarifa Senior\n");
  		printf("\nSe aplica un descuento del 30 por ciento\n");
  		descuento=(precio2/nbilletes)*0.3;
  		precio -= descuento;
  		printf("\nBillete/s de ida: %.2f euros actualmente\n",precio);
  		}
	}
```
Después el usuario tendrá que elegir si desea o no facturar su equipaje.
```
for(i=0;i<nbilletes;i++){
	do{
    printf("\nDesea facturar el equipaje  %d? Pulse 1- Si, 2- No\n",i+1);
    scanf("%d",&equipaje);
    }while(equipaje!=1&&equipaje!=2);
    
    if(equipaje==1){
      
      do{
      printf("\nIntroduzca el numero de bultos que desea facturar\n");
      scanf("%d",&bultos);
      
       if(bultos>2){
       printf("\nLe recordamos que no es posible facturar mas de 2 bultos por persona\n");
        }
    }while(bultos>2);
    
        printf("\n Introduzca la informacion de su equipaje\n");
    
      for(j=0;j<bultos;j++){
       printf("Introduzca el peso en kg del bulto %d: ",j+1);
       scanf("%f",&peso);
       if(peso<5){
       	printf("El precio del equipaje es gratis");
	   }
       if(peso>=5&&peso<9){
       precio+=10; 
        }
       if(peso>=9&&peso<15){
       precio+=20;
        }
       if(peso>=15&&peso<=25){
       precio+=30; 
        }
       printf("\nBillete de ida: %.2f euros actualmente\n",precio);
      if(peso>26)
       printf("\nLo sentimos, el bulto %d no puede ser transpotado por sobrepeso\n",j+1);
      else
      printf("\nEl bulto %d sera transportado\n",j+1);
    
        }
    }else if(equipaje==2){
     printf("\nUsted ha elegido no facturar\n");
    }else{
    printf ("\nError. La opcion no es correcta\n");
    }
    }while(equipaje>=3);
```
Una vez introducida la edad, se le preguntará la preferencia horaria donde podrá elegir entre mañana, tarde y noche. A partir de ahí, tendrá que seleccionar una hora concreta. 

```
int horarioManiana(){
	int hora;
	printf("\n1- 7:30\n");
	printf("2- 10:30\n");
	printf("3- 12:30\n");
	scanf("%d",&hora);
	return hora;
}
int horarioTarde(){
	int hora;
	printf("\n1- 15:30\n");
	printf("2- 17:15\n");
	printf("3- 19:15\n");
	scanf("%d",&hora);
	return hora;
}
int horarioNoche(){
	int hora;
	printf("1- 12:30\n");
	printf("2- 2:30\n");
	printf("3- 4:30\n");
	scanf("%d",&hora);
	return hora;
}
```
Por último, el pasajero tendrá que elegir el tipo de asiento en el que quiere viajar (turista o turista plus) y la fecha del billete de ida.

Todo este proceso se repetirá a la hora de elegir el tren de regreso. 
Cuando el usuario termina el proceso de compra, se le muestra un resumen de su compra.

![](https://github.com/aigora/twIQ_2021-interrail-europe/blob/master/images/Resumen%20compra.png)

Posteriormente, el pasajero debera proporcionar sus datos (nombre,apellido,telefono), y se guardara en un vector de estructuras.
En el fichero se guardara el nombre, apellido ,la fecha de ida/vuelta y el lugar de destino.
Para realizar el pago el usuario puede elegir entre tarjeta de crédito o Paypal, si escoge pagar con tarjeta tendrá que proporcionar los siguientes datos:
- Nombre
- Apellidos
- Número de tarjeta
- CVC
- Fecha de caducidad

![](https://github.com/aigora/twIQ_2021-interrail-europe/blob/master/images/Pago%20tarjeta.png)

En caso de escoger la opción de pago vía Paypal, tendrá que introducir el número de teléfono y su clave, la clave se pedirá dos veces para comprobar qué es la misma.

![](https://github.com/aigora/twIQ_2021-interrail-europe/blob/master/images/Pago%20con%20Pay%20Pal.png)

### 3. COMPRA DE BILLETES DE TREN DE IDA: 
El proceso de esta opción es igual que el del caso anterior pero sin tener en cuenta el tren de regreso.

### 4. VER PRECIO DEL EQUIPAJE

En esta opción, el usuario tiene la posibilidad de ver los distintos precios del equipaje, para ello hemos utilizado un fichero llamado `equipaje.txt`.

![](https://github.com/aigora/twIQ_2021-interrail-europe/blob/master/images/Equipaje.png)

### 5. SALIR

Si pulsamos 5, en este caso el programa te pregunta si quieres salir de la aplicación; en caso afirmativo el usuario deberá pulsar 1 y su sesión se cerrará y en caso contrario deberá pulsar 2, en este caso se le redirigirá al menú principal.

![](https://github.com/aigora/twIQ_2021-interrail-europe/blob/master/images/Salir.png)



A continuacion,se muestra el diagrama de flujo:
![](https://github.com/aigora/twIQ_2021-interrail-europe/blob/master/images/Diagrama%20de%20Flujo.png)
