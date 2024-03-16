## O que é o código?

O código é a escrita da especificação de requisitos, seja de negócio ou técnico, que é passado para a máquina para sua execução. 

O tempo passou e a programação baseada em cartões perfurados também, mas  o código ainda continua sendo a forma mais eficiente e simples de expressarmos a execução desses requisitos atualmente, convertendo ideia de negócio em trabalho computacional.

Para Uncle Bobi  “O código é a linguagem na qual expressamos os nossos requisitos”.

## O que é um código limpo?

Um código limpo é aquele que expressa de maneira clara e objetiva o que se propõe fazer, tanto para os usuários como para a máquina que irá processá-los.

Geralmente apresenta algumas dessas características:
* Fácil de ler;
* Fácil de entender;
* É pequeno;
* Não é ambíguo e
* Possui apenas um fluxo de execução.


## O que  é um código sujo?

Um código sujo geralmente causa grandes confusões aos seus mantenedores, levando ao cansaço e enfado. 

O código sujo muitas vezes se revela muito complexo e arriscado fazer alterações, quase ninguém quer alterá-los ou fazer melhorias, isso porque geralmente existe a possibilidade de aparecer bugs.

Geralmente um código sujo apresenta algumas dessas característica:

* Ele é muito grande;
* Muitas entradas de dados;
* Vários fluxos de execução;
* Ele é ambígua;
* Não expressa com clareza o que se propõe;
* Tem várias responsabilidades;
* Existe muito acoplamento.
 

## Qual o custo de ter um código ruim?

O custo de ter um código sejo se reflete primeiramente em manutenção, e é caro. Analisando esse quesito, serão gastos mais horas para fazer uma sustentação de um recurso. Tempo esse que poderia ser gasto em criação de novas inovações, por exemplo.

Segundo, podemos destacar o esforço empregado para reescrita de algumas partes do código, gerando mais gastos para manter o mesmo recurso existente.

Por fim, podemos destacar a existência de bus, que compromete a eficiência e o fluxo de execução da funcionalidade. Isso porque, o código sujo dificulta a aplicação dos testes, muitas vezes ficando difícil cobrir todos os cenários como deveria, comprometendo assim qualidade do produto.

Abaixo podemos vê um gráfico que relaciona o **esforço de correçã**o e **dano ao produto** de um código sujo.

![Produtividade x Tempo](https://miro.medium.com/v2/0*DHSq_WegOln3RB5a)

**Figura 1.** _Quanto mais confuso o código, mais tempo é necessário para a sua manutenção._


## A responsabilidade sobre o código sujo

Cada desenvolvedor deve possuir a consciência que um código mal desenhado vai gerar custo e dificuldade de manutenção. Partindo deste cenário, é de  fundamental importância que o time adote padrões e mecanismo de revisão de código, para apontar melhorias e sugestões.  Também é importante o auxílio de ferramentas de análise estática de código, como o SonarQube.

Um ponto importante é com relação a arquitetura adotada. Essa deve privilegiar implementações pequenas de cada lógica de negócio, e com responsabilidades claras e bem definidas.

Também é importante estabelecer uma convenção de nomenclaturas para funções, classes, arquivos, variáveis, constantes, PR, commits e etc.


## Sujeira de código x Arquitetura

Muitas vezes a sujeira do código está relacionada a uma arquitetura ruim, onde a arquitetura não deixa muita claro os limites de cada camada, ou até mesmo permite gerar muitos acoplamentos entre os objetos.

Podemos exemplificar com arquiteturas onde a regra de negócio está junta com a lógica da aplicação, que também está junto com a lógica de persistência de dados. Gerando 3 responsabilidades para uma única camada da aplicação.

O ideal seria adotar arquiteturas onde cada camada teria sua responsabilidade bem clara e definida e com implementações pequenas, como se fosse pequenos fragmentos que devem ser acoplados para serem usados.

