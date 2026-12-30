# OBOI 2024 - Primeira Fase - Nível Pleno

- Fonte: https://neps.academy/br/competition/2006
- Data: 2024-08-03
- Problemas: 4

---

## A. Pedras

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*

Enzo e Lalic vivem fazendo apostas um com o outro, e dessa vez, Enzo criou um jogo para eles apostarem mais. O jogo funciona da seguinte maneira:

* Primeiro eles empilham $N$ pedras, e então, eles jogam em turnos alternados. Enzo joga primeiro e tira exatamente 2 pedras da pilha. Depois, Lalic tira exatamente 1 pedra. E eles jogam alternadamente até não poderem fazer mais movimentos. Quem não puder jogar mais perde.

Lalic estuda matemática a um bom tempo e, por isso, percebeu que, dependendo da quantidade inicial de pedras, o resultado do jogo já está definido! Porém, ele está com dificuldade de descobrir quem que ganha em cada jogo, e pediu sua ajuda para isso. Escreva um código que, dado a quantidade de pedras na pilha, diz quem ganha.

#### Entrada
A primeira e única linha recebe um inteiro N, a quantidade inicial de pedras na pilha.

#### Saída
Seu programa deve imprimir uma única palavra, indicando quem ganhou: Imprima "Lalic" (sem aspas) caso Lalic ganhe o jogo, e imprima "Enzo" (sem aspas) caso Enzo ganhe o jogo.

#### Restrições

* $ 1 \leq N \leq 2*(10^9) $
#### Informações sobre a pontuação

* (10 pontos) $ N \leq 3 $
* (40 pontos) $ N \leq 10^8 $
* (50 pontos) Sem restrições adicionais

##### Nota
* No primeiro exemplo, o jogo decorre da seguinte maneira: Começamos com 5 pedras. Então, Enzo tira 2 pedras, Lalic tira 1 , Enzo tira 2 e Lalic não pode mais jogar, já que não há mais pedras na pilha, e Enzo ganha.

* No segundo exemplo, começamos com 7 pedras. Então, Enzo tira 2 pedras, Lalic tira 1, Enzo tira 2, Lalic tira 1 e Enzo não pode mais jogar, já que só há 1 pedra na pilha, e Lalic ganha.

#### Exemplo 1 — entrada
```
5
```
#### Exemplo 1 — saída
```
Enzo
```

#### Exemplo 2 — entrada
```
7
```
#### Exemplo 2 — saída
```
Lalic
```

---

## B. B - Cartomância

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*


 Enzo e seu arqui-inimigo Lobo estão competindo na fase final da seleção do mais novo membro da SBC (Sociedade Brasileira de Cartomancia). A seleção é muito simples, e consiste de uma prova com $N$ questões, com cada questão tendo duas alternativas: A e B. Quem acertar mais questões conquista a tão sonhada vaga. As questões não possuem enunciado, já que o objetivo é fazer os candidatos adivinharem o gabarito.
 O gabarito consiste de uma string $G$, onde cada caractere tem um significado. No i-ésimo caractere:
- "A" significa que a resposta da i-ésima questão é a alternativa A
- "B" significa que a resposta da i-ésima questão é a alternativa B
-  "?" significa que a resposta da i-ésima não está definida, e será decidida só depois dos candidatos enviarem suas resposta (A SBC tem um favorito).

Antes do início da prova, cada um deles tem uma string, onde cada caractere tem um significado. No i-ésimo caractere:

- "A" significa que o competidor vai marcar a alternativa A na i-ésima questão.
- "B" significa que o competidor vai marcar a alternativa "B" na i-ésima questão
- "?" significa que ele ainda não decidiu, e só vai decidir durante a prova (Ou seja, a SBC não tem acesso a essa resposta).

Dada a resposta do Enzo, do Lobo e o gabarito, diga qual o possível resultado do jogo. Perceba que tem casos em que nós não conseguimos saber quem ganha o jogo.

#### Entrada
A primeira linha recebe um inteiro $N$, a quantidade de perguntas. A próxima linha contém uma string de $N$ caracteres, representando a resposta de Enzo. A próxima linha contém uma string de $N$ caracteres, representando a respota do Lobo. A última linha contém mais uma string, representando o gabarito das questões.

#### Saída
Seu programa deve imprimir uma única palavra, indicando o resultado: Imprima "Enzo" caso Enzo ganhe o jogo; Imprima "Lobo" caso Lobo ganhe o jogo; Imprima "Empate" caso o jogo acabe em empate; Imprima "Indefinido" caso não conseguimos descobrir qual o resultado do jogo.

#### Restrições
As restrições do exercício deve ser informada através de listas, conforme o exemplo abaixo:

*  $1 \le N \le 10^5$
* Todas as letras são "A", "B" ou "?".

#### Informações sobre a Pontuação

* (20 pontos) $N \le 10$
* (20 pontos) Não tem caracteres de "?".
* (20 pontos) O gabarito do Lobo é o mesmo que o do Enzo.
* (40 pontos) Sem restrições adicionais. 


#### Exemplo 1 — entrada
```
3
ABA
?BB
BBB
```
#### Exemplo 1 — saída
```
Lobo
```

#### Exemplo 2 — entrada
```
3
AAA
??B
AAA
```
#### Exemplo 2 — saída
```
Enzo
```

#### Exemplo 3 — entrada
```
3
AAA
??B
AA?
```
#### Exemplo 3 — saída
```
Indefinido
```

#### Exemplo 4 — entrada
```
3
ABA
AAB
?BB
```
#### Exemplo 4 — saída
```
Empate
```

