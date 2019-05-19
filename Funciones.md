
Las funciones utilizadas en nuestro trabajo están compuestas por dos argumentos,a excepción de la función menú que no tiene ninguno, uno de tipo estructura(Producto) y otro de tipo entero el cual nos dice la longitud de la cadena de caracteres o del vector del tipo Producto.

Las funciones creadas en el programa se utilizan para que cada una de ellas realice una de las opciones que te da el menú, a excepción de la propia función menú, y todas ellas se cierran y te devuelven al menú principal pulsando intro.
```
	printf("Pulsa intro para volver al menu\n");
	while(getchar() != '\n');	
```
En muchos de los bucles utilizados se utilizan `variables `flag` como banderas para poder salir de ellos sin utilizar un `break`. Por esa misma razón se utiliza después para mostrar por pantalla `i-1` ya que la variable `i` aumenta una posición al salir del bucle, debido a que sale por culpa de la bandera.

```
	for (i = 0; i < dim-1 && flag == 1; i++) {
		if (strcmp(p[i].codigo, cod) == 0) {
			j = 1;
			flag = 0;
                }
        }
```
En las funciones en las que se quiere sacar por pantalla el stock completo o escribir en el fichero un nuevo producto se utiliza siempre el mismo tipo de bucle for, en el cual hacemos que vaya desde la primera linea hasta la ultima -1. Esto es debido a que en la primera línea de nuestro fichero hay un número el cual nos va indicando el número de filas que tiene este y se actualiza cuando se mete un nuevo producto. Ejemplo de la función `stock`:
```
for(i = 0; i < a-1; i++){
	printf("%s %s %s %s %s %i %f\n", 
		p[i].codigo, p[i].genero, p[i].clase, p[i].tipo, p[i].marca, p[i].cantidad, p[i].precio);
	}
```

### Menú:
Esta función nos muestra por pantalla las diferentes opciones que tenemos en el programa y nos permite seleccionar cual de esas opciones queremos que haga. Esta opción será lo que devuelva al main principal que será utilizado para, dentro de la sentencia de control switch, nos lleve a las demás funciones del programa.

### Stock:
La función stock sólo saca por pantalla todos los prodcutos.

### Nuevo producto:
En esta función creamos un primer bucle para poder ir comprobando si el producto que estamos solicitando integrar no existe, y si no es así inicializamos una variable `cont` a 0 para que no entre en la siguiente condición.

Tras ello pedimos la cantidad y el precio del producto y actualizamos la variable `dim` que hay para controlar el numero de filas de nuestro fichero. Es el único momento en todo el programa en que se actualiza ya que es la única vez que aumentamos las líneas del fichero `Almacen.txt`.

Luego abrimos nuestro fichero y escribimos en él el nuevo producto.
```
	h=fopen("Almacen.txt","w");
		
		if(h==NULL)
			printf("Error al abrir el archivo");
		
		fprintf(h,"%i\n",dim);
		for(i=0;i<dim-1;i++){
			fprintf(h,"%s %s %s %s %s %i 
                                %f\n",p[i].codigo,p[i].genero,p[i].clase,p[i].tipo,p[i].marca,p[i].cantidad,p[i].precio);
		}
		fclose(h);
```


### Suministrar:
Para suministrar una nueva cantidad de un producto mostramos por pantalla los productos que tenemos con un bucle for y con otro bucle for comprobamos si el código que se ha introducido existe o no. Si es así, se actualiza una variable `j` a 5 y así poder entra a la siguiente condición.

En este if se hace una suma para poder modificar la cantidad anterior a la nueva y se muestra el resultado.
```
	p[i-1].cantidad=p[i-1].cantidad+add;
		printf("Se ha suministrado exitosamente:\n");
		printf("%s %s %s %s %s %i", p[i-1].codigo, p[i-1].genero, p[i-1].clase, p[i-1].tipo, p[i-1].marca,     
                       p[i-1].cantidad);
```
Se abre otra vez el fichero para poder modificar en él la nueva cantidad.

### Buscar productos:
La función buscar producto es de las más sencillas ya que consiste en un bucle para comprobar si el código introducido es correcto y modifica la variable `j` para entrar en la siguiente condición.
```
for(i=0;i<dim-1 && flag == 1;i++){
		if(strcmp(busqueda,p[i].codigo)==0){
			j=5;
			flag = 0;
		}
	}
	if(j==5)
		printf("\n%s %s %s %s %s %i %f\n",p[i].codigo, p[i-1].genero, p[i-1].clase, p[i-1].tipo, p[i-1].marca, 
                          p[i-1].cantidad, p[i-1].precio);
			
	else
		printf("\nEl codigo introducido no existe. \n");
```
### Modificar precio:
Para modificar un precio de un producto se utiliza el mismo bucle que se ha visto en la función anterior y se hace luego, tras entrar en la condición if, una suma para cambiar el antiguo precio al actual y se muestra por pantalla el nuevo precio.
```
	p[i].precio += incre;
		
		printf("Precio modificado: \n");
		printf("%s %i", p[i].codigo, p[i].precio);
```
### Pedido
En la función pedido se empieza rellenando dos vectores con 0. Estos dos vectores son `lista1`, que controlará el número de pedidos que se hagan, y `lista2` que controlará la cantidad de cada producto que se pide.
```
	for(j=0; j<30; j++){
		lista1[j] = 0;
	}
	
	for(j=0; j<30; j++){
		lista2[j] = 0;
	}
```
Tras ello se comprueban uno a uno todos los datos introducidos para ver si coinciden con algún producto del stock.
```
	for(i=0; i<dim-1 && flag ==1 ; i++){
			if(strcmp(cod, p[i].codigo)==0 && strcmp(gen, p[i].genero)==0 && strcmp(clas, p[i].clase) && 
                                      strcmp(tip, p[i].tipo)==0 && strcmp(marc, p[i].marca)==0){
				x = 5;
				flag = 0;
			}
```
Después se mete en una condición `if` en la que se ve si la variable `cant` es más pequeña que el número de unidades que hay del producto pedido. A su vez se hacen operaciones para variar la nueva cantidad del fichero y se inicializa un contador `cont` para ir cambiando si se hace más de un pedido a la vez.
```
	if(cant <= p[i].cantidad){
				printf("Tu pedido se ha realizado correctamente\n");
				cont++;
				p[i].cantidad -= cant;
				prec += cant*p[i].precio;
				lista1[cont] = i+1;
				lista2[cont] = cant;
```
Tras hacer esta acción se muestra por pantalla el pedido actual, el cual se mostrará varios productos si se hace más de uno. Esto es posible gracias a los vectores `lista1` y `lista2` que son capaces de almacer hasta 30 pedidos.
```
	printf("Pedido actual:\n");
				
				for(j=0; j<30; j++){
					if(lista1[j] != 0){
						if(lista2[j] != 0){
							printf("%s %s %s %s %s %f x %d\n", 
								p[lista1[j]-1].codigo, p[lista1[j]-1].genero, 
                                      p[lista1[j]-1].clase, p[lista1[j]-1].tipo, p[lista1[j]-1].marca, 
                                       p[lista1[j]-1].precio, lista2[j]);
						}	
					}
				}
				printf("Coste de tu pedido: %f\n", prec);
			}
			else
				printf("Se nos han agotado las unidades de ese producto\n");
```
Finalmente pedirá al usuario que teclee 1 si quiere hace otro pedido u otro numero si quiere salir.
```
		
		printf("Introduzca 1 si quiere seguir añadiendo algun producto mas o cualquier otro num para salir, 
                        gracias.\n");
		scanf("%d", &flag1);
		fflush(stdin);
	}while(flag1 == 1);	
```

### Devolución:
La última función de todas nos muestra por pantalla todos los productos que hay en el stock, tras esto pasa a un bucle que compara el código pedido con todos los demás del stock.
```
	for(i=0;i<dim-1 && flag==1;i++){
		if(strcmp(p[i].codigo,scod)==0){
			v=5;
			flag=0;
		}
	}
```
Tras ello se aumenta la cantidad del producto deseado y se actualiza el fichero.
```
	fprintf(f,"%i\n",dim);
		
		for(i=0;i<dim-1;i++){
			fprintf(f,"%s %s %s %s %s %i %f\n",p[i].codigo, p[i].genero, p[i].clase, p[i].tipo, p[i].marca, 
                                p[i].cantidad, p[i].precio);
		}
		fclose(f);
```
