---
title: "Tema 06: Desarrollo de clases y paquetes"
css: ["../estilos/estilo.css"]
---

# Desarrollo de clases y paquetes

<nav class="menu-flotante">
<input type="checkbox" id="menu-toggle" class="menu-checkbox">
<label for="menu-toggle" class="menu-boton">☰</label>
<div class="menu-contenido">
<h3>Contenido</h3>
<ul>
<li><a href="#introducción">Introducción</a></li>
<li><a href="#encapsulación-y-control-de-acceso">Encapsulación y control de acceso</a>
<ul>
<li><a href="#ocultación-de-información">Ocultación de información</a></li>
<li><a href="#modificadores-de-acceso">Modificadores de acceso</a></li>
<li><a href="#niveles-de-visibilidad-e-interfaz-pública">Niveles de visibilidad e interfaz pública</a></li>
</ul>
</li>
<li><a href="#organización-en-paquetes">Organización en paquetes</a>
<ul>
<li><a href="#la-sentencia-package-y-la-estructura-de-directorios">La sentencia package y la estructura de directorios</a></li>
<li><a href="#convención-de-nombres">Convención de nombres</a></li>
<li><a href="#la-sentencia-import">La sentencia import</a></li>
<li><a href="#resolución-de-conflictos-de-nombres">Resolución de conflictos de nombres</a></li>
<li><a href="#compilación-y-ejecución-de-clases-pertenecientes-a-paquetes">Compilación y ejecución</a></li>
<li><a href="#creación-y-distribución-de-una-biblioteca-de-clases">Creación y distribución de una biblioteca</a></li>
</ul>
</li>
<li><a href="#documentación-de-código">Documentación de código</a>
<ul>
<li><a href="#comentarios-javadoc">Comentarios Javadoc</a></li>
<li><a href="#generación-de-documentación-mediante-javadoc">Generación de documentación mediante Javadoc</a></li>
</ul>
</li>
<li><a href="#relaciones-entre-clases">Relaciones entre clases</a>
<ul>
<li><a href="#colaboración-y-relaciones-estructurales-entre-objetos">Colaboración y relaciones estructurales entre objetos</a></li>
<li><a href="#asociación-agregación-y-composición">Asociación, agregación y composición</a></li>
<li><a href="#delegación-de-responsabilidades-y-bajo-acoplamiento">Delegación de responsabilidades y bajo acoplamiento</a></li>
</ul>
</li>
</ul>
<a href="#pie">Navegación</a>
</div>
</nav>

<section class="objetivos">
<h2>Objetivos</h2>

* Profundizar en la finalidad de la encapsulación y la ocultación de información.
* Distinguir entre interfaz pública e implementación interna.
* Aplicar adecuadamente los niveles de acceso a miembros.
* Organizar clases relacionadas mediante paquetes.
* Utilizar las sentencias package e import.
* Comprender la estructura de paquetes.
* Comprender el uso del class path.
* Crear y utilizar bibliotecas de clases distribuidas.
* Documentar clases, atributos, constructores y métodos.
* Utilizar etiquetas para describir la interfaz de métodos y constructores.
* Generar documentación técnica.
* Identificar las relaciones entre objetos.
* Diferenciar asociación, agregación y composición.
* Aplicar la delegación de responsabilidades.

</section>

<section class="toc">
<h2>Contenido</h2>

