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
* Enrique Vicente Bonet Esteban. Lenguaje de Programación C.
* SEBESTA: Concepts of Programming languages. Benjamin/Cumming. (2010) 10a. Ed.
* https://docs.microsoft.com/es-es/cpp/c-language/l-value-and-r-value-expressions?view=msvc-160
* https://www.unioviedo.es/ate/manuel/ESMC-EyA-Bolonia/Programacion-en-C.pdf
* https://www.fing.edu.uy/tecnoinf/mvd/cursos/prinprog/material/teo/prinprog-teorico02a.pdf
* http://www.profmatiasgarcia.com.ar/uploads/tutoriales/Lenguaje_C_Tema_5.pdf
* T. Karvi. C Programming, Chapter 1: C vs. Java, Types, Reading and Writing. (2013)
* http://www.it.uc3m.es/pbasanta/asng/course_notes/data_types_es.html
* https://docs.oracle.com/javase/8/docs/api/
* Kernighan B., Ritchie, D. “El lenguaje de programación C”. Segunda Edicion.
* https://informatica.uv.es/estguia/ATD/apuntes/laboratorio/Lenguaje-C.pdf
* https://www.w3schools.com/java/java_syntax.asp
* https://www.aprenderaprogramar.com/index.php?option=com_content&view=category&id=82&Itemid=210
* https://javadesdecero.es/basico/operadores-en-java-ejemplos/
* AmericanTI.com. “Ventajas y Desventajas: Comparación de los Lenguajes C, C++ y Java. (2006).
* https://elvex.ugr.es/decsai/c/apuntes/control.pdf
* https://unipython.com/java/
* http://www.it.uc3m.es/pbasanta/asng/course_notes/functions_passing_parameters_es.html
* https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_Java/Funciones
* https://es.linkfang.org/wiki/Lenguaje_de_programación_Java#Conversión_de_tipos
* https://stackoverflow.com/questions/4124810/explain-c-fundamentally-has-a-corrupt-type-system
* https://www.oreilly.com/library/view/java-in-a/9781449371296/ch04.html
* https://www.ictdemy.com/c-language/basics/variables-and-the-type-system-in-the-c-language
* https://wiki.c2.com/?CeeLanguage
* https://javadesdecero.es/intermedio/manejo-de-excepciones/
* https://www.w3schools.com/java/java_type_casting.asp


<div style="page-break-after: always;"></div>

**A. Enuncie y compare distintas caracteristicas (o criterios de evaluación) de cada uno de los lenguajes asignados funcamentando cada uno con ejemplos de código.**

* Simplicidad y legibilidad: Fácil de escribir y leer.

El lenguaje C siempre fue distinguido como altamente expresivo y potencialmente muy económico dada su reducida cantidad de palabras claves y el poder de algunos de sus operadores (por ej, el de los punteros). Sin embargo, en la actualidad sus implementaciones tienden a tornarse oscuras e inseguras (frente a otros lenguajes).
Por su lado, Java, si bien está basado en el lenguaje C, presenta un salto cualitativo ya que proporciona nuevas características útiles en diversos contextos. Entre estas características que aumentan la expresividad del lenguaje, se encuentran la sobrecarga de operadores, la sintaxis de clases y objetos, las excepciones que permiten procesar de modo claro los casos de errores, etc. Además elimina los punteros, lo cual no lo hace ni más ni menos expresivo, pero si lo hace más seguro.
C no fue creado para ser sencillos de aprender, sino que fue creado principalmente para ser eficiente. Java, por el contrario, tuvo desde el principio la intención de ser un lenguaje muy fácil de comprender y utilizar, y si bien eso no significa que su aprendizaje sea rápido ni trivial, ciertamente libera al aprendiz de diversos aspectos confusos y sintaxis oscura de otros lenguajes.
A continuación, se presenta un ejemplo en donde se ingresan dos números y se retorna cual es mayor por pantalla. Con este ejemplo, se puede evidenciar que Java es mas sencillo de comprender que C.

```c
int main()
{
    int n1, n2; printf( "\n   Introduzca el primer n%cmero (entero): ", 163 );
    scanf( "%d", &n1 ); printf( "\n   Introduzca el segundo n%cmero (entero): ", 163 );
    scanf( "%d", &n2 );
    if ( n1 > n2 )
        printf( "\n   El %d es mayor.", n1 );
    else
        if ( n1 < n2 )
            printf( "\n   El %d es mayor.", n2 );
        else
            printf( "\n   SON IGUALES" );
}
```

```java
public class InOut{
    public static void main(String[]args){    
       Scanner teclado = new Scanner();
       int a; int b;
       print("Ingrese el primer número: "); a=teclado.nextInt();
       print("ingrese el segundo número: "); b=teclado.nextInt();
       if(a>b) print("el número mayor es: "+a);
       else print("el número mayor es: "+b);
   }
}
```

* Claridad en los bindings

En cuanto a la ligadura, tanto Java como C se establecen la ligadura en tiempo de compilación. 

* Confiabilidad: Chequeo de tipos y manejo de excepciones
 
C es conocido por ser un lenguaje de tipeo permisivo; esto quiere decir que los tipos de datos que se le asignan a las variables no requieren necesariamente que se ingresen en ellas solo esos tipos de datos. Si se declara una variable como tipo numérico y luego ingresa un carácter alfabético, C le permite hacerlo. 

Por ejemplo, la expresión siguiente es válida en C:

```c
char a; /*Declaro una variable para carácter*/
int b; /*Declaro otra variable para número enteros*/
b=a;
```

