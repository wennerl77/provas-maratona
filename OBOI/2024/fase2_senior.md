# OBOI Segunda Fase Nível Sênior

- Fonte: https://neps.academy/br/competition/2207
- Data: 2024-09-21
- Problemas: 6

---

## A. Aposta da Final

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Você está em um grande torneio de esportes, e dois times estão prestes a competir na final. Como um grande fã de apostas esportivas, você foi até uma casa de apostas para tentar ganhar algum dinheiro. Os dois times têm chances de vitória, mas você quer garantir que vai apostar de forma inteligente.

O primeiro time tem uma chance de vencer de $A/100$, enquanto o segundo time tem uma chance de vencer de $B/100$, onde $A$ e $B$ são inteiros, e a soma deles é sempre $100$. A casa de apostas está oferecendo odds para a vitória de ambos os times.

### O que é uma odd?
Em apostas, uma odd indica o quanto você receberá de retorno se sua aposta for bem-sucedida. Por exemplo, se você apostar $1$ real com uma odd de $3$, receberá $3$ reais de volta se vencer ($2$ de lucro + $1$ da aposta original), e não receberá nada se perder.

Agora, a casa de apostas oferece as odds $X$ para a vitória do primeiro time e $Y$ para a vitória do segundo time. Sua tarefa é decidir qual aposta vale mais a pena: apostar no primeiro time, no segundo time ou se tanto faz.

A aposta que "vale mais a pena" é o valor esperado do retorno é o maior possível.

#### Entrada
A primeira linha contém dois inteiros $A$ e $B$ $(1 \leq A, B \leq 100)$, representando as chances de vitória do primeiro e do segundo time, respectivamente. A soma de $A$ e $B$ será sempre $100$.
A segunda linha contém dois inteiros $X$ e $Y$ $(1 \leq X, Y \leq 100)$, representando as odds para a vitória do primeiro e do segundo time, respectivamente.

#### Saída
Escreva apenas um inteiro na saída:
* 1 se apostar no primeiro time for mais vantajoso.
* 2 se apostar no segundo time for mais vantajoso.
* 0 se as duas apostas forem igualmente vantajosas.

#### Exemplo 1 — entrada
```
70 30
1 4
```
#### Exemplo 1 — saída
```
2
```

#### Exemplo 2 — entrada
```
80 20
1 4
```
#### Exemplo 2 — saída
```
0
```

#### Exemplo 3 — entrada
```
10 90
50 5
```
#### Exemplo 3 — saída
```
1
```

---

## B. B - Soma de Xor

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 40*

