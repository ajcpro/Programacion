---
title: "Tema 05: Programación segura"
css: ["../estilos/estilo.css"]
---

# Programación segura

<a href="../pdf/temas/tema_05.pdf" target="_blank" class="boton-descarga-top">📥 PDF</a>

<nav class="menu-flotante">
<input type="checkbox" id="menu-toggle" class="menu-checkbox">
<label for="menu-toggle" class="menu-boton">☰</label>
<div class="menu-contenido">
<h3>Contenido</h3>
<ul>
<li><a href="#introducción">Introducción</a></li>
<li><a href="#programación-defensiva">Programación defensiva</a>
<ul>
<li><a href="#factores-de-calidad">Factores de calidad</a></li>
<li><a href="#errores-de-sintaxis-lógicos-y-en-tiempo-de-ejecución">Errores de sintaxis, lógicos y en tiempo de ejecución</a></li>
<li><a href="#principios-de-la-programación-defensiva">Principios de la programación defensiva</a></li>
<li><a href="#validación-en-constructores-y-transformadores">Validación en constructores y transformadores</a></li>
<li><a href="#el-principio-de-falla-rápida-fail-fast">El principio de falla rápida (Fail-Fast)</a></li>
</ul>
</li>
<li><a href="#aserciones-y-verificación-de-invariantes">Aserciones y verificación de invariantes</a>
<ul>
<li><a href="#uso-de-assert">Uso de assert</a></li>
<li><a href="#aserciones-frente-a-validación">Aserciones frente a validación</a></li>
<li><a href="#regla-de-no-efecto-lateral">Regla de no-efecto lateral</a></li>
</ul>
</li>
<li><a href="#mecanismo-de-gestión-de-excepciones">Mecanismo de gestión de excepciones</a>
<ul>
<li><a href="#errores-de-la-máquina-frente-a-excepciones">Errores de la máquina frente a excepciones</a></li>
<li><a href="#el-bloque-try-catch">El bloque try-catch</a></li>
<li><a href="#gestión-de-múltiples-excepciones">Gestión de múltiples excepciones</a></li>
<li><a href="#la-cláusula-finally">La cláusula finally</a></li>
</ul>
</li>
<li><a href="#lanzamiento-explícito-de-excepciones">Lanzamiento explícito de excepciones</a>
<ul>
<li><a href="#la-instrucción-throw">La instrucción throw</a></li>
<li><a href="#excepciones-habituales">Excepciones habituales</a></li>
<li><a href="#mensajes-de-error-descriptivos">Mensajes de error descriptivos</a></li>
</ul>
</li>
<li><a href="#buenas-prácticas-y-depuración">Buenas prácticas y depuración</a>
<ul>
<li><a href="#bloques-catch-vacíos">Bloques catch vacíos</a></li>
<li><a href="#lectura-y-análisis-de-la-pila">Lectura y análisis de la pila</a></li>
</ul>
</li>
</ul>
<a href="#pie">Navegación</a>
</div>
</nav>

<section class="objetivos">
<h2>Objetivos</h2>

* Comprender la importancia de la robustez en el software
* Conocer la programación defensiva.
* Diferenciar errores de sintaxis, lógicos y los que se producen durante la ejecución.
* Identificar condiciones antes de crear un objeto o modificar su estado.
* Aplicar el principio de falla rápida.
* Comprender el papel de las aserciones.
* Distinguir las aserciones de la validación y gestión de excepciones.
* Conocer el mecanismo de gestión de excepciones
* Identificar las excepciones de Java y su relación con los objetos.
* Utilizar los bloques try-catch-finally.
* Lanzar excepciones en Java.
* Seleccionar excepciones habituales de Java
* Proporcionar mensajes descriptivos.
* Interpretar la traza de la pila para localizar el origen de un error.

</section>

<section class="toc">
<h2>Contenido</h2>