Esta característica impone mucha más responsabilidad sobre el programador. En contrapartida, Java es un lenguaje fuertemente tipado lo que permite la detección del mal manejo de variables que resultan en errores de tipo. En el ejemplo anterior, Java hubiese lanzado una excepción en tiempo de ejecución. Por otro lado, en Java, cada vez que ocurre un error se lanza una excepción mientras que C no tiene excepciones. Los errores en C los retorna una función (en caso de que el error sea esperado) o el programa directamente se bloquea.

* Soporte: Accesible para cualquiera. Debería poder ser implementado en diferentes plataformas. Existencia de medios para familiarizarse con el lenguaje

El lenguaje C tradicionalmente se ha proporcionado como parte de la distribución del sistema operativo Unix siempre siguiendo los lineamientos de sus creadores (K&R) por lo que es reconocido como uno de los lenguajes más difundidos y portables de la historia, al menos, hasta los años 80.
No obstante, presenta importantes dificultades de portabilidad, particularmente en cuanto a los siguientes aspectos:

1. Características dependientes de la implementación: Lo que permite realizar fuertes optimizaciones en distintas arquitecturas, resulta con frecuencia una gran complejidad para la portabilidad. Muchos detalles importantes son dejados a criterio de quien escribe el compilador, tales como los tamaños de diversos tipos de datos, juego de caracteres, comportamiento ante ciertos errores, etc.
2. Acceso a las librerías del SO: Las interfaces y librerías principales no han seguido un proceso de estandarización tan riguroso como el lenguaje, lo que ha traído como consecuencia diversas soluciones incompatibles para los mismos problemas. Estrictamente este no es un problema del lenguaje, sino más bien de la plataforma utilizada (por ej, las variantes de Unix)

Por otro lado, Java introdujo un enfoque radical (aunque predecible) al diseñar un lenguaje prácticamente sin características dependientes del implementador, y con una extensa librería utilitaria cuya interfaz de programación está muy fuertemente estandarizada. Esto trajo consigo la famosa promesa: "write once, run everywhere" (escribir una sola vez, ejecutar en cualquier lugar) la cual ha sido muchas veces objeto de burla debido a diversos errores de implementación y especificaciones poco claras ("write once, debug everywhere".) Con todo, la portabilidad alcanzada es cualitativamente superior a la que se puede obtener en C, y se consigue de manera automática por cualquier desarrollador.
En conclusión, si es imprescindible una máxima portabilidad a "bajo costo", la respuesta es Java.

* Abstracción

Java es un lenguaje de programación OO. La abstracción es uno de los pilares de este paradigma. Un objeto es una abstracción de algún hecho o ente del mundo real, con atributos que representan sus características o propiedades, y métodos que emulan su comportamiento o actividad. Por otro lado, C es un lenguaje procedural y no hay noción de objetos en él.

* Ortogonalidad

El lenguaje C no es ortogonal ya que tiene 3 tipos de datos compuestos: arreglos, registros y cadenas. Los registros se pueden devolver desde funciones, pero no así a los arreglos. Un miembro de una estructura puede ser cualquier tipo de datos excepto ‘void’ o una estructura del mismo tipo. Un miembro de una estructura puede ser cualquier tipo de datos excepto vacío o una estructura del mismo tipo. Un elemento de un arreglo puede ser cualquier tipo de dato excepto vacío o una función. Los parámetros pueden pasarse por valor, a menos que sean arreglos, en cuyo caso son pasados por referencia (porque la aparición de cualquier un nombre de arreglo sin un subíndice en un programa en C se interpreta para ser la dirección del primer elemento de la matriz).

Por su parte Java tampoco es ortogonal. Supongamos que se quiere definir distintas variables de tipos numéricos para poder compararlas luego utilizando el operador ‘==’. En principio, existen distintas maneras de definir estas variables.

```java
Integer a = 3; Integer b = 3;
Integer c = new Integer(3); Integer d = new Integer(3); Integer e = new Integer(2);
int f = 3;
```

Considerando que se utiliza el entero "objeto", la semántica esperada del operador ‘==’ funciona únicamente en condiciones con "literales", con "primitivos" o con objetos creados de manera especial (polimórfica), o sea, tenemos no-ortogonalidad. Sin embargo, el lenguaje no es consecuente con esto pues el operador ‘<’ no compara referencias mientras que el operador ‘==’ sí y además la comparación con ‘==’ compara valores cuando se trata de objetos inicializados de manera polimórfica (estamos hablando del objeto Integer).  Así:

```java
if (a == b) /* Verdadero, funciona como esperado */ println("a == b");
if (b == c) /* Falso, no funciona como esperado */ println("b == c");
if (c == d) /* Falso, no funciona como esperado */ println("c == d");
if (e < d) /* Verdadero, funciona como esperado (con la semántica de entero a pesar de ser referencias) */ println("e < d");
if (d == f) /* Verdadero, funciona como esperado */ println("d == e");
if (a == f) /* Verdadero, funciona como esperado */ println("a == e");
```

* Eficiencia: Tiempo y Espacio. Esfuerzo humano. Optimización

