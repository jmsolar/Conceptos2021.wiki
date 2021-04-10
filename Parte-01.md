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
* https://docs.microsoft.com/es-es/cpp/c-language/c-language-reference?view=msvc-160
* https://docs.oracle.com/javase/8/docs/api/

<div style="page-break-after: always;"></div>

**A. Enuncie y compare distintas caracteristicas (o criterios de evaluación) de cada uno de los lenguajes asignados funcamentando cada uno con ejemplos de código.**

**B. Defina y compare diferentes aspectos de la sintáxis que Ud. considere. Ejemplifique.**

**C. Enuncie y compare distintos aspectos semánticos (tanto de la semántica estática y dinámica) de cada uno de los lenguajes asignados.**

**D. Defina una porción de código donde pueda apreciarse las características más relevantes de las variables en cuanto a sus atributos. Elija alguno de los lenguajes asignados que presente mayores posibilidades para mostrar estas características y desarrolle el ejercicio de la misma forma que se realiza en la práctica. Luego, si es necesario realice las explicaciones que permitan una mayor comprensión del ejercicio.**

Analizaremos sobre el lenguaje C los siguientes conceptos sobre variables con ejemplos prácticos para mayor entendimiento:

* Nombre

Los nombres de identificadores deben diferir en ortografía y mayúsculas y minúsculas de cualquier palabra clave. No se puede utilizar palabras clave propias del lenguaje como identificadores; se reservan para uso especial. Para crear un identificador, se especifica en la declaración de una variable, un tipo o una función. 
En este ejemplo, resultado es un identificador para una variable de tipo entero y main y printf son nombres de identificador para funciones.

```c
#include <stdio.h>

int main()
{
    int resultado;
    if ( resultado != 0 )
        printf_s( "Ejemplo atributo Nombre N01\n" );
}
```

La sintáxis permitida para el nombre de una variable esta compuesta por:
_Identificador_

** No dígitos: _ a b c d e f g h i j k l mn o p q r s t u v w x y z A B C D E F G H I J K L MN O P Q R S T U V W X Y Z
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

























































* Alcance
* Tipo
* L-value
* R-value