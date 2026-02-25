# Calculadora de Notas de Ginástica Artística

## Resumo do Projeto
Aplicação capaz de receber o nome e as notas de um atleta, calcular a média e apresentar ao usuário.

## Introdução
Em uma determinada competição de ginástica artística, vários atletas realizam apresentações para uma banca composta por cinco jurados. Cada jurado é responsável por avaliar um critério em específico, sendo eles o tempo de duração da apresentação, originalidade da coreografia, postura do atleta, dificuldade das acrobacias e sincronismo.

A competição possui a seguinte regra de avaliação:
1. Cada jurado pode fornecer uma nota de um (1) a dez (10);
2. A média é calculada com base nas três notas do meio, desconsiderando a maior e menor nota.

## Especificações
A função recebe uma matriz de objetos contendo o nome do atleta e as cinco notas atribuídas, calcula a média desconsiderando a maior e menor nota e apresenta o nome de cada atleta, seguido das notas e da média calculada.

## Entrada

```js
let atletas = [
  { nome: "Cesar Abascal",    notas: [10, 9.34, 8.42, 10, 7.88] },
  { nome: "Fernando Puntel",  notas: [8, 10, 10, 7, 9.33] },
  { nome: "Daiane Jelinsky",  notas: [7, 10, 9.5, 9.5, 8] },
  { nome: "Bruno Castro",     notas: [10, 10, 10, 9, 9.5] }
];
```
