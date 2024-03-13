## O que é o código?

O código é a escrita da especificação de requisitos, seja de negócio ou técnico, que é passado para a máquina para sua execução. 

O tempo passou e a programação baseada em cartões perfurados também, mas  o código ainda continua sendo a forma mais eficiente e simples de expressarmos a execução desses requisitos atualmente, convertendo ideia de negócio em trabalho computacional.

Para Uncle Bobi  “O código é a linguagem na qual expressamos os nossos requisitos”.

## O que é um código limpo ou código bom?

Um código limpo é aquele que expressa de maneira clara e eficiente para a máquina e seus leitores o que ele efetivamente se propõe fazer. 
Um código limpo precisa ter algumas características.

* Fácil de ler.
* Fácil de entender
* Precisa ser simples 
* Precisa ser pequeno.
* Não se ambíguo 
* Ter apenas um fluxo de execução

## O que  é um código sujo ou ruim?

Um código ruim geralmente causa grandes confusões aos seus mantenedores, levando ao acesso e o enfado. Algumas características de um código sujo:

* Muito grande, com muitas funções
* Muitas entradas de dados
* Vários fluxos de execução
* Linguagem ambígua
* Não expressa com clareza o que se propõe
* Várias responsabilidades atribuídas a ele.  

## Qual o custo de ter um código ruim ?

O custo de ter um código ruim se reflete primeiramente em manutenção, pois serão gastos mais horas para dar manutenção em uma funcionalidade ou recurso. Segundo, podemos destacar mais esforço empregado para reescrita do mesmo recurso para melhoria da funcionalidade, gerando mais gastos para o projeto.

Por fim, pode existir presença de bus, que compromete a eficiência e o fluxo de execução da funcionalidade. Gerando esforço de correção e dano ao produto.

![Produtividade x Tempo](https://miro.medium.com/v2/0*DHSq_WegOln3RB5a)

Quanto mais confuso o código, mais tempo é necessário para a sua manutenção.

## A responsabilidade sobre o código sujo

A responsabilidade sobre o código sujo é do desenvolvedores, em vista que são eles que fazem as implementações, embora tenha pressão do negócio e outros demandam que exige rapidez, mas nós como bons devs, devemos garantir a qualidade das implementações.

## Como evitar o código sujo?

Cada desenvolvedor deve colocar em sua consciência que um código mal desenhado vai gerar custo e dificuldade de manutenção. Partindo desses princípios é muito importante o time adotar como padrão o mecanismo de revisão de código, para apontar melhorias e sugestões. 

Também é importante o auxílio de ferramentas de análise estática de código, como o SonarQube.

Um ponto importante deve ser a arquitetura adotada. Que deve privilegiar implementações pequenas de cada pedaço de código com responsabilidades bem definidas.

Também é importante estabelecer uma convenção de nomenclaturas, para funções, classes, arquivos, variáveis, constantes, PR, commits e etc.

## Sujeira de código x Arquitetura

Muitas vezes a sujeira do código está relacionada a uma arquitetura ruim, onde não deixa muita claro os limites de implementações ou até mesmo arquitetura mais acopladas, onde  boas partes das implementações são feitas em ponto da camada. Gerando muitas implementações de regra de negócio e técnico. 
