# Hola, aquí encontrarás la sustentación de la actividad evaluativa 1 de la Unidad 2 - Sistemas Computacionales

## Parte 1 (getArray)
***

    parr->pdata = malloc(50);  //Se asignan 50 bytes de memoria a los elemetos del arreglo a crear (el 50 es arbitrario, se puede optimizar mejor, soy conciente de ello)
    char size[10];             //Se define variable para ingresar el tamaño del arreglo
    char *endptr;              //Se define parametro para la funcion strtol(para convertir la cadena de caracteres a numeros) 
    char item[10];             //Se define variable para ingresar los elementos del arreglo
    if(fgets(size, 10, stdin) != NULL){                     //Se ingresa por teclado el tamaño del arreglo
        parr->size = strtol(size, &endptr, 10);             //Se convirete el caracter a número y se guarda en la variable de tamaño(size) en el puntero del arreglo(parr)
        for(int i = 0; i < parr->size; i++ ){               //Se hace un ciclo que se repita tantas veces como el tamaño definido del arreglo
            fgets(item, 10, stdin);                         //Se ingresa por teclado el elemento del arreglo
            *(parr->pdata+i) = strtol(item, &endptr, 10);   //Se convirete el caracter a número y se guarda en el puntero de elementos(pdata) en la en la posicion i(del ciclo), en el puntero del arreglo(parr) 

## Parte 2 (arrayCommon)
***

    arrOut->pdata = malloc(50);                     //Se asignan 50 bytes de memoria a los elemetos del arreglo a crear (mismo caso anterior)
    int pos = 0;                                    //Se define variable para asignar las posiciones del arreglo de salida
    int a = 0;                                      //Se define variable para usar como condicion/booleano
    for(int i = 0; i < arrIn1->size; i++){          //Se recorren los elementos del primer arreglo  
        for(int j = 0; j < arrIn2->size; j++){      //Mientras el ciclo anterior recorre un numero del arreglo1, este ciclo recorre todos los numeros del arreglo2
            if(*(arrIn1->pdata+i) == *(arrIn2->pdata+j)){          //Si encuentra una coincidencia mientras recorre los ciclos,-
                for(int k = 0; k < pos; k++){                      //-se empieza a recorrer el ciclo de salida-
                    if(*(arrOut->pdata+k) == *(arrIn1->pdata+i)){  //-y se fija si el numero de la coincidencia ya ha sido guardado antes en el arreglo de salida
                        a = 1;                                     //Si sí fue guardado antes, la condicion "a" se vuelve = 1, y se salta el "if" que viene, el cual se encarga de guardar los numeros de las coincidencias en el arreglo de salida
                    }
                }
                if(a != 1){                                        //Si el numero de la coincidencia no habia sido guardado antes, entonces la condicion "a" se manitene en 0 y guarda el numero en el arreglo de salida
                    *(arrOut->pdata+pos) = *(arrIn1->pdata+i);     //Se guarda el numero
                    pos++;                                         //Aumenta la posicion en el arreglo de salida
                }
                a = 0;                                             //Se reinicia la condicion en caso de ser alterada
            }
        }
    }
    arrOut->size = pos;                                            //Una vez se agregaron todos los numeros, toma el valor final de la posicion y se le asigna al tamaño del arreglo final