# Conceitos de Orientação a Objetos

Durante o desenvolvimento, aplicamos os seguintes conceitos:


## Encapsulamento: A "Mochila Mágica" de Cada Personagem

> **O que é:** Em POO, Encapsulamento é a ideia de agrupar os dados (o que um objeto é) e os comportamentos (o que ele faz) em uma única "cápsula", protegendo sua complexidade interna.

Imagine que cada personagem da sua história é um "objeto" no mundo da programação. O nosso protagonista, **Peixe 1**, é um exemplo perfeito. Dentro de sua "mochila mágica" invisível, ele carrega seus **atributos**: seu `nivelDeFome`, sua `posicaoNoMar`, e seu `estadoEmocional` (que muda de curioso para horrorizado e, finalmente, para determinado).

Ele também tem suas próprias ferramentas, que são seus **métodos** (ações): `nadar()`, `chorar()`, e o mais importante, `terIdeia()`. Quando ele tem a grande ideia na **cena 30**, nós, como espectadores, vemos apenas o resultado ("!"). Não precisamos entender toda a tempestade de emoções, memórias e lógica que aconteceu dentro de sua mente. Tudo está perfeitamente organizado e protegido dentro do objeto `Peixe 1`.

## Herança: A "Árvore Genealógica" do Oceano

> **O que é:** Herança permite que uma nova classe "herde" características e habilidades de uma classe já existente, criando uma família de objetos relacionados.

Na sua história, todos os peixes pertencem a uma grande família. Poderíamos ter uma classe-mãe `Peixe`, que sabe fazer coisas básicas que todo peixe faz, como `nadar()` e `comer()`.

Tanto a classe `PeixeComum` (da qual **Peixe 1**, **Peixe 2** e o **Peixe Pai** fazem parte) quanto a classe `Tubarão` são "filhos" da classe `Peixe`. Eles herdam tudo que um peixe faz, mas cada um tem seus talentos especiais. O `Tubarão`, por exemplo, além de saber `nadar()`, tem um método exclusivo herdado de sua natureza: `assustarHumano()`.

## Polimorfismo: "Muitas Formas" de Reagir

> **O que é:** Polimorfismo é a capacidade de diferentes objetos responderem à mesma mensagem (ou método) de maneiras completamente diferentes.

Pense na situação "encontrar um lixo no mar". A forma como cada personagem reage a isso muda drasticamente:

* O **Peixe Pai** (cena 16) responde à presença do lixo comendo-o, o que tragicamente resulta em sua morte.
* O **Tubarão** (cena 34) responde usando o lixo como um gatilho para iniciar o método `assustarHumano()`.
* O **Peixe 1**, transformado pela sua jornada, responde ao lixo criando um plano para eliminá-lo.

A mesma situação provoca reações (métodos) completamente diferentes, dependendo de quem é o personagem e de suas experiências. Isso é Polimorfismo.

## Modularização: Contando a História em "Capítulos"

> **O que é:** Modularização é a prática de quebrar um sistema grande em partes menores e independentes (módulos), tornando-o mais fácil de criar e entender.

Sua narrativa é perfeitamente modularizada. Podemos vê-la como "capítulos" de um livro ou módulos de um software:

* **Módulo 1: "A Tentação"** (Cenas 1-13): Apresenta o problema e os personagens.
* **Módulo 2: "O Flashback"** (Cenas 14-19): Um capítulo autocontido que nos dá o contexto.
* **Módulo 3: "A Tragédia e a Culpa"** (Cenas 20-29): O grande ponto de virada da história.
* **Módulo 4: "A Solução"** (Cenas 30-45): A resolução do conflito.

Cada "capítulo" tem seu próprio foco e resolve uma parte da história. Juntos, eles formam a jornada completa. Em programação, fazemos o mesmo para que o código seja organizado e fácil de manter.

## Concorrência: Ação em Paralelo

> **O que é:** Concorrência é a execução simultânea de múltiplas tarefas ou processos.

A **cena 34** é o melhor exemplo. Enquanto o `Humano`, na superfície, executa a ação de `jogarLixo()`, o `Tubarão`, no mar, executa a ação de `detectarEPerseguir()`. As duas coisas acontecem ao mesmo tempo, em "threads" diferentes (acima e abaixo da água), para criar a tensão e o avanço da história.

## Persistência de Estado: A "Memória" que Motiva

> **O que é:** Persistência é a capacidade de um objeto salvar suas informações (seu "estado") para que não sejam perdidas. É, essencialmente, a memória do objeto.

A memória é o verdadeiro motor da sua história.

* O **Peixe 2** é definido por uma memória persistente: seu atributo `lembrancaDoPai` está sempre "salvo" dentro dele. Esse estado salvo dita suas ações e seu aviso ao Peixe 1.
* Após a tragédia da **cena 28**, o estado do **Peixe 1** muda para sempre. Um novo atributo, `sentimentoDeCulpa = true`, é "salvo" nele. É essa memória, essa informação que persiste, que o motiva a mudar o mundo. A cena final, onde ele se lembra do amigo, é a prova de que esse estado foi o legado mais importante da história.