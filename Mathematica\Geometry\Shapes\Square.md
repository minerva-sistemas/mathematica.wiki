# Introdução

Essa classe tem como objetivo automatizar os cálculos referentes as propriedades geométricas do quadrado. Os cálculos automatizados por essa classe são de área, perímetro, e comparações entre área e perímetro de duas formas geométricas distintas.

## Métodos

### Square::getArea() : float

Esse método tem como objetivo, retornar o calculo da área de um quadrado tendo como base o tamanho de uma aresta, como no exemplo a seguir, onde informamos que o quadrado terá dez de lado, então, portanto, a área do mesmo deve ser cem.

```php
$square = new Mathematica\Geometry\Shapes\Square();
$square = new Square();
$square->setName('Quadrado de Testes');
$square->setEdgeSize(10);

echo $square->getArea(); // output: 100
```

### Square::getPerimeter() : float

Esse método tem como objetivo retornar a soma de todos os lados de um quadrado, ou seja, a soma da medida de todas as arestas, retornando assim, o valor do perímetro do mesmo. No caso a seguir, diremos que a aresta tem o medida dez, retornando então um perímetro de 40.

```php
$square = new Mathematica\Geometry\Shapes\Square();
$square = new Square();
$square->setName('Quadrado de Testes');
$square->setEdgeSize(10);

echo $square->getArea(); // output: 40
```