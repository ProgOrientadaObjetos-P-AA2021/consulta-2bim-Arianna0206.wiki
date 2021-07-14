Este principio fue formulado y usado por primera vez por Robert C. Martin mientras hacía consultas para Xerox. En ese entonces Xerox había creado un sistema de impresoras. Este sistema era capaz de ejecutar una variedad de tareas incluyendo enviar faxes. A medida que este software fue creciendo, introducir cambios se convirtió en una tarea más y más difícil con el pasar del tiempo, incluso los más pequeños cambios obligaban a desplegar nuevamente por alrededor de una hora, una verdadera pesadilla.  

El problema con el diseño era una clase. Esta era utilizada prácticamente para la mayoría de las tareas. Era llamada cada vez que una tarea era ejecutada, resultando en una clase con múltiples métodos específicos para una variedad de clientes distintos. Por este diseño cada trabajo que se necesitaba ejecutar conocía los métodos de otro trabajo a pesar de que no guardaban relación, esto en consecuencia trajo complejidad y redundancia innecesaria, que es lo que precisamente viene este principio a intentar resolver. 

### ISP: Principio de Segregación de Interfaces
Los clientes no deben ser forzados a depender de métodos que no utilizan. 
Cuando los clientes se ven forzados a depender de métodos que no necesitan, eventualmente estarán sujetos a cambios en esos métodos. Esto resulta en un acoplamiento involuntario entre todos los clientes, viéndose forzados a cambiar constantemente para poder satisfacer las necesidades de otros, incluso cuando las necesidades no guardan relación con ellos mismos. 

### Abstraer correctamente es la clave de ISP
Abstraer correctamente es un arte. Las abstracciones equivocadas son peores que no tener abstracción alguna. Si algún cliente depende de un método que no utiliza, lo más seguro es que nuestras abstracciones no sean correctas.  
Es útil concentrarnos en poner atención en el espacio del problema en vez del espacio de la solución, de este modo le permitimos al problema definir su propia solución.

### Ejemplo
Hay casos de proyectos que se han vuelto inmantenibles debido a la violación de este principio al crearse una clase en la que se va metiendo casi toda la funcionalidad en lugar de ir extrayéndola en diferentes clases. En ocasiones esta clase suele ser un singleton que está accesible siempre para el resto del programa.

Esto va provocando que casi todos los cambios y bugs se encuentren siempre en la misma clase, y normalmente arreglar o modificar algo en ella conlleva consecuencias inesperadas en el resto de esta.

Observaremos un ejemplo de violación de este principio.

Estamos implementando un zoo, y queremos crear una interfaz que sirva para todas las aves.

Pensamos en loros, flamencos, gaviotas, aves rapaces y gorriones, por lo que implementamos los métodos de comer y volar.

Posteriormente el zoo consigue presupuesto extra y compra una pareja de avestruces, por lo que definimos también el método correr.

No nos podemos olvidar tampoco de los pingüinos, necesitamos un método para nadar.

![imagen 1](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-Arianna0206/main/fullsizeoutput_2fb.jpeg)

El problema viene con que, por ejemplo, el avestruz tiene que implementar métodos que no usa, y con la llegada del pingüino tuvo que cambiar innecesariamente para implementar el método de nadar.

Una forma correcta de haber modelado el problema seria haber dividido la interfaz en otras mas pequeñas de esta manera

![imagen 2](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-Arianna0206/main/fullsizeoutput_2fc.jpeg)

De esta manera cada pájaro concreto solo tiene lo que realmente necesita y se pueden añadir nuevas clases sin modificar otras zonas que no estén afectadas.