---
title: "Ejercicios Tema 05: Programación segura"
css: ["../estilos/estilo.css"]
---

# Ejercicios: Tema 05

<ol type="1">
<li>Explica qué se entiende por calidad del software. Describe los factores de calidad estudiados en el tema y explica por qué no basta con que un programa produzca resultados correctos para unos datos de prueba concretos.</li>
<li>Indica qué diferencia existe entre corrección y robustez. Utiliza como ejemplo una aplicación que permita gestionar cuentas bancarias y explica qué situaciones podrían poner en peligro cada una de estas características.</li>
<li>Clasifica los siguientes errores según sean de sintaxis, lógicos o en tiempo de ejecución. Justifica cada respuesta:
<ol type="a">
<li><span class="codigo-java">int resultado = 10 / 0;</span></li>
<li><span class="codigo-java">double area = base + altura;</span></li>
<li><span class="codigo-java">int edad = 20</span></li>
<li><span class="codigo-java">String nombre = null; System.out.println(nombre.length());</span></li>
</ol>
</li> <li>Explica qué se entiende por programación defensiva y cuáles son sus objetivos. ¿Por qué debemos comprobar los argumentos que reciben los métodos y los constructores? ¿Qué relación tiene esta práctica con la conservación de un estado válido en los objetos?</li> <li>Una clase `Rectangulo` representa rectángulos cuyas dimensiones deben ser estrictamente positivas. Indica qué comprobaciones deberían realizarse en su constructor y en los métodos que modifican la base y la altura. Explica qué podría suceder si únicamente se comprobasen los valores durante la creación del objeto.</li> <li>Considera el siguiente método:
<pre class="codigo-java">
public void retirar(double cantidad) {
    saldo -= cantidad;
    if ( saldo < 0 )
        System.out.println("Saldo incorrecto");
}
</pre>
Identifica los problemas que presenta esta implementación desde el punto de vista de la programación defensiva. Modifícala para que compruebe las condiciones necesarias antes de modificar el saldo y no permita que la cuenta quede en una situación no válida.</li>
<li>Explica el principio de falla rápida (*Fail-Fast*). ¿Por qué es preferible detectar un argumento incorrecto en el propio método que lo recibe en lugar de permitir que el problema se manifieste más adelante? Pon un ejemplo relacionado con la creación o modificación de un objeto.</li>
<li>Diseña una clase `Persona` que almacene el nombre y la edad de una persona. Establece que la edad debe encontrarse entre 0 y 120 años. Implementa un constructor y un método transformador para modificar la edad, realizando las comprobaciones necesarias antes de asignar el valor. Cuando el dato no sea válido, la operación deberá comunicar el problema mediante el mecanismo de excepciones de Java.</li>
<li>Explica qué es una invariante y por qué resulta importante comprobar que se mantiene durante la ejecución de un programa. Utiliza como ejemplo una cuenta bancaria cuyo saldo no puede ser negativo.</li>
<li>Explica la finalidad de las aserciones y cómo se utiliza la palabra reservada `assert` en Java. ¿Qué diferencia existe entre las dos formas siguientes?
<pre class="codigo-java">
assert saldo >= 0;
</pre>
<pre class="codigo-java">
assert saldo >= 0 : "El saldo no puede ser negativo";
</pre>
</li>
<li>Considera el siguiente fragmento:
<pre class="codigo-java">
int contador = 10;

assert contador > 0;

