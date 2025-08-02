# Estructuras de Selección

## Estructuras de Selección Simple 

En programación las estructuras de selección simple, son estructuras de control básicas usadas para tomar decisiones. Estas ayudan a un programa a ejecutar un bloque de Código únicamente basado en las condicionales que le demos.

#### Existen 2 tipos de estructuras básicas: 
- If
- Else

### If
Este nos permite correr un bloque de Código con la unica condición de que algo sea verdadero o falso. 

Aca tenemos un ejemplo básico de un If en C:
```c
if (temperatura < 22) {
    printf("Que frio!");
}
```

### Else
Esta condicion acompaña al If y nos ayuda a definir que sucede en caso de que la condicion sea falsa.

Aca tenemos un ejemplo básico de un Else en C:
```c
if (temperatura < 22) {
    printf("Que frio!");
    else printf("Que calor!");
}
```
## Estructuras de Selección Multiple 

Las estructuras de seleccion multiple son estructuras de control que nos ayudan a elegir entre 2 o mas posibilidades
dependiendto de las condiciones dadas.

Estas van mas alla del if y else, nos ayudan a comprobar varias condiciones en secuencia.

### Switch
Un Switch es una estructura en bloque que nos proporciona varias opciones de una sola variable o expresion.

Se usa mayormente ya que es una manera mas ordenada de comparar el valor de una variable en lugar de usar ifs anidados.

Aca tenemos un ejemplo básico de un Switch en C:
```c
int dia = 2;

switch (dia) {
    case 1:
        printf("Lunes");
        break;
    case 2:
        printf("Martes");
        break;
    case 3:
        printf("Miercoles");
        break;
    default:
        printf("Otro dia");
}
```

Aca abajo puedes encontrar un link con un video de YouTube que lo explica aun mejor!

[Estructuras de Selección Simple - Fundamentos de Programación](https://youtu.be/k4C8fJgSQik?si=Ch1TuetDBvD8qYoU)

### Gracias por leer!