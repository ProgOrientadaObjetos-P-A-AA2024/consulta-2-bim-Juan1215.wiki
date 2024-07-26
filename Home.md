Aplicando los principios de Herencia y Polimorfismo en Python.
Herencia en Python Un aspecto crucial dentro de la programación orientada a objetos es el concepto de herencia. Una clase puede heredar atributos y métodos de otra en el proceso de herencia. Cuando alguien hereda algo, significa que lo está recibiendo de una generación anterior.
https://pythondiario.com/wp-content/uploads/2016/10/fig108_01_0.jpg

La herencia es un tema fundamental en la programación orientada a objetos. La herencia es un proceso en el que una clase puede heredar los atributos y métodos de otra clase. El término heredado implica recibir algo de una generación anterior.

<>Ventajas de la herencia
   <>Reutilización de código: Permite reutilizar código existente, evitando así duplicidades y facilitando el mantenimiento.

   <>Organización jerárquica: Permite crear una jerarquía de clases en el entorno de desarrollo en el que se está trabajando.

   <>Extensibilidad: A través de la herencia, se pueden añadir más características a la clase sin modificar el código existente.

<>Tipos de herencia en Python: Se pueden encontrar muchos tipos de herencia, pero ahora tomaremos dos que serían los más comunes y utilizados.

   <>Herencia simple: Una clase derivada hereda de una sola clase base. Este es el tipo de herencia más común y simple.
   <>Herencia múltiple: Una clase derivada hereda de varias clases base. Aunque es potente, debe utilizarse con precaución para evitar problemas.
      https://mcazorla.gitbooks.io/programacion-en-el-servidor/content/php-s08-herencia-multiple.jpg

<>Implementación de la herencia en Python

Python implementa la herencia de una manera sencilla y directa. La sintaxis básica para definir una clase derivada que hereda de una clase base es la siguiente:

En esta estructura, ClaseDerivada hereda todos los atributos y métodos de ClaseBase, y puede agregar o modificar atributos y métodos según sea necesario.

Polimorfismo en Python

El polimorfismo es otro pilar de la programación orientada a objetos y se refiere a la capacidad de los objetos de diferentes clases de ser tratados como objetos de una clase común. El polimorfismo permite que la misma operación se comporte de diferentes maneras en diferentes contextos.
Ventajas del polimorfismo

  <>Flexibilidad y reutilización: permite escribir funciones y métodos más flexibles y reutilizables que pueden funcionar con objetos de diferentes clases.
  <>Simplificación de código: reduce la necesidad de estructuras condicionales complejas, ya que las operaciones pueden comportarse de manera adecuada según el tipo de objeto.
  <>Extensibilidad: facilita la extensión de programas agregando nuevas clases sin cambiar el código existente.

Tipos de polimorfismo
  <>Polimorfismo de sobrecarga: permite definir varios métodos con el mismo nombre pero con distintas firmas. Python no admite directamente la sobrecarga de métodos, pero se puede lograr mediante argumentos predeterminados y *args.

  <>Polimorfismo de inclusión (anulación): una clase derivada anula los métodos de la clase base. Este es el tipo de polimorfismo más común en Python.
Polimorfismo paramétrico: permite que las funciones y los métodos operen sobre objetos de distintos tipos sin tener que especificar el tipo exacto. Esto se logra mediante la tipificación dinámica de Python.
https://pythones.net/wp-content/uploads/2020/05/Untitled-Diagram-1-min.png

Implementación de polimorfismo en Python

Python es un lenguaje dinámico y fuertemente tipado, lo que facilita la implementación del polimorfismo. A continuación, se muestran algunas técnicas para implementar el polimorfismo en Python:

  <>Polimorfismo a través de interfaces: las clases pueden implementar métodos comunes definidos en una clase base o una interfaz abstracta, lo que permite que diferentes clases compartan una interfaz común.

Ejemplos de aplicación
<>Herencia
En una aplicación de comercio electrónico, es posible que tenga una clase base Producto con atributos como nombre y precio. Las clases derivadas Ropa y Electrónica pueden heredar de Producto y agregar atributos específicos, como talla para Ropa y marca para Electrónica.


<>Polimorfismo
En un sistema de gestión de empleados, es posible que tenga una función calcularSalario que opere sobre objetos de diferentes clases Empleado, Manager y Director, cada una implementando su propia versión del método calcularSalario.

Conclusión
La herencia y el polimorfismo son conceptos esenciales en la programación orientada a objetos, y Python ofrece una implementación simple y poderosa de estos conceptos. La herencia facilita la reutilización y la organización del código, mientras que el polimorfismo permite una mayor flexibilidad y extensibilidad en el diseño de software. Comprender y aplicar estos conceptos de manera efectiva puede mejorar significativamente la calidad y la capacidad de mantenimiento del código Python.

Citas Bibliográficas
•	Lutz, M. (2013). Learning Python. O'Reilly Media.
•	Hetland, M. L. (2017). Beginning Python: From Novice to Professional. Apress.
•	Phillips, D. (2018). Python 3 Object-Oriented Programming. Packt Publishing.
•	Zelle, J. M. (2016). Python Programming: An Introduction to Computer Science. Franklin, Beedle & Associates Inc.
•	Sweigart, A. (2015). Automate the Boring Stuff with Python. No Starch Press.