Você tem $N$ inteiros $v_1, v_2, \cdots , v_n$. Calcule a soma do xor de todos os intervalos desses inteiros, ou seja, calcule
$$\sum_{l = 1}^{n} \sum_{r=l}^n (v_l  \oplus v_{l+1}\oplus \cdots \oplus v_r)$$
Caso você não saiba o que é xor, [leia aqui](https://pt.wikipedia.org/wiki/Ou_exclusivo)
#### Entrada
Você recebe $N$ inteiros na primeira linha. Na segunda linha, você recebe $N$ inteiros $x_1, x_2, \cdots x_n$.

#### Saída
Imprima a soma do xor de todos os intervalos.

#### Restrições
As restrições do exercício deve ser informada através de listas, conforme o exemplo abaixo:

* $1 \leq N \leq 10^5$
* $x_i \leq 2^{30}-1$
* É garantido que a resposta total é menor que $2^{64}$

#### Informações sobre a pontuação
* (25 pontos) $N \le 10^3$
* (75 pontos) Sem restrições adicionais


#### Exemplo 1 — entrada
```
4
1 1 1 1
```
#### Exemplo 1 — saída
```
6
```

#### Exemplo 2 — entrada
```
4
1 2 3 4
```
#### Exemplo 2 — saída
```
30
```

---

## C. C - Jogo na árvore

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 70*

Pedro e Felipe aprenderam um novo jogo! Ele funciona da seguinte maneira. Primeiro, eles pegam o tabuleiro, que tem o formato de uma árvore (Um grafo sem ciclos e conexo), e o tabuleiro também contém um valor especial $x$. Eles fazem a seguinte jogada alternadamente, e Pedro começa jogando:

* Escolhe uma componente conexa do grafo, pega o vértice de menor valor dessa componente, e remove esse vértices, criando novas componentes conexas menores.

Quem pegar o vértice especial ganha.

Por exemplo, na árvore com arestas: $[1, 5], [1, 3], [1, 4], [5, 2]$, e vértice especial $2$, no primeiro turno, Pedro só tem a opção de pegar a componente conexa que é a árvore inteira, e então, remover o menor vértice dela, que é o $1$. Depois disso, temos $4$ componentes conexas, a $5, 2$, $4$, $3$. Então, Felipe pode ganhar, pegando a componente conexa $5, 2$, e então removendo o vértice $2$.

Agora, se na mesma árvore, o vértice especial fosse o $5$, se o Felipe removesse o $2$, no próximo turno Pedro removeria o $5$ e ganharia, então, outra jogada possível é o Felipe remover o $3$, e então, só sobra as componentes conexas $4$ e $5, 2$, e então, o Pedro pode ganhar removendo o vértice $4$, que ai Felipe ia ser forçado a remover o vértice $2$, e então ele conseguiria remover o vértice $5$.

Felipe percebeu que, dada a árvore e o vertice especial $x$, ele poderia descobrir facilmente quem ganha o jogo, sem nem o jogo acontecer! Como ele está com preguiça de fazer os cálculos, ele pediu para você falar pra ele quem ganha em cada caso! Ou seja, dada uma árvore, para todo $x$ entre $1$ e $n$, diga quem ganha, Pedro ou Felipe.

#### Entrada
Na primeira linha, você recebe um inteiro $N$, a quantidade de vértices. Nas próximas $N-1$ linhas, são dois inteiros $a, b$, uma aresta entre $a$ e $b$.

#### Saída
Imprima $N$ caracteres separados por um espaço, para o $i-$ésimo caractere, imprima $P$ caso o Pedro ganhe

#### Restrições
* $2 \leq N \leq 10^5$
* $1 \le a, b \le N, a \ne b$
* O grafo é uma árvore.

#### Informações sobre a Pontuação
* (25 pontos) $N \le 10^3$
* (25 pontos) Enraizando a árvore por $1$, se um vértice $u$ é mais profundo que um vértice $v$, então $u > v$ para todo $u$ e $v$.
* (50 pontos) Sem restrições adicionais


#### Exemplo 1 — entrada
```
5
1 5
1 3
1 4
5 2
```
#### Exemplo 1 — saída
```
P F F F P
```

---

## D. D - Pompoms Coloridos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 40*

Você está montando bonecos personalizados para um grande festival de arte. Cada boneco precisa ser decorado com dois pompons coloridos, e para deixá-los mais divertidos, há uma condição importante: os dois pompons precisam ser de cores diferentes.

Você tem várias caixas de pompons, onde cada caixa contém pompons de uma cor específica. Cada cor é representada por um número de $1$ a $N$, e você tem um array $C_1, C_2, ..., C_N$, onde Ci representa quantos pompons da cor $i$ estão disponíveis.

Durante o festival, várias pessoas irão fazer perguntas sobre como montar os bonecos, serão feitas Q perguntas. Cada pergunta define um intervalo de cores de pompons $L, L+1, ..., R$, e você precisa dizer o maior número de bonecos que pode ser montado com pompons com as cores desse intervalo. Cada boneco Precisa de exatamente 2 pompons e eles precisam ter cores diferentes.

Sua tarefa é responder a todas as perguntas, informando quantos bonecos podem ser montados em cada intervalo de cores de pompons fornecido.

#### Entrada

A primeira linha contém um inteiro $N$, representando o número de cores de pompons.

A segunda linha contém $N$ inteiros $C_1, C_2, ..., C_N$, onde $C_i$ é o número de pompons da cor $i$.

A terceira linha contém um inteiro $Q$, representando o número de perguntas.

As próximas $Q$ linhas contêm dois inteiros $L$ e $R$, representando os extremos do intervalo de cores para cada pergunta.

#### Saída

Para cada pergunta, imprima um linha com um número inteiro: o máximo número de bonecos divertidos que podem ser montados usandos as cores do intervalo $[L, R]$.

#### Restrições
* $1 \leq N,Q \leq 10^5$
* $1 \leq C_i \leq 10^9$
* $1 \leq L \leq R \leq N$


#### Informações sobre pontuação

Para um conjunto valendo $20$ pontos, $R = L+1$

Para um conjunto valendo $20$ pontos, $N,Q \leq 100$ e $C_i \leq 50$

Para um conjunto valendo $20$ pontos, $N,Q \leq 1000$

Para um conjunto valendo $40$ pontos, Sem Restrições Adicionais


#### Exemplo 1 — entrada
```
6
1 4 2 5 1 5
3
1 6
3 5
1 1
```
#### Exemplo 1 — saída
```
9
3
0
```

---

## E. E - Assalto no Museu

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 70*


Lobo está muito ocupado estudando para a OBI, e por conta disso, ele está precisando de dinheiro. Então, ele teve a ideia de assaltar um museu!

Ele conseguiu a planta do museu. O museu é composto de $N$ salas, conectadas por $M$ corredores, onde cada corredor conecta duas salas. A sala $i$ contém um artefato que custa $x_i$ reais.

Em cada corretor, tem um segurança que, caso eles vejam o Lobo, eles vão suspeitar de algo, por isso, Lobo não quer passar por um corredor com um policial. Por sorte, ele descobriu que o policial que está no corredor $i$ tem um período de folga, do tempo $l_i$ até o $r_i$ (Ou seja, ele sai do corredor no tempo $l_i$, e volta para o corredor no tempo $r_i$, ou seja, ele fica fora do corredor do tempo $[l_i, r_i)$).

Lobo tem uma mochila que aguenta levar no máximo $K$ itens. E então, ele faz $Q$ perguntas do tipo
* Ao entrar na sala $v$ no tempo $t$, qual é a quantidade máxima de dinheiro que posso obter? Lobo se move muito rápido, então, assim que entra na sala $v$ no tempo $t$, ele pode se deslocar livremente por todos os corredores que não estão sendo vigiados por policiais naquele momento. Ele pode roubar qualquer item que encontrar pelo caminho, desde que o total dos itens roubados não ultrapasse a capacidade da mochila.

Responda cada uma das perguntas de Lobo.

#### Entrada
Na primeira linha, você recebe $3$ inteiros $N, M, K$, a quantidade de salas, a quantidade de corredores e a capacidade máxima da mochila.

Depois disso, segue uma linha com $N$ inteiros, onde o $i$--éismo inteiro é o valor do artefato na sala $i$.

Nas próximas $m$ linhas, contém $4$ inteiros. Na $i$-ésima dessas linhas, temos os inteiros $a_i, b_i, l_i, r_i$, avisando que o $i$-ésimo corredor conecta as salas $a_i$ e $b_i$, e que o policial desse corredor sai no tempo $l_i$ e volta no tempo $r_i$.

Na próxima linha, temos um inteiro $q$, a quantidade de perguntas.
Nas próximas $Q$ linhas, recebemos dois inteiros $v, t$, o vértice e o tempo da pergunta.

#### Saída
Imprima $q$ linhas, cada um conténdo um inteiro. O i-ésimo inteiro é a resposta da $i$-ésima pergunta.

#### Restrições
As restrições do exercício deve ser informada através de listas, conforme o exemplo abaixo:

* $2 \leq N \leq 5\times 10^4$
* $1 \le M \leq 5 \times 10^4$
* $1 \le K \le 5$
* $1 \le x_i \le 5 \times 10^4$
* $1 \le a_i, b_i \le N, 1 \le l_i, r_i \le 5 \times 10^4$ 
* $1 \le q \le 5 \times 10^4$
* $1 \le v \le N, 1 \le t \le 5 \times 10^4$

#### Informações sobre a pontuação
* (20 pontos) Todos os números do input são menores que $10^3$
* (20 pontos) $l_i = 1, r_i = 2, t = 1$
* (60 pontos) Sem restrições adicionais

#### Exemplo 1 — entrada
```
4 4 1
2 4 8 16
1 2 1 3
2 3 2 4
3 4 1 5
4 1 3 4
4
2 1
4 1
2 3
1 4
```
#### Exemplo 1 — saída
```
4
16
16
2
```

---

## F. F - Sequência de Peças

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 70*

Depois de Terminar de montar um quebra-cabeça, Leo (Paes) achou uma sequência infinita de números que começa com $1, 2, 3, ...$ até o infinito. Ele colocou essa sequência no vértice 1.

Todos os outros vértices também vão ter uma sequência atrelada a eles e são formados a partir de operações de split ou merge:

* $Split$ (divisão): Possui um vértice de entrada e cria dois novos vértices (que são chamados de vértice de saída dessa operação). Os números são distribuídos alternadamente entre as duas saídas, ou seja, se a sequência no vértice de entrada é $A_1,A_2,A_3,A_4...$, então o primeiro vértice da saída vai ter a sequência $A_1,A_3,A_5...$, enquanto o segundo vai ter $A_2,A_4,A_6...$

* $Merge$ (fusão): Possui dois vértices de entrada que criam um único novo vértice (que vai ser o vértice de saída dessa operação). A nova sequência é criada intercalando números das duas entradas. Ou seja, se o primeiro vértice de entrada for $A_1,A_2,A_3,...$ e o segundo for $B_1,B_2,B_3...$, então a sequência do vértice de saída será $A_1,B_1,A_2,B_2,A_3,B_3...$.

Começando com a sequência do vértice 1, Leo vai criar uma rede de vértices utilizando $N$ $Splits$ e, em seguida, $M$ $Merges$. Além disso:

* Cada vértice é usado como entrada em no máximo 1 operação de $Split$ ou $Merge$.
* Cada vértice é usado como saída em no máximo 1 operação de $Split$ ou $Merge$.
* Todos os $Splits$ são aplicados antes de todos os $Merges$.
* Nenhum número aparece numa operação de $Split$ mais de $12$ vezes. Ou seja, a sequência de operações que foram feitas para gerar qualquer vértice nunca possui mais de 12 operações de $Split$.

Luca olhou todas essa rede de sequências gigantes (na verdade, infinitas) feitas pelo seu amigo Leo e agora quer testar pra ver se ele sabe como está cada uma delas fazendo perguntas do tipo: dado $V$ e $K$, qual o $K-$esimo menor elemento presente na sequência do vértice $V$?

#### Entrada
A primeira linha contém um inteiro $N$: O número de $Splits$.

As próximas $N$ linhas contém 3 inteiros cada: $A_i,B_i,C_i$, representando uma operação de $Split$. Isso quer dizer que Leo colocou o vértice com índice $A_i$ como entrada na operação $Split$ e os vértices com índices $B_i$ e $C_i$ foram gerados.

Por conveniência, $B_i = 2\times i$ e $C_i = 2\times i + 1$.

A próxima linha contém um inteiro $M$: O número de $Merges$.

As próximas $M$ linhas contém 3 inteiros cada: $D_i,E_i,F_i$, representando uma operação de $Merge$. Isso quer dizer que Leo colocou os vértice com índices $D_i$ e $E_i$ como entradas na operação $Merge$ e o vértice com índice e $F_i$ foi gerado.

Por conveniência, $F_i = 2\times N + i + 1$.

A próxima linha contém um inteiro $Q$: a quantidade de perguntas.

As próximas $Q$ linhas vão ter 2 inteiros $V$ e $K$, representando uma pergunta de qual o $K-$esimo menor elemento presente na sequência do vértice $V$.

#### Saída
Para cada pergunta, imprima o $K$-ésimo menor número na sequência do vértice $V$.

#### Restrições
* $1 \leq N,Q \leq 800$
* $0 \leq M \leq 800$
* $1 \leq K \leq 10^9$
* $ 1 \leq V \leq 2 \times N + M+1$
* $B_i = 2\times i$
* $C_i = 2\times i+1$.
* $F_i = 2\times N + i + 1$

#### Exemplo 1 — entrada
```
2
1 2 3
2 4 5
1
3 4 6
3
6 3
5 2
6 7
```
#### Exemplo 1 — saída
```
4
7
9
```