* [Introducción](#introducción)
* [Encapsulación y control de acceso](#encapsulación-y-control-de-acceso)
    * [Ocultación de información](#ocultación-de-información)
    * [Modificadores de acceso](#modificadores-de-acceso)
    * [Niveles de visibilidad e interfaz pública](#niveles-de-visibilidad-e-interfaz-pública)
* [Organización en paquetes](#organización-en-paquetes)
    * [La sentencia package y la estructura de directorios](#la-sentencia-package-y-la-estructura-de-directorios)
    * [Convención de nombres](#convención-de-nombres)
    * [La sentencia import](#la-sentencia-import)
    * [Jerarquía de paquetes y resolución de conflictos de nombres](#jerarquía-de-paquetes-y-resolución-de-conflictos-de-nombres)
    * [Compilación y ejecución de clases pertenecientes a paquetes](#compilación-y-ejecución-de-clases-pertenecientes-a-paquetes)
    * [Creación y distribución de una biblioteca de clases](#creación-y-distribución-de-una-biblioteca-de-clases)
* [Documentación de código](#documentación-de-código)
    * [Comentarios Javadoc](#comentarios-javadoc)
    * [Generación de documentación mediante Javadoc](#generación-de-documentación-mediante-javadoc)
* [Relaciones entre clases](#relaciones-entre-clases)
    * [Colaboración y relaciones estructurales entre objetos](#colaboración-y-relaciones-estructurales-entre-objetos)
    * [Asociación, agregación y composición](#asociación-agregación-y-composición)
    * [Delegación de responsabilidades y bajo acoplamiento](#delegación-de-responsabilidades-y-bajo-acoplamiento)

</section>

## Introducción

En el tema cuatro hemos estudiado los fundamentos de la programación orientada a objetos y hemos aprendido a definir nuestras propias clases, crear instancias y establecer los atributos y métodos que describen el estado y el comportamiento de los objetos. También hemos utilizado constructores para inicializar las instancias y hemos distinguido entre los miembros que pertenecen a cada objeto y aquellos que pertenecen a la clase.

Sin embargo, a medida que una aplicación crece, aparecen nuevas necesidades. Una clase puede utilizarse desde muchas partes del programa y colaborar con otras para resolver un problema común. Por tanto, no basta con saber cómo declarar atributos y métodos: debemos decidir qué elementos pueden utilizarse desde el exterior, cuáles deben permanecer ocultos y cómo organizar las clases para que el proyecto sea comprensible y fácil de mantener.

En este tema profundizaremos en la **encapsulación y el control de acceso**, que permiten definir una interfaz pública y ocultar los detalles internos de una clase. A continuación, estudiaremos los **paquetes**, un mecanismo que permite agrupar clases relacionadas y organizar el código fuente en una estructura coherente. También aprenderemos a documentar las clases y sus operaciones mediante comentarios **Javadoc**, generando documentación técnica que puede consultarse sin necesidad de examinar directamente la implementación.

Por último, analizaremos las relaciones que pueden establecerse entre objetos de distintas clases. Veremos cómo colaboran entre sí, qué diferencias existen entre asociación, agregación y composición y cómo podemos distribuir las responsabilidades para reducir las dependencias innecesarias entre las distintas partes de una aplicación.

El propósito de estos mecanismos es construir programas organizados en clases que puedan comprenderse, utilizarse y mantenerse de forma independiente, siempre que respetemos las interfaces que cada una ofrece.

## Encapsulación y control de acceso

Cuando definimos una clase, determinamos qué información almacenan sus instancias y qué operaciones pueden realizarse sobre ellas. No obstante, debemos decidir también **desde dónde se podrá acceder a cada uno de esos elementos**. No todos los atributos y métodos tienen por qué estar disponibles para cualquier otra clase del programa. Sin un control de acceso adecuado, cualquier componente externo modificar directamente los atributos de un objeto, eludiendo los filtros de validación defensiva y dejando la instancia en un estado inconsistente o corrupto.

La **encapsulación** constituye uno de los pilares metodológicos de la programación orientada a objetos. Consiste en reunir en una misma unidad los datos y las operaciones relacionadas con ellos y controlar la forma en que el resto del programa puede utilizarlos. Para conseguirlo, Java proporciona mecanismos de control de acceso que permiten establecer distintos niveles de visibilidad sobre las clases y sus miembros.

### Ocultación de información

El principio de **ocultación de información** (*Information Hiding*), formulado por David Parnas, establece que los detalles de implementación interna de un módulo de software deben permanecer inaccesibles para otros componentes. El resto de la aplicación sólo debe interactuar con el módulo a través de una **interfaz pública estable**.

Imaginemos una clase que representa una cuenta bancaria. Su estado interno está formado, entre otros datos, por el titular y el saldo. Si permitimos que cualquier parte de la aplicación pueda modificar directamente esos atributos, resulta difícil garantizar que las operaciones se realizan correctamente. Un fragmento de código podría asignar un saldo negativo, modificar el titular sin comprobar el dato o alterar la información de la cuenta sin seguir las reglas establecidas.

Una primera solución consiste en **ocultar los atributos** y ofrecer operaciones públicas que permitan consultar o modificar su contenido de forma controlada. De esta manera, la clase mantiene la responsabilidad sobre su propio estado y puede comprobar que las operaciones solicitadas son válidas.

<pre class="codigo-java">
public class CuentaBancaria {
    private String titular;
    private double saldo;

    public CuentaBancaria ( String titular, double saldoInicial ) {
        if ( titular == null || titular.isEmpty() ) {
            throw new IllegalArgumentException("Titular no válido");
        }
        if ( saldoInicial < 0 ) {
            throw new IllegalArgumentException("Saldo inicial negativo");
        }

        this.titular = titular;
        this.saldo = saldoInicial;
    }

    public String getTitular ( ) {
        return titular;
    }

    public double getSaldo ( ) {
        return saldo;
    }

    public void ingresar ( double cantidad ) {
        if ( cantidad <= 0 ) {
            throw new IllegalArgumentException("La cantidad debe ser positiva");
        }
        saldo += cantidad;
    }
}
</pre>

En este ejemplo, los atributos <span class="campo">titular</span> y <span class="campo">saldo</span> se han declarado con el modificador <span class="palabra">private</span>. Por tanto, una clase externa no puede acceder directamente a ellos mediante una expresión como <span class="variable">cuenta</span><span class="operador">.</span><span class="campo">saldo</span>. Para consultar esos datos debe utilizar los métodos públicos <span class="metodo">getTitular</span> y <span class="metodo">getSaldo</span>. Para incrementar el saldo, debe invocar <span class="metodo">ingresar</span>, que comprueba previamente que la cantidad sea válida.

La ocultación de información no consiste únicamente en impedir que otras clases lean o modifiquen un atributo. Su finalidad es **evitar que el resto del programa dependa de la representación interna de un objeto**. Si en un momento posterior decidimos almacenar el saldo de otra manera o incorporar comprobaciones adicionales, podremos modificar la implementación sin que las clases que utilizan la interfaz pública tengan que conocer esos cambios.

Debemos distinguir, por tanto, dos aspectos:

- **Interfaz:** conjunto de elementos públicos que una clase ofrece para que otras partes del programa puedan utilizar sus objetos.
- **Implementación:** detalles internos de la clase, como sus atributos privados y las instrucciones que ejecutan sus métodos.

La interfaz expresa qué operaciones se pueden solicitar y qué información se puede obtener. La implementación determina cómo se realizan internamente esas operaciones.

<aside class="definicion">

**Encapsulación:** Principio de la programación orientada a objetos que reúne en una misma unidad los datos y las operaciones relacionadas con ellos y controla el acceso a su contenido.

**Ocultación de información (*Information Hiding*):** Técnica que dicta que los detalles de implementación de un componente deben permanecer ocultos tras una interfaz pública, impidiendo que otras clases dependan directamente de los detalles internos.

**Interfaz pública:** Conjunto de miembros accesibles desde el exterior que permiten utilizar las funcionalidades proporcionadas por un componente.

</aside>

#### Los métodos observadores y transformadores como interfaz

En el tema anterior distinguimos entre métodos observadores y métodos transformadores. Los primeros permiten consultar el estado de un objeto, mientras que los segundos realizan operaciones que pueden modificarlo. Ambos forman parte de la interfaz que una clase ofrece a los demás elementos del programa.

Un método observador puede proporcionar información sin modificar el estado:

<pre class="codigo-java">
public double getSaldo ( ) {
    return saldo;
}
</pre>

Por su parte, un método transformador permite modificar el estado siguiendo las reglas definidas por la clase:

<pre class="codigo-java">
public void ingresar ( double cantidad ) {
    if ( cantidad <= 0 ) {
        throw new IllegalArgumentException("La cantidad debe ser positiva");
    }
    saldo += cantidad;
}
</pre>

No debemos interpretar que todo campo privado necesita obligatoriamente un *getter* y un *setter*. Una clase debe ofrecer las operaciones que tengan sentido para el objeto que representa. Por ejemplo, puede ser adecuado consultar el saldo de una cuenta, pero no necesariamente permitir que cualquier parte del programa establezca directamente un nuevo saldo. Es preferible proporcionar operaciones con significado dentro del problema, como <span class="metodo">ingresar</span> o <span class="metodo">retirar</span>, que permitan mantener las reglas de funcionamiento.

Tampoco debemos confundir la encapsulación con la simple utilización de métodos de acceso. Una clase que declara todos sus atributos privados, pero después ofrece métodos que permiten asignar cualquier valor sin realizar ninguna comprobación, apenas protege su estado. La finalidad no es añadir métodos de forma mecánica, sino definir una interfaz coherente que controle las operaciones permitidas.

### Modificadores de acceso

Java permite establecer la visibilidad de las clases y de sus miembros mediante modificadores de acceso. Estos modificadores son **public**, **private** y el acceso por defecto o de paquete, también denominado habitualmente *default*. Los modificadores determinan desde qué partes del programa puede utilizarse una clase, un atributo, un método o un constructor. No cambian el tipo del elemento ni su comportamiento interno: establecen las restricciones de acceso que debe comprobar el compilador.

#### Acceso público: *public*

El modificador <span class="palabra">public</span> indica que el elemento puede utilizarse desde cualquier clase que tenga acceso a su tipo y que pueda localizarlo. Es el nivel de visibilidad que empleamos para ofrecer las operaciones que forman parte de la interfaz pública.

<pre class="codigo-java">
public class Punto {
    public double getX ( ) {
        return x;
    }

    private double x;
}
</pre>

En este ejemplo, la clase <span class="clase">Punto</span> es pública y el método <span class="palabra">getX</span> también. Una clase externa podrá crear objetos <span class="clase">Punto</span> y consultar su coordenada mediante ese método, siempre que disponga de acceso a la clase. Sin embargo, no podrá consultar directamente el atributo <span class="campo">x</span>, porque se ha declarado privado.

Debe reservarse para los métodos que ofrecen los servicios de la clase y para las constantes inmutables declaradas con <span class="palabra">public static final</span>.

#### Acceso privado: `private`

El modificador <span class="palabra">private</span> restringe el acceso al elemento a la propia clase en la que se declara. Es el nivel de visibilidad que utilizaremos habitualmente para ocultar los atributos y para mantener como detalles internos aquellos métodos auxiliares que no deban formar parte de la interfaz pública.

<pre class="codigo-java">
public class Rectangulo {
    private double base;
    private double altura;

    public double calcularArea ( ) {
        return base * altura;
    }

    private boolean dimensionesValidas ( double b, double h ) {
        return b > 0 && h > 0;
    }
}
</pre>

Los atributos <span class="campo">base</span> y <span class="campo">altura</span> solo pueden consultarse o modificarse directamente desde el cuerpo de <span class="clase">Rectangulo</span>. El método <span class="metodo">dimensionesValidas</span> también es privado porque se utiliza como operación auxiliar de la implementación y no resulta necesario ofrecerlo a las clases cliente.

Que un método sea privado no significa que no pueda utilizar otros métodos privados o acceder a los atributos de la misma clase. Todos ellos forman parte de la implementación y colaboran para realizar las operaciones que ofrece la interfaz pública.

Como regla general de diseño, **todos los atributos de instancia** deben declararse como <span class="palabra">private</span>, así como aquellos métodos auxiliares internos que realizan cálculos intermedios y no forman parte de los servicios ofrecidos al exterior.

#### Acceso de paquete (sin modificador)

Cuando declaramos una clase o un miembro sin escribir ningún modificador de acceso, Java aplica el **acceso de paquete**. También se conoce como acceso *package-private* o, de forma informal, acceso *default*. No existe una palabra reservada *default* que deba escribirse delante de la declaración para establecer este nivel de visibilidad: se obtiene simplemente omitiendo los modificadores de acceso.

Un elemento con acceso de paquete puede utilizarse desde las clases que pertenecen al mismo paquete, pero no desde clases de otros paquetes.

<pre class="codigo-java">
class ConversorInterno {
    static double aMetros ( double centimetros ) {
        return centimetros / 100.0;
    }
}
</pre>

La clase <span class="clase">ConversorInterno</span> y su método <span class="metodo">aMetros</span> no se han declarado como públicos. Por tanto, podrán utilizarse desde otras clases del mismo paquete, pero no constituirán una parte accesible de una biblioteca para clases externas a ese paquete.

<aside class="definicion">

**Modificador de acceso:** Palabra reservada que establece desde qué partes del programa puede utilizarse una clase o uno de sus miembros.

**Acceso de paquete (*package-private*):** Nivel de visibilidad que se aplica cuando no se especifica ningún modificador de acceso. Permite utilizar el elemento desde otras clases del mismo paquete.

</aside>

Este nivel de acceso resulta útil cuando varias clases de un mismo paquete necesitan colaborar, pero no queremos ofrecer determinadas operaciones al resto de la aplicación. Permite agrupar componentes relacionados y reservar algunos detalles para su uso interno.

#### Resumen de los niveles de acceso

La siguiente tabla resume los tres niveles que utilizaremos en este tema:

<table>
<tr><th>Declaración</th><th>Desde la propia clase</th><th>Desde otra clase del mismo paquete</th><th>Desde una clase de otro paquete</th></tr>
<tr><td><span class="palabra">private</span></td><td>Sí</td><td>No</td><td>No</td></tr>
<tr><td>Sin modificador (acceso de paquete)</td><td>Sí</td><td>Sí</td><td>No</td></tr>
<tr><td><span class="palabra">public</span></td><td>Sí</td><td>Sí</td><td>Sí, si el tipo también es accesible</td></tr>
</table>

Debemos tener presente que, para utilizar un miembro público desde otra clase, también debe ser accesible la clase que lo contiene. No tendría sentido declarar un método público dentro de una clase que no puede localizarse desde el código que pretende utilizarlo.

<div class="plantilla-sintactica">
<div class="produccion">
<div class="produccion-encabezado">FieldModifier:</div>
<div class="produccion-alternativas">
(One of)<br>
<span class="terminal">public private static final</span>
</div>
</div>
<div class="produccion">
<div class="produccion-encabezado">MethodModifier:</div>
<div class="produccion-alternativas">
(One of)<br>
<span class="terminal">public private static</span>
</div>
</div>
<div class="produccion">
<div class="produccion-encabezado">ConstructorModifier:</div>
<div class="produccion-alternativas">
(One of)<br>
<span class="terminal">public private</span>
</div>
</div>
</div>

### Niveles de visibilidad e interfaz pública

La elección del nivel de acceso forma parte del diseño de una clase. No debemos declarar todos los elementos como públicos por comodidad, ni convertirlos en privados sin analizar si otras clases necesitan utilizarlos. Cada elemento debe tener la visibilidad mínima que permita cumplir su función.

Como criterio general, los atributos que representan el estado interno de los objetos se declaran <span class="palabra">private</span>. Los constructores y métodos que deban utilizar otras clases se declaran <span class="palabra">public</span>, mientras que los métodos auxiliares que solo colaboran en la implementación se mantienen <span class="palabra">private</span>. Cuando varias clases de un paquete necesitan compartir una operación interna, puede utilizarse el acceso de paquete.

Consideremos una clase que representa un producto:

<pre class="codigo-java">
public class Producto {
    private String nombre;
    private double precio;

    public Producto ( String nombre, double precio ) {
        if ( nombre == null || nombre.isEmpty() ) {
            throw new IllegalArgumentException("Nombre no válido");
        }
        if ( precio < 0 ) {
            throw new IllegalArgumentException("Precio negativo");
        }
        this.nombre = nombre;
        this.precio = precio;
    }

    public String getNombre ( ) {
        return nombre;
    }

    public double getPrecio ( ) {
        return precio;
    }

    public double precioConDescuento ( double porcentaje ) {
        if ( porcentaje < 0 || porcentaje > 100 ) {
            throw new IllegalArgumentException("Descuento no válido");
        }
        return precio * (100.0 - porcentaje) / 100.0;
    }
}
</pre>

La clase ofrece operaciones que permiten consultar el nombre y el precio o al aplicar un descuento. Sin embargo, ningún código cliente puede hacer <span class="codigo">producto.precio = -1000.0;</span>. De esta forma, la clase controla las condiciones bajo las que cambia su estado.

Podemos pensar en la interfaz pública como un **contrato de utilización**. Quien utiliza un objeto debe conocer qué operaciones están disponibles, qué parámetros reciben, qué resultados devuelven y qué condiciones deben cumplirse. No necesita saber cómo se almacenan los atributos ni qué instrucciones se ejecutan para completar cada operación.

Esta separación facilita el mantenimiento. Si cambiamos la implementación de <span class="clase">Producto</span> para calcular el precio de otra manera, mientras mantengamos la misma interfaz pública, las clases que utilizan sus objetos podrán seguir funcionando sin necesidad de conocer la modificación.

También reduce el acoplamiento entre clases. Una clase que utiliza <span class="clase">Producto</span> depende de las operaciones que este ofrece, pero no de la disposición interna de sus atributos. Cuanto menos conozca una clase sobre los detalles de otra, menor será el número de modificaciones que pueden propagarse de una a otra.

## Organización en paquetes

Hasta ahora hemos trabajado con programas formados por unas pocas clases, escribiendo todos los archivos de código fuente en un mismo directorio de trabajo (denominado *paquete por defecto* o *unnamed package*). En aplicaciones de mayor tamaño, el número de clases puede crecer considerablemente y resulta necesario establecer una organización que facilite su localización, reutilización y mantenimiento.

Java proporciona los **paquetes** (*packages*) para agrupar clases relacionadas. Un paquete reúne un conjunto de clases e interfaces conceptualmente relacionadas; constituye un espacio de nombres (*namespaces*) que permite organizar las clases proporcionando una estructura jerárquica, reducir los conflictos entre identificadores y controlar el acceso de paquete. Los paquetes también se reflejan en la estructura de directorios donde se almacenan los archivos fuente y los archivos compilados.

### La sentencia package y la estructura de directorios

La pertenencia de una clase a un paquete se indica mediante la sentencia <span class="palabra">package</span>, que debe aparecer al principio del archivo fuente, antes de las declaraciones de las clases y de las sentencias <span class="palabra">import</span>, sólo precedida por comentarios o líneas en blanco.

La forma general es la siguiente:

<pre class="codigo-fuente">
package nombre.del.paquete;
</pre>

Por ejemplo, podemos definir una clase <span class="clase">Producto</span>Producto dentro del paquete <span class="codigo">es.pabloserrano.programacion.ejemplo</span>:

<pre class="codigo-java">
package es.pabloserrano.programacion.ejemplo;

public class Producto {
    private String nombre;
    private double precio;

    public Producto ( String nombre, double precio ) {
        this.nombre = nombre;
        this.precio = precio;
    }

    public String getNombre ( ) {
        return nombre;
    }
}
</pre>

El nombre del paquete está formado por varios identificadores separados mediante puntos. En este caso, la estructura de directorios correspondiente será:

<pre class="codigo-fuente">
es.pabloserrano.programacion.ejemplo
┬─ ──────┬───── ─────┬────── ───┬───
│        │           │          └─ Nombre del submódulo o componente
│        │           └─ Nombre del proyecto o asignatura
│        └─ Nombre de la institución u organización
└─ Código del país de primer nivel (Top-Level Domain)
</pre>

Cada identificador del nombre del paquete representa un nivel de directorio. Por tanto, el archivo <span class="codigo">Producto.java</span> se encuentra dentro de <span class="codigo">ejemplo</span>, que a su vez está dentro de <span class="codigo">programacion</span>, <span class="codigo">pabloserranbo</span> y <span class="codigo">es</span>.

La correspondencia entre el nombre del paquete y la estructura de directorios permite que las herramientas de Java localicen los archivos fuente y las clases compiladas. Debemos respetar las mayúsculas y minúsculas de los identificadores, ya que los nombres de paquetes distinguen entre ellas en los sistemas de archivos que son sensibles a este aspecto.

Si una clase no contiene una sentencia <span class="palabra">package</span>, pertenece al paquete predeterminado (*unnamed package*). Puede resultar cómodo en programas muy pequeños o en los primeros ejemplos, pero no es adecuado para proyectos organizados en varios componentes[^1]. En aplicaciones reales es preferible declarar siempre un paquete.

#### Plantilla sintáctica

En el tema 2, al principio y siguiendo nuestros intereses, veíamos que la plantilla sintáctica de un programa en Java que denominábamos <span class="produccion-palabra">Programa</span>. En Java, sin embargo, la construcción que se declara es la unidad de compilación (<span class="produccion-palabra">CompilationUnit</span>):

<div class="plantilla-sintactica">
<div class="produccion">
<div class="produccion-encabezado">CompilationUnit:</div>
<div class="produccion-alternativas">
[PackageDeclaration]{ImportDeclaration}{ClassDeclaration}
</div>
</div>
<div class="produccion">
<div class="produccion-encabezado">PackageDeclaration:</div>
<div class="produccion-alternativas">
<span class="terminal">package</span> Identifier {<span class="terminal">.</span> Identifier} <span class="terminal">;</span> 
</div>
</div>
</div>

### Convención de nombres

Los nombres de los paquetes se escriben habitualmente en **minúsculas**, sin utilizar mayúsculas para separar palabras. De esta forma se distinguen visualmente de los nombres de las clases, que siguen la convención *UpperCamelCase*.

Cuando un proyecto pertenece a una organización o entidad, suele emplearse la convención de **dominio invertido**. Consiste en invertir los componentes del nombre de dominio de la organización para crear una raíz de paquetes que reduzca la posibilidad de coincidencias con los nombres utilizados por otros proyectos.

Por ejemplo, una organización cuyo dominio fuera <span class="codigo">pabloserrano.es</span> podría utilizar como raíz:

<pre class="codigo-fuente">
es.pabloserrano
</pre>

A partir de esa raíz se pueden organizar los diferentes componentes de una aplicación:

<pre class="codigo-fuente">
es.pabloserrano.programacion
es.pabloserrano.programacion.ejemplo
es.pabloserrano.programacion.cuatro
</pre>

En una organización de este tipo podríamos situar las clases de las entidades del dominio en <span class="codigo">programacion</span>, los ejemplos de clase en <span class="codigo">ejemplo</span> y las clases de la cuarta unidad en <span class="codigo">cuatro</span>; o incluso crear subpaquetes, uno por problema, dentro de <span class="codigo">cuatro</span>.

El criterio de organización debe responder a la función de las clases y a las responsabilidades que desempeñan. No se trata de crear un paquete para cada clase, sino de agrupar aquellas que forman parte de un mismo ámbito funcional y que tiene sentido mantener relacionadas.

<aside class="definicion">

**Paquete (*package*):** Mecanismo de Java que permite agrupar jerárquicamente clases relacionadas, organizar los nombres de los tipos y establecer un ámbito de acceso compartido.

**Nombre cualificado:** Nombre completo de una clase, formado por el nombre del paquete al que pertenece y el identificador de la clase.

**Dominio invertido:** Convención para construir el nombre raíz de los paquetes basada en invertir la URL de la organización para garantizar la unicidad global de los nombres.

**Unidad de compilación:** Archivo fuente <span class="codigo">.java</span> que contiene declaraciones de paquetes, importaciones y clases en Java.

</aside>

### La sentencia import

Cuando una clase necesita utilizar otra que pertenece a un paquete diferente, podemos referirnos a ella mediante su **nombre cualificado**:

<pre class="codigo-java">
es.pabloserrano.programacion.ejemplo.Cliente c = new es.pabloserrano.programacion.ejemplo.Cliente("Juan");
</pre>

 Sin embargo, escribir el nombre completo cada vez puede resultar muy laborioso y oscurece la lectura del algoritmo. Java proporciona la sentencia <span class="palabra">import</span>, ya conocida, que permite utilizar el nombre simple de la clase en el resto del archivo.

Recordemos que podemos importar cada clase individualmente o el paquete de forma global usado el asterisco (<span class="operador">*</span>). En general, es conveniente importar explícitamente las clases que utiliza un archivo cuando ello mejora la lectura del código. La utilización del operador no provoca que se incorporen todas las clases a la aplicación ni que aumente por sí misma el tamaño del programa; simplemente permite resolver los nombres de los tipos de ese paquete.

### Resolución de conflictos de nombres

Una de las ventajas de utilizar paquetes es que permite que dos clases tengan el mismo nombre simple siempre que pertenezcan a paquetes distintos. Si importamos dos paquetes distintos que contienen una clase con exactamente el mismo identificador (por ejemplo, <span class="codigo">java.util.Date</span> y <span class="codigo">java.sql.Date</span>), el compilador de Java emitirá un error de ambigüedad al intentar utilizar la clase por su nombre corto <span class="clase">Date</span>.

Para resolver el conflicto de nombres, el desarrollador está obligado a **utilizar el nombre cualificado completo** en el punto de declaración de la variable para evitar esa ambigûedad:

<pre class="codigo-java">
import java.util.*;
import java.sql.*;

public class Registro {
    private java.util.Date fechaRegistro;
    private java.sql.Date  fechaTransaccionSQL;
}
</pre>

Aunque ambas se denominan <span class="clase">Date</span>, sus nombres cualificados son diferentes y representan tipos distintos. Esto evita que el identificador de una clase tenga que ser único en toda la plataforma Java.

Cuando necesitamos utilizar las dos clases dentro de un mismo archivo, aparece un conflicto si intentamos importarlas de forma que ambas se identifiquen mediante el mismo nombre simple. En ese caso, podemos utilizar el nombre cualificado de una de ellas, o de ambas, directamente en el código

No debemos confundir este conflicto de nombres con un error de acceso. Una clase puede pertenecer a un paquete diferente y ser pública, pero aun así necesitamos identificarla correctamente para que el compilador sepa a qué tipo nos referimos.

### Compilación y ejecución de clases pertenecientes a paquetes

La organización mediante paquetes también determina cómo debemos compilar y ejecutar una aplicación. Para que el compilador y la máquina virtual localicen las clases, necesitan conocer la raíz desde la que comienza la estructura de paquetes.

Supongamos que los archivos fuente están organizados de la siguiente manera:

<pre class="codigo-fuente">
proyecto/
  src/
    es/
      pabloserrano/
        ejemplo/
          Producto.java
          PruebaProducto.java
  bin/
</pre>

El directorio <span class="codigo">src</span> contiene los archivos fuente, mientras que <span class="codigo">bin</span> será el destino de los archivos compilados. Desde el directorio <span class="codigo">proyecto</span>, podemos compilar la clase conductora y las clases que utiliza mediante el siguiente comando:

<pre class="codigo-fuente">
javac -d bin -sourcepath src src/es/pabloserrano/programacion/ejemplo/PruebaProducto.java
</pre>

La opción <span class="codigo">-sourcepath</span> indica dónde debe buscar el compilador otros archivos fuente que sean necesarios para resolver las dependencias. La opción <span class="codigo">-d</span> establece el directorio de destino de los archivos <span class="codigo">.class</span>. El compilador creará dentro de <span class="codigo">bin</span> la estructura de directorios correspondiente a los paquetes.

Para ejecutar la aplicación, debemos indicar la raíz de las clases compiladas y el nombre cualificado de la clase que contiene el método <span class="codigo">main</span>:

<pre class="codigo-fuente">
java -cp bin es.pabloserrano.programacion.ejemplo.PruebaProducto
</pre>

La opción <span class="codigo">-cp</span> indica el *class path* o ruta de búsqueda de las clases. En este caso, <span class="codigo">bin</span> es la raíz a partir de la cual la máquina virtual localizará <span class="codigo">es.pabloserrano.programacion.ejemplo.PruebaProducto</span> y las clases que utilice.

El *class path* puede incluir varios directorios y archivos JAR. El separador utilizado depende del sistema operativo: en Windows se emplea habitualmente el punto y coma (<span class="codigo">;</span>), mientras que en Linux y macOS se utiliza dos puntos (<span class="codigo">:</span>).

<aside class="definicion">

**Class path:** Conjunto de rutas en las que las herramientas de Java buscan las clases y los paquetes necesarios para compilar o ejecutar una aplicación.

</aside>

#### La variable de entorno `CLASSPATH`

Java permite establecer una variable de entorno denominada <span class="codigo">CLASSPATH</span> para indicar rutas de búsqueda que utilizarán las herramientas cuando no se especifique otra configuración. Sin embargo, en los proyectos actuales suele resultar más claro indicar expresamente el *class path* mediante la opción <span class="codigo">-cp</span> o <span class="codigo">--class-path</span> en cada operación de compilación o ejecución.

De esta forma, el comando deja visible qué directorios o bibliotecas necesita la aplicación y se reduce la dependencia de una configuración externa que podría variar entre equipos.

### Creación y distribución de una biblioteca de clases

Una de las ventajas de organizar las clases en paquetes es que podemos reutilizar un conjunto de ellas en diferentes aplicaciones. En lugar de copiar sus archivos fuente a cada proyecto, podemos distribuir las clases compiladas en una biblioteca.

En Java, una de las formas habituales de distribuir una biblioteca es mediante un archivo **JAR** (*Java Archive*). Un archivo JAR es un contenedor comprimido en formato ZIP estandarizado que agrupa archivos compilados y otros recursos, manteniendo la estructura de directorios correspondiente a los paquetes.

Supongamos que hemos compilado las clases del ejemplo dentro del directorio <span class="codigo">bin</span>. Podemos crear un archivo JAR desde el directorio del proyecto mediante:

<pre class="codigo-fuente">
jar --create --file ejemplo.jar -C bin .
</pre>

La opción <span class="codigo">--create</span> indica que queremos crear un archivo JAR, <span class="codigo">--file</span> establece su nombre y <span class="codigo">-C</span> permite indicar el directorio desde el que se incorporarán los archivos. El punto final representa el contenido de ese directorio.

Una vez creado <span class="codigo">ejemplo.jar</span>, otra aplicación puede utilizar las clases públicas que ofrece la biblioteca. Para compilar una clase cliente que las utilice, incluiremos el archivo JAR en el class path:

<pre class="codigo-fuente">
javac -cp ejemplo.jar -d binCliente -sourcepath srcCliente srcCliente/es/pabloserrano/programacion/ejemplo/PruebaProducto.java
</pre>

Para ejecutar posteriormente la aplicación, habrá que indicar tanto las clases de la aplicación cliente como la biblioteca:

<pre class="codigo-fuente">
java -cp "binCliente;ejemplo.jar" es.pabloserrano.programacion.ejemplo.PruebaProducto
</pre>

La clase cliente podrá utilizar los tipos públicos de la biblioteca siempre que estén correctamente accesibles y que sus dependencias también puedan localizarse.

Debemos distinguir entre **distribuir una biblioteca** y **distribuir una aplicación completa**. Una biblioteca proporciona clases y operaciones para que otros programas las utilicen. Una aplicación, en cambio, suele incorporar una clase conductora o un punto de entrada que permite poner en marcha el programa. Una biblioteca no necesita que sus clases contengan un método <span class="codigo">main</span>.

La calidad de una biblioteca no depende únicamente de que sus clases funcionen. También es importante que tenga una interfaz pública coherente, que sus paquetes estén bien organizados y que disponga de documentación suficiente para que otros programadores puedan utilizarla correctamente.

## Documentación de código

Una clase puede estar correctamente implementada y, sin embargo, resultar difícil de utilizar si no conocemos qué representa, qué operaciones ofrece o qué condiciones deben cumplirse para invocarlas. Los nombres de las clases y de los métodos deben ayudar a comprender el código, pero no siempre son suficientes para explicar su finalidad y sus restricciones. El código fuente no solo debe estar escrito para ser ejecutado por el ordenador: debe estar redactado para ser **leído, comprendido y mantenido por personas**.

Por este motivo, la documentación forma parte integral del desarrollo de software. No solo describe lo que hace una aplicación, sino que también permite conocer cómo utilizar sus componentes, qué parámetros reciben sus operaciones, qué resultados producen y qué situaciones anómalas pueden provocar.

Java dispone de un formato propio de comentarios especiales denominado **Javadoc**, junto con una herramienta que permite generar documentación técnica en formato HTML a partir del código fuente.

### Comentarios Javadoc

Los comentarios ordinarios permiten añadir aclaraciones para las personas que leen el código. Sin embargo, la herramienta Javadoc identifica un tipo especial de comentario que se escribe mediante tres caracteres de apertura: <span class="codigo">/**</span>.

Su forma general es:

<pre class="codigo-fuente">
/**
 * Descripción del elemento que se documenta.
 * Puede ocupar varias líneas.
 *
 * @etiqueta descripción correspondiente
 */
</pre>

Para que la herramienta asocie correctamente la documentación al elemento del programa que documenta, el comentario debe situarse inmediatamente antes de la declaración correspondiente. Puede utilizarse para describir paquetes, clases, atributos, constructores y métodos. La herramienta Javadoc interpreta su contenido y las etiquetas que contiene para generar las páginas HTML de la documentación.

Los comentarios Javadoc no sustituyen a los comentarios internos que podamos utilizar para explicar una decisión de implementación. Su objetivo principal es describir los elementos que forman parte de la interfaz y facilitar su utilización desde otros componentes.

La primera frase de la descripción principal debe ser breve y expresar con claridad la finalidad del elemento. La herramienta puede utilizar esa frase como resumen en los índices y en las tablas de la documentación generada. A continuación podemos añadir explicaciones más detalladas, ejemplos o referencias a otros elementos.

#### Documentación de una clase

El comentario Javadoc de una clase debe explicar qué entidad representa, qué responsabilidad tiene y qué finalidad cumple dentro del programa. También puede incluir información complementaria como el autor, la versión o referencias relacionadas.

<pre class="codigo-java">
/**
 * Representa una cuenta bancaria y permite realizar operaciones
 * sobre el saldo disponible.
 *
 * La clase valida las cantidades recibidas y evita que las
 * operaciones ordinarias dejen la cuenta con saldo negativo.
 *
 * @author Equipo de desarrollo
 * @version 1.0
 */
public class CuentaBancaria {
    // Cuerpo de la clase
}
</pre>

Las etiquetas <span class="codigo">@author</span> y <span class="codigo">@version</span> permiten indicar, respectivamente, la autoría y la versión de la clase. No sustituyen a la descripción principal, que debe seguir explicando el cometido de la clase.

Este tipo de etiquetas se añaden porque aportan información útil al mantenimiento y trazabilidad del proyecto. Tradicionalmente, por consideración, también se ha añadido una fecha que marca el inicio del código; Javadoc no lo soporta[^2]. Actualmente, con el uso de Git se suele añadir solo el autor y la fecha de creación aunque, en proyectos grandes o profesionales, se omiten en favor de la licencia o *copyright*.

#### Documentación de atributos

También podemos documentar los atributos, especialmente cuando su significado o sus unidades no resultan evidentes por el nombre.

<pre class="codigo-java">
// Nombre completo de la persona titular de la cuenta.
private String titular;

// Saldo disponible, expresado en euros.
private double saldo;
</pre>

La documentación de un atributo debe explicar qué información almacena y, cuando sea necesario, indicar unidades, restricciones o convenciones utilizadas. No es necesario repetir lo que ya resulta evidente en todos los identificadores, pero sí evitar que quien lea la clase tenga que deducir aspectos importantes de la representación.

#### Documentación de constructores

Un constructor también debe documentarse. Su descripción debe explicar qué objeto crea y cómo establece su estado inicial. Se utilizará una etiqueta <span class="codigo">@param</span> para describir cada uno de sus parámetros, si los recibe. También, se incluirán etiquetas <span class="codigo">@throws</span> que indiquen en qué condiciones se pueden producir excepciones.

<pre class="codigo-java">
package es.pabloserrano.programacion.ejemplo;

/**
 * Crea una cuenta bancaria con el titular y el saldo inicial indicados.
 *
 * @param titular nombre de la persona titular de la cuenta
 * @param saldoInicial saldo inicial expresado en euros
 * @throws IllegalArgumentException si el titular no es válido
 *                                  o el saldo inicial es negativo
 */
public CuentaBancaria ( String titular, double saldoInicial ) {
    if ( titular == null ) {
        throw new IllegalArgumentException("Titular no válido");
    }
    if ( saldoInicial < 0 ) {
        throw new IllegalArgumentException("Saldo inicial negativo");
    }
    this.titular = titular;
    this.saldo = saldoInicial;
}
</pre>

#### Documentación de métodos

En los métodos debemos explicar qué operación realizan, qué información necesitan y qué resultado producen. Para ello podemos utilizar las mismas etiquetas que usábamos en los constructores.

Además, una etiqueta <span class="codigo">@return</span> describe el valor que devuelve el método. Se utiliza cuando el método es una función: tiene un tipo de retorno distinto de <span class="palabra">void</span>.

Veamos un método que ingresa una cantidad en una cuenta:

<pre class="codigo-java">
/**
 * Ingresa una cantidad de dinero en la cuenta.
 *
 * @param cantidad cantidad que se desea ingresar, expresada en euros
 * @throws IllegalArgumentException si la cantidad es menor o igual que cero
 */
public void ingresar ( double cantidad ) {
    if ( cantidad <= 0 ) {
        throw new IllegalArgumentException("La cantidad debe ser positiva");
    }
    saldo += cantidad;
}
</pre>

Consideremos ahora un método observador:

<pre class="codigo-java">
/**
 * Obtiene el saldo disponible en la cuenta.
 *
 * @return saldo actual expresado en euros
 */
public double getSaldo ( ) {
    return saldo;
}
</pre>

Un método puede recibir varios parámetros y lanzar más de una excepción:

<pre class="codigo-java">
/**
 * Transfiere una cantidad a otra cuenta bancaria.
 *
 * @param destino cuenta que recibirá el dinero
 * @param cantidad cantidad que se desea transferir, en euros
 * @throws IllegalArgumentException si destino es null o la cantidad
 *                                  no es positiva
 * @throws IllegalStateException si el saldo disponible es insuficiente
 */
public void transferir ( CuentaBancaria destino, double cantidad ) {
    // Implementación de la transferencia
}
</pre>

Las etiquetas deben corresponderse con la declaración real. Si el método recibe dos parámetros, no debemos documentar uno solo ni utilizar nombres diferentes. Del mismo modo, no debe describirse un resultado con <span class="codigo">@return</span> si el método es un procedimiento.

#### Documentación de excepciones

La documentación de las excepciones es especialmente importante cuando una operación puede rechazarse por no cumplirse determinadas condiciones. No basta con indicar que un método puede lanzar una excepción: debemos explicar **qué condición provoca el lanzamiento y qué significa para quien utiliza la clase**.

En las unidades anteriores hemos utilizado excepciones de ejecución como <span class="clase">IllegalArgumentException</span> e <span class="clase">IllegalStateException</span>. Resulta conveniente documentarlas mediante <span class="codigo">@throws</span> cuando forman parte de las condiciones de uso de la operación.

No debemos confundir la etiqueta Javadoc <span class="codigo">@throws</span> con la cláusula <span class="palabra">throws</span> de la declaración de un método. La primera pertenece al comentario y documenta una situación que puede producirse. La segunda forma parte de la sintaxis de Java y se utiliza para declarar excepciones que deben ser notificadas al código que invoca al método según las reglas del lenguaje.

#### Otras etiquetas habituales

Además de las etiquetas anteriores, podemos encontrar otras que ayudan a completar la documentación:

<table>
<tr><th>Etiqueta</th><th>Finalidad</th></tr>
<tr><td><span class="codigo">@author</span></td><td>Identifica a la persona o equipo responsable de la clase o del componente.</td></tr>
<tr><td><span class="codigo">@version</span></td><td>Indica la versión del elemento documentado.</td></tr>
<tr><td><span class="codigo">@since</span></td><td>Indica a partir de qué versión del proyecto o biblioteca está disponible el elemento.</td></tr>
<tr><td><span class="codigo">@see</span></td><td>Añade una referencia a otra clase, método o recurso relacionado.</td></tr>
<tr><td><span class="codigo">@deprecated</span></td><td>Indica que un elemento está obsoleto y que no se recomienda seguir utilizándolo.</td></tr>
<tr><td><span class="codigo">{@link ...}</span></td><td>Inserta un enlace a otro elemento documentado dentro de la descripción.</td></tr>
<tr><td><span class="codigo">{@code ...}</span></td><td>Presenta un fragmento de código o un identificador con formato de código.</td></tr>
</table>

Las etiquetas deben utilizarse cuando aportan información útil. Una documentación llena de etiquetas irrelevantes no mejora la comprensión del programa. Es preferible describir con claridad la finalidad de cada elemento, sus parámetros, su resultado y las excepciones que puede provocar.

<aside class="definicion">

**Javadoc:** Sistema de documentación de Java que interpreta comentarios especiales del código fuente y genera documentación técnica, habitualmente en formato HTML.

**Comentario Javadoc:** Comentario que comienza por <span class="codigo">/**</span>y se sitúa inmediatamente antes del elemento que documenta. Puede incluir una descripción y etiquetas que aportan información estructurada.

</aside>

### Generación de documentación mediante Javadoc

Una vez documentadas las clases y sus miembros, podemos utilizar la herramienta <span class="codigo">javadoc</span> para generar las páginas HTML correspondientes. Esta herramienta analiza los archivos fuente, localiza los comentarios Javadoc y construye páginas que describen las clases, sus constructores, métodos y atributos documentados.

La forma básica de utilizarla es:

<pre class="codigo-fuente">
javadoc -d directorioDocumentacion archivosFuente.java
</pre>

La opción <span class="codigo">-d</span> permite indicar el directorio en el que se generará la documentación. Si trabajamos con clases organizadas en paquetes, podemos indicar la ruta de búsqueda de los archivos fuente mediante <span class="codigo">-sourcepath</span> y solicitar la documentación de un paquete y sus subpaquetes mediante <span class="codigo">-subpackages</span>.

Por ejemplo, si los archivos fuente están en <span class="codigo">src</span> y queremos documentar todas las clases del paquete <span class="codigo">es.pabloserrano.programacion.ejemplo</span>, podemos utilizar:

<pre class="codigo-fuente">
javadoc -d docs -sourcepath src -subpackages es.pabloserrano.programacion.ejemplo
</pre>

La herramienta genera una estructura de páginas HTML dentro del directorio <span class="codigo">docs</span>. Entre ellas encontraremos páginas generales del paquete y páginas específicas para las clases documentadas. Desde un navegador podremos consultar la descripción de cada clase, sus constructores, métodos y otros elementos públicos que formen parte de su API.

<figure class="img-grande">
<img src="../imagenes/06_01_documentacion.png">
</figure>

La documentación generada constituye una **API técnica** (*Application Programming Interface*): describe los elementos que otros programas pueden utilizar y las condiciones bajo las que deben hacerlo. No es necesario conocer la implementación interna de una clase para consultar su API. Esta separación es especialmente útil cuando distribuimos una biblioteca a otros desarrolladores.

Debemos recordar que la herramienta no inventa la documentación. Solo puede generar información a partir de los comentarios que hayamos escrito y de las declaraciones que encuentra en el código. Si los comentarios son incompletos, ambiguos o incorrectos, el resultado también lo será. La calidad de la documentación depende, por tanto, de la precisión con la que describimos las responsabilidades y las operaciones de cada clase.

## Relaciones entre clases

En una aplicación orientada a objetos no consiste en una única clase gigantesca que resuelve todo el problema, ni en un conjunto de clases aisladas que no se conocen entre sí. Para resolver un problema, sus objetos colaboran, interactúan intercambiando cambian información a través de mensajes. Por tanto, además de definir correctamente cada clase, debemos diseñar cómo se relacionan entre sí.

Una relación entre clases expresa que los objetos de una clase conocen, utilizan o contienen objetos de otra. Estas relaciones se materializan habitualmente mediante atributos de tipo referencia, parámetros de métodos o variables locales que permiten acceder a otras instancias.

Por ejemplo, una clase <span class="clase">Reserva</span> puede mantener una referencia al objeto <span class="clase">Cliente</span> que ha realizado la reserva. Cuando la reserva necesita consultar el nombre del cliente, utiliza la interfaz pública de ese objeto. La clase <span class="clase">Reserva</span> no necesita almacenar una segunda copia de todos los datos del cliente ni conocer cómo se implementan internamente sus operaciones.

### Colaboración y relaciones estructurales entre objetos

La **colaboración** se produce cuando dos o más objetos trabajan conjuntamente para realizar una tarea. Cada objeto mantiene sus responsabilidades y solicita a los demás las operaciones que necesita.

Consideremos un sistema sencillo de control de climatización. Podemos disponer de una clase <span class="clase">SensorTemperatura</span>, que representa un sensor y proporciona una lectura, y una clase <span class="clase">ControlCalefaccion</span>, que utiliza esa lectura para decidir si debe activar la calefacción.

<pre class="codigo-java">
public class SensorTemperatura {
    private double temperatura;

    public SensorTemperatura ( double temperatura ) {
        this.temperatura = temperatura;
    }

    public double leerTemperatura ( ) {
        return temperatura;
    }
}
</pre>

<pre class="codigo-java">
public class ControlCalefaccion {
    private SensorTemperatura sensor;

    public ControlCalefaccion ( SensorTemperatura sensor ) {
        if ( sensor == null ) {
            throw new IllegalArgumentException("Sensor no válido");
        }
        this.sensor = sensor;
    }

    public boolean necesitaCalefaccion ( ) {
        return sensor.leerTemperatura() < 17.0;
    }
}
</pre>

En este ejemplo, <span class="clase">ControlCalefaccion</span> no almacena directamente una segunda temperatura. Mantiene una referencia al sensor y delega en él la obtención de la lectura. A partir del valor proporcionado, toma su propia decisión.

Podemos distinguir dos responsabilidades: <span class="clase">SensorTemperatura</span> conoce la temperatura y proporciona una operación para consultarla; <span class="clase">ControlCalefaccion</span> utiliza la lectura para decidir si debe solicitar calefacción.

Esta distribución evita que una clase asuma responsabilidades que corresponden a otra. También permite sustituir la implementación del sensor sin necesidad de modificar la lógica de decisión, siempre que se mantenga la operación que el controlador necesita utilizar.

#### Relaciones estructurales

Las relaciones estructurales describen vínculos relativamente estables entre los objetos. Se suelen representar mediante atributos que mantienen referencias a otras instancias. Por ejemplo:

<pre class="codigo-java">
public class Reserva {
    private Cliente cliente;

    public Reserva ( Cliente cliente ) {
        this.cliente = cliente;
    }
}
</pre>

La clase <span class="clase">Reserva</span> mantiene una referencia a un objeto <span class="clase">Cliente</span>. Esta referencia permite que una reserva utilice la información o las operaciones de su cliente. Aunque el <span class="clase">Cliente</span> puede existir independientemente, la relación existe mientras <span class="clase">Reserva</span> conserve esa referencia. 

No debemos confundir una relación estructural con una simple utilización puntual. Si un método recibe un objeto como parámetro y lo utiliza durante una operación, existe colaboración entre ambos objetos, pero no necesariamente se establece una relación estructural permanente. En cambio, cuando la clase mantiene una referencia como atributo, esa relación forma parte del estado de sus instancias.

### Asociación, agregación y composición

En el diseño orientado a objetos se utilizan tres conceptos para describir relaciones estructurales entre clases: **asociación, agregación y composición**. Los tres expresan vínculos entre objetos, pero se diferencian por el significado que tiene la relación y, especialmente, por el grado de dependencia entre las entidades relacionadas.

#### Asociación

Una asociación representa una relación entre objetos que colaboran o mantienen algún vínculo, sin que necesariamente exista una relación de pertenencia entre ellos. Los objetos relacionados pueden existir de forma independiente.

Por ejemplo, podemos modelar que una <span class="clase">Reserva</span> está asociada a un <span class="clase">Cliente</span>. El cliente puede existir antes de realizar la reserva y seguirá existiendo cuando esta se cancele. La reserva conoce al cliente porque necesita relacionarse con él, pero no es responsable de crear ni de controlar todo su ciclo de vida.

<pre class="codigo-java">
public class Reserva {
    private Cliente cliente;

    public Reserva ( Cliente cliente ) {
        if ( cliente == null ) {
            throw new IllegalArgumentException("Cliente no válido");
        }
        this.cliente = cliente;
    }

    public Cliente getCliente ( ) {
        return cliente;
    }
}
</pre>

El atributo <span class="campo">cliente</span> mantiene una referencia al objeto relacionado. La clase <span class="clase">Reserva</span> puede consultar sus datos mediante la interfaz pública de <span class="clase">Cliente</span>, pero no necesita conocer cómo se almacenan.

#### Agregación

La agregación representa una relación de tipo **todo-parte** en la que un objeto agrupa o reúne otros objetos, pero estos mantienen una existencia independiente. Las partes no dependen del todo para poder existir y, conceptualmente, pueden separarse de él o participar en otras relaciones.

Podemos utilizar como ejemplo un <span class="clase">Equipo</span> de objetos de tipo <span class="clase">Jugador</span>. Los jugadores pueden existir antes de incorporarse al equipo, abandonar el equipo y formar parte de otro. El equipo mantiene una relación con ellos, pero no determina su existencia.

La agregación expresa, por tanto, una relación de pertenencia débil. El objeto que representa el conjunto conoce a las partes, pero su ciclo de vida no tiene por qué controlar el de estas.

#### Composición

La composición representa una relación de tipo todo-parte más fuerte. En ella, las partes se consideran componentes cuya existencia está vinculada al objeto que las contiene. El objeto compuesto es responsable de crear o gestionar esos componentes como parte de su propia estructura.

Un ejemplo puede ser un <span class="clase">Pedido</span> formado por sus <span class="clase">LineaPedido</span>. Cada línea describe uno de los elementos que componen ese pedido concreto y, en el modelo que estamos construyendo, no tienen sentido como partes independientes de otros pedidos. Si eliminamos el pedido, también dejamos de necesitar sus líneas como componentes de esa operación.

La composición expresa, por tanto, una relación de pertenencia fuerte y una dependencia conceptual del ciclo de vida de las partes respecto del todo.

<aside class="definicion">

**Asociación:** Relación entre objetos que mantienen un vínculo o colaboran, aunque pueden existir de forma independiente.

**Agregación:** Relación de tipo todo-parte en la que el objeto que representa el conjunto agrupa objetos que conservan su existencia independiente.

**Composición:** Relación de tipo todo-parte en la que los componentes dependen conceptualmente del objeto compuesto y su ciclo de vida está ligado al de este.

</aside>

#### Diferencias entre asociación, agregación y composición

Podemos resumir las diferencias principales en la siguiente tabla:

<table>
<tr><th>Relación</th><th>Significado</th><th>Dependencia entre los objetos</th><th>Ejemplo</th></tr>
<tr><td>Asociación</td><td>Un objeto está relacionado con otro o utiliza sus servicios.</td><td>Los objetos pueden existir de forma independiente.</td><td>Reserva y Cliente.</td></tr>
<tr><td>Agregación</td><td>Un objeto agrupa otros objetos como partes de un conjunto.</td><td>Las partes conservan su existencia independiente.</td><td>Equipo y Jugador.</td></tr>
<tr><td>Composición</td><td>Un objeto está formado por componentes que constituyen su estructura interna.</td><td>El ciclo de vida de las partes está ligado al del objeto compuesto.</td><td>Pedido y LíneaPedido.</td></tr>
</table>

En los diagramas de clases UML se utilizan símbolos específicos para representar estas relaciones. La asociación se representa mediante una línea; la agregación utiliza un rombo vacío en el extremo correspondiente al conjunto; y la composición utiliza un rombo relleno en el extremo del objeto compuesto. También se representan la multiplicidad: cuántas instancias de una clase están asociadas con una instancia de la otra.

<figure class="img-grande">
<img src="../imagenes/06_02_relaciones.png">
</figure>

Debemos tener en cuenta que estas relaciones expresan el significado del modelo, no una operación automática que Java ejecute sobre la memoria. El lenguaje permite mantener referencias entre objetos, pero no impone por sí mismo que una relación sea una agregación o una composición. Es el diseño de la aplicación y la forma en que se crean, comparten y gestionan los objetos lo que establece esa diferencia.

Por ejemplo, seguro que muchos hebéis pensado que la relación entre <span class="clase">Cliente</span> y <span class="clase">Reserva</span> debería ser una agregación. Pero podemos representarlo como hemos hecho o haber declarado <span class="clase">Reserva</span> dentro de <span class="clase">Cliente</span>, que sería una composición. Que haya una relación no permite deducir por sí sola si existe una asociación, una agregación o una composición. Debemos conocer el significado que tiene dicha relación en el problema que estamos modelando. Del mismo modo, que un objeto se construya dentro del constructor de otro no basta siempre para demostrar una composición: también debemos analizar si el componente puede reutilizarse o tener sentido fuera del objeto que lo contiene.

### Delegación de responsabilidades y bajo acoplamiento

Cuando varios objetos colaboran, debemos decidir qué clase debe realizar cada operación. Una buena organización consiste en asignar a cada clase las responsabilidades relacionadas con la entidad que representa y solicitar a otros objetos aquellas operaciones que les corresponden. Cada clase debe encargarse únicamente de resolver las operaciones ligadas a su propio dominio de datos.

La **delegación** consiste en que un objeto encarga a otro la realización de una operación que corresponde a la responsabilidad de este último. El objeto que delega no necesita conocer todos los detalles de la implementación: basta con utilizar la interfaz pública del objeto colaborador.

Volvamos al ejemplo del sistema de calefacción. El objeto <span class="clase">ControlCalefaccion</span> necesita conocer la temperatura actual, pero no debe reproducir el funcionamiento interno del sensor ni almacenar una copia independiente de la información. Para obtenerla, invoca el método <span class="metodo">leerTemperatura</span> del objeto <span class="clase">SensorTemperatura</span>.

<pre class="codigo-java">
public boolean necesitaCalefaccion ( ) {
    double temperaturaActual = sensor.leerTemperatura();
    return temperaturaActual < 17.0;
}
</pre>

La operación de lectura se delega en el sensor. El controlador se ocupa únicamente de decidir si la temperatura requiere activar la calefacción.

Esta distribución permite sustituir el sensor por otro componente que proporcione la misma operación, sin necesidad de modificar la decisión que realiza el controlador. También facilita las pruebas, ya que podemos proporcionar un objeto de prueba que devuelva temperaturas conocidas.

#### Acoplamiento entre clases

El **acoplamiento** expresa el grado de dependencia que existe entre dos o más componentes de un programa. Dos clases están muy acopladas cuando una conoce numerosos detalles internos de la otra o necesita modificarse cada vez que cambia su implementación.

Por el contrario, existe un acoplamiento reducido cuando las clases se comunican mediante interfaces claras y dependen únicamente de las operaciones que necesitan utilizar.

Consideremos dos formas de realizar una operación sobre un objeto:

<pre class="codigo-java">
// Acceso directo a una representación interna
pedido.precio -= descuento;
</pre>

<pre class="codigo-java">
// Solicitud de una operación a través de la interfaz
pedido.aplicarDescuento(descuento);
</pre>

La primera forma presupone que conocemos cómo se representa internamente el precio y que tenemos permiso para modificarlo. La segunda solicita al objeto que realice la operación. La clase <span class="clase">Pedido</span> puede comprobar la validez del descuento y mantener las condiciones que debe cumplir su estado.

El objetivo de reducir el acoplamiento no significa que las clases deban estar completamente aisladas. Los objetos necesitan colaborar para resolver los problemas. Lo importante es que las dependencias sean necesarias, estén bien definidas y se establezcan mediante interfaces estables.

#### Cohesión y responsabilidad

Junto con el acoplamiento, debemos considerar la **cohesión**. Este concepto expresa hasta qué punto los elementos de una clase están relacionados con una misma finalidad. Una clase tiene una cohesión elevada cuando sus atributos y métodos colaboran para desempeñar una responsabilidad bien definida.

Por ejemplo, una clase <span class="clase">CuentaBancaria</span> puede almacenar el titular y el saldo y ofrecer operaciones para ingresar, retirar y transferir dinero. Todas estas operaciones están relacionadas con la gestión de una cuenta.

En cambio, si la misma clase incorpora métodos para imprimir informes, enviar mensajes de correo, dibujar gráficos y realizar cálculos de conversión de unidades, estaría acumulando responsabilidades muy diferentes. Su mantenimiento sería más complejo y cualquier modificación podría afectar a operaciones que no están relacionadas entre sí.

Como criterio general, debemos procurar que cada clase tenga una responsabilidad clara y que la colaboración entre clases se realice mediante operaciones bien definidas. De esta forma, favorecemos una **cohesión elevada** dentro de cada clase y un **acoplamiento reducido** entre las distintas partes del programa.

<aside class="definicion">

**Delegación:** Mecanismo mediante el cual un objeto solicita a otro que realice una operación que corresponde a la responsabilidad de este último.

**Acoplamiento:** Grado de dependencia que existe entre las clases o componentes de una aplicación.

**Cohesión:** Grado de relación entre los elementos de una clase en función de la responsabilidad que desempeñan.

</aside>

<footer class="pie" id="pie">
<div class="navegacion-principal">
<a href="tema_05.html" class="anterior">Anterior</a> | 
<a href="../index.html" class="inicio">Inicio</a>
<!--a href="tema_05.html" class="siguiente">Siguiente</a-->
</div>
  
<div class="navegacion-secundaria">
<!-- Renderizar solo si existen en el tema >
<a href="../ejercicios/tema_05.html">Ejercicios</a> | 
<a href="../problemas/tema_05.html">Problemas</a-->
</div>
</footer>


[^1]: Es probable que ningún problema de los propuestos durante el curso tenga más de ocho clases por lo no exijo la creación de paquetes. Sin embargo, los IDE que utilicéis, seguramente, os propondrán automáticamente (u obligarán a) la creación de un paquete (e incluso de módulos, que no vamos a ver). Es por ello importante que sepáis cómo funcionan y los organicéis correctamente.
[^2]: Que no os confunda la etiqueta <span class="codigo">@since</span>; indica en qué versión de la biblioteca se añade un componente.