C es un lenguaje compilado, el cual posee una estructura de datos muy simple que resultan generalmente de traducción bastante directa al "lenguaje máquina", con lo cual el programador está muchas veces muy cerca de escribir en un lenguaje similar al que el CPU comprende. En muchos casos, esta simplicidad consigue que el programa tenga una excelente performance dada la simplicidad del lenguaje máquina producido.
Java fue creado desde el inicio para ser ejecutado en cualquier clase de dispositivo o CPU, y uno de sus aspectos más interesantes es que no se compila directamente en el lenguaje máquina del CPU en uso, sino en un "pseudo lenguaje máquina" denominado "byte code". Este Java compilado en "byte code" puede ser transportado a cualquier PC en el cual se dispone de un programa especial encargado de la traducción del "byte code" al verdadero "lenguaje máquina" del CPU en uso. En otras palabras, este programa especial "interpreta" el "byte code", efectivamente ejecutando la aplicación Java original. Este programa intéprete se conoce como "Java Virtual Machine" (JVM) o "Java Runtime Environmet".
Es evidente que un programa compilado en "byte code" en tanto debe ser, además traducido (interpretado) en lenguaje máquina, en general resulta algo más lento que un programa ya traducido al lenguaje máquina del CPU donde este paso adicional ya no se requiere.
Un segundo inconveniente, particularmente en aplicaciones relativamente pequeñas, radica en los recursos de memoria que típicamente utiliza el Java Virtual Machine, los cuales generan alto costo en su ejecución.

* Gestión de memoria

En Java existe un recolector de basura, el cual libera automáticamente de la memoria los objeto que no son utilizados. Por otro lado, en C la memoria es gestionada por el programador en primera persona. Para liberar memoria debe utilizarse la sentencia free.

A continuación, se presenta un cuadro resumen elaborado por la AmericanTI

| CARACTERISTICA | C | JAVA |
| ------------- | ------------- | ------------- |
| Expresividad | regular | muy buena |
| Bien definido | regular | muy buena |
| Tipos y estructuras de datos | deficiente| muy buena |
| Modularidad| regular | muy buena |
| Facilidad de E/S | buena | buena |
| Transportabilidad/Portabilidad | buena | excelente |
| Eficiencia/Performance | excelente | buena |
| Pedagogía | regular | buena |
| Generalidad | buena | muy buena |
| Estandarización | buena | excelente |
| Evolución | estable | acelerada |
| Soporte de librerías | bueno| excelente |

**B. Defina y compare diferentes aspectos de la sintáxis que Ud. considere. Ejemplifique.**

La mejor forma de comparar la sintáxis de ambos lenguajes, es analizando cómo implementan los elementos de su sintáxis. Estos son:

* Alfabeto o conjunto de caracteres

