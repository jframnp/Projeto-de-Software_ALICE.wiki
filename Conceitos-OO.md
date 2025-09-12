# Conceitos de Orientação a Objetos

Durante o desenvolvimento, aplicamos os seguintes conceitos:

- **Encapsulamento:** Os métodos "andar" e "falar" foram definidos dentro de cada personagem, ocultando sua implementação interna.
- **Herança:** O personagem "Dragão" herda da classe "AnimalFantástico", que já possui métodos básicos como "andar" e "emitirSom".
- **Polimorfismo:** O método "andar" foi usado tanto pelo Menino quanto pelo Dragão, mas com comportamentos diferentes (andar humano x andar de quatro patas).
- **Modularização:** Cada cena foi organizada em métodos separados (Cena1, Cena2, Cena3…), facilitando manutenção.
- **Concorrência:** O menino anda ao mesmo tempo em que o dragão fala.
- **Persistência de Estado:** Após atravessar o rio, a posição dos personagens é mantida para a próxima cena.