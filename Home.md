# Hola, aquí encontrarás la sustentación de la actividad evaluativa 1 de la Unidad 2 - Sistemas Computacionales

***

    parr->pdata = malloc(50);  //Se asignan 50 bytes de memoria a los arreglos a crear (se puede optimizar mejor, soy conciente de ello)
    char size[10];  //Se define variable para ingresar el tamaño del arreglo
    char *endptr;   //Se define parametro para la funcion strtol(para convertir la cadena de caracteres a numeros) 
    char item[10];  //Se define variable para ingresar los elementos del arreglo
    if(fgets(size, 10, stdin) != NULL){
        parr->size = strtol(size, &endptr, 10);  //Se convirete el caracter a número y se guarda en la variable de tamaño(size) en el puntero del arreglo(parr)
        for(int i = 0; i < parr->size; i++ ){  //Se hace un ciclo que se repita tantas veces como el tamaño definido del arreglo
            fgets(item, 10, stdin);
            *(parr->pdata+i) = strtol(item, &endptr, 10);   //Se convirete el caracter a número y se guarda en el puntero de elementos(pdata) en la en la posicion i(del ciclo), en el puntero del arreglo(parr) 