# Introdução

Essa classe tem como objetivo automatizar os cálculos referentes as propriedades geométricas do triângulo isósceles. Os cálculos automatizados por essa classe são de área, perímetro, e comparações entre área e perímetro de duas formas geométricas distintas.

## Métodos

### IsoscelesTriangle::getArea() : float

Esse método tem como objetivo, retornar o calculo da área de um triângulo isósceles tendo como base o tamanho das arestas, como no exemplo a seguir, onde informamos que o triangulo terá dois lados de 10 e um lado de 5 passado pelo construtor, então, portanto, a área do mesmo deve ser 24.20...

```php
$triangle = new Mathematica\Geometry\Shapes\IsoscelesTriangle(10,5);
$triangle->setName('Triangulo de Testes');

echo $triangle->getArea(); // output: 24.20...
```

### IsoscelesTriangle::getPerimeter() : float

Esse método tem como objetivo retornar a soma de todos os lados de um triângulo isósceles , ou seja, a soma da medida de todas as arestas, retornando assim, o valor do perímetro do mesmo. No caso a seguir, que o triangulo terá dois lados de 10 e um lado de 5 passado pelo construtor, retornando então um perímetro de 25.

```php
$triangle = new Mathematica\Geometry\Shapes\IsoscelesTriangle(10,5);
$triangle->setName('Triangulo de Testes');

echo $triangle->getPerimeter(); // output: 25
```