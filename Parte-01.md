# Conceptos y paradigmas de lenguajes de programación

## Integrantes del grupo

* Leon De Lena, Ignacio 16883/1
* Oleastro, Lautaro 14242/3
* Ranua, Nicolas Jose 15456/0
* Solar, Jonatan Matias 8396/0

## Lenguajes asignados

* C
* Java

### Bibliografía utilizada

* https://devdocs.io/c/
* http://c0x.coding-guidelines.com/
* https://docs.microsoft.com/es-es/cpp/c-language/c-identifiers?view=msvc-160
* https://docs.microsoft.com/es-es/cpp/c-language/lifetime?view=msvc-160
* https://docs.microsoft.com/es-es/cpp/c-language/l-value-and-r-value-expressions?view=msvc-160
* https://www.unioviedo.es/ate/manuel/ESMC-EyA-Bolonia/Programacion-en-C.pdf
* https://www.fing.edu.uy/tecnoinf/mvd/cursos/prinprog/material/teo/prinprog-teorico02a.pdf
* http://www.profmatiasgarcia.com.ar/uploads/tutoriales/Lenguaje_C_Tema_5.pdf
* http://www.it.uc3m.es/pbasanta/asng/course_notes/data_types_es.html
* https://docs.oracle.com/javase/8/docs/api/
* https://informatica.uv.es/estguia/ATD/apuntes/laboratorio/Lenguaje-C.pdf
* https://www.w3schools.com/java/java_syntax.asp
* https://www.aprenderaprogramar.com/index.php?option=com_content&view=category&id=82&Itemid=210
* https://javadesdecero.es/basico/operadores-en-java-ejemplos/ 

<div style="page-break-after: always;"></div>

**A. Enuncie y compare distintas caracteristicas (o criterios de evaluación) de cada uno de los lenguajes asignados funcamentando cada uno con ejemplos de código.**

**B. Defina y compare diferentes aspectos de la sintáxis que Ud. considere. Ejemplifique.**

La mejor forma de comparar la sintáxis de ambos lenguajes, es analizando cómo implementan los elementos de su sintáxis. Estos son:

* Alfabeto o conjunto de caracteres

