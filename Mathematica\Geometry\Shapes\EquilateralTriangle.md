# Introdução

Essa classe tem como objetivo automatizar os cálculos referentes as propriedades geométricas do triângulo equilátero. Os cálculos automatizados por essa classe são de área, perímetro, e comparações entre área e perímetro de duas formas geométricas distintas.

## Métodos

### EquilateralTriangle::getArea() : float

Esse método tem como objetivo, retornar o calculo da área de um triângulo equilátero tendo como base o tamanho das arestas, como no exemplo a seguir, onde informamos que o triangulo terá dez de lado passado pelo construtor, então, portanto, a área do mesmo deve ser 43.3...

```php
$triangle = new Mathematica\Geometry\Shapes\EquilateralTriangle(10);
$triangle->setName('Triangulo de Testes');

echo $triangle->getArea(); // output: 43.3...
```

### EquilateralTriangle::getPerimeter() : float

Esse método tem como objetivo retornar a soma de todos os lados de um triângulo equilátero, ou seja, a soma da medida de todas as arestas, retornando assim, o valor do perímetro do mesmo. No caso a seguir, diremos que a aresta tem o medida dez passado para o construtor, retornando então um perímetro de 30.

```php
$triangle = new Mathematica\Geometry\Shapes\EquilateralTriangle(10);
$triangle->setName('Triangulo de Testes');

echo $triangle->getPerimeter(); // output: 30
```