* [Introducción](#introducción)
* [Programación defensiva](#programación-defensiva)
    * [Factores de calidad](#factores-de-calidad)
    * [Errores de sintaxis, lógicos y en tiempo de ejecución](#errores-de-sintaxis-lógicos-y-en-tiempo-de-ejecución)
    * [Principios de la programación defensiva](#principios-de-la-programación-defensiva)
    * [Validación en constructores y transformadores](#validación-en-constructores-y-transformadores)
    * [El principio de falla rápida (Fail-Fast)](#el-principio-de-falla-rápida-fail-fast)
* [Aserciones y verificación de invariantes](#aserciones-y-verificación-de-invariantes)
    * [Uso de assert](#uso-de-assert)
    * [Aserciones frente a validación](#aserciones-frente-a-validación)
    * [Regla de no-efecto lateral](#regla-de-no-efecto-lateral)
* [Mecanismo de gestión de excepciones](#mecanismo-de-gestión-de-excepciones)
    * [Errores de la máquina frente a excepciones](#errores-de-la-máquina-frente-a-excepciones)
    * [El bloque try-catch](#el-bloque-try-catch)
    * [Gestión de múltiples excepciones](#gestión-de-múltiples-excepciones)
    * [La cláusula finally](#la-cláusula-finally)
* [Lanzamiento explícito de excepciones](#lanzamiento-explícito-de-excepciones)
    * [La instrucción throw](#la-instrucción-throw)
    * [Excepciones habituales](#excepciones-habituales)
    * [Mensajes de error descriptivos](#mensajes-de-error-descriptivos)
* [Buenas prácticas y depuración](#buenas-prácticas-y-depuración)
    * [Bloques catch vacíos](#bloques-catch-vacíos)
    * [Lectura y análisis de la pila](#lectura-y-análisis-de-la-pila)

</section>

## Introducción

A lo largo de los temas anteriores hemos aprendido a construir programas que resuelven problemas mediante algoritmos, estructuras de control y clases cuyos objetos almacenan información y ofrecen operaciones. Sin embargo, que un programa compile y produzca el resultado esperado para unos datos concretos no significa necesariamente que sea correcto en todas las situaciones. En el mundo real, un programa rara vez opera en un entorno ideal o perfectamente controlado. Las aplicaciones están expuestas de forma continua a factores de incertidumbre: datos introducidos incorrectamente por los usuarios, archivos ausentes o corruptos, fallos en las comunicaciones de red o valores numéricos fuera de los rangos permitidos.

Un programa debe hacer algo más que resolver correctamente los casos habituales: también debe **comportarse de forma controlada cuando las condiciones no son las esperadas**. Por ejemplo, una cuenta bancaria no debería admitir un ingreso negativo, un rectángulo no debería crearse con dimensiones incompatibles con el modelo que hemos definido y una operación de retirada no debería dejar un saldo negativo si esa situación está prohibida.

La **programación segura**, en el sentido que abordamos en esta unidad, se ocupa de desarrollar programas que previenen situaciones anómalas, detectan las incoherencias y responden a ellas de una manera adecuada. Para conseguirlo utilizaremos distintas técnicas: validación de datos y estados, aserciones para comprobar nuestras propias suposiciones y excepciones para comunicar y gestionar situaciones que impiden continuar una operación con normalidad.

Es importante distinguir desde el principio dos objetivos relacionados, pero diferentes. La **corrección** indica que el programa realiza las operaciones adecuadas y satisface las especificaciones del problema. La **robustez** expresa su capacidad para controlar situaciones anómalas sin producir resultados incoherentes ni continuar ejecutándose como si nada hubiera sucedido.

## Programación defensiva

La programación defensiva consiste en diseñar e implementar el software teniendo en cuenta que las condiciones de uso no siempre serán las ideales. No debemos suponer que todos los datos recibidos son correctos, que las operaciones solicitadas siempre son posibles ni que los objetos conservarán necesariamente un estado válido si no establecemos mecanismos para protegerlos.

Esta forma de trabajar implica anticipar las situaciones que pueden provocar un comportamiento incorrecto y establecer comprobaciones en los puntos adecuados. No se trata de llenar el programa de condiciones sin criterio, sino de identificar qué requisitos deben cumplirse para que cada operación tenga sentido y garantizar que se respetan.

### Factores de calidad

La calidad de un programa no depende únicamente de que resuelva el problema para el que ha sido creado. También debemos considerar cómo se comporta ante situaciones imprevistas, si resulta comprensible, si puede modificarse sin introducir nuevos errores y si utiliza los recursos de forma razonable. Entre los factores más relevantes podemos destacar los siguientes:

<table>
<tr><th>Factor</th><th>Descripción</th></tr>
<tr><td><b>Corrección</b></td><td>El programa satisface las especificaciones y produce los resultados esperados para los datos de entrada válidos.</td></tr>
<tr><td><b>Robustez</b></td><td>El programa detecta y controla las situaciones anómalas (como que un usuario introduzca texto en un campo numérico), evitando que provoquen estados incoherentes o resultados inesperados (no se detiene o deja datos corruptos en memoria).</td></tr>
<tr><td><b>Fiabilidad</b></td><td>El programa mantiene un comportamiento consistente durante su funcionamiento y puede realizar la tarea prevista de forma continuada.</td></tr>
<tr><td><b>Mantenibilidad (o extensibilidad)</b></td><td>El código puede comprenderse, corregirse y ampliarse sin que cada modificación implique rehacer partes importantes del programa.</td></tr>
<tr><td><b>Eficiencia</b></td><td>El programa utiliza de forma adecuada el tiempo de ejecución y los recursos de memoria y procesamiento.</td></tr>
<tr><td><b>Usabilidad</b></td><td>La aplicación permite que sus usuarios comprendan cómo utilizarla y reciban información adecuada sobre el resultado de sus operaciones.</td></tr>
</table>

Estos factores pueden influir unos sobre otros. Por ejemplo, incorporar numerosas comprobaciones puede mejorar la robustez, pero también aumentar el tamaño del código y el coste de ejecución. Por ello, debemos seleccionar las comprobaciones necesarias y situarlas donde aporten valor. Una validación correctamente diseñada evita errores posteriores y, a menudo, simplifica el resto de la implementación.

### Errores de sintaxis, lógicos y en tiempo de ejecución

Durante el desarrollo de un programa podemos encontrar errores de distinta naturaleza. Aunque todos ellos pueden impedir que la aplicación funcione como esperamos, no se detectan del mismo modo ni requieren las mismas técnicas para corregirlos.

**Errores de sintaxis.** Se producen cuando el código fuente no respeta las reglas gramaticales del lenguaje. Pueden deberse a la ausencia de un punto y coma, a un paréntesis sin cerrar, a una palabra reservada mal escrita o a una declaración que no cumple las reglas de Java. El compilador detecta estos errores y no permite generar el programa ejecutable mientras permanezcan sin corregir. Aunque pueden resultar frustrantes durtante el aprendizaje, son los más sencillos de arreglar porque el compilador indica la línea y la causa del problema.

**Errores lógicos.** Se producen cuando el programa está escrito correctamente desde el punto de vista sintáctico, pero el algoritmo no resuelve el problema como se pretendía. Por ejemplo, utilizar una suma en lugar de una resta o plantear incorrectamente la condición de un <span class="palabra">if</span> puede provocar que el programa compile y se ejecute, pero genere un resultado equivocado. Estos errores suelen localizarse mediante pruebas[^1], trazas y revisión de la lógica.

**Errores en tiempo de ejecución (*runtime errors*).** Se producen cuando el programa ha compilado con éxito, mientras está funcionando. Pueden aparecer al realizar una operación no permitida, utilizar una referencia nula, convertir una cadena que no representa un número o dividir un entero entre cero. En determinadas situaciones el lenguaje o la biblioteca detectan el problema y generan una excepción que interrumpe el flujo normal de ejecución.

<table>
<tr><th>Tipo de error</th><th>Cuándo se detecta</th><th>Ejemplo</th></tr>
<tr><td>Sintaxis</td><td>Durante la compilación.</td><td>Olvidar el punto y coma al terminar una sentencia.</td></tr>
<tr><td>Lógico</td><td>Al comprobar el resultado del programa.</td><td>Calcular el área de un rectángulo sumando la base y la altura.</td></tr>
<tr><td>Tiempo de ejecución</td><td>Mientras se ejecuta el programa.</td><td>Dividir un entero entre cero.</td></tr>
</table>

No debemos confundir un error lógico con una excepción. En el primer caso, el programa realiza una operación válida para Java, pero esa operación no corresponde a la solución del problema. En el segundo, durante la ejecución se produce una situación que el lenguaje o la biblioteca reconocen como anómala y que puede interrumpir la operación en curso.

### Principios de la programación defensiva

La programación defensiva traslada la seguridad al código fuente. Se apoya en una serie de principios que ayudan a reducir los errores y a evitar que una situación anómala se propague por distintas partes de la aplicación.

**Comprobar las condiciones de entrada.** Los parámetros que recibe un método constituyen una de las principales vías por las que puede introducirse un valor incompatible con la operación. Antes de utilizarlos, debemos comprobar que cumplen las condiciones necesarias: que una cantidad sea positiva, que una referencia no sea nula o que una posición se encuentre dentro del intervalo permitido, por ejemplo.

**Mantener un estado válido.** Un objeto debe conservar las condiciones que definen su coherencia. Si un bono de transporte, por ejemplo no admite un número de viajes disponibles negativo, todos los métodos que modifican su estado deben respetar esa condición. No basta con comprobarla al crear el objeto: también debe mantenerse durante toda su vida útil.

**Comprobar antes de modificar.** Cuando una operación puede fallar, las comprobaciones deben realizarse antes de alterar el estado del objeto. Así evitamos que una operación incompleta deje la instancia en una situación intermedia o inconsistente.

**Informar de la causa del fallo.** Cuando no sea posible realizar una operación, el programa debe proporcionar información suficiente para comprender qué condición no se ha cumplido. Un mensaje como «Error» resulta poco útil; otro que indique que el número de viajes debe ser positivo permite localizar el problema y corregirlo.

**No ocultar los errores.** Continuar la ejecución ignorando una situación anómala puede provocar errores posteriores más difíciles de localizar. Si el método no puede resolver el problema, deberá comunicarlo al código que lo invocó mediante el mecanismo adecuado.

Estos principios no sustituyen al diseño del algoritmo ni a las pruebas. Los complementan, estableciendo límites claros sobre los datos que acepta una operación y las condiciones que deben conservarse durante su ejecución.

### Validación en constructores y transformadores

En la programación orientada a objetos, los constructores y los métodos transformadores son puntos especialmente importantes para aplicar programación defensiva. Los primeros establecen el estado inicial de una instancia; los segundos modifican su estado durante la ejecución. En ambos casos debemos comprobar que los valores recibidos permiten mantener un objeto coherente.

Supongamos que deseamos implementar una clase <span class="clase">Rectangulo</span> cuyas dimensiones deben ser estrictamente positivas. La validación debe realizarse en el constructor, porque no tendría sentido crear un objeto que ya incumpliera las condiciones de nuestro modelo:

<pre class="codigo-java">
public class Rectangulo {
    private double base;
    private double altura;

    Rectangulo ( double base, double altura ) {
        if ( base <= 0 || altura <= 0 ) {
            throw new IllegalArgumentException(
                "La base y la altura deben ser positivas");
        }
        this.base = base;
        this.altura = altura;
    }
}
</pre>

La comprobación se realiza antes de asignar los valores a los atributos. Si alguno de ellos no es válido, se comunica el problema y no se completa la construcción de la instancia. Más adelante estudiaremos el mecanismo utilizado para comunicar este tipo de situaciones; por ahora, vamos a suponer que ese **throw** que incorpora el código actúa de foma similar a <span class="palabra">return</span> significando que la validación impide asignar al objeto un estado que nuestra clase considera incorrecto.

El mismo criterio debe aplicarse a los métodos transformadores. Imaginemos una cuenta bancaria que no admite ingresos negativos o iguales a cero:

<pre class="codigo-java">
public void ingresar ( double cantidad ) {
    if ( cantidad <= 0 ) {
        throw new IllegalArgumentException(
            "La cantidad que se ingresa debe ser positiva");
    }
    saldo += cantidad;
}
</pre>

La cantidad se comprueba antes de modificar el atributo <span class="campo">saldo</span>. De esta manera, si el argumento no es válido, el objeto mantiene el mismo estado que tenía antes de invocar el método.

También debemos comprobar las condiciones relacionadas con el estado actual de la instancia. Para retirar dinero de una cuenta no basta con que la cantidad sea positiva: además, debe existir saldo suficiente. En este caso, el argumento puede ser válido por sí mismo, pero la operación no puede realizarse debido al estado de la cuenta.

<pre class="codigo-java">
public void retirar ( double cantidad ) {
    if ( cantidad <= 0 ) {
        throw new IllegalArgumentException(
            "La cantidad que se retira debe ser positiva");
    }
    if (cantidad > saldo) {
        throw new IllegalStateException(
            "No hay saldo suficiente para realizar la retirada");
    }
    saldo -= cantidad;
}
</pre>

Observemos que en el ejemplo se utilizan dos tipos diferentes de excepción. <span class="clase">IllegalArgumentException</span> indica que el valor recibido como argumento no cumple las condiciones exigidas por el método. <span class="clase">IllegalStateException</span> indica que, aunque los argumentos son válidos, el estado actual del objeto no permite realizar la operación solicitada.

En ambos casos, la operación se interrumpe antes de modificar el saldo. Esta precaución es fundamental: una vez superadas las comprobaciones, el resto del método puede ejecutarse suponiendo que se cumplen las condiciones necesarias.

### El principio de falla rápida (*Fail-Fast*)

A pesar de que asignar valores por defecto (como 0) permite evitar que un objeto nazca roto, en muchos escenarios la estrategia más segura ante un dato inválido consiste en aplicar el principio de **falla rápida** (*Fail-Fast*). Este principio establece que, cuando se detecta una situación que impide realizar una operación correctamente, debemos comunicarla tan pronto como sea posible, en lugar de permitir que el programa continúe trabajando con datos o estados incorrectos.

La finalidad de este principio es localizar el origen del problema. Si aceptamos un dato inválido y lo utilizamos en distintas operaciones, el error puede propagarse (efecto dominó) y manifestarse mucho más adelante, cuando resulte difícil identificar qué lo provocó. En cambio, si comprobamos el dato en el punto de entrada y rechazamos inmediatamente el valor incorrecto, la causa queda localizada.

Consideremos un método que recibe una cantidad y modifica un saldo. Una implementación poco adecuada podría realizar primero una parte de la operación y comprobar después si la cantidad era válida. Si la comprobación falla, el objeto podría haber quedado ya modificado. Una implementación defensiva comprueba todas las precondiciones al principio y solo modifica el estado cuando sabe que puede completar la operación.

El principio de falla rápida no significa que el programa deba finalizar siempre que encuentre un dato incorrecto. Significa que la operación afectada debe detenerse en el momento en que se detecta la condición inválida y comunicar el motivo. El código que invocó al método podrá decidir si informa al usuario, solicita otro dato, realiza una operación alternativa o termina el proceso.

Por tanto, **fallar rápidamente es preferible a continuar silenciosamente en un estado incorrecto**. Esta idea será especialmente importante al utilizar excepciones, porque permiten interrumpir el método donde aparece el problema y trasladar su tratamiento al código que pueda tomar una decisión adecuada.

## Aserciones y verificación de invariantes

La validación de argumentos permite proteger los objetos frente a datos incorrectos o a solicitudes que no pueden atenderse. Sin embargo, existe otro tipo de comprobación que no está dirigida al usuario ni a los datos de entrada, sino a verificar que nuestro propio código mantiene las condiciones lógicas que deberían cumplirse durante la ejecución.

Una **invariante** es una condición que debe mantenerse verdadera durante una parte determinada de la ejecución o a lo largo de la vida de un objeto. Por ejemplo, si el diseño de una clase establece que el saldo de una cuenta nunca puede ser negativo, esa condición constituye una invariante que podemos comprobar en determinados puntos del programa. Si en algún momento dicha condición se evalúa como falsa, no nos encontramos ante un mal uso por parte del usuario, sino ante un error del programador en el diseño de la lógica del algoritmo.

Una **aserción** (*assertion*) es una expresión lógica que el programador asume como incondicionalmente verdadera en un punto determinado del programa. Se utiliza para comprobar una suposición sobre el estado interno (invariante) o el resultado de una operación. Si la expresión resulta falsa, significa que se ha incumplido una condición que, según el diseño, nunca debería fallar en un programa correcto.

El propósito primario de la aserción es adherirse al principio de Falla Rápida (Fail-Fast) durante la fase de construcción y prueba del software. Si la condición declarada en la aserción resulta ser falsa cuando el programa se ejecuta, el sistema ha entrado en un estado inconsistente y aborta la ejecución de inmediato.

De este modo, las aserciones actúan como «auditores internos» o puntos de inspección integrados dentro del propio código fuente. Al detener el programa en el instante preciso en que se vulnera la invariante, se evita que el estado corrupto se propague silenciosamente por el sistema, permitiendo al programador identificar el origen exacto del error.

### Uso de assert

Java proporciona la palabra reservada <span class="palabra">assert</span> para expresar estas comprobaciones. Su forma más sencilla consiste en escribir la palabra reservada seguida de una expresión lógica:

<pre class="codigo-java">
assert condicion;
</pre>

También podemos añadir un mensaje que indique qué suposición ha fallado:

<pre class="codigo-java">
assert condicion : mensaje;
</pre>

La expresión debe producir un valor lógico. Si es verdadera, la ejecución continúa normalmente. Si es falsa y las aserciones están habilitadas, se produce un error de aserción (<span class="clase">AssertionError</span>) y se interrumpe el flujo normal de ejecución.

Podemos representar ambas formas mediante la siguiente plantilla sintáctica:

<div class="plantilla-sintactica">
<div class="produccion">
<div class="produccion-encabezado">StatementWithoutTrailingSubstatement:</div>
<div class="produccion-alternativas">
Block<br>
EmptyStatement<br>
ExpressionStatement<br>
AssertStatement<br>
SwitchStatement<br>
BreakStatement<br>
YieldStatement
</div>
</div>
<div class="produccion">
<div class="produccion-encabezado">AssertStatement:</div>
<div class="produccion-alternativas">
<span class="terminal">assert</span> <span class="produccion-palabra">Expression</span> <span class="terminal">;</span><br>
<span class="terminal">assert</span> <span class="produccion-palabra">Expression</span> <span class="terminal">:</span> <span class="produccion-palabra">Expression</span> <span class="terminal">;</span>
</div>
</div>
</div>

El segundo formato permite proporcionar información adicional sobre la condición que se está comprobando. Lo habitual es utilizar una cadena de texto que ayude a localizar la incoherencia.

Veamos un ejemplo sencillo en el que una clase <span class="clase">CuentaBancaria</span> comprueba que el saldo sigue siendo no negativo después de realizar una transferencia:

<pre class="codigo-java">
public void transferir ( CuentaBancaria destino, double cantidad ) {
    if ( destino == null ) {
        throw new IllegalArgumentException(
            "La cuenta destino no puede ser null");
    }
    if ( cantidad <= 0 ) {
        throw new IllegalArgumentException(
            "La cantidad debe ser positiva");
    }
    if ( cantidad > saldo ) {
        throw new IllegalStateException(
            "Saldo insuficiente");
    }

    double saldoTotal = saldo + destino.getSaldo();
    saldo -= cantidad;
    destino.ingresar(cantidad);

    assert Math.abs(saldoTotal -
        (saldo + destino.getSaldo())) < 0.0001
        : "El saldo total ha cambiado durante la transferencia";
}
</pre>

La comprobación final verifica que la suma de los saldos de ambas cuentas se mantiene después de la transferencia. La condición no está destinada a validar los argumentos ni a decidir si la operación solicitada es admisible: sirve para verificar que la implementación ha conservado una propiedad que debería mantenerse siempre.

Las aserciones están desactivadas por defecto en la JVM. Para utilizarlas durante las pruebas debemos habilitarlas al ejecutar el programa mediante la opción <span class="codigo">-ea</span> (*enable assertions*). Por ejemplo:

<pre class="codigo-fuente">
java -ea CuentaBancaria
</pre>

Si ejecutamos el programa sin esta opción, las instrucciones `assert` no se evalúan. Por este motivo, nunca debemos utilizar una aserción para realizar una operación necesaria para el funcionamiento normal del programa ni para validar datos que proceden del usuario.

### Aserciones frente a validación

Uno de los errores conceptuales más frecuentes durante el aprendizaje consiste en confundir el uso de la validación defensiva (estructuras if con excepciones o mensajes de error) con el uso de las aserciones. Aunque ambas técnicas realizan comprobaciones, su finalidad es diferente. La validación protege el programa frente a datos o solicitudes que pueden ser incorrectos durante su utilización normal. La aserción, en cambio, comprueba que una suposición interna del desarrollador se mantiene y que la implementación respeta las propiedades establecidas durante el diseño.

Podemos resumir esta diferencia de la siguiente manera:

<table>
<tr><th>Criterio</th><th>Validación</th><th>Aserción</th></tr>
<tr><td><b>Qué comprueba</b></td><td>Argumentos, datos externos y condiciones necesarias para realizar una operación.</td><td>Suposiciones e invariantes internas del programa.</td></tr>
<tr><td><b>De quién protege</b></td><td>Del uso incorrecto o de circunstancias que pueden presentarse durante la ejecución.</td><td>De defectos en la implementación y de errores de razonamiento del desarrollador.</td></tr>
<tr><td><b>Qué sucede si falla</b></td><td>Se informa del incumplimiento y se impide realizar la operación.</td><td>Se señala que el programa se encuentra en un estado que no debería producirse.</td></tr>
<tr><td><b>Cuándo debe utilizarse</b></td><td>Siempre que el dato o la condición de entrada deba comprobarse.</td><td>Durante el desarrollo y las pruebas para verificar propiedades internas.</td></tr>
<tr><td><b>Activación</b></td><td>Forma parte del funcionamiento normal del programa.</td><td>Puede desactivarse en la ejecución de producción si no se habilita mediante la JVM.</td></tr>
</table>

Supongamos que un método recibe una cantidad que debe ser positiva. Esa condición forma parte del contrato de uso del método, por lo que deberá comprobarse siempre mediante una validación. En cambio, que el saldo de una cuenta permanezca no negativo después de una operación correctamente ejecutada puede comprobarse mediante una aserción, porque es una propiedad que el propio programa debe garantizar.

No debemos sustituir una validación por una aserción. Si una condición es necesaria para impedir que el programa acepte datos incorrectos, debe comprobarse mediante código ordinario, independientemente de que las aserciones estén activadas o no.

### Regla de no-efecto lateral

Recordemos que un efecto lateral ocurre cuando la evaluación de una expresión modifica el estado de las variables en memoria o ejecuta operaciones de entrada/salida. Dado que la evaluación de una aserción debe limitarse a comprobar una condición, **una expresión utilizada en <span class="palabra">assert</span> no debe modificar el estado del programa ni realizar operaciones**.

Una expresión como la siguiente es adecuada porque únicamente consulta el valor de una variable:

<pre class="codigo-java">
assert saldo >= 0;
</pre>

En cambio, no debemos introducir en una aserción una operación que modifique una instancia o una variable. Por ejemplo, la siguiente expresión incrementa <span cklass="variable">contador</span> como parte de su evaluación:

<pre class="codigo-java">
assert contador++ > 0;
</pre>

Esta instrucción es incorrecta como mecanismo de comprobación, porque modifica <span cklass="variable">contador</span>. Si las aserciones están desactivadas, el incremento no se ejecutará y el comportamiento del programa será diferente. Una operación necesaria nunca debe depender de que una aserción se encuentre habilitada.

La forma correcta consiste en realizar primero la operación y comprobar después el resultado o la propiedad que nos interesa:

<pre class="codigo-java">
contador++;
assert contador > 0 : "El contador debería ser positivo";
</pre>

La modificación se realiza siempre, independientemente de la activación de las aserciones. La instrucción <span class="palabra">assert</span> se limita a verificar que el resultado coincide con lo que esperábamos.

## Mecanismo de gestión de excepciones

Las comprobaciones y las aserciones permiten anticipar muchos problemas, pero no siempre es posible evitar todas las situaciones anómalas. Algunas se producen durante la ejecución como consecuencia de los valores utilizados, del estado de los objetos o de operaciones realizadas por el entorno de ejecución.

El modelo clásico para informar de que se ha producido un error es la devolución de un diagnóstico. Por ejemplo, el método puede ser implementado como una función booleana que devuelva verdadero solo si la operación se ha realizado con éxito:

<pre class="codigo-java">
public boolean ingresar ( double cantidad ) {
    if ( cantidad <= 0 ) {
        return false;
    }
    saldo += cantidad;
    return true;
}
</pre>

La salida de la función deberá ser comprobada por el método que la invocó:

<pre class="codigo-java">
if ( ! objeto.metodo(parametros) ) {
    // tratar error
} else {
    // código normal
}
</pre>

Este enfoque tradicional presenta dos inconvenientes graves:

1. Enmarañamiento del código: Obliga a intercalar continuas comprobaciones tras cada invocación a un método, mezclando y oscureciendo la lógica principal del programa con el código de tratamiento de errores.
2. Propagación manual laboriosa: Cuando el error ocurre en un método situado en un nivel profundo de la pila de llamadas, cada subprograma intermedio debe recibir el código de error y volver a retornarlo de forma manual hacia el invocador superior, complicando drásticamente el mantenimiento del software.

En lenguajes modernos, especialemten los que soportan la programación orientada a objetos, el mecanismo habitual para comunicar estas situaciones es el uso de [excepciones](https://es.wikipedia.org/wiki/Manejo_de_excepciones). De forma general, una excepción representa una circunstancia anómala que interrumpe el desarrollo normal de una operación y que puede ser comunicada al código que la invocó para que decida cómo actuar. El objetivo primario de la gestión de excepciones es separar limpiamente la secuencia de ejecución normal de la lógica de recuperación de errores, permitiendo que la aplicación responda a los fallos de forma transparente, controlada y elegante, sin colapsar.

En Java, las excepciones se representan mediante **objetos creados a partir de clases de excepción**. Estos objetos contienen información acerca de la situación que se ha producido y pueden acompañarse de un mensaje explicativo. Por tanto, una excepción no es simplemente un texto que se muestra por pantalla: es un objeto que se crea, se lanza y puede ser recibido por el código encargado de tratarla.

Cuando se produce una excepción, el método en ejecución deja de realizar las instrucciones que quedaban pendientes en su flujo normal y el control se transfiere al mecanismo de gestión correspondiente. Si el método que la ha provocado no la trata, la excepción puede propagarse hacia los métodos que lo han invocado hasta encontrar un bloque capaz de gestionarla. Si no existe ninguno, la JVM muestra la información de la excepción y termina la ejecución del hilo.

### Errores de la máquina frente a excepciones

En Java encontraremos distintas situaciones anómalas, pero conviene distinguir desde el principio entre los errores graves relacionados con el funcionamiento de la máquina virtual y las excepciones que representan situaciones que una aplicación puede detectar y, en determinados casos, gestionar. Los nombres **Error** y **Excepcion** identifican clases de la biblioteca de Java utilizadas para representar estas dos categorías de situaciones.

Los objetos del tipo **Error** representan problemas graves que afectan a la JVM o al entorno de ejecución. Suelen corresponder a situaciones para las que una aplicación ordinaria no puede ofrecer una recuperación fiable. Algunos ejemplos son <span class="clase">OutOfMemoryError</span>, cuando la máquina virtual no puede disponer de la memoria necesaria, y <span class="clase">StackOverflowError</span>, cuando se agota el espacio disponible para la pila de ejecución. No es habitual que una aplicación intente capturar este tipo de errores para continuar como si nada hubiera sucedido.

Los objetos del tipo **Exception** representan situaciones anómalas que se producen durante la ejecución de las operaciones del programa. Algunas pueden deberse a argumentos incorrectos, a un estado inadecuado de un objeto o a una operación que no puede completarse. En estos casos, el programa puede disponer de información suficiente para comunicar el problema y decidir si debe solicitar nuevos datos, cancelar una operación o mostrar un mensaje.

En esta unidad trabajaremos con excepciones de ejecución (*runtime*), como <span class="clase">IllegalArgumentException</span> o <span class="clase">ArithmeticException</span>. Estas son clases concretas de excepción que podemos instanciar y lanzar directamente, suficientes para estudiar el mecanismo tratamiento de excepciones del lenguaje.

<table>
<tr><th>Tipo</th><th>Significado</th><th>Ejemplos</th><th>Tratamiento habitual</th></tr>
<tr><td><b>Error</b></td><td>Problema grave relacionado con la JVM o el entorno de ejecución.</td><td><span class="codigo">OutOfMemoryError</span>, <span class="codigo">StackOverflowError</span>.</td><td>No suele ser posible recuperarse de forma segura desde la aplicación.</td></tr>
<tr><td><b>Excepción</b></td><td>Situación anómala que afecta a una operación del programa.</td><td><span class="codigo">IllegalArgumentException</span>, <span class="codigo">IllegalStateException</span>, <span class="codigo">ArithmeticException</span>.</td><td>Puede comunicarse y gestionarse cuando existe una respuesta adecuada.</td></tr>
</table>

No debemos interpretar que todas las excepciones tienen que capturarse. En ocasiones, el método que detecta el problema no dispone de información suficiente para decidir qué debe hacer. En ese caso resulta preferible comunicar la excepción y permitir que se propague hasta una parte del programa que pueda tratarla correctamente.

### El bloque try-catch

El mecanismo habitual para tratar una excepción en Java utiliza una estructura formada por un bloque <span class="palabra">try</span> y uno o varios bloques <span class="palabra">catch</span>, que denominamos **bloque try-catch** (manejador de excepciones o exception handler*).

El bloque <span class="palabra">try</span> contiene las instrucciones que pueden provocar una excepción. Si durante su ejecución no se produce ninguna, el programa continúa después de la estructura. Si se produce una excepción, la ejecución se detiene de inmediato y las sentencias restantes ubicadas dentro del bloque <span class="palabra">try</span> son omitidas. Si la excepción es compatible con el tipo indicado en un bloque <span class="palabra">catch</span>, se ejecutan las instrucciones de tratamiento correspondientes.

Una metáfora empleada en la literatura[^2] compara la cláusula **try-catch** con un entrenador de gimnasia que le dice al atleta: «Intenta (*try*) este ejercicio en el que no te sientes seguro; si caes, yo te atrapo (*catch*)».

La forma general de esta estructura es la siguiente:

<pre class="codigo-java">
try {
    // Instrucciones que pueden producir una excepción
} catch ( TipoExcepcion identificador ) {
    // Instrucciones para tratar la excepción
}
</pre>

Su estructura sintáctica puede representarse de forma esquemática mediante la siguiente plantilla:

<div class="plantilla-sintactica">
<div class="produccion">
<div class="produccion-encabezado">StatementWithoutTrailingSubstatement:</div>
<div class="produccion-alternativas">
Block<br>
EmptyStatement<br>
ExpressionStatement<br>
AssertStatement<br>
SwitchStatement<br>
BreakStatement<br>
TryStatement<br>
YieldStatement
</div>
</div>
<div class="produccion">
<div class="produccion-encabezado">TryStatement:</div>
<div class="produccion-alternativas">
<span class="terminal">try</span> Block Catches
</div>
</div>
<div class="produccion">
<div class="produccion-encabezado">Catches:</div>
<div class="produccion-alternativas">
CatchClause
</div>
</div>
<div class="produccion">
<div class="produccion-encabezado">CatchClause:</div>
<div class="produccion-alternativas">
<span class="terminal">catch</span> <span class="terminal">(</span> CatchFormalParameter <span class="terminal">)</span> Block
</div>
</div>
<div class="produccion">
<div class="produccion-encabezado">CatchFormalParameter:</div>
<div class="produccion-alternativas">
CatchType Identifier
</div>
</div>
<div class="produccion">
<div class="produccion-encabezado">CatchType:</div>
<div class="produccion-alternativas">
ClassType
</div>
</div>
</div>

Consideremos el caso de una división entre dos números enteros. Si el divisor es cero, Java genera una excepción de tipo <span class="clase">ArithmeticException</span>. Podemos capturarla para informar de la situación y evitar que el programa termine de forma inesperada:

<pre class="codigo-java">
public class PruebaDivision {
    public static void main ( String[] args ) {
        int dividendo = 20;
        int divisor = 0;

        try {
            int resultado = dividendo / divisor;
            System.out.println("Resultado: " + resultado);
        } catch ( ArithmeticException e ) {
            System.out.println("No se puede dividir entre cero");
        }

        System.out.println("El programa continúa");
    }
}
</pre>

Cuando se ejecuta la división, se produce la excepción y se abandona el resto de instrucciones que quedan dentro del bloque <span class="palabra">try</span>. Por tanto, no se muestra el resultado. A continuación se ejecuta el bloque <span class="palabra">catch</span>, que recibe el objeto de excepción mediante la variable <span class="variable">e</span> y muestra un mensaje. Una vez finalizado el tratamiento, el programa continúa después de la estructura **try-catch**.

Si el divisor tuviera un valor distinto de cero, no se ejecutaría el bloque <span class="palabra">catch</span>: la división se realizaría con normalidad y el programa continuaría después del bloque **try-catch**.

Debemos destacar que el bloque <span class="palabra">catch</span> recibe una **referencia al objeto de excepción**. Esto permite consultar la información que contiene, utilizar sus métodos y mostrar un mensaje más preciso que el que podríamos escribir sin conocer el motivo concreto del fallo.

### Gestión de múltiples excepciones

En aplicaciones reales, una misma operación puede estar expuesta a diferentes situaciones anómalas. Por ejemplo, al convertir una cadena en un número entero, podemos encontrarnos con un texto que no represente un número válido. También podemos realizar posteriormente una operación aritmética que no sea posible.

Java permite definir varios bloques <span class="palabra">catch</span> asociados a un mismo <span class="palabra">try</span>. Cuando se produce una excepción dentro del try, la JVM inspecciona secuencialmente cada uno de ellos seleccionando aquél que especifica el tipo de excepción que se ha producido:

<pre class="codigo-java">
try {
    int numero = Integer.parseInt(texto);
    int resultado = 100 / numero;
    System.out.println(resultado);
} catch ( NumberFormatException e ) {
    System.out.println("El texto no representa un entero");
} catch ( ArithmeticException e ) {
    System.out.println("El divisor no puede ser cero");
}
</pre>

Si el texto no contiene una representación válida de un entero, se ejecutará el primer bloque <span class="palabra">catch</span>. Si el texto representa el valor cero, la conversión se realizará correctamente, pero la división provocará una <span class="clase">ArithmeticException</span> y se ejecutará el segundo bloque. En cada caso se ejecuta el tratamiento asociado a la excepción que se ha producido.

Cuando se produce una excepción dentro del bloque <span class="palabra">try</span>, el resto de sus instrucciones deja de ejecutarse. Por tanto, si el primer error se produce durante la conversión, no se llegará a realizar la división. Si se produce durante la división, la conversión ya habrá finalizado correctamente.

A partir de Java 7, también es posible utilizar un único bloque <span class="palabra">catch</span> para varias clases de excepción cuando todas ellas requieren exactamente el mismo tratamiento. Para ello, los tipos se separan mediante el símbolo <span class="operador">|</span>:

<pre class="codigo-java">
try {
    int numero = Integer.parseInt(texto);
    int resultado = 100 / numero;
    System.out.println(resultado);
} catch ( NumberFormatException | ArithmeticException e ) {
    System.out.println("No ha sido posible realizar la operación");
}
</pre>

La variable <span class="variable">e</span> permite acceder al objeto de excepción que se haya producido. Esta forma resulta adecuada cuando el tratamiento que debemos realizar es el mismo con independencia de cuál de las excepciones haya ocurrido.

Conviene destacar una regla importante sobre su uso: cuando se agrupan varias excepciones en una misma cláusula, la variable de referencia <span class="variable">e</span> se considera implícitamente constante, lo que significa que no se le puede reasignar un nuevo objeto dentro del cuerpo del bloque catch.

<div class="plantilla-sintactica">
<div class="produccion">
<div class="produccion-encabezado">CatchType:</div>
<div class="produccion-alternativas">
ClassType {<span class="terminal">|</span> ClassType}
</div>
</div>
</div>

Por tanto, podemos elegir entre escribir varios bloques <span class="palabra">catch</span>, cuando necesitamos responder de forma diferente a cada situación, o utilizar un único bloque con varios tipos, cuando el tratamiento es común.

### La cláusula finally

En la gestión de recursos de una aplicación, la ocurrencia de una excepción provoca un salto abrupto en la secuencia de ejecución. Si dentro de un bloque try se ha abierto un recurso (como una conexión de red, una ventana o un archivo), una interrupción imprevista podría evitar que se ejecute la línea encargada de liberar dicho recurso, provocando una fuga de recursos (resource leak).

Además de <span class="palabra">try</span> y <span class="palabra">catch</span>, Java proporciona la cláusula <span class="palabra">finally</span>, que permite incluir un bloque de instrucciones que se ejecuta al finalizar la estructura, tanto si el bloque <span class="palabra">try</span> termina correctamente como si se produce una excepción y se ejecuta un <span class="palabra">catch</span>.

La forma general de la estructura es la siguiente:

<pre class="codigo-java">
try {
    // Instrucciones que pueden producir una excepción
} catch ( TipoExcepcion identificador ) {
    // Tratamiento de la excepción
} finally {
    // Instrucciones que deben ejecutarse al finalizar
}
</pre>

Por ejemplo:

<pre class="codigo-java">
try {
    System.out.println("Inicio de la operación");
    int resultado = 10 / divisor;
    System.out.println("Resultado: " + resultado);
} catch ( ArithmeticException e ) {
    System.out.println("No se puede dividir entre cero");
} finally {
    System.out.println("Fin del intento de operación");
}
</pre>

El mensaje del bloque <span class="palabra">finally</span> se mostrará tanto si la división se realiza correctamente como si se produce la excepción. Su finalidad no es sustituir al tratamiento del error, sino proporcionar un lugar para ejecutar instrucciones que deben realizarse al finalizar la operación.

La ejecución de <span class="palabra">finally</span> se produce incluso si el bloque <span class="palabra">try</span> o el <span class="palabra">catch</span> terminan mediante una sentencia <span class="palabra">return</span>. No obstante, no puede garantizarse en circunstancias excepcionales en las que la JVM deje de funcionar o el proceso finalice abruptamente antes de alcanzar ese bloque.

<div class="plantilla-sintactica">
<div class="produccion">
<div class="produccion-encabezado">TryStatement:</div>
<div class="produccion-alternativas">
<span class="terminal">try</span> Block Catches<br>
<span class="terminal">try</span> Block [Catches] Finally
</div>
</div>
<div class="produccion">
<div class="produccion-encabezado">Finally:</div>
<div class="produccion-alternativas">
<span class="terminal">finally</span> Block
</div>
</div>
</div>

La cláusula <span class="palabra">finally</span> resulta especialmente útil cuando necesitamos realizar tareas de limpieza, como liberar o cerrar recursos que se han utilizado durante una operación. Todavía no hemos estudiado el manejo de ficheros ni de otros recursos externos, por lo que en nuestros ejemplos nos limitaremos a observar su funcionamiento. Su utilidad será más evidente cuando abordemos esas operaciones en unidades posteriores.

## Lanzamiento explícito de excepciones

Hasta ahora hemos visto cómo capturar excepciones que puede producir Java al ejecutar determinadas operaciones. Sin embargo, la gestión de excepciones no es únicamente un mecanismo pasivo de reacción ante fallos del sistema: es también una herramienta activa de diseño. En muchas ocasiones es nuestro propio código el que detecta una condición que impide continuar con una operación. En esos casos podemos provocar explícitamente una excepción para comunicar el problema.

El lanzamiento explícito permite aplicar de forma coherente los principios de programación defensiva que estudiamos anteriormente. Un constructor puede rechazar unos valores iniciales que no cumplen las condiciones de la clase; un método transformador puede impedir una modificación incompatible con el estado actual del objeto. En ambos casos, podemos generar una excepción en el punto exacto en que detectamos la situación.

### La instrucción throw

Para lanzar una excepción utilizamos la palabra reservada <span class="palabra">throw</span>, seguida de una expresión que proporcione el objeto que deseamos lanzar. Como las excepciones se representan mediante objetos, necesitamos crear una instancia de la clase correspondiente. Para ello utilizaremos el operador <span class="palabra">new</span>, igual que cuando creamos cualquier otro objeto.

La forma habitual de lanzar una excepción en una única instrucción es:

<pre class="codigo-java">
throw new TipoExcepcion(mensaje);
</pre>

Podemos representar su forma general mediante la siguiente plantilla:

<div class="plantilla-sintactica">
<div class="produccion">
<div class="produccion-encabezado">StatementWithoutTrailingSubstatement:</div>
<div class="produccion-alternativas">
Block<br>
EmptyStatement<br>
ExpressionStatement<br>
AssertStatement<br>
SwitchStatement<br>
BreakStatement<br>
ThrowStatement<br>
TryStatement<br>
YieldStatement
</div>
</div>
<div class="produccion">
<div class="produccion-encabezado">ThrowStatement:</div>
<div class="produccion-alternativas">
<span class="terminal">throw</span> <span class="terminal">new</span> Expression </span> <span class="terminal">;</span>
</div>
</div>
</div>

Esa <span class="produccion-palabra">Expression</span> tiene que ser una instancia de una excepción que, en la práctica, consiste en instanciar un nuevo objeto del tipo de excepción del que se trate. Veamos de nuevo el método <span class="metodo">retirar</span> de una cuenta bancaria:

<pre class="codigo-java">
public void retirar ( double cantidad ) {
    if ( cantidad <= 0 ) {
        throw new IllegalArgumentException(
            "La cantidad que se retira debe ser positiva");
    }
    if ( cantidad > saldo ) {
        throw new IllegalStateException(
            "No hay saldo suficiente para realizar la retirada");
    }
    saldo -= cantidad;
}
</pre>

En la primera comprobación creamos y lanzamos un objeto de tipo <span class="clase">IllegalArgumentException</span> cuando el valor recibido no es válido. En la segunda, lanzamos un objeto <span class="clase">IllegalStateException</span> cuando la operación no puede realizarse debido al saldo disponible. Si ninguna de las dos condiciones se cumple, el método llega a la última instrucción y modifica el saldo.

Cuando se ejecuta una instrucción <span class="palabra">throw</span>, el método finaliza inmediatamente su flujo normal. Las instrucciones que aparecen después del lanzamiento no se ejecutan en esa invocación. El control pasa al mecanismo de gestión de excepciones: si existe un bloque <span class="palabra">catch</span> adecuado en el propio método, o en alguno de los métodos que lo han invocado, podrá tratarse allí. En caso contrario, la excepción seguirá propagándose hasta que sea gestionada o alcance la JVM.

Observemos que <span class="palabra">throw</span> y <span class="palabra">catch</span> desempeñan funciones distintas. La primera **lanza** el objeto que representa la situación anómala. El segundo **recibe** ese objeto y su bloque asociado contiene el código que debe ejecutarse para tratarla.

En esta unidad utilizaremos excepciones de ejecución proporcionadas por la biblioteca de Java.

### Excepciones habituales

La biblioteca de Java proporciona diferentes tipos de excepciones para representar situaciones frecuentes. En esta etapa nos interesa reconocer algunas de ellas y seleccionar la que describa con mayor precisión el problema detectado.

<table>
<tr><th>Excepción</th><th>Situación habitual</th><th>Ejemplo</th></tr>
<tr><td><b><span class="codigo">IllegalArgumentException</span></b></td><td>Un método recibe un argumento que no cumple las condiciones exigidas.</td><td>Crear un rectángulo con una dimensión negativa.</td></tr>
<tr><td><b><span class="codigo">IllegalStateException</span></b></td><td>La operación no puede realizarse debido al estado actual del objeto.</td><td>Retirar de una cuenta una cantidad superior al saldo disponible.</td></tr>
<tr><td><b><span class="codigo">NullPointerException</span></b></td><td>Se intenta utilizar una referencia que contiene <span class="literal">null</span> como si apuntara a un objeto.</td><td>Invocar <span class="metodo">length()</span> sobre una variable <span class="codigo">String</span> nula.</td></tr>
<tr><td><b><span class="codigo">ArithmeticException</span></b></td><td>Se realiza una operación aritmética no permitida.</td><td>Dividir un entero entre cero.</td></tr>
<tr><td><b><span class="codigo">NumberFormatException</span></b></td><td>Se intenta convertir una cadena cuyo contenido no representa un número válido.</td><td>Ejecutar <span class="metodo">Integer.parseInt("hola")</span>.</td></tr>
<tr><td><b><span class="codigo">IndexOutOfBoundsException</span></b></td><td>Se utiliza una posición fuera de los límites admitidos por una estructura.</td><td>Consultar una posición inexistente en una cadena.</td></tr>
</table>

No es necesario memorizar una lista extensa de excepciones. Lo importante es comprender que el tipo elegido debe expresar la naturaleza del problema. Si un argumento no cumple las condiciones del método, utilizaremos una excepción que indique que el argumento es incorrecto. Si el objeto se encuentra en un estado que impide realizar la operación, elegiremos una excepción que describa esa situación.

También debemos recordar que muchas excepciones pueden ser generadas automáticamente por Java o por los métodos de su biblioteca. Por ejemplo, <span class="clase">Integer</span><span class="operador">.</span><span class="metodo">parseInt</span> puede producir <span class="clase">NumberFormatException</span> si la cadena no representa un entero. No tenemos que crear ni lanzar esa excepción manualmente: basta con saber que puede producirse y, cuando proceda, decidir cómo tratarla.

### Mensajes de error descriptivos

Las clases de excepción permiten crear objetos con información adicional. Una de las formas más habituales de proporcionar esa información consiste en proporcionar una cadena de texto explícita al constructor:

<pre class="codigo-java">
throw new IllegalArgumentException(
    "La edad debe estar comprendida entre 0 y 120 años");
</pre>

El mensaje de error no es un simple adorno: constituye el principal canal de comunicación entre el punto donde se detecta el rechazo y la persona que depura el código o el cliente que maneja la excepción. Este mensaje queda asociado al objeto de excepción y puede recuperarse posteriormente desde el bloque <span class="palabra">catch</span>. Para ello, la clase de excepción proporciona el método <span class="metodo">getMessage</span>.

<pre class="codigo-java">
try {
    Persona persona = new Persona("Ana", -4);
} catch ( IllegalArgumentException e ) {
    System.out.println(e.getMessage());
}
</pre>

En este ejemplo, el constructor de <span class="clase">Persona</span> podría comprobar que la edad recibida no sea negativa y lanzar una <span class="clase">IllegalArgumentException</span> cuando no se cumpla la condición. El bloque <span class="palabra">catch</span> recibe la excepción y muestra el mensaje que se proporcionó al crearla.

También podemos utilizar <span class="metodo">printStackTrace</span> para mostrar la traza completa de la pila, que estudiaremos en el último apartado.

Por tanto, entre los métodos que nos interesa reconocer inicialmente se encuentran los siguientes:

<table>
<tr><th>Método</th><th>Finalidad</th></tr>
<tr><td><b><span class="metodo">getMessage()</span></b></td><td>Devuelve el mensaje descriptivo asociado a la excepción.</td></tr>
<tr><td><b><span class="metodo">printStackTrace()</span></b></td><td>Muestra información sobre la excepción y la secuencia de llamadas que condujeron hasta ella.</td></tr>
</table>

Un mensaje descriptivo debe indicar qué condición ha fallado y, cuando sea útil, qué valor ha provocado el problema. No es recomendable utilizar mensajes genéricos como «Error» o «Dato incorrecto», porque no permiten comprender qué debe corregirse.

Por ejemplo, no ofrecen la misma información los siguientes mensajes:

<pre class="codigo-fuente">
"Error"
"La cantidad debe ser positiva"
"No se puede retirar 250.0 euros: el saldo disponible es 100.0 euros"
</pre>

El tercer mensaje proporciona información adicional que facilita la localización del problema. No obstante, debemos evitar incluir en los mensajes datos personales o información que no deba mostrarse al usuario.

## Buenas prácticas y depuración

Los mecanismos de validación, aserciones y excepciones deben utilizarse con criterio. Incorporarlos al programa no garantiza por sí solo que sea robusto: también debemos decidir qué situaciones son realmente anómalas, dónde deben comprobarse y qué parte de la aplicación está en condiciones de responder a ellas.

Una aplicación incorrecta de las estructuras de control de errores puede resultar más perjudicial para la estabilidad del software que la propia ausencia de protecciones. Una buena implementación debe separar el funcionamiento normal del tratamiento de los errores, evitar capturas innecesarias y proporcionar información suficiente para localizar los problemas durante las pruebas y la depuración.

### Bloques catch vacíos

Una de las malas prácticas más peligrosas es el denominado **silenciamiento de excepciones** (conocido técnicamente en inglés como *exception swallowing* o *empty catch block*). Consiste en capturar una excepción y no realizar ninguna acción. Por ejemplo:

<pre class="codigo-java">
try {
    cuenta.retirar(cantidad);
} catch ( IllegalStateException e ) {
}
</pre>

En este caso, si no hay saldo suficiente, la excepción se captura, pero el programa no informa del problema ni realiza ninguna operación alternativa. Desde el punto de vista del resto de la aplicación, la retirada podría parecer que se ha realizado correctamente, aunque no haya sido así.

Un bloque <span class="palabra">catch</span> vacío oculta la causa del error y dificulta su localización. Si el código que captura la excepción no puede resolver la situación, debe valorar si puede propagarla para que otro método la gestione. Si decide tratarla, deberá realizar una acción coherente: informar al usuario, solicitar un dato diferente, cancelar la operación o dejar constancia del problema.

Por ejemplo:

<pre class="codigo-java">
try {
    cuenta.retirar(cantidad);
    System.out.println("Retirada realizada correctamente");
} catch (IllegalStateException e) {
    System.out.println("No se ha podido realizar la retirada: "
        + e.getMessage());
}
</pre>

En este caso se informa de que la operación no se ha podido completar y se proporciona el motivo. El tratamiento es explícito y no oculta la situación anómala.

Tampoco es recomendable capturar una excepción únicamente para mostrar un mensaje y continuar si el programa queda en un estado que ya no puede utilizarse correctamente. Capturar una excepción no significa que el problema haya desaparecido: el código debe determinar si existe una recuperación válida o si la ejecución debe finalizar.

En general, conviene aplicar las siguientes recomendaciones:

- No utilizar excepciones para controlar las decisiones habituales del algoritmo. Las condiciones normales deben resolverse mediante estructuras de selección y repetición.
- Capturar únicamente las excepciones que el código pueda tratar de forma adecuada.
- Utilizar tipos concretos de excepción en lugar de capturas indiscriminadas.
- Evitar bloques <span class="palabra">try</span> demasiado extensos, porque dificultan identificar qué instrucción ha provocado el problema.
- No ocultar una excepción ni continuar si el estado del programa no permite hacerlo de forma segura.
- Documentar las condiciones que pueden provocar excepciones en los métodos y constructores que las utilizan[^3].

### Lectura y análisis de la pila

Cuando se produce una excepción que no es capturada por ningún bloque <span class="palabra">catch</span>, la JVM muestra información que permite conocer el tipo de excepción, el mensaje asociado y la secuencia de métodos que se estaban ejecutando cuando apareció el problema. Esta información recibe el nombre de **traza de la pila** (*stack trace*).

La traza es la «caja negra» de la aplicación: una radiografía completa que registra el estado exacto de la memoria y la secuencia de métodos que se encontraban activos en la pila Stack en el momento preciso en que se emitió el fallo.

Ppermite reconstruir el camino seguido por el programa. Cada vez que un método invoca a otro, se añade un nuevo marco de ejecución a la pila. Si durante esa ejecución se produce una excepción que no se captura, la información de esos marcos permite conocer qué métodos estaban activos y desde qué instrucciones se habían invocado.

Consideremos el siguiente ejemplo:

<pre class="codigo-java">
public class Calculadora {
    public static int dividir ( int a, int b ) {
        return a / b;
    }

    public static void procesar ( ) {
        int resultado = dividir(20, 0);
        System.out.println(resultado);
    }

    public static void main ( String[] args ) {
        procesar();
    }
}
</pre>

Al ejecutar este programa, se produce una excepción porque se intenta realizar una división entera entre cero. Una salida posible de la JVM tendrá esta forma:

<pre class="codigo-fuente">
Exception in thread "main" java.lang.ArithmeticException: / by zero
    at Calculadora.dividir(Calculadora.java:3)
    at Calculadora.procesar(Calculadora.java:7)
    at Calculadora.main(Calculadora.java:11)
</pre>

Podemos interpretar la información de la siguiente manera:

1. **Tipo de excepción y mensaje.** La primera línea especifica el tipo exacto del objeto de excepción emitido; en este caso, una <span class="clase">ArithmeticException</span>.
1. **Mensaje descriptivo del error.** A continuación de los dos puntos aparece la cadena de texto suministrada en el constructor de la excepción; que la causa concreta ha sido una división entre cero.
1. **Primer método de la traza.** La primera entrada identifica el método <span class="metodo">dividir</pan> y la línea del archivo donde se ha producido la operación que ha provocado la excepción.
1. **Métodos invocantes.** Las entradas siguientes muestran los métodos que habían llamado al método anterior. En este caso, <span class="metodo">procesar</span> llamó a <span class="metodo">dividir</span> y <span class="metodo">main</spna> llamó a <span class="metodo">procesar</span>.
1. **Localización del problema.** Los nombres de los archivos y los números de línea permiten localizar las instrucciones implicadas en el código fuente.

La traza no indica necesariamente que todos los métodos que aparecen contengan errores. Únicamente describe la secuencia de llamadas que condujo hasta la excepción. El origen suele encontrarse en la primera ubicación de la traza, aunque debemos analizar también los argumentos y el estado que han conducido hasta ella.

Cuando te enfrentes a un error en el entorno de desarrollo, sigue esta secuencia de inspección:
1. Lee la primera línea: Identifica qué excepción se ha emitido y lee el mensaje explicativo para comprender la regla del dominio que se ha violado.
2. Localiza tu código fuente: Examina las líneas de arriba hacia abajo y busca la primera entrada que corresponda a una clase escrita por ti (ignorando las clases internas de la biblioteca de Java como java.lang o java.util).
3. Acude a la línea marcada: Ve al número de línea exacto del archivo fuente indicado entre paréntesis (ej. Calculadora.java:3). Ese es el punto concreto donde se ha generado o emitido la excepción.
4. Examina el estado de las variables: Analiza los valores recibidos por los parámetros y variables involucradas en esa línea para identificar la causa del dato inconsistente.

Durante las pruebas podemos mostrar la información de la traza de pila desde un bloque <span class="palabra">catch</span> mediante el método <span class="metodo">printStackTrace</span>:

<pre class="codigo-java">
try {
    procesar();
} catch ( ArithmeticException e ) {
    System.out.println("Se ha producido un error aritmético");
    e.printStackTrace();
}
</pre>

Este método resulta especialmente útil durante la depuración, porque conserva la información sobre el recorrido de llamadas. En una aplicación destinada al usuario final, sin embargo, no siempre será apropiado mostrar una traza técnica completa. Conviene distinguir entre la información que necesita el desarrollador para localizar un error y el mensaje comprensible que necesita el usuario para saber qué ha sucedido.

En definitiva, la traza de la pila constituye una herramienta fundamental para comprender cómo se ha llegado hasta una situación anómala. Si sabemos interpretar el tipo de excepción, el mensaje, el método y la línea indicados, podremos localizar el punto donde se ha producido el problema y reconstruir las llamadas que han conducido hasta él.

<footer class="pie" id="pie">
<div class="navegacion-principal">
<a href="tema_04.html" class="anterior">Anterior</a> | 
<a href="../index.html" class="inicio">Inicio</a> 
<!--a href="tema_06.html" class="siguiente">Siguiente</a-->
</div>
  
<div class="navegacion-secundaria">
<!-- Renderizar solo si existen en el tema -->
<a href="../ejercicios/tema_05.html">Ejercicios</a> | 
<a href="../problemas/tema_05.html">Problemas</a>
</div>
</footer>

[^1]: Las pruebas de software pueden demostrar la presencia de errores, pero nunca su ausencia». Edsger W. Dijkstra. Por este motivo, la verificación mediante casos de prueba y la programación defensiva son actividades indispensables en todas las fases del desarrollo.
[^2]: Véase Nell B. Dale, Chip Weems y Mark R. Headington, Programming and Problem Solving with Java (Sudbury, MA: Jones & Bartlett Publishers, 2003).
[^3]: Veremos cómo en la siguiente unidad.