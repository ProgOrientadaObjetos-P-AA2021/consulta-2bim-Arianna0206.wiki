# Qué es una interface en Java? 
Una interfaz se compone de un conjunto de declaraciones de cabeceras de métodos que especifican un protocolo de comportamiento para una o varias clases. Además, una clase puede implementar una o varias interfaces: en ese caso, la clase debe proporcionar la declaración y definición de todos los métodos de cada una de las interfaces o bien declararse como clase abstract. Por otro lado, una interfaz puede emplearse también para declarar constantes que luego puedan ser utilizadas por otras clases.

### Una interfaz puede parecer similar a una clase abstracta, pero existen una serie de diferencias entre una interfaz y una clase abstracta:

> * Todos los métodos de una interfaz se declaran implícitamente como abstractos y públicos.
> * Una clase abstracta no puede implementar los métodos declarados como abstractos, una interfaz no puede implementar ningún método.
> * Una interfaz no declara variables de instancia.
> * Una clase puede implementar varias interfaces, pero sólo puede tener una clase ascendiente directa.
> * Una clase abstracta pertenece a una jerarquía de clases mientras que una interfaz no pertenece a una jerarquía de clases. En consecuencia, clases sin relación de herencia pueden implementar la misma interfaz.

La declaración de una interfaz es similar a una clase, aunque emplea la palabra reservada interface en lugar de class y no incluye ni la declaración de variables de instancia ni la implementación del cuerpo de los métodos. La sintaxis de declaración de una interfaz es:
> public interface IdentificadorInterfaz {
  } 

### Implementación de una interfaz en una clase

Para declarar una clase que implemente una interfaz es necesario utilizar la palabra reservada implements en la cabecera de declaración de la clase. Las cabeceras de los métodos (identificador y número y tipo de parámetros) deben aparecer en la clase tal y como aparecen en la interfaz implementada. Por ejemplo, la clase Acumulador implementa la interfaz Modificacion y por lo tanto debe declarar un método incremento:

> public class Acumulador implements Modificacion {
>     private int valor;
>  
>     public Acumulador (int i) {
>         this.valor = i;
>     }
>  
>     public int daValor () {
>         return this.valor;
>     }
>  
>     public void incremento (int a) {
>         this.valor += a;
>     }
> }

Esta cabecera con la palabra implements implica la obligación de la clase Acumulador de definir el método incremento declarado en la interfaz Modificacion. El siguiente código muestra un ejemplo de uso de la clase Acumulador.

 > public class PruebaAcumulador {

>        public static void main (String [] args) {
>        Acumulador p = new Acumulador(25);
>        p.incremento(12);
>        System.out.println(p.daValor());
>        }
>  }

La compilación y posterior ejecución del código anterior origina la siguiente salida por pantalla:

  > $>javac PruebaAcumulador.java
>    $>java PruebaAcumulador
>     37

La clase Acumulador tendría también la posibilidad de utilizar directamente las constantes declaradas en la interfaz si las hubiera.
Para poder emplear una constante declarada en una interfaz, las clases que no implementen esa interfaz deben anteponer el identificador de la interfaz al de la constante.