contador++;
System.out.println(contador);
</pre>
Indica qué valor se muestra por pantalla si las aserciones están habilitadas y qué sucede si se ejecuta el programa sin habilitarlas. Explica cómo se activan las aserciones al ejecutar una aplicación Java.</li>
<li>Explica qué diferencia existe entre utilizar una validación y utilizar una aserción. Indica cuál de los dos mecanismos emplearías en cada uno de los siguientes casos y justifica la respuesta:
<ol type="a">
<li>Comprobar que la edad recibida por un constructor no sea negativa.</li>
<li>Comprobar que el saldo de una cuenta sigue siendo no negativo después de una operación que debería conservar esa propiedad.</li>
<li>Comprobar que un método recibe una referencia distinta de `null`.</li>
<li>Verificar que el resultado de un cálculo interno cumple una propiedad matemática que debería mantenerse siempre.</li>
</ol>
</li>
<li>La regla de no-efecto lateral establece que una aserción debe limitarse a comprobar una condición. Indica cuál de los siguientes fragmentos es correcto y explica qué problema presenta el otro:
<pre class="codigo-java">
assert contador > 0;
</pre>
<pre class="codigo-java">
assert contador++ > 0;
</pre>
Modifica el segundo fragmento para que el incremento se realice siempre, con independencia de que las aserciones estén habilitadas o no.</li>
<li>Explica qué diferencia existe entre los errores representados por `Error` y las excepciones representadas por `Exception`. Indica qué relación tiene cada uno con el funcionamiento de la JVM y con las operaciones habituales de una aplicación. Pon dos ejemplos de cada categoría y explica por qué no suele ser apropiado intentar recuperar una aplicación de un error grave de la máquina virtual.</li>
<li>Explica qué se entiende por excepción en programación y qué sucede con el flujo de ejecución cuando se produce una. En Java, ¿por qué decimos que una excepción es un objeto? ¿Qué relación existe entre una clase de excepción y la instancia que se lanza?</li>
<li>Analiza el siguiente programa y determina el resultado que se muestra por pantalla:
<pre class="codigo-java">
public class PruebaDivision {
    public static void main(String[] args) {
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
Explica qué instrucciones se ejecutan, cuáles se omiten y en qué momento se transfiere el control al bloque catch.</li>
<li>Modifica el programa del ejercicio anterior para que el divisor tenga inicialmente el valor 4. ¿Qué bloque se ejecuta en este caso? Explica qué sucede cuando no se produce ninguna excepción dentro del bloque `try`.</li>
<li>Considera el siguiente fragmento:
<pre class="codigo-java">
String texto = "hola";

try {
    int numero = Integer.parseInt(texto);
    System.out.println(numero);
} catch ( NumberFormatException e ) {
    System.out.println("El texto no representa un entero");
}
</pre>
Explica qué sucede durante la ejecución. ¿Qué parte del programa genera la excepción? ¿Qué objeto recibe el bloque catch? ¿Qué instrucciones se ejecutan después de producirse la excepción?</li>
<li>Una aplicación puede encontrarse con diferentes situaciones anómalas. Indica qué excepción de las estudiadas utilizarías para representar cada uno de los siguientes casos: <ol type="a"> <li>Un método recibe una cantidad negativa cuando solo admite valores positivos.</li> <li>Se intenta retirar dinero de una cuenta sin disponer de saldo suficiente.</li> <li>Se intenta invocar un método sobre una referencia que contiene `null`.</li> <li>Se intenta dividir un entero entre cero.</li> <li>Se intenta convertir una cadena que no representa un número entero mediante `Integer.parseInt`.</li> <li>Se intenta acceder a una posición que se encuentra fuera de los límites de una estructura indexada.</li> </ol> Explica por qué es importante seleccionar una excepción que describa adecuadamente la situación que se ha producido.</li> <li>Considera el siguiente fragmento:
<pre class="codigo-java">
try {
    int numero = Integer.parseInt("12a");
    int resultado = 10 / numero;
    System.out.println(resultado);
} catch ( NumberFormatException e ) {
    System.out.println("Formato incorrecto");
} catch ( ArithmeticException e ) {
    System.out.println("Error aritmético");
    }
</pre>
Indica qué bloque `catch` se ejecuta y por qué. Modifica el contenido de la cadena para que se produzca una excepción aritmética en lugar de una excepción de formato. Explica por qué cada bloque trata una situación diferente.</li> <li>En ocasiones, dos excepciones diferentes requieren el mismo tratamiento. Modifica el fragmento anterior para utilizar una única cláusula `catch` que gestione tanto `NumberFormatException` como `ArithmeticException`, utilizando el operador `|`. Explica qué ventaja tiene esta forma de gestión múltiple.</li> <li>Explica qué sucede si se produce una excepción dentro de un bloque `try` y no existe ningún bloque `catch` capaz de recibirla. ¿Qué significa que una excepción se propague? ¿Qué ocurre si ningún método llega a tratarla?</li> <li>Considera el siguiente programa:
<pre class="codigo-java">
public class PruebaFinally {
    public static void main( String[] args ) {
        try {
            System.out.println("Dentro del try");
            int resultado = 10 / 0;
            System.out.println(resultado);
        } catch ( ArithmeticException e ) {
            System.out.println("Dentro del catch");
        } finally {
            System.out.println("Dentro del finally");
        }

        System.out.println("Después de la estructura");
    }
}
</pre>
Realiza una traza e indica el orden de los mensajes que se muestran. Explica qué finalidad tiene la cláusula finally y en qué situaciones se ejecuta.</li>
<li>Modifica el programa anterior para que no se produzca ninguna excepción. Compara el flujo de ejecución con el caso en que se produce la división entre cero. ¿Se ejecuta el bloque `finally` en ambos casos?</li>
<li>Explica la diferencia entre las instrucciones `throw` y `catch`. ¿Qué función desempeña cada una dentro del mecanismo de gestión de excepciones?</li>
<li>Considera la siguiente clase:
<pre class="codigo-java">
public class CuentaBancaria {
    private double saldo;

public CuentaBancaria(double saldoInicial) {
    saldo = saldoInicial;
}

public void ingresar(double cantidad) {
    saldo += cantidad;
}

public void retirar(double cantidad) {
    saldo -= cantidad;
}

public double getSaldo() {
    return saldo;
}

}
</pre>
Modifica la clase para que:
<ol type="a"> <li>El constructor no permita crear cuentas con un saldo inicial negativo.</li> <li>El método `ingresar` no permita cantidades negativas ni iguales a cero.</li> <li>El método `retirar` no permita cantidades negativas ni iguales a cero.</li> <li>El método `retirar` impida realizar una operación cuando no haya saldo suficiente.</li> </ol> Cuando un argumento no sea válido, se deberá lanzar una `IllegalArgumentException`. Cuando la operación no pueda realizarse debido al saldo disponible, se lanzará una `IllegalStateException`. Las comprobaciones deberán realizarse antes de modificar el atributo `saldo`.</li> <li>Explica qué ocurre cuando se ejecuta una instrucción como la siguiente: <pre class="codigo-java"> throw new IllegalArgumentException("La edad no puede ser negativa"); </pre> Identifica qué representa la palabra reservada `throw`, qué función desempeña el operador `new`, qué objeto se crea y qué información se proporciona al constructor de la excepción.</li> <li>Considera el siguiente fragmento:
<pre class="codigo-java">
try {
    Persona persona = new Persona("Ana", -4);
} catch ( IllegalArgumentException e ) {
    System.out.println(e.getMessage());
}
</pre>
Supón que el constructor de `Persona` comprueba que la edad no sea negativa y lanza la excepción correspondiente. Explica el recorrido de la ejecución y qué información obtiene el bloque `catch` mediante el método `getMessage()`.</li> <li>Explica para qué sirven los métodos `getMessage()`, `toString()` y `printStackTrace()` de un objeto de excepción. ¿Qué información proporciona cada uno? ¿En qué situaciones utilizarías cada método?</li> <li>Compara los siguientes mensajes de error y explica cuál proporciona información más útil para localizar el problema:
<pre class="codigo-fuente">
"Error" "Cantidad incorrecta" "No se puede retirar 250 euros: el saldo disponible es 100 euros"
</pre>
Propón un mensaje descriptivo para cada una de estas situaciones: una edad negativa, una dimensión de rectángulo igual a cero y un intento de retirada superior al saldo disponible.</li> <li>Analiza el siguiente fragmento:
<pre class="codigo-java">
try {
    cuenta.retirar(cantidad);
} catch ( IllegalStateException e ) {

}
</pre>
Explica por qué se considera una mala práctica dejar vacío un bloque `catch`. Modifica el código para informar del problema mediante un mensaje que incluya la información proporcionada por la excepción. ¿Qué debería hacerse si el método que captura la excepción no puede resolver el problema?</li> <li>Explica qué es una traza de la pila (*stack trace*) y qué información proporciona cuando se produce una excepción que no llega a ser tratada. ¿Por qué resulta útil para localizar el origen de un error?</li> <li>Considera el siguiente programa:
<pre class="codigo-java">
public class Calculadora {
    static int dividir ( int a, int b ) {
        return a / b;
    }

    static void procesar ( ) {
        int resultado = dividir(20, 0);
        System.out.println(resultado);
    }

    public static void main ( String[] args ) {
        procesar();
    }
}
</pre>
Realiza una traza de las llamadas a los métodos e indica dónde se produce la excepción. Explica qué relación existe entre los métodos dividir, procesar y main en la secuencia de llamadas que aparece en la traza de la pila.</li>
<li>Modifica el programa anterior para capturar la `ArithmeticException` dentro del método `procesar`. A continuación, modifica la solución para que la excepción sea capturada en `main`. Compara ambas alternativas e indica qué criterio utilizarías para decidir dónde debe tratarse una excepción.</li> <li>Diseña e implementa una clase `Termometro` que almacene una temperatura en grados Celsius. La temperatura admitirá valores comprendidos entre -50 y 60 grados. Incluye un constructor y un método transformador para modificar la temperatura. Ambos deberán validar los valores recibidos y lanzar una excepción cuando no sean válidos. Añade un método observador para consultar la temperatura y otro para obtener su equivalente en Fahrenheit. Implementa una clase conductora que pruebe valores válidos y no válidos y capture las excepciones correspondientes.</li> <li>Amplía la clase `CuentaBancaria` del ejercicio anterior para incorporar un método `transferir` que reciba una cuenta destino y una cantidad. El método deberá comprobar que la cuenta destino no sea `null`, que la cantidad sea positiva y que exista saldo suficiente. Si alguna condición no se cumple, deberá lanzar la excepción apropiada sin modificar ninguna de las dos cuentas. Si la transferencia se realiza correctamente, deberá actualizar ambos saldos. Incorpora una aserción que permita comprobar que la suma de los saldos antes y después de la transferencia se conserva. Implementa una clase conductora que pruebe transferencias correctas y situaciones de error.</li>
</ol>

[Tema 5](../temas/tema_05.html) | [Problemas](../problemas/tema_05.html)
