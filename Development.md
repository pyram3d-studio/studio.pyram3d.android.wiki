# Objetivos

Pyram3d Studio pretende influir en el aprendizaje de geometría básica, brindando una aplicación intuitiva en dónde se puedan realizar cálculos para la obtención de medidas correspondientes a elementos de figuras geométricas, específicamente pirámides y triángulos.

## Abstracto

### Desarrollo Multiplataforma

Pyram3d Studio, inicialmente se planteaba desarrollarse bajo un concepto "multiplataforma", o web, ya que es considerada la forma más eficiente de proveer tecnología al mayor número de personas y sectores.

### Desarollo Nativo

Más recientemente, se determinó que el desarrollo se emplearía bajo un concepto nativo, en donde se proveería una aplicación [Android](https://android.com) a los usuarios del mismo, pero reduciría notablemente la disponibilidad de nuestro aplicativo a usuarios.

### Conclusión

Se llegó a este cambio, ya que aunque consideramos el desarrollo web, o multiplataforma la manera más económica y sencilla de implementar nuestro proyecto, podría ser también la más inefectiva para nuestro nicho de usuarios. Enfocandonos específicamente en estudiantes, consideramos poco prudente asumir que estos contarán con acceso a internet en dado momento que requieran hacer uso de nuestra aplicación, por lo que, poder contar con una app previamente instalada, y aprovechar sus funcionalidades en geometría, daría más provecho.

## Diseño

Consideramos importante captar la necesidad de un diseño amigable para el usuario, ya que queremos lograr que este pueda ocupar nuestra aplicación sin inconvenientes, encofandose únicamente en realizar sus ejercicios geométricos/matemáticos utilizando una interfaz que resulte familiar e intuitiva.

Por esto hemos hecho uso de los componentes y principios de [Material Design](https://material.io/design/introduction#principles).

## Experiencia de Desarrollo

Para desarrollar la aplicación móvil, se dispuso a utilizarse [Android Studio](https://developer.android.com/studio) como el entorno de desarrollo integrado (IDE) oficial para Android, este dispone de muchas herramientas útiles para el desarrollo.

Muchas veces se confunde el sistema operativo Android con otro lenguaje de programación, pero Android no se programa en Android, originalmente se programaba en C++, pero más recientemente Java es el nuevo lenguaje preferido para desarrollar en Android, sin embargo, durante los últimos años Kotlin es el nuevo favorito por su simplicidad y mejor interopabilidad en el código, que incluso Google ha optado por utilizarlo en la mayoría de sus aplicaciones.

Por lo cual, optamos a utilizar [Kotlin](https://kotlinlang.org) como lenguaje de programación para el desarrollo de nuestra app, ya que nos provee altas capacidades en la implementación de conceptos OOP, lo que haría más fácil ciertos procesos en cuanto a validación y obtención de datos por usuario, así como el control de estos a través de nuestra aplicación.

## Reflejo de la Captura de Requisitos

> Los requisitos, son una condición o capacidad que emplea un proyecto para resolver un problema o cumplir con un objetivo determinado.

Para cumplir con nuestro objetivo, utilizamos fórmulas matemáticas para calcular ciertos elementos de una figura geométrica, específicamente la pirámide cuadrángular regular.

### Definición de Modelos

Android trabaja con una metodología de desarrollo conocida como Modelo-Vista-Vista-Modelo (MVVM) en dónde generalmente, la información que se presenta en una vista, o una interfáz, corresponde a un dato almacenado en nuestro código, y conforme este cambie en el código, cambia en la interfáz y vice versa. Este "dato" es muy comúnmente representado por una clase.

Hemos denominado dos clases dentro de nuestro proyecto las cuales le darán vida a la matemática, siendo estas [`Pyramid`](https://github.com/pyram3d-studio/studio.pyram3d.android/blob/master/app/src/main/java/studio/pyram3d/data/Pyramid.kt), designada a almacener la información de los elementos correspondientes a una pirámide, y sus cálculos; y [`Triangle`](https://github.com/pyram3d-studio/studio.pyram3d.android/blob/master/app/src/main/java/studio/pyram3d/data/Triangle.kt), pero este encargado de los cálculos y valores de un triángulo.

### Pirámide como Modelo

Decíamos que un modelo es un clase, una clase es la definición de un dato en la programación, y por lo que hemos definido a la pirámide como un modelo, encontramos:

```kotlin
// Definición de una pirámide como una clase.
class Pyramid(...) {
    // ...
}
```

Ahora bien, esto únicamente declara un nuevo tipo de valor dentro de nuestra aplicación, pero también debemos de definir de qué se compone nuestra pirámide:

> Removímos código por claridad. 
```kotlin

/**
* En Kotlin declaramos una variable con las declarativas "val" y "var".
* La diferencia es que la primera, no permite la modificación del valor asignado a la variable, una vez se le asigne,
* además requiere que siempre se le asigne un valor inicial,.
* La segunda, no requiere nada de esto, y toma como valor inical "null", o nulo.
* 
* Otra característica especial de Kotlin, es que nos permite definir una variable parámetro como una propiedad de una clase.
* Por lo que no sólo podremos definir que aceptamos, por ejemplo, un dato que corresponda a la altura
* sino poder disponer de este dato como algo propio de nuestra pirámide.
*
* Por lo tanto, declaramos que para poder crear una pirámide, solicitamos:
*     height: corresponde a la altura de la pirámide.
*     side: corresponde a la medida de un lado de la base de la pirámide.
*     OPCIONALMENTE, se puede proveer baseType, que corresponde a la cantidad de lados que tiene la pirámide.
*        opcionalmente se determina que la pirámide es triangular, por lo que posee tres lados.
*     OPCIONALMENTE, se puede especificar si la pirámide es regular, por defecto asumiremos que no lo es.
* 
*/
class Pyramid(val height: Double, val side: Double, baseType: Int = 3, regular: Boolean = false) {
    // Representa un conjunto de triangulos, que refieren a los laterales de la piramide.
    val laterals: HashSet<Triangle> = hashSetOf()

    // Representa la altura de la base de la piramide.
    private val baseHeight: Double

    // Representa el valor del area de la base de la piramide.
    val area: Double

    // Representa el apotema de un lateral de la piramide.
    val apothem: Double

    // Representa el valor del area de los laterales de la piramide.
    private val lateralArea: Double

    // Representa el area total de la piramide.
    val totalArea: Double

    // Representa el volumen de la piramide.
    val volume: Double
}
```
Una clase es como una función, se debe "ejecutar" para poder producir un resultado, sin embargo el término correcto es "instanciar". En nuestra aplicación, para poder instanciar una pirámide, se requiere explícitamente de dos valores, la altura de la pirámide, y el lado de la base, sin embargo podemos especificar cuántos lados tiene la base de la pirámide, y si esta es regular o irregular.

Nótese, como en las propiedades de la pirámide, hemos declarado la mayoría con el tipo de valor `Double`, esto es debido a que es un tipo de datos de 64 bits, lo que permite efectuar operaciones matemáticas de manera más rápida, aunque reconocemos que este tipo de dato brinda un mayor márgen de error con respecto a cifras decimales, lo utilizaremos para almacenar valores reales positivos.

A excepción del campo laterals, que corresponde a un conjunto de [`Triangles`](#triángulo-como-modelo)


### Triángulo como Modelo

Aunque el nombre del modelo es ambiguo, internamente reconocemos un triángulo no como las caras laterales de la pirámide, sino como los triángulos internos que se forman a partir de la altura y la base de la pirámide, en el cuál calculamos únicamente el apotema referente al triángulo lateral de la pirámide.

```kotlin
/**
* Definimos un triángulo como una clase
* Para poder instanciarla, necesitaremos proporcionar:
*     height: Corresponde a la altura de la pirámide.
*     side: Corresponde a la medida de la base del triángulo, en sí, la mitad del lado de la base de la pirámide.
*/
class Triangle(height: Double, side: Double) {
    // Definimos que posee un apotema, este representa la raiz cuadrada de la suma (altura al cuadrado) mas (lado al cuadrado)
    val apothem: Double = sqrt((height * height) + (side * side))
}
```

## Aplicación de Fórmulas

Bien, ya habiendo definido las propiedades que calcularemos y usaremos para aplicar las fórmulas, nos encofamos en plantearlas a nivel de código.

Recordemos los siguientes factores:

* Nuestra App está visionada a poder proveer los cálculos de los elementos de una pirámide, para los diferentes tipos de base de estas. Sin embargo, al momento de escribir esta documentación, únicamente es posible calcular los valores de pirámides triangulares y cuadrangulares, por lo que nos enfocaremos en documentar específicamente esos cálculos.
* El usuario **siempre** deberá proveer la medida de la altura y la medida del lado de la base de la pirámide, así mismo especificiar si esta es regular, y qué tipo de base posee.

> NOTA: Es importante tener en cuenta que el valor proporcionado por el usuario con respecto al tipo de base, o cantidad de lados de la base, **siempre** será, ya sea 3, 4, 5 o 6. Ya que estos valores son predefinidos por la app, y no es editable por el usuario.


#### Altura de la Base.
```kotlin
// Se removió código por claridad.
class Pyramid(...) {
    // ...
    // La fórmula de la altura de la base depende de la cantidad de lados de la misma,
    // por lo tanto, condicionamos el valor a asignar con respecto a la cantidad de lados:
    private val baseHeight: Double = when (baseType) { // Cuando la cantidad de lados...
        // Sea 3, o triangular
        3 -> sqrt((side * side) - ((side / 2) * (side / 2))) // Raiz cuadrada de (lado al cuadrado) menos (medio lado al cuadrado)
        // Sea 4, o cuadrangular
        4 -> side // La altura de la base a usar es igual a la medida del lado de la base previamente dada por el usuario.
        // No se implemento una formula para otro tipo de base, por defecto devolvemos 0
        else -> 0.0
    }
    // ...
}
```

#### Area de la base

```kotlin
// Se removió código por claridad.
class Pyramid(...) {
    // ...
    // De igual forma, la formula a aplicar para calcular el area, varia conforme a la cantidad de lados, entonces:
    val area: Double = when (baseType) { // Cuando la cantidad de lados...
        // Sea 3...
        3 -> (side * baseHeight) / 2 // el lado por la altura, entre 2
        // Sea 4...
        4 -> side * side // lado al cuadrado.
        // No se implemento una formula para otro tipo de base, por defecto devolvemos 0
        else -> 0.0
    }
    // ...
}
```

#### Volumen de la piramide

```kotlin
// Se removió código por claridad.
class Pyramid(...) {
    // ...
    // En este caso, la formula del volumen depende tanto de si la piramide es regular, o no, y la cantidad de lados de la base.
    val volume: Double = if (regular) // Si la piramide es regular...
        // Y cuando la cantidad de lados...
        when (baseType) {
            // Sea 3
            3 -> (area * height) / (sqrt(3.0) / 12) // area de la base por altura, entre, raiz de 3 entre 2
            // Sea 4
            4 -> (area * height) / 3 // area de la base por altura, entre 3
            // No se implemento una formula para otro tipo de base, por defecto devolvemos 0
            else -> 0.0
        }
    // Cuando no sea regular,
    else (area * height) / 3 // area de la base por altura, entre 3
    // ...
}
```

#### Otros calculos

```kotlin
// Se removió código por claridad.
class Pyramid(...) {
    // ...
    init {
        // Inflamos un arreglo con nulos del tamaño de la cantidad de lados del triángulo,
        // Esto lo hacemos con la intención de rellenar dinámicamente los triángulos laterales correspondientes a la pirámide
        // El triángulo necesita la altura de la pirámide, y la altura de la base entre 2, para poder darnos el apotema del mismo.
        arrayOfNulls<Triangle>(baseType).iterator().forEach { _ -> this.laterals.add(Triangle(height,baseHeight / 2)) }

        // Una vez generado los triángulos laterales, podemos solicitar el valor de la apotema del primero,
        // esto porque todos los triángulos, en nuestro modelo, son congruentes.
        apothem = if (this.laterals.any()) this.laterals.first().apothem else 0.0

        // Calculamos el area de los triángulos laterales,
        // la fórmula varía por tipo de base, entonces
        lateralArea = when (baseType) { // Cuando la cantidad de lados de la base...
            // Sea 3
            3 -> ((side * 3) * apothem) / 2 // lado de la base por 3, multiplicado por el apotema, entre dos
            // Sea 4
            4 -> ((side * apothem) / 2) * baseType // Lado de la base por el apotema, entre dos, multiplicado por la cantidad de lados (4)
            // No se implemento una formula para otro tipo de base, por defecto devolvemos 0
            else -> 0.0
        }

        // El area total, es igual a la suma del area de la base, y el area lateral
        totalArea = area + lateralArea
    }
}
```
