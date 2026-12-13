---
title: "Problemas Tema 05: Programación segura"
css: ["../estilos/estilo.css"]
---

# Problemas: Tema 05

En todos los problemas se deberá analizar el enunciado, identificar las condiciones que deben cumplirse y diseñar una solución que controle las situaciones anómalas. Cuando se solicite implementar una clase, se deberán separar sus atributos y operaciones de la clase conductora que permita probar su funcionamiento.

Las validaciones deberán realizarse antes de modificar el estado de un objeto. Cuando una operación no pueda completarse, se utilizarán las excepciones de ejecución adecuadas y se proporcionarán mensajes descriptivos. También se utilizarán aserciones cuando se quiera comprobar una propiedad interna que debería cumplirse siempre durante la ejecución.

Las pruebas deberán incluir tanto operaciones correctas como situaciones que provoquen errores. En los problemas que utilicen `assert`, se comprobará el comportamiento del programa con las aserciones habilitadas mediante la opción `-ea` de la JVM.

## Problemas del tema 5

**1. Rectángulos válidos**

Diseña e implementa una clase `Rectangulo` que represente un rectángulo mediante dos atributos privados: base y altura. Ambas dimensiones deberán ser estrictamente positivas.

La clase dispondrá de un constructor que reciba las dimensiones iniciales y de métodos transformadores para modificar cada una de ellas. También ofrecerá métodos observadores para consultar las dimensiones y calcular la superficie y el perímetro.

Aplica programación defensiva para garantizar que ningún objeto pueda crearse ni modificarse con una base o una altura no válidas. Cuando se reciba un valor incorrecto, se deberá lanzar una `IllegalArgumentException` con un mensaje que indique qué dimensión ha provocado el problema. Las comprobaciones deberán realizarse antes de modificar los atributos.

Implementa una clase conductora que cree varios rectángulos y pruebe las operaciones con valores correctos e incorrectos. Comprueba que, cuando una modificación no se puede realizar, el objeto conserva las dimensiones que tenía antes de invocar el método.

**2. Gestión segura de cuentas bancarias**

Una entidad bancaria necesita gestionar cuentas que mantienen el nombre del titular y el saldo disponible. Diseña e implementa una clase `CuentaBancaria` con estos atributos y las operaciones necesarias para consultar el saldo, ingresar dinero y retirar dinero.

El saldo inicial no podrá ser negativo. Los ingresos y las retiradas deberán realizarse por cantidades estrictamente positivas. Además, una retirada solo podrá completarse cuando exista saldo suficiente.

Utiliza `IllegalArgumentException` cuando la cantidad recibida no sea válida e `IllegalStateException` cuando el estado de la cuenta impida realizar una operación. Los métodos deberán comprobar todas las condiciones antes de modificar el saldo y no deberán dejar el objeto en un estado incoherente.

Implementa una clase conductora que cree varias cuentas y pruebe ingresos y retiradas. Incluye casos con cantidades negativas, cantidades iguales a cero y retiradas superiores al saldo disponible. Después de cada intento, muestra el saldo para comprobar que las operaciones rechazadas no han modificado el objeto.

**3. Control de temperatura**

Diseña una clase `Termometro` que almacene una temperatura en grados Celsius. Para este modelo, la temperatura válida estará comprendida entre -50 y 60 grados, ambos incluidos.

La clase deberá disponer de un constructor para establecer la temperatura inicial, un método transformador para modificarla y métodos observadores para consultar el valor en Celsius y obtener su equivalente en Fahrenheit. La conversión se realizará mediante la fórmula:

\[
F = \frac{9}{5} C + 32
\]

El constructor y el método transformador deberán comprobar que la temperatura se encuentra dentro del intervalo permitido. En caso contrario, lanzarán una `IllegalArgumentException` con un mensaje descriptivo. La temperatura almacenada no deberá modificarse si el nuevo valor no es válido.

Implementa una clase conductora que pruebe temperaturas situadas en los extremos del intervalo, valores interiores y valores que queden fuera de él. Comprueba también que una conversión de unidades no modifica la temperatura almacenada.