En C, para formar los elementos básicos (constantes, variables, operadores, expresiones) pueden utilizarse, las letras mayúsculas de la "A" a la "Z", las minúsculas de la "a" a la "z", los dígitos del "0" al "9" y ciertos caracteres especiales (!, *, +, \ , ", <, #, (, =, |, {, >, %, ), ~, ;, }, /, ^, -, _, [, :, ', ?, &, ., ], “blanco”).
El lenguaje Java utiliza el conjunto de caracteres Unicode, que incluye no solamente el conjunto ASCII sino también caracteres específicos de la mayoría de los alfabetos. Así, podemos declarar una variable que contenga la letra ñ.

* Identificadores

Tanto Java como C son lenguajes denominados “case-sensitive”, esto quiere decir que diferencian entre mayúsculas y minúsculas al momento de analizar los identificadores. Por ej, diferencian entre una palabra escrita total o parcialmente en mayúsculas y otra escrita completamente en minúsculas. 
En ambos lenguajes, la declaración de una o más variables tienen la siguiente forma: <tipo de dato> <nombre de la variable> [, <nombre de variable>];

En el lenguaje C, puede ser un identificador cualquier palabra que comience por una letra o por un subrayado, pudiendo contener en su interior letras, números y subrayados. La longitud máxima de un identificador depende del compilador que se esté usando, pero, generalmente, suelen ser de 32 caracteres, ignorándose todos aquellos caracteres que componen el identificador y sobrepasan la longitud máxima. Algunos ejemplos de variables de C serían:

```c
float a; int b,c; char caracter, otro_caracter;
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
++x; x++
```

Los operadores relacionales y lógicos de C y Java se encuentran detallados en el punto D, sección _TIPO_. En comparación, estos tienen menor prioridad que los operadores aritméticos, por lo que escribir “10>3+9” es equivalente a escribir “10>(3+9)”.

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

Java y C usan los mismos caracteres para los comentarios, cumpliendo el mismo efecto en ambos lenguajes: los comentarios en línea comienzan con “//” y finalizan cuando termina esa línea.

```
// Esto es un comentario de un sólo renglón
/* Esto es un comentario en múltiples renglones.
   Y todo esto será ignorado
   por el compilador */
```

Como puede observarse en ambos lenguajes se utiliza la misma sintaxís para la utilización de comentarios. Además cabe destacar que no es obligatorio el uso de blancos para la indentación del código, pero es altamente recomendado su correcto uso para aumentar la legibilidad del código.

También nos resulta conveniente analizar estos lenguajes según el tipo de sintaxis.

* Sintaxis Abstracta

Todo programa de C consta básicamente de un conjunto de funciones, y una función llamada “main”, la cual es la primera que se ejecuta al comenzar el programa, llamándose desde ella al resto de funciones que componen nuestro programa. De una forma bastante similar, todos los programas de Java requieren la implementación del método “main()” que se ejecuta al iniciar el programa.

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

En Java, la asignación de valores se representa con el operador “=”. Como este lenguaje posee tipado estático, debemos declarar el tipo específico de variable al declararla. Una sentencia sintácticamente válida puede ser:

```java
   int edad=20;
```

De esta forma, la variable “edad” queda seteada con el valor 20. Más tarde podríamos asignarle otro valor, siempre que sea de tipo entero (int). Existen otros operadores de asignación que además tienen una operación asociada, como pueden ser “+=”, “-=”, “*=”, “/=”, “%=” que realizan, además de la asignación del valor, una operación que se puede traducir de la siguiente manera:

```java
   int numero=10;
numero+=30; //es equivalente a: numero=numero+30;
```

El lenguaje C también es de tipado estático, con lo cual todas las variables (y sus tipos) que vayamos a usar se deben declarar antes de su uso. Al igual que Java la asignación se realiza con el operador “=”.

```java
   char letra = 'A';
```

Los operadores de asignación en C son los mismos que en Java. También cabe destacar que ambos lenguajes tienen los mismos operadores incrementales y decrementales “++” y “--” respectivamente.

* Estructuras de control

Tanto en Java como en C existen diversas estructuras de control que permiten realizar determinadas acciones de forma repetida determinando de distintas formas sus inicios y sus finales. Debido a que la comparación de cada una de ellas sería muy extensa, sólo compararemos dos de ellas: el bucle “for” y el operador ternario "?:", que funciona como una estructura de selección if else.
El bucle “for” tanto en Java como en C tienen la siguiente estructura:

    for ([expresionInicial]; [condicion]; [expresionIncremento])
        sentencia

Ej en Java

```java
   for(int i = 100; i > 0; i--) {//Notemos que escribir i-- es lo mismo a escribir i = i - 1 
      println(i);
   }
```

Cuando el mismo se ejecuta, ocurre lo siguiente:
- Si existe “expresionInicial”, se ejecuta. Esta puede contener declaraciones o inicializaciones. Si se emite, hay que tener en cuenta que las variables utilizadas para los demás espacios deben estar declaradas.
- Se evalúa “condicion”. Si es verdadera o si se omite, devuelve “true” y se ejecuta la sentencia. Caso contrario, devuelve “false” y termina el bucle.
Se ejecuta “expresionIncremento” y se vuelve al primer paso.

Otra estructura de control que comparten Java y C es el operador ternario “?:” que proporciona una instrucción equivalente a la estructura de selección if else. La estructura de esta instrucción es la siguiente:

    Expresion1  ?  Expresion2  :  Expresion3

La Expresión 1 se evalúa primero. Se trata de una expresión booleana, si no lo es, se convierte explícitamente en una. Esta sólo adopta los valores 'verdadero' o 'falso'; al igual que en el condicional if, cualquier cosa distinta de 0 se considera 'verdadero', en este caso se realiza la Expresión 2, pero no la Expresión 3. Si la Expresión 1 se evalúa como 'falso', entonces se realiza la Expresión 3, pero no la Expresión 2. Las expresiones 2 y 3 tienen que ser expresiones simples, no se admite un cuerpo de instrucciones agrupadas en corchetes y separadas por punto y coma. Ej en C:

```c
  int main(void) {
     int x;
     printf("\nPor favor introduzca un numero entero:\n");
     scanf("%d", &x);
     printf( ( 0 < x) ? "\nEl numero es positivo\n":"\nEl numero no es positivo\n");
     return 0;
  }
```

Como podemos observar, luego de la instrucción “printf” se evalúa si la variable “x” es menor que cero. Si esto es verdadero, entonces el programa imprime “El número es positivo”. En caso de ser falso, se imprime el mensaje “El número no es positivo” (la expresión 3).

* Funciones y parámetros

En Java y en C, las funciones tienen la misma estructura, y es la siguiente:

```
   tipoDeRetorno nombreFuncion ( tipoPar1 par1, tipoPar2 par2, ..., tipoParN parN) {
      Instrucción 1;
      Instrucción 2;
      ...
      Instrucción n;
      return valorDevueltoPorLaFuncion;
   }
```

En caso de que la función no retorne nada, se indica “void” como tipoDeRetorno. Tanto en Java como en C, todos los parámetros de los métodos se pasan por valor. Cuando se realiza la llamada a un método, los parámetros formales (parámetros indicados en la declaración) reservan un espacio en memoria independiente y reciben los valores de los parámetros reales (parámetros indicados en la llamada al método).
En ambos lenguajes podemos llamar funciones que están declaradas debajo del cuerpo del main, pero necesitamos declararlas con anterioridad.
En el caso de Java, podemos diferenciar los métodos estáticos (los que pertenecen a la clase principal) de los métodos no estáticos (sólo son ejecutados en un objeto). Estos últimos son utilizados mas frecuentemente que los estáticos.

**D. Defina una porción de código donde pueda apreciarse las características más relevantes de las variables en cuanto a sus atributos. Elija alguno de los lenguajes asignados que presente mayores posibilidades para mostrar estas características y desarrolle el ejercicio de la misma forma que se realiza en la práctica. Luego, si es necesario realice las explicaciones que permitan una mayor comprensión del ejercicio.**

Analizaremos sobre el lenguaje C los siguientes conceptos sobre variables con ejemplos prácticos para mayor entendimiento:

#### Nombre

Los nombres de identificadores deben diferir en ortografía y mayúsculas y minúsculas de cualquier palabra clave. No se puede utilizar palabras clave propias del lenguaje como identificadores; se reservan para uso especial. Para crear un identificador, se especifica en la declaración de una variable, un tipo o una función. 
En este ejemplo, resultado es un identificador para una variable de tipo entero y main y printf son nombres de identificador para funciones.

```c
void main()
{
    int resultado;
    if ( resultado != 0 ) printf_s( "Ejemplo atributo Nombre N01\n" );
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
add ADD Add aDD
```

Los siguientes son ejemplos válidos que cumplen con las restricciones del lenguaje:

```c
h count Nombre_y_Apellido temp1 take_per_page
```

#### Alcance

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

#### Tipo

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

#### L-value y R-value

Las expresiones que hacen referencia a ubicaciones de memoria se denominan expresiones de “L valor”. Estás representa un valor de "localizador" de la región de almacenamiento o un valor "izquierdo", lo que implica que puede aparecer a la izquierda del signo igual ( = ). Los L valores suelen ser identificadores. Las expresiones que hacen referencia a ubicaciones modificables se denominan “L valores modificables”. No puede tener un tipo de matriz, un tipo incompleto o un tipo con el atributo const. Para que las estructuras y las uniones sean L valores modificables, no deben tener ningún miembro con el atributo const. El nombre del identificador indica una ubicación de almacenamiento, mientras que el valor de la variable es el valor almacenado en esa ubicación. Un identificador es un L valor modificable si hace referencia a una ubicación de memoria y si su tipo es aritmético, de estructura, de unión o de puntero. Por ej, si _ptr_ es un puntero a una porción de memoria, entonces *ptr es un L valor modificable que designa la región de memoria a la que apunta _ptr_.

Cualquiera de las siguientes expresiones de C pueden ser expresiones de valor L:

* Un identificador de tipo entero, flotante, puntero, estructura o unión
* Una expresión de subíndice ( [ ] ) que no se evalúe como una matriz
* Una expresión de selección de miembro ( -> o . )
* Una expresión de direccionamiento indirecto unario (*) que no hace referencia a una matriz
* Una expresión de L valor entre paréntesis
* Un objeto const

El término “R valor” se utiliza a veces para describir el valor de una expresión y distinguirlo de un L valor. Todos los L valores son R valores, pero no se cumple lo contrario.
A continuación, veremos un ejemplo de código en C con el fin de demostrar las características más importantes de las variables en cuanto a sus atributos:

```c
1.int main() {
2.    int x;
3.    static int z;
4.    int funA(){
5.        int x = 10;
6.        int y;
7.        printf("%d",x+y);
8.    }
9.    printf(“fin”);
10.    return 0;
11.}
```

| Ident | Tipo | R-valor | Alcance | T.V. |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| x (línea 2) | auto. | 0 | 3-5,9-11 | 1-11 |
| z | estática | 0 | 4-11 | <1-11> |
| funA | n/a | n/a | 4-10 | 4-7 |
| x (línea 5) | auto. | 10 | 6-8 | 4-7 |
| y | auto. | indef | 7-8 | 4-7 |

_Aclaraciones:_

* Al igual que en la práctica, el alcance de los identificadores está indicado a partir de la línea siguiente a su declaración.
* En C, las variables estáticas y globales se inicializan con valores por defecto dependiendo del tipo (ver las variables “x (línea 2)” y la variable “z” de la línea 3), mientras que las variables locales contienen un valor basura si no son inicializadas explícitamente con un valor (ver la variable “y” de la línea 6).
* La variable “z” tiene un tiempo de vida “<1-10>” porque esto indica que su tiempo de vida comienza antes de la línea 1, ya que es alocada previamente en compilación, y mayor que la línea 10 porque excede a la ejecución del programa.

**E. Mencione y compare entre ambos lenguajes los diferentes tipos de parámetros y características de su implementación.**

El lenguaje C solo permite pasar parámetros por valor. Si se desea que los cambios efectuados en una función sobre una variable afecten fuera del alcance de la función, es posible simular un paso por referencia mediante el uso de punteros. De esta manera, si a una función se le pasa como argumento la dirección de una variable, cualquier modificación que se realice en esa dirección afectará lógicamente al valor de la variable original.
Un aspecto a tener en cuenta es que C no permite el paso de un array por valor a una función, un array siempre es pasado por “referencia”, pues en la llamada, lo que se pasa es la dirección del primer elemento del array. Por valor solo es posible pasar el valor de elementos individuales del array.
En Java, al igual que en C, todos los parámetros se pasan por valor. Cuando se realiza la llamada a un método, los parámetros formales (parámetros indicados en la declaración) reservan un espacio en memoria independiente y reciben los valores de los parámetros reales (parámetros indicados en la llamada al método).
Cuando parámetro es de tipo primitivo, el paso por valor significa que, durante la ejecución del método, se reserva un nuevo espacio para el parámetro formal y no se puede modificar el parámetro real durante la ejecución del método.
Por otra parte, si el argumento es de tipo referencia (array, objeto, etc) el paso por valor significa que no puede modificarse la referencia peso si se puede realizar llamadas a los métodos del objeto y modificar el valor asignado a las variables accesibles del objeto durante la ejecución del método.

```c
void Alfa(int *val,float pos)
{
*val=5;
pos=7.7;
return;
}
void Beta(int val,float *pos)
{
val=10;
*pos=14.7;
}
int main(void)
{
int a=6;
float b=9.87;
printf(“Al principio valen a=%d b=%f\n”,a,b);
Alfa(&a,b);
printf(“Después de Alfa valen a=%d b=%f\n”,a,b);
Beta(a,&b);
printf(“Después de Beta valen a=%d b=%f\n”,a,b);
}
```

Este programa mostrara en pantalla:

```c
Al principio valen a=6 b=9.87
Después de Alfa valen a=5 b=9.87
Después de Beta valen a=5 b=14.7
```

```java
public class Parametros {
    public static void main (String [] args ) {
        int n;
int [] v = new int[2];
        n=10;
        v[0]=20;
        v[1]=30;
 
        System.out.println("Antes:   " + n + " " + v[0] +" "+ v[1]);
        cambiar(n, v);
        System.out.println("Después: " + n + " " + v[0] +" "+ v[1]);
    }
    public static void cambiar (int a, int [] b) {
        a = 50;
        b[0] = 60; 
        b[1] = 70;
        System.out.println("Dentro: " + a + " " + b[0] +" "+ b[1]);
    }
} 
```

La ejecución del código anterior origina la siguiente salida por pantalla:
```
Antes:   10 20 30
Dentro:  50 60 70
Despues: 10 60 70
```

**F. Analice y explique la fortaleza del sistema de tiposde cada uno de los lenguajes asignados.**

En cuanto a su sistema de tipos, sabemos que ambos son lenguajes de tipado estático, pero con la diferencia de que Java es fuertemente tipado y C es débilmente tipado.

¿Por qué tienen tipado estático?
Porque tanto en Java como en C, las entidades deben tener sus tipos definidos y el compilador chequea si todos coinciden antes de ejecutar el programa (en compilación), por lo que asignar un valor de un tipo incompatible a una entidad provocaría un error.

¿Por qué Java es fuertemente tipado?
Porque posee fuertes restricciones para evitar el acceso indebido a memoria, garantizando la ausencia de errores en tiempo de ejecución. Java almacena cada objeto en una región de memoria y le coloca una etiqueta de clase a dicho objeto. Esto le permite al compilador chequear si un objeto puede o no realizar cierta operación en nuestro programa, comprobando si los tipos son compatibles antes de ejecutar el programa. Que sea fuertemente tipado (type safety) nos garantiza que los programas no harán cosas peligrosas, como tratar a punteros como si fueran números enteros o exceder el final de un arreglo. Además, las restricciones de tipado hacen posible que un módulo encapsule su estado. Esto le permite indicar cuáles de sus métodos y variables no pueden ser accedidos por fuera del código perteneciente al mismo. De esta forma, se reducen los puntos de acceso y se puede controlar mejor el acceso indebido al estado de los módulos.
Java puede realizar operaciones entre datos de distintos tipos siempre y cuando sean compatibles. Para esto posee ciertas instrucciones que permiten al programador convertir los tipos (type-casting).

Widening (automático)

```java
{
    int x = 10;
    int y= 5;
    double z = x + y;
    System.out.println(z);  // “15.0” del tipo “double”
}
```

Narrowing (error)

```java
{     
     int x = 10;
     double y= 5.5;
     int z = x + y;
     System.out.println(z); // “error: incompatible types: possible lossy conversion from double to int”
}
```

Narrowing (manual)
```java
{       
     int x = 10;
     double y= 5.5;
     int z = x + (int) y;
     System.out.println(z); // “15” del tipo “int”
}
```

El compilador realiza “Widening” automáticamente, mientras que para hacer “Narrowing” requiere que el programador lo indique explícitamente, de lo contrario genera un error.

¿Por qué C es débilmente tipado? Si bien muchas veces se cree que los lenguajes de tipado estático tienen un tipado más fuerte que los que poseen tipado dinámico, el caso de C es diferente ya que existen ciertas situaciones que demuestran la debilidad de su sistema de tipos…
Una de estas vulnerabilidades es que permite realizar operaciones entre datos de distintos tipos sin las restricciones necesarias. Por ejemplo, podemos sumar un número entero (“int”) con un número con coma (“double”) y luego guardar el resultado en una variable del tipo “int”. Esto está mal, ya que podemos perder información del número con coma y sin embargo, el compilador no genera ningún error. 

```java
int suma = 10 + 10.5; 
printf("%d", suma);  // imprime el número 20, es incorrecto
```

Esto se puede entender como un “Narrowing automático” del lenguaje C, generando una pérdida de información inadvertida por el compilador.
Otro ejemplo puede ser que permite manejar punteros como si fueran números enteros, es decir, podemos sumar un puntero con un número entero. Aunque el compilador genere una advertencia, el código puede compilar sin problema, sin lanzar ninguna excepción, lo que puede generar errores en ejecución. Además, carece de controles suficientes para comprobar los límites de un arreglo y esto puede causar un grave error al intentar acceder a un arreglo fuera de sus límites. Esto nos demuestra que no existe relación entre el tiempo de ligadura y la fortaleza del sistema de tipos de un lenguaje. Es decir, no importa si el lenguaje es de tipado estático o dinámico, lo que realmente define la fortaleza de su sistema de tipos es el conjunto de restricciones que éste posee para evitar futuros errores en ejecución.

**G. Enuncie las características más importantes del manejo de excepciones que presentan los lenguajes asignados.**

Una excepción es un acontecimiento que ocurre durante la ejecución de un programa y que interrumpe el flujo normal de las instrucciones del programa. Algunos lenguajes no presentan mecanismos para el manejo de excepciones como Pascal, en estos casos se pueden simular este manejo de excepciones con otros recursos. Ejemplo de excepciones:

    Abrir un archivo que no existe
    Acceder a una clave de un diccionario que no existe
    Invocar un método que no existe
    Dividir por cero

C cuenta con una característica denominada especificación de excepciones, que sirve para enumerar, en una declaración, las excepciones que puede lanzar un método. Por ej:

```c
class MiClase{
private:
   int FX;
   int FY;
   void SetX (int _X) throw (EFueraRango); // Si hay problemas se crea un objeto de clase EFueraRango
   void SetY (int _Y) throw (EFueraRango);
   ...

// Funciones de escritura de las propiedades X e Y

void TObjGraf :: SetX (int _X) throw (EFueraRango)
{
   ...
   throw EFueraRango();  // Lanzar excepcion 
}

void TObjGraf :: SetY (int _Y) throw (EFueraRango)
{
   ...
   throw EFueraRango();  // Lanzar excepcion
}
```

¿Cómo capturar excepciones? El bloque con posibilidad de producir alguna excepción ("zona crítica") se encierra en un bloque _try catch_, la captura se efectúa en una instrucción catch y su procesamiento se realiza a continuación, en el bloque catch.

```c
try {
       <bloque de instrucciones críticas>
}
catch (<tipo excepción1> <variable1>) {
       <manejador 1>
}
catch (<tipo excepción2> <variable2>) {
       ...
}
```

Podemos especificar tantos bloques catch para un bloque try como deseemos, en el momento que ocurra una excepción se ejecutará el bloque catch cuya clase concuerde con la de la excepción. Si se especifica catch (...) se capturará cualquier excepción. La excepción no tiene porqué lanzarse explícitamente en el bloque try sino que puede ser consecuencia de la ejecución de una función que se ha llamado dentro de ese bloque.

¿Qué sucede con las xxcepciones no tratadas? Si una excepción que fue lanzada no encuentra un manejador se llamará a la función terminate(), la cual por defecto realiza un abort(). Pero se puede definir nuestra propia función terminate() con la orden set_terminate(). Algo muy parecido ocurre si un método lanza una excepción de un tipo que no tiene listado en su especificación de excepciones, entonces se llama a la función unexpected() la cual por defecto llama a terminate(). Pero de igual manera que con terminate() podemos definir nuestra propia función unexpected() con set_unexpected().

En Java:
La forma general de los bloques de manejo de excepciones try/catch es la siguiente:

```java
try{
  //bloque de código para monitorear errores
 }
catch (TipoExcepcion1 exOb){
  //Manejador para TipoExepción1
 }
catch (TipoExcepcion2 exOb){
 //Manejador para TipoExepción2
 }
```

_TipoExcepcion_ es el tipo de excepción que ocurrió. Cuando se lanza una excepción, es atrapada por su instrucción catch correspondiente, que luego procesa la excepción. Ahora bien, puede haber más de una declaración catch asociada con un try. El tipo de la excepción determina qué declaración de captura se ejecuta. Es decir, si el tipo de excepción especificado por una instrucción catch coincide con el de la excepción, entonces se ejecuta esa instrucción de catch (y todos los demás se anulan). Cuando se detecta una excepción, exOb recibirá su valor.
Un bloque try se puede anidar dentro de otro. Una excepción generada dentro del bloque try interno que no está atrapada por un catch asociado con este try, se propaga al bloque try externo. Por ejemplo, la excepción ArrayIndexOutOfBoundsException no es capturada por el catch interno, sino por el catch externo:

```java
// Uso de un bloque try anidado
public class TryAnidado{
    public static void main(String[] args) {
        int nums[]={4,8,16,32,64,128,256,512};
        int denom[]={2,0,4,4,0,8};

        try { //try externo
            for (int i = 0; i < nums.length; i++) {
                try { //try anidado
                    System.out.println(nums + " / " + denom + " es " + nums / denom);
                } catch (ArithmeticException exc) {
                    //Capturando la excepción
                    System.out.println("No se puede dividir por cero!");
                }
            }
        }
        catch (ArrayIndexOutOfBoundsException exc) {
                    //Capturando la excepción
                    System.out.println("Alguna excepción ocurrió.");
                    System.out.println("ERROR: Programa terminado.");
                }
            }
        }
```

```
Salida:

4 / 2 es 2
No se puede dividir por cero!
16 / 4 es 4
32 / 4 es 8
No se puede dividir por cero!
128 / 8 es 16
Alguna excepción ocurrió.
ERROR: Programa terminado.
```

En este ejemplo, una excepción que puede ser manejada por el try interno, en este caso, un error de división por cero, permite que el programa continúe. Sin embargo, un error de límite de un arreglo es capturado por la try externo, lo que hace que el programa finalice. Por lo general los bloques try anidados se usan para permitir que las diferentes categorías de errores se manejen de diferentes maneras. Algunos tipos de errores son severos y no se pueden solucionar. Algunos son menores y pueden manejarse de inmediato.

* Uso de finally

Al ejecutar el código catch de una excepción este finaliza y abandona la función actual, pero muchas veces esto puede provocar por ej: dejar conexiones abiertas a la base de datos, es decir, tener la sesión en ejecución; dejar archivos abiertos, etc. Para estos casos, es bueno contar con alguna instrucción a nivel del try catch que nos permita aún habiendo levantado una excepción, ejecutar un bloque adicional. Para ello hacemos uso de _finally_, que se ejecutara si o si. Para especificar un bloque de código a ejecutar cuando se sale de un bloque try/catch, definimos lo siguiente:

```java
try{
   //bloque de código para monitorear errores
}
catch(TipoExcepcion1 exOb){
   //manejador para TipoExcepcion1
}
catch(TipoExcepcion2 exOb){
   //manejador para TipoExcepcion2
}
   //...
finally{
   //código final
}
```

El bloque finally se ejecutará siempre que la ejecución abandone un bloque try/catch, sin importar las condiciones que lo causen. Es decir, si el bloque try finaliza normalmente, o debido a una excepción, el último código ejecutado es el definido por finally. Además se ejecuta si algún código dentro del bloque try o cualquiera de sus declaraciones catch retorna del método.

**H. Conclusión sobre los lenguajes: Realice una entrevista a un usuario/s experimentado de los lenguajes asignados con el fin de obtener una opinión acerca del lenguaje respecto de los temas tratados en el trabajo. Esta conclusión no debe superar una carilla.**

* Encuesta - JAVA (Entrevistado: San Roman Alejandro - Desarrollador Sr Java - Santander Tecnología)

_1 - ¿Considera que la sintaxis del lenguaje permite mantener un buen grado de legibilidad de código?_
Si, el lenguaje te permite crear un grado de legibilidad bastante alto, potenciado a partir de las versión 9 con la inclusión de las lambdas y sobre todo dado que su sintáxis no permite generar construcciones para los nombres de variables (por mencionar un ejemplo) que sean confusas y difíciles de leer.

_2 - ¿Qué ventajas/desventajas puede nombrar sobre la utilización de variables globales dentro de su código fuente?_
Una variable global que sea vista por todo el programa rompería el paradigma de programación orientada a objetos. No tiene sentido en este lenguaje hacer algo así, de todos modos, la desventaja, en general, de usar variables globales es el riesgo de que alguién le cambie el valor y tenga efectos inesperados e indeseados en otras partes del programa.

_3 - ¿Los tipos de datos ofrecidos pueden ser extendidos fácilmente y así crear nuevos?_
Los tipos de datos del lenguaje, Integer, Long, etc son final, lo que quiere decir, no se pueden extender, pero uno puede hacer clases usando composición y lograr la funcionalidad deseada.

_4 - ¿Qué dificultades o desventajas frente a otros lenguajes encuentra al momento de realizar pasaje de parámetros?_
No encuentro deseventajas en el modo que Java pasa parámetros, los objetos se pasan por referencia y las primitivas por valor.
Además y en la actualidad Java se está "mudando" a un lengjuaje mas funcional y así permitir tener objetos inmutables.

_5 - ¿Considera como concepto de seguridad el hecho de que una variable conozca su tipo de dato antes de la ejecución del programa?_
No necesariamente. En Java uno de los errores mas comunes en tiempo de ejecución es el de nullPointerException, y esto puede mitigarse ya que se concoce de ante mano el tipo de una variable.

* Encuesta - C (Entrevistado: Lopez Fernando - Docente Cátedra C - UNLP)

_1 - ¿Considera que la sintaxis del lenguaje permite mantener un buen grado de legibilidad de código?_
Si bien es posible escribir código difícil de leer en cualquier lenguaje de programación, considero que C es un lenguaje que permite escribir código muy legible (siempre que no se entre en declaraciones complejas como punteros a funciones y punteros a punteros). Pero en general, puede decirse que su grado de legibilidad no resulta complejo, aún para programador principiantes.

_2 - ¿Qué ventajas/desventajas puede nombrar sobre la utilización de variables globales dentro de su código fuente?_
En general recomendaría no usar nunca variables globales en un programa serio.
- El uso de variables globales incrementa la posibilidad de tener bugs difíciles de detectar. Por ejemplo si nos olvidamos de declarar una variable local y justo hay una local que se llama igual, el programa va a compilar pero va a acceder a la variable equivocada.
- En un proyecto grande es difícil determinar en qué partes del programa se accede o modifica.
- Hacen que el programa sea menos modularizable y más difícil de testear con tests de unidad.

_3 - ¿Los tipos de datos ofrecidos pueden ser extendidos fácilmente y así crear nuevos?_
El lenguaje permite crear nuevos tipos de datos, pero muchas veces es complejo definir estructuras de datos dinámicas (listas, árboles, diccionarios...) ya que el manejo de memoria dinámica no es automático.

_4 - ¿Qué dificultades o desventajas frente a otros lenguajes encuentra al momento de realizar pasaje de parámetros?_
C no cuenta con pasaje de parámetros por referencia (siempre es por copia), por lo que para modificar un valor dentro de una función hay que enviar un puntero a ese valor. Si uno no está acostumbrado esto a veces es difícil de entender.

_5 - ¿Considera como concepto de seguridad el hecho de que una variable conozca su tipo de dato antes de la ejecución del programa?_
Creo que ahí la seguridad está dada por el hecho que eso permite al compilador hacer una serie de chequeos estáticos sobre el código y detectar algunos de los posibles bugs que pueda haber.

**I. Conclusión sobre el trabajo: Realice una conclusión mencionando los aportes que le generó la realización del trabajo en comparación con sus conocimientos previos de los lenguajes asignados.**

Al realizar ambos trabajos provistos por la cátedra, llegamos a la conclusión de que ambos nos han enseñado a entender los conceptos básicos de cómo analizar el funcionamiento y características de un lenguaje de programación. Sin embargo creemos que el aprendizaje profundo es obtenido con el tiempo, en base a experiencia y sobre todo de la cantidad de código escrito. A medida que nos vamos enfrentando a diferentes problemas, vamos conociendo mejor el lenguaje y podemos tomar cada característica para aplicarla de la mejor forma. 
Por otra parte cada aspecto que brinde es importante a la hora de seleccionar un lenguaje para llevar a cabo un proyecto de principio a fin, por esta razón el aprendizaje en cuanto, por ejemplo, a tipos de datos, restricciones en las operaciones por cada tipo, modos de ejecución (compilación o interpretación), curva de aprendizaje, portabilidad, documentación oficial y foros; estos aspectos y muchos más nos presentan mayor base de conocimiento para realizar una elección más óptima y ajustada a la necesidad inicial: poder desarrollar software y dar solución a un problema mediante esta herramienta.
Podemos concluir entonces que la elección de un buen lenguaje basados en el conocimiento del mismo ya sea por investigación o experiencia previa nos garantiza, en cierta forma, gran parte del éxito del producto final y en consecuencia un cliente satisfecho.