#### Exemplo 5 — entrada
```
1
?
A
A
```
#### Exemplo 5 — saída
```
Indefinido
```

---

## C. C - Espelhos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 40*

  Ortsac adora brincar com números! Sabendo disso, seu amigo Lobo deu um presente para ele: uma sequência de $N$ elementos, $a_1,a_2, \cdots a_n$, com os números 0, 1, 2, 5, 6, 8, 9 e um espelho. Uma operação que Ortsac pode fazer é a seguinte:
  
> Pegar um intervalo $[l, r]$ da sequência, apagar ele, e escrever o que apareceu no espelho. Ou seja, $0$ vira $0$, $1$ vira $1$, $2$ vira $5$, $5$ vira $2$, $6$ vira $9$, $8$ vira $8$ e $9$ vira $6$.

Por exemplo, se a sequência for $1, 1, 2, 5, 1, 0, 6, 9, 5, 2$, e ele escolhe aplicar a operação no intervalo $[3, 8]$, a sequência vira $1, 1, 5, 2, 1, 0, 9, 6, 5, 2$. Ortsac também ama o número $3$, por conta disso, ele também pega intervalos $[L, R]$, escreve o número $a_la_{l+1}\cdots a_r$, e vê se o número é divisível por $3$.

Por exemplo, se a sequência é $1, 1, 2, 5, 1, 0, 6, 9, 5, 2$, e ele faz uma pergunta para o range $[2, 5]$, ele olha o número $1251$ e verifica se ele é divisível por $3$, que nesse caso é!

Ortsac está com dificuldades para fazer essas contas enormes com os números, e pediu sua ajuda! Ele vai te dar $Q$ perguntas da forma:

* ? $L, R\rightarrow$ Você deve responder se o número $a_l a_{l+1} \cdots a_r$ é divisível por $3$ ou não.
* ! $L, R \rightarrow$ Você deve aplicar a operação espelho nos elementos de $L$ até $R$

 #### Entrada
A primeira linha contém um inteiro $N$, que representa a quantidade de inteiros na sequência.
Na próxima linha, temos $N$ inteiros $a_1, a_2, \cdots, a_N$, os números na sequência.
Depois disso, recebemos um $Q$, a quantidade de operações que Ortsac vai fazer. Nas próximas $Q$ linhas, recebemos um caractere:
* ? caso for uma operação de pergunta
* ! caso for uma operação espelho

e um intervalo $[L, R]$.
#### Saída
Para cada operação de pergunta, responda com "S" caso o número daquele intervalo for divisível por $3$, e com "N" caso contrário (sem aspas).
#### Restrições
* $N, Q \le 10^5$
* $a_i = 0, 1, 2, 5, 6, 8$ ou $9$.
* Em cada operação, $1 \le L \le R \le N$
#### Informações sobre a pontuação
* (10 pontos) $N \le 15$
* (20 pontos) $N, Q \le 10^3$
* (20 pontos) Em cada operação, $L = R$
* (50 pontos) Sem restrições adicionais



#### Exemplo 1 — entrada
```
10
0 1 2 5 6 8 9 8 5 2
5
? 1 8
! 4 9
! 5 7
? 4 7
? 1 10
```
#### Exemplo 1 — saída
```
S
N
N
```

---

## D. D - Xadrez

*Limite de tempo: 2.0 s — Memória: 256 MB — Pontos: 50*

Fernando gosta muito de xadrez, mesmo sem entender as regras do jogo. 
Ele acha que o rei é uma peça que pode mover para qualquer casa com distância¹ menor ou igual a $K$ dele, e que o objetivo do jogo é colocar $N$ reis que não se atacam² no tabuleiro. Por exemplo, se $K = 2$, um rei na posição d5 pode se mover para qualquer uma dessas casas verdes:
![50%](https://i.imgur.com/eGFu0J4.png)
E, para $N = 3$, um arranjo válido com $K = 3$ seria:
![50%](https://i.imgur.com/0HSM1uv.png)
Fernando está se divertindo bastante jogando "xadrez", mas ele acha que logo não haverá jogos que ele não jogou. Então, ele quer saber, dados um $N$ e um $K$, quantas posições válidas existem.

Mais formalmente, Fernando quer saber quantos arranjos de $N$ reis que andam $K$ casas cada existem em um tabuleiro $8 × 8$, de forma que não há dois reis que se atacam².

¹ *Aqui, a distância entre duas casas é igual ao máximo entre a diferença horizontal e diferença vertical das duas posições. Essa distância é conhecida como distância de Chebyshev.*
² *Dois reis se atacam quando é possível mover um rei para a posição do outro em um turno.*

#### Entrada
A primeira e única linha contém dois inteiros $N$ e $K$,  a quantidade de reis colocados num tabuleiro $8 × 8$ e a distância que cada rei pode andar, respectivamente.

#### Saída
Seu programa deve imprimir um único inteiro, a quantidade de maneiras de colocar $N$ reis que andam uma distância $K$ de modo que não existam dois deles que se atacam.

#### Restrições
* $1 \leq N \leq 64$
* $2 \leq K \leq 7$

### Informações sobre a pontuação
* (10 pontos) $N = 1$
* (30 pontos) $1 \leq N \leq 9$
* (60 pontos) Sem restrições adicionais

#### Exemplo 1 — entrada
```
3 2
```
#### Exemplo 1 — saída
```
15468
```

#### Exemplo 2 — entrada
```
2 7
```
#### Exemplo 2 — saída
```
0
```