**4. Reserva de plazas en una sala**

Una sala de reuniones dispone de una capacidad máxima de 30 personas. Diseña una clase `ReservaSala` que almacene el número de plazas reservadas y permita realizar nuevas reservas y cancelar reservas existentes.

El constructor deberá crear una sala sin plazas ocupadas. El método `reservar` recibirá el número de personas que desean asistir. No se admitirán cantidades iguales o inferiores a cero, ni reservas que superen la capacidad disponible. El método `cancelar` recibirá el número de plazas que se desean liberar y no permitirá cancelar más plazas de las que se encuentran reservadas.

Distingue entre los argumentos no válidos, que deberán provocar una `IllegalArgumentException`, y las operaciones que no puedan realizarse debido al estado actual de la sala, que deberán provocar una `IllegalStateException`. En todos los casos, las comprobaciones se realizarán antes de actualizar el número de plazas ocupadas.

Implementa una clase conductora que realice varias reservas y cancelaciones. Cada operación se probará dentro de una estructura `try-catch`, mostrando un mensaje cuando se produzca una excepción. Añade una cláusula `finally` que muestre un mensaje indicando que el intento de reserva o cancelación ha terminado, tanto si la operación se ha realizado correctamente como si ha provocado una excepción. Comprueba el orden de los mensajes en ambos casos.

**5. Transferencias y conservación del saldo**

Amplía la clase `CuentaBancaria` del problema 2 para incorporar un método `transferir` que reciba una cuenta destino y una cantidad.

El método deberá comprobar que la cuenta destino no sea `null`, que la cantidad sea positiva y que la cuenta de origen disponga de saldo suficiente. Si alguna condición no se cumple, se lanzará la excepción apropiada y ninguna de las dos cuentas deberá modificar su saldo.

Cuando la transferencia pueda realizarse, se actualizarán ambos saldos: se restará la cantidad de la cuenta de origen y se añadirá a la cuenta destino. Antes de realizar la operación, se almacenará en una variable local la suma de los saldos de ambas cuentas. Después de completarla, se utilizará una aserción para comprobar que la suma no ha cambiado. Debido a la representación aproximada de los valores `double`, se podrá comparar la diferencia con una tolerancia pequeña, por ejemplo `0.0001`.

Implementa una clase conductora que pruebe transferencias correctas y situaciones de error. Ejecuta el programa con las aserciones habilitadas y comprueba qué sucede cuando se introduce deliberadamente un error en la operación de actualización de los saldos.

**6. Calculadora con tratamiento de excepciones**

Diseña una clase `Calculadora` que permita realizar las operaciones de suma, resta, multiplicación y división entre dos números enteros. Cada operación se implementará mediante un método estático que reciba los operandos y devuelva el resultado.

El método de división deberá comprobar si el divisor es cero antes de realizar la operación. En ese caso, lanzará explícitamente una `ArithmeticException` con un mensaje descriptivo. No se deberá devolver un resultado ficticio ni continuar el cálculo como si la operación se hubiera realizado correctamente.

Implementa una clase conductora que invoque los distintos métodos y capture la excepción que pueda producirse durante una división. Comprueba que, después de tratar el error, el programa puede continuar realizando otras operaciones.

**7. Conversión de texto y operación aritmética**

Amplía la calculadora del problema anterior para que reciba los operandos como cadenas de texto. Antes de efectuar la operación, deberá convertirlos a enteros mediante `Integer.parseInt`.

La conversión puede provocar una `NumberFormatException` cuando alguna cadena no represente un número entero válido. La división, por su parte, puede provocar una `ArithmeticException` cuando el segundo operando sea cero.

Implementa una clase conductora que pruebe, al menos, los siguientes casos:

- Dos cadenas que representen números enteros y permitan realizar la operación.
- Una cadena que contenga caracteres que no formen un número entero.
- Una división cuyo divisor sea cero.

