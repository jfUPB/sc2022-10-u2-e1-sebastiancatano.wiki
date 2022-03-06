# Hola, aquí encontrarás la sustentación de la actividad evaluativa 1 de la Unidad 2 - Sistemas Computacionales

***

    parr->pdata = malloc(50);  //Se asignan 50 bytes de memoria a los arreglos a crear (se puede optimizar mejor, soy conciente de ello)
    char size[10];  //Se define variable para ingresar el tamaño del arreglo
    char *endptr;   //Se define parametro para la funcion strtol(para convertir la cadena de caracteres a numeros)
    long sizeInt;   //Se define 
    char sancocho[10];
    if(fgets(size, 10, stdin) != NULL){
        sizeInt = strtol(size, &endptr, 10);
        parr->size = sizeInt;
        for(int i = 0; i < sizeInt; i++ ){
            fgets(sancocho, 10, stdin);
            *(parr->pdata+i) = strtol(sancocho, &endptr, 10);    