En C, para formar los elementos básicos (constantes, variables, operadores, expresiones) pueden utilizarse, las letras mayúsculas de la "A" a la "Z", las minúsculas de la "a" a la "z", los dígitos del "0" al "9" y ciertos caracteres especiales (!, *, +, \ , ", <, #, (, =, |, {, >, %, ), ~, ;, }, /, ^, -, _, [, :, ', ?, &, ., ], “blanco”).
El lenguaje Java utiliza el conjunto de caracteres Unicode, que incluye no solamente el conjunto ASCII sino también caracteres específicos de la mayoría de los alfabetos. Así, podemos declarar una variable que contenga la letra ñ.

* Identificadores

Tanto Java como C son lenguajes denominados “case-sensitive”, esto quiere decir que diferencian entre mayúsculas y minúsculas al momento de analizar los identificadores. Por ej, diferencian entre una palabra escrita total o parcialmente en mayúsculas y otra escrita completamente en minúsculas. 
En ambos lenguajes, la declaración de una o más variables tienen la siguiente forma:
 <tipo de dato> <nombre de la variable> [, <nombre de variable>];

En el lenguaje C, puede ser un identificador cualquier palabra que comience por una letra o por un subrayado, pudiendo contener en su interior letras, números y subrayados. La longitud máxima de un identificador depende del compilador que se esté usando, pero, generalmente, suelen ser de 32 caracteres, ignorándose todos aquellos caracteres que componen el identificador y sobrepasan la longitud máxima. Algunos ejemplos de variables de C serían:

```c
float a; 
int b,c; 
char caracter, otro_caracter;
```

En Java, el primer carácter tiene que ser una letra (a, b, c...), el carácter guión bajo (_) o el dólar ($), y los siguientes caracteres pueden ser letras, el guión bajo, el dólar o dígitos (0, 1, 2...).
Cabe destacar que ninguno de los dos lenguajes permite usar palabras reservadas para un identificador.
Este aspecto es abordado en el punto D con mayor profundidad.

* Operadores

Sorprendentemente, los operadores principales (aritméticos, lógicos y relacionales) de ambos lenguajes son idénticos. A continuación, se incluyen cuadros indicando cuáles son.

| OPERADOR | OPERACION | OPERADOR | OPERACION | OPERADOR | OPERACION |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| ++ | Incremento | -- | Decremento | | |
| - | Menos unario | | | | | |
| * | Multiplicación | / | División | % | Módulo |
| + | Suma  | - | Resta | | |

_Donde, misma fila indica misma precedencia_

En C, los operadores _incremento_ y _decremento_ pueden ubicarse antes o después del operando siempre y cuando esta instrucción sea usada de forma aislada. Por ej: 

```c
++x
x++
```

Los operadores relacionales y lógicos de C y Java se encuentran detallados en el punto D, sección _TIPO_
En comparación, estos tienen menor prioridad que los operadores aritméticos, por lo que escribir “10>3+9” es equivalente a escribir “10>(3+9)”.

* Palabras clave y palabras reservadas

En C existe un número reducido de palabras reservadas (tan solo 32). Estas son: 

```c
auto, break, case, char, const, continue, default, do, double, else, enum, extern, 
float, for, goto, if, int, long, register, return, short, signed, sizeof, static, struct, switch, 
typedef, union, unsigned, void, volatile y while
```

En Java, el total de palabras reservadas es mayor ya que son 54 (a las que luego fueron añadidas 10 en versiones posteriores). 
Aquí claramente vemos una diferencia, en Java tenemos casi el doble de palabras reservadas que en C. Esto nos genera mayor complicación al momento de aprender Java, nos limita las palabras que podemos usar para nuestros identificadores.

* Comentarios y uso de blancos

Java y C usan los mismos caracteres para los comentarios, cumpliendo el mismo efecto en ambos lenguajes:
Los comentarios en línea comienzan con “//” y finalizan cuando termina esa línea.

```c
// Esto es un comentario de un sólo renglón en C
/* Esto es un comentario en múltiples renglones.
   Y todo esto será ignorado
   por el compilador de C */
```

```java
// Esto es un comentario de un sólo renglón en Java
/* Esto es un comentario en múltiples renglones.
   Y todo esto será ignorado
   por el compilador de Java */
```

Como puede observarse en ambos lenguajes se utiliza la misma sintaxís para la utilización de comentarios. Además cabe destacar que no es obligatorio el uso de blancos para la indentación del código, pero es altamente recomendado su correcto uso para aumentar la legibilidad del código.

También nos resulta conveniente analizar estos lenguajes según el tipo de sintaxis.

* Sintaxis Abstracta

Todo programa de C consta básicamente de un conjunto de funciones, y una función llamada “main”, la cual es la primera que se ejecuta al comenzar el programa, llamándose desde ella al resto de funciones que componen nuestro programa.
De una forma bastante similar, todos los programas de Java requieren la implementación del método “main()” que se ejecuta al iniciar el programa.

* Sintaxis Concreta

Java y C son similares en cuanto a su sintaxis concreta, por ej ambos lenguajes:

- [x] usan los corchetes para delimitar el cuerpo de una función
- [x] requieren que las sentencias de código finalicen con un punto y coma (“;”)
- [x] usan los mismos caracteres de la misma forma para realizar comentarios en el código
- [x] usan la sentencia “return” para devolver un valor al final de una función
- [x] usan los mismos operadores principales 

* Sintaxis Pragmática

A nuestro entender, el código escrito en Java es ligeramente más legible que el que fue escrito en C. Sin embargo, como vimos previamente, ambos lenguajes comparten muchas cosas en común.
Tanto en C como en Java, se pueden omitir los corchetes que delimitan el cuerpo de un bloque de código, si éste contiene sólo una sentencia. Esto puede conducir a errores al momento de modificar el código, por ejemplo agregando una sentencia en el mismo bloque y olvidando agregar los corchetes.

_Conclusión final sobre la sintaxis de ambos lenguajes_
Ambos lenguajes son muy similares en cuanto a su sintaxis. Comparten la mayoría de sus características al momento de ser escritos, pero mantienen sus diferencias.

**C. Enuncie y compare distintos aspectos semánticos (tanto de la semántica estática y dinámica) de cada uno de los lenguajes asignados.**

**D. Defina una porción de código donde pueda apreciarse las características más relevantes de las variables en cuanto a sus atributos. Elija alguno de los lenguajes asignados que presente mayores posibilidades para mostrar estas características y desarrolle el ejercicio de la misma forma que se realiza en la práctica. Luego, si es necesario realice las explicaciones que permitan una mayor comprensión del ejercicio.**

Analizaremos sobre el lenguaje C los siguientes conceptos sobre variables con ejemplos prácticos para mayor entendimiento:

### Nombre

Los nombres de identificadores deben diferir en ortografía y mayúsculas y minúsculas de cualquier palabra clave. No se puede utilizar palabras clave propias del lenguaje como identificadores; se reservan para uso especial. Para crear un identificador, se especifica en la declaración de una variable, un tipo o una función. 
En este ejemplo, resultado es un identificador para una variable de tipo entero y main y printf son nombres de identificador para funciones.

```c
#include <stdio.h>

void main()
{
    int resultado;
    if ( resultado != 0 )
        printf_s( "Ejemplo atributo Nombre N01\n" );
}
```

La sintáxis permitida para el nombre de una variable esta compuesta por:

_Identificador_

* No dígitos: _ a b c d e f g h i j k l mn o p q r s t u v w x y z A B C D E F G H I J K L MN O P Q R S T U V W X Y Z
* Dígitos: 0 1 2 3 4 5 6 7 8 9
* Identificador dígito
* Identificador no dígito

El primer carácter debe ser _no dígito_. ANSI permite seis caracteres significativos en el nombre de un identificador externo y 31 para los nombres de identificadores internos (dentro de una función). Los identificadores externos (los declarados en el ámbito global o declarados con la clase de almacenamiento extern) pueden estar sujetos a restricciones de nomenclatura adicionales, porque estos identificadores se tienen que procesar con otro software, tal como vinculadores.
El compilador considera que las mayúsculas y minúsculas son caracteres distintos. Esta característica permite crear identificadores distintos que tienen la misma ortografía pero distintas mayúsculas y minúsculas. Por ejemplo, cada uno de los identificadores siguientes es único:

```c
add
ADD
Add
aDD
```

Los siguientes son ejemplos válidos que cumplen con las restricciones del lenguaje:

```c
h
count
Nombre_y_Apellido
temp1
take_per_page
```

### Alcance

Un identificador declarado con el especificador de clase de alamcenamiento _static _tiene una duración de almacenamiento estática. Éstos, a los cuales también se les denomina "global" tienen un almacenamiento y un valor definido para la duración de un programa. Se reserva el almacenamiento y su valor se inicializa una sola vez, antes del inicio del programa. Un identificador declarado con vinculación externa o interna también tiene una duración de almacenamiento estática.
Un identificador declarado sin el especificador de clase de almacenamiento _static _tiene una duración de almacenamiento automática si se declara dentro de una función. Un identificador con la duración de almacenamiento automática (un "identificador local") tiene un almacenamiento y un valor definido únicamente en el bloque donde se define o se declara el identificador. A un identificador automático se le asigna nuevo almacenamiento cada vez que el programa entra en ese bloque y pierde el almacenamiento (y el valor) cuando el programa sale del bloque. Los identificadores declarados en una función sin vinculación también tienen una duración de almacenamiento automática.

##### Reglas de alcance - globales (estáticas) / locales (automáticas)

* Todas las funciones tienen una duración estática. Por consiguiente, existen en todo momento durante la ejecución del programa. Los identificadores declarados en el nivel externo (es decir, fuera de todos los bloques del programa en el mismo nivel de definiciones de función) siempre tienen una duración global (estática).

* Si una variable local tiene un inicializador, se inicializa cada vez que se crea (a menos que se declare como static). Los parámetros de función también tienen una duración local. Se puede especificar la duración global para un identificador dentro de un bloque si se incluye el especificador de clase de almacenamiento static en su declaración. Una vez declarada como static la variable mantiene su valor desde una entrada del bloque hasta la siguiente.

Aunque un identificador con una duración global existe a lo largo de la ejecución del programa, por ej: _una variable declarada externamente o una variable local declarada con la palabra clave static_, puede no estar visible en todas las partes del programa.

##### Reglas de visibilidad según su ámbito

* De archivo: Aparece fuera de un bloque o una lista de parámetros y es accesible desde cualquier lugar de la unidad de traducción después de su declaración. Los identificadores con ámbito de archivo suelen denominarse "global" o "externo". El ámbito de un identificador global comienza en el momento de su definición o declaración y finaliza al final de la unidad de traducción.

* De función: Una etiqueta es la única clase de identificador que tiene ámbito de función. Una etiqueta se declara implícitamente por su uso en una instrucción. Los nombres de etiqueta deben ser únicos dentro de una función. 

```c
#include <stdio.h>

void main() {
    int a = 30; int b = 56; int suma = a + b;
    goto finalizar;

    /* El mensaje no se imprimira ya que el salto (goto finalizar) se ejecutará antes que ésta */
    printf( "La suma es:%d\n", suma);
    finalizar: printf( "Imprimo el llamado al salto");
}
```

> La suma es: 86

* De bloque: Aparece dentro de un bloque o dentro de la lista de declaraciones de parámetros formales de una definición de función. Solo es visible desde el momento de su declaración o definición hasta el final del bloque que contiene su declaración o definición. Su ámbito se limita a ese bloque y los bloques anidados en ese bloque y termina en la llave de cierre del bloque asociado. Dichos identificadores se denominan a veces "variables locales".

```c
#include <stdio.h>
int a = 13; int b = 9; int suma;

void uno() {
    const b = -4; suma = a + b; printf( "La suma es:%d\n", suma);
}

void main() {
    printf( "La suma es:%d\n", suma); uno(); printf( "La suma es:%d\n", suma);
}
```

> La suma es: 22

> La suma es: 9

> La suma es: 9

* De prototipo de función: Aparece en la lista de declaraciones de parámetros (no es parte de la declaración de función). Su ámbito finaliza al final del declarador de función.

### Tipo

* carácteres: El tipo char se usa para almacenar el valor entero de un miembro del conjunto de caracteres que se puede representar. Ese valor entero es el código ASCII correspondiente al carácter especificado.
Las cadenas de texto o strings son simplemente tablas de “char”, es decir, un conjunto agrupado de carácteres que forman palabras.

Algunas operaciones posibles

```
strcpy(char a[], char b[]): Copia el String b al string a
strlen(char a[]): Obtiene el largo de un string
strcmp(char a[],char b[]): Compara si dos string son iguales. Retorna 0 si son iguales
strcat(char a[], char b[]): Concatena dos strings
```
* numéricos: Dividido en dos grandes grupos; enteros y flotantes.
Las operaciones se encuentran detalladas en el punto B de este mismo documento.

* booleanos: representan los estados _verdadero_ y _falso_
Las expresiones booleanas se forman utilizando los operadores de igualdad y los operadores relacionales. Estos últimos tienen el mismo nivel de precedencia y se asocian de izquierda a derecha. Los operadores de igualdad tienen un nivel de precedencia menor en comparación y también se asocian de izquierda a derecha.

| Operador de igualdad | significa | ejemplo | es verdadero si |
| ------------- | ------------- | ------------- | ------------- |
| == | igualdad | x==y | x es igual a y |
| != | distinto | x!=y | x es distinto a y |

| Operador relacional | significa | ejemplo de condición | es verdadero si |
| ------------- | ------------- | ------------- | ------------- |
| > | mayor | x>y | x es mayor que y |
| < | menor | x<y | x es menor que y |
| >= | mayor o igual | x>=y | x es mayor o igual a y |
| <= | menor o igual | x<=y | x es menor o igual a y |

Existe la posibilidad de aplicar expresiones booleanas con conectores lógicos como:

| Operador | Significado | ejemplo | verdadero si |
| ------------- | ------------- | ------------- | ------------- |
| && | AND | x && y | x e y son verdaderos, falso en otro caso |
| \|\| | OR | x\|\|y | verdadero si x o y son verdaderos, falso en otro caso |
| ! | NOT | !x | verdadero si x es falso, falso si x es verdadero |

### L-value y R-value

Las expresiones que hacen referencia a ubicaciones de memoria se denominan expresiones de “L valor”. Estás representa un valor de "localizador" de la región de almacenamiento o un valor "izquierdo", lo que implica que puede aparecer a la izquierda del signo igual ( = ). Los L valores suelen ser identificadores. Las expresiones que hacen referencia a ubicaciones modificables se denominan “L valores modificables”. No puede tener un tipo de matriz, un tipo incompleto o un tipo con el atributo const. Para que las estructuras y las uniones sean L valores modificables, no deben tener ningún miembro con el atributo const. El nombre del identificador indica una ubicación de almacenamiento, mientras que el valor de la variable es el valor almacenado en esa ubicación. Un identificador es un L valor modificable si hace referencia a una ubicación de memoria y si su tipo es aritmético, de estructura, de unión o de puntero. Por ej, si _ptr_ es un puntero a una porción de memoria, entonces *ptr es un L valor modificable que designa la región de memoria a la que apunta _ptr_.

Cualquiera de las siguientes expresiones de C pueden ser expresiones de valor L:

* Un identificador de tipo entero, flotante, puntero, estructura o unión
* Una expresión de subíndice ( [ ] ) que no se evalúe como una matriz
* Una expresión de selección de miembro ( -> o . )
* Una expresión de direccionamiento indirecto unario (*) que no hace referencia a una matriz
* Una expresión de L valor entre paréntesis
* Un objeto const

El término “R valor” se utiliza a veces para describir el valor de una expresión y distinguirlo de un L valor. Todos los L valores son R valores, pero no se cumple lo contrario.