Utiliza bloques `catch` diferentes para informar de los errores de conversión y de los errores aritméticos. A continuación, modifica la solución para utilizar una única cláusula `catch` con los dos tipos de excepción separados mediante `|`, siempre que el tratamiento que se realice sea el mismo. Explica qué información se pierde al utilizar un único mensaje genérico y qué información podría conservarse consultando el objeto de excepción.

**8. Verificación de una operación mediante aserciones**

Una aplicación realiza el cálculo del precio final de un conjunto de productos. Para simplificar el problema, cada compra estará representada por una clase `Compra` que almacene el importe inicial y el descuento aplicado.

El constructor recibirá el importe inicial y el porcentaje de descuento. Ambos valores deberán ser válidos: el importe no podrá ser negativo y el descuento deberá estar comprendido entre 0 y 100, ambos incluidos. Estas condiciones se comprobarán mediante validaciones ordinarias, no mediante aserciones.

Implementa un método que calcule el importe final y otro que aplique el descuento. En la clase conductora, calcula previamente el resultado esperado mediante una expresión independiente de la implementación de la clase. Después de aplicar el descuento, utiliza una aserción para comprobar que el importe almacenado coincide con el resultado esperado, admitiendo una pequeña tolerancia por la representación de los valores `double`.

Prueba distintos importes y porcentajes, incluidos los valores límite. Modifica deliberadamente la fórmula del descuento para introducir un error lógico y comprueba si la aserción permite detectarlo al ejecutar el programa con `-ea`. Explica por qué la validación de los argumentos debe mantenerse aunque se desactiven las aserciones.

**9. Diagnóstico de errores en una secuencia de métodos**

Diseña una clase `ProcesadorNumerico` con tres métodos estáticos. El primero recibirá una cadena y la convertirá en entero mediante `Integer.parseInt`. El segundo recibirá el entero obtenido y calculará el cociente de dividir 100 entre ese valor mediante una división entera. El tercero coordinará las operaciones anteriores y mostrará el resultado.

Implementa una clase conductora que invoque el método coordinador con diferentes cadenas. Prueba una cadena numérica válida distinta de cero, una cadena que no represente un entero y la cadena `"0"`.

En una primera versión, no captures las excepciones. Ejecuta el programa con cada dato y analiza la información que muestra la JVM cuando se produce una excepción no tratada. En una segunda versión, captura las excepciones en el método coordinador y utiliza `printStackTrace()` para mostrar la traza. Compara los resultados e identifica qué método y qué instrucción originan cada problema.

**10. Depuración de una clase con errores de implementación**

Se proporciona la siguiente implementación de una clase `Contador`:

<pre class="codigo-java">
public class Contador {
    private int valor;

    public Contador(int inicial) {
        valor = inicial;
    }

    public void incrementar(int cantidad) {
        valor += cantidad;
        if (cantidad <= 0) {
            System.out.println("Cantidad incorrecta");
        }
    }

    public void decrementar(int cantidad) {
        valor -= cantidad;
    }

    public int getValor() {
        return valor;
    }
}
</pre>

El diseño establece que el valor del contador nunca puede ser negativo y que las operaciones de incremento y decremento solo admiten cantidades estrictamente positivas. El método `decrementar` tampoco podrá restar una cantidad superior al valor actual.

Analiza la implementación e identifica todos los problemas relacionados con la programación defensiva. A continuación, realiza las modificaciones necesarias para que:

- El constructor rechace un valor inicial negativo.
- Los métodos transformadores rechacen cantidades iguales o inferiores a cero.
- El método `decrementar` impida que el contador quede con un valor negativo.
- Las comprobaciones se realicen antes de modificar el atributo.
- Se utilicen excepciones adecuadas y mensajes descriptivos.
- Se incorpore una aserción que permita verificar la invariante del contador después de una operación correcta.

Implementa una clase conductora que pruebe operaciones válidas y no válidas. Comprueba que el objeto conserva su estado cuando una operación se rechaza y que la aserción detecta una modificación incorrecta introducida deliberadamente durante las pruebas, por ejemplo, una asignación errónea que deje el valor en negativo.

[Tema 5](../temas/tema_05.html)
