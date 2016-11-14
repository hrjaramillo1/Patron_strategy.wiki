El patrón Estrategia (Strategy) es un patrón de diseño para el desarrollo de software. Se clasifica como patrón de comportamiento porque determina cómo se debe realizar el intercambio de mensajes entre diferentes objetos para resolver una tarea. El patrón estrategia permite mantener un conjunto de algoritmos de entre los cuales el objeto cliente puede elegir aquel que le conviene e intercambiarlo dinámicamente según sus necesidades.

![](https://github.com/hrjaramillo1/Patron_strategy/blob/master/strategy.png)

## Participantes:

Las clases y objetos que participan en este modelo son:

## Strategy

Declara una interfaz común para todos los algoritmos compatibles. El Contex utiliza esta interfaz para llamar al algoritmo definido por un ConcreteStrategy

## ConcreteStrategy

Implementa el algoritmo utilizando la interfaz de Strategy

## Context

Está configurado con un objeto ConcreteStrategy

Mantiene una referencia a un objeto de Strategy

Puede definir una interfaz que le permite acceder a sus datos Strategy.


## Bibliografia

http://codigolinea.com/2015/03/19/strategy-pattern-patron-estrategia/ 

https://es.wikipedia.org/wiki/Strategy_(patr%C3%B3n_de_dise%C3%B1o) 

http://informaticapc.com/patrones-de-diseno/strategy.php 
