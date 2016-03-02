# Introdução

Essa classe tem como objetivo automatizar os cálculos referentes as propriedades geométricas do circulo. Os cálculos automatizados por essa classe são de área, perímetro, e comparações entre área e perímetro de duas formas geométricas distintas.

A classe utiliza o valor de Pi(\pi) sendo 3.14

## Métodos

### Circle::getArea() : float

Esse método tem como objetivo, retornar o calculo da área de um circulo tendo como base o tamanho do diâmetro ou raio, como no exemplo a seguir, onde informamos que o circulo terá dez de diâmetro, então, portanto, a área do mesmo deve ser 78.5.

```php
$circle = new Mathematica\Geometry\Shapes\Circle();
$circle->setName('Circulo de Testes');
$circle->setDiameter(10);

echo $circle->getArea(); // output: 78.5
```

### Circle::getPerimeter() : float

Esse método tem como objetivo retornar o valor do perímetro do circulo tendo como base o tamanho do diâmetro ou raio. No caso a seguir, diremos que o raio tem a medida cinco, retornando então um perímetro de 31.4.

```php
$circle = new Mathematica\Geometry\Shapes\Circle();
$circle->setName('Quadrado de Testes');
$circle->setEdgeSize(10);

echo $circle->getPerimeter(); // output: 31.4
```