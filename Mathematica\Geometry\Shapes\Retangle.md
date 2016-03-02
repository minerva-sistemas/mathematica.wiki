# Introdução

Essa classe tem como objetivo automatizar os cálculos referentes as propriedades geométricas do retangulo. Os cálculos automatizados por essa classe são de área, perímetro, e comparações entre área e perímetro de duas formas geométricas distintas.

## Métodos

### Retangle::getArea() : float

Esse método tem como objetivo, retornar o calculo da área de um retângulo tendo como base o tamanho de duas arestas, como no exemplo a seguir, onde informamos que o retângulo terá 20 de um lado e 35 de outro, então, portanto, a área do mesmo deve ser 700 (setecentos).

```php
$retangle = new Mathematica\Geometry\Shapes\Retangle();
        $retangle->setName('Retangulo de Testes');
        $retangle->setEdgeY(20);
        $retangle->setEdgeX(35);

echo $retangle->getArea(); // output: 700
```

### Retangle::getPerimeter() : float

Esse método tem como objetivo retornar a soma de todos os lados de um retângulo, ou seja, a soma da medida de todas as arestas, retornando assim, o valor do perímetro do mesmo. No caso a seguir, diremos que uma aresta tem a medida 20 e outra aresta 35, retornando então um perímetro de 110 (cento e dez).

```php
$retangle = new Mathematica\Geometry\Shapes\Retangle();
        $retangle->setName('Retangulo de Testes');
        $retangle->setEdgeY(20);
        $retangle->setEdgeX(35);

echo $square->getPerimeter(); // output: 110
```