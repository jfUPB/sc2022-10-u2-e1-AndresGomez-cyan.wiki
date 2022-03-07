# Sustentación Parcial 2
## Explicación
### Función 1:
Procedimiento getArray
1)
int TAM = 0;
int *DATOS;
Int success;

Se declaran las variables TAM, y Success para almacenar valores de Tamaño del arreglo y el valor que retorna la función sscanf al convertir cadenas a enteros, esta última no se usa más que para almacenar si hubi error o no al convertir pero no se evalúa.

También un puntero de tipo entero llamado DATOS para almacenar temporalmente el arreglo que se va a guardar en el struct.

2)
char commandBuf2[64];

Con el arreglo commandBuf2, se almacena cada línea del archivo, una a la vez.

3)
fgets(commandBuf2, sizeof(commandBuf2), stdin)

Primero se lee de memoria el valor de la línea que contiene el tamaño del arreglo. Se hace desde el archivo que se envía al ejecutar el programa. Si devuelve un valor válido, sigue haciendo la operación.

       commandBuf2[strlen(commandBuf2) - 1] = 0;
        success = sscanf( commandBuf2, "%d", &TAM );

El valor leído corresponde al tamaño del arreglo y este se almacena en TAM.

DATOS = (int *)malloc( sizeof(int) * TAM );

Se reserva el espacio de memoria del arreglo, depende del valor de TAM

4)
for( int i = 0; i <TAM; i++ ){
            if (fgets(commandBuf2, sizeof(commandBuf2), stdin) != NULL){
                commandBuf2[strlen(commandBuf2) - 1] = 0;
                success = sscanf( commandBuf2 , "%d",  &DATOS[i]);
            }
        }
    }

Luego se hace un ciclo para poder leer los valores del arreglo e ir almacenando en DATOS, con previa conversión de tipos de datos (cadenas a enteros).

Internamente el archivo va moviendo su posición interna con cada lectura de datos.

5)
parr->size = TAM;
    parr->pdata = (int *)malloc( sizeof(int) * parr->size );
    for (int i = 0; i < parr->size; i++ ){
        parr->pdata[i] = DATOS[i];
    }

Después se almaceba en la estructura el tamaño TAM del arreglo.

Se reserva el espacio del areeglo de la estructura

Luego se hace un ciclo para poder recorrer el arreglo temporal e ir almacenando los datos en el arreglo de la estructura.

### Función 2
1)
    int v1, tam;
    int enc;

Se declaran tres variables. v1 para almacenar cada valor del primer arreglo para compararlo con cada valor del segundo arreglo y posteriormente ver si aparece en el segundo arreglo. La variable tam almacenar el tamaño del arreglo que sea más pequeño, * análisis se dedujo que el arreglo resultante tendría como máximo la cantidad de elementos del arreglo con menor tamaño. Y la variable enc es como una bandera para determinar si el valor que se quiere almacenar en el arreglo resultante ya existe dentro de el.

2)
    tam = arrIn2->size;
    if( arrIn1->size <= arrIn2->size ){
        tam = arrIn1->size;
    }

En esta parte se determina cuál es el arreglo que tiene menor tamaño y se almacena en la variable tam.

3)
    arrOut->pdata = (int *)malloc( sizeof(int) * tam );
    arrOut->size = 0;

Se inician los valores por defecto del arreglo resultante colocando como tamaño del arreglo en cero y Se reserva el espacio de memoria para el arreglo correspondiente a tam.

4.)

    for (int i = 0; i < arrIn1->size; i++ ){
        v1 = arrIn1->pdata[i];
Se recorre el arreglo uno y se va almacenando cada valor en la variable v1.

5)
        for(int j = 0; j < arrIn2->size; j++){
 Se inicia recorrido en el arreglo número 2 para buscar el valor v1 en el arreglo dos.

6).        
     
            if( v1 == arrIn2->pdata[j] ){
Se va preguntando si el valor v1 = cualquier valor almacenado en el arreglo número 2. Sí eso sucede se verifica primero si el elemento encontrado se encuentra almacenado en el arreglo resultante. Esto último lo hace en las siguientes líneas de código:
 
                enc = 0;
                for( int k = 0; k < arrOut->size && enc == 0; k++ ){
                    if( v1 == arrOut->pdata[k] ){
                        enc = 1;
                    }
                }

Acá se verifica si no se encontró el elemento en el arreglo resultante Y si eso es así se almacena el valor encontrado y se aumenta la cantidad de elementos que tiene el arreglo resultante.
                if( enc == 0 ){
                    arrOut->pdata[arrOut->size] = v1;
                    arrOut->size++;
                }

Con esto se garantiza que no se devuelva un arreglo resultante con valores repetidos.

## Problemas
Se hizo el procedimiento getArray para que solicitar al usuario los valores del tamaño del arreglo y los valores del arreglo a crear pero esa no era la forma en la que se estaba solicitando en el trabajo.
El procedimiento getCommon, desde que se codifico no tuvo ningún cambio.
Con el llamado del comando test-main.sh -t X, de forma local, funcionaba el proceso pero al aplicar el otro comando ./main este se quedaba detenido. Y no lo aceptaba en GitHub.
Al comprender un poco más el funcionamiento del envío del archivo .in cómo parámetro del ejecutable el programa, se hizo la prueba de lectura en archivo desde el procedimiento getArray, pues quise probsr si éste quedaba de forma global al programa y podía ser usado en todas la funciones presentes en el código. No estaba seguro que eso funcionaría, pues no encontré información al respecto y sólo fue hacerlo de prueba y error.
