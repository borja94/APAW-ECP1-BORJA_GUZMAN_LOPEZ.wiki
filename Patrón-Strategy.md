# DESCRIPCIÓN

El patrón Startegy es un patrón de comportamiento que permite modificar el comportamiento de una acción sin que el objeto que la llame se entere, dependiendo del contexto en el que se encuentre. En este proyecto se ha diseñado un ejemplo en el cual tendremos una clase interfaz "Operation"(Estrategy) con un método doOperation() y varias clases concretas que impletan dicho método.Por otro lado tendremos una clase Context, la cual tendrá una instancia de la clase Operation que ira cambiando dependiendo de las circunstancias y al ejecutar el método doOperation se ejecutarán los distintos algoritmos definidos en las clases concretas.

# Diagrama ejemplo patrón strategy
![](https://github.com/borja94/APAW-ECP1-BORJA_GUZMAN_LOPEZ/blob/develop/docs/strategy_pattern_uml_diagram.jpg)
