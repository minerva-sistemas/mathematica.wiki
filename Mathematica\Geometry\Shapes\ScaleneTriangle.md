# Introdução

Essa classe tem como objetivo automatizar os cálculos referentes as propriedades geométricas do triângulo equilátero. Os cálculos automatizados por essa classe são de área, perímetro, e comparações entre área e perímetro de duas formas geométricas distintas.

## Métodos

### ScaleneTriangle::getArea() : float

Esse método tem como objetivo, retornar o calculo da área de um triângulo escaleno tendo como base o tamanho das arestas, como no exemplo a seguir, onde informamos que o triangulo terá lado 14, 9 e 7, então, portanto, a área do mesmo deve ser 26.8...

```php
$triangle = new Mathematica\Geometry\Shapes\ScaleneTriangle(14,9,7);
$triangle->setName('Triangulo de Testes');

echo $triangle->getArea(); // output: 26.8...
```

### ScaleneTriangle::getPerimeter() : float

Esse método tem como objetivo retornar a soma de todos os lados de um triângulo escaleno , ou seja, a soma da medida de todas as arestas, retornando assim, o valor do perímetro do mesmo. No caso a seguir, diremos que a aresta tem o medida 14, 9 e 7 passado para o construtor, retornando então um perímetro de 30.

```php
$triangle = new Mathematica\Geometry\Shapes\ScaleneTriangle(14,9,7);
$triangle->setName('Triangulo de Testes');

echo $triangle->getPerimeter(); // output: 30
```