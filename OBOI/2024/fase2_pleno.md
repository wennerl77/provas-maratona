# OBOI Segunda Fase Nível Pleno

- Fonte: https://neps.academy/br/competition/2206
- Data: 2024-09-21
- Problemas: 5

---

## A. Zelda

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

O jogo favorito do Murilo é Zelda: Ocarina of Time. Ele gosta tanto do jogo que ele decidiu reprogramar o jogo do zero. Ele já está com quase tudo pronto, exceto por uma parte que ele achou muito complicada, e para isso ele pediu a sua ajuda.

O jogo tem um sistema de tocar música em um instrumento chamado ocarina. Cada botão do controle (Que são os botões das setinhas: Cima, Baixo, Esquerda e Direita, e os botões de ação: A e B, dando no total 6 botões) representa uma nota a ser tocada, e se ele tocar seis notas em uma ordem especifica, o Link (Personagem principal do jogo) começa a tocar uma música!

Então por exemplo, imagine que as melodias que o Link sabe são as seguintes:
* Canto da Zelda: Composta pelos botões Esquerda, Cima, Direita, Esquerda, Cima, Direita
* Música da Saria: Composta pelos botões Baixo, Direita, Esquerda, Baixo, Direita, Esquerda
* Música da tempestade: Composta pelos botões A, Baixo, Cima, A, Baixo, Cima
Então, se o Link apertar os botões Esquerda, Cima, Direita, Esquerda, Cima, Direita, o programa tem que detectar que o jogador quer tocar o canto da Zelda, e começar a tocar essa música sozinho.

Sua tarefa é, sabendo quais músicas o Link sabe atualmente, para cada uso da ocarina, dizer qual música o jogador quer tocar. 

#### Entrada
A primeira linha contém dois inteiros $N, Q$, a quantidade de músicas que o link sabe e quantas vezes ele vai usar a ocarina respectivamente.

Depois disso, segue $N$ linhas, onde cada uma contém uma palavra e 6 caracteres. A palavra é qual música o Link sabe, e os 6 caracteres são os botões que o Link tem que tocar para tocar a música. Os caracteres são: A, B, U, D, L, R, onde A, B são os botões A e B, e U é o botão de Cima, D é o botão de baixo, L é o botão da Esquerda, e R é o botão da Direita.

Depois disso, segue mais $Q$ linhas, onde cada linha contém uma sequência de $6$ caracteres, que também são os botões A, B, U, D, L, R.

#### Saída
Para cada uma das $Q$ linhas, responda:
* "Nao existe musica" Caso a  música não esteja na lista de músicas que o link conhece
* O nome da música que ele está tocando, caso contrário

#### Restrições
* $N, Q \le 2 \times 10^4$
* A quantidade de caracteres no input não passa de $10^6$ 

#### Exemplo 1 — entrada
```
3 5
Canto_Da_Zelda L U R L U R
Musica_Da_Saria D R L D R L
Musica_Da_Tempestade A D U A D U
L U R L U R
A D U A D U
L U R U U R
D R L D R L
A A A A A A
```
#### Exemplo 1 — saída
```
Canto_Da_Zelda
Musica_Da_Tempestade
Nao existe musica
Musica_Da_Saria
Nao existe musica
```

---

## B. B - Jogo Baiano

*Limite de tempo: 2.0 s — Memória: 256 MB — Pontos: 50*

Depois de conseguir 5000 de rating no codeforces, Fernando, **o Fera**, ficou entediado e foi buscar mais desafios informáticos em Xique Xique, Bahia e lá foi desafiado pelo Sigma da Bahia a resolver um desafio tradicional da cidade. O desafio consiste no seguinte:
   * Você inicialmente tem $N$ pilhas de pedra e a i-ésima tem a altura de $c_i$ pedras. O desafio é fazer com que todos as pilhas tenham a mesma altura $X$ com o menor custo total possível. O custo para transformar a altura de uma pilha de $a$ para $b$ é a diferença entre  a quantidade original e a nova, ou seja, $|a - b|$. Determine o menor custo total possível.

Mas, como Fernando é o Fera, o Sigma da Bahia decidiu deixar o desafio mais difícil. Para isso, ele fará $Q$ alterações no grupo de pilhas a ser considerado para o desafio:

*  __Tipo 0__: Uma pilha de altura $x$ é adicionada.
* __Tipo 1__: Uma pilha de altura $x$ é removida (se houverem múltiplas pilhas com $x$ pedras, apenas uma delas é removida) Caso, após essa alteração, não tenha mais nenhuma pilha de pedras, imprima $-1$.

O Sigma da Bahia é bonzinho, então, é garantido que sempre é possível remover a pilha em questão nas operações de tipo 1.

Depois de cada alteração, o Sigma da Bahia quer saber qual é a resposta do desafio para o novo grupo de pilhas. As alterações são cumulativas.

Após essa mudança no problema, nem mesmo Fernando foi capaz de resolvê-lo. Ajude ele a resolver o problema do Sigma da Bahia, respondendo $Q + 1$ desafios (uma vez considerando o grupo inicial de $N$ pedras e uma vez para cada alteração).

#### Entrada
A primeira linha contém dois números: $N$ e $Q$,  o número inicial de pilhas e o número de alterações, respectivamente.
A segunda linha contém $N$ números, onde $c_i$ representa a altura da i-ésima pilha.
As $Q$ linhas seguintes contém dois números cada: $t_j$ e $x_j$, representando o tipo e o valor da j-ésima alteração.

#### Saída
Imprima $Q + 1$ linhas: a primeira contendo a resposta para o desafio com as $N$ pedras iniciais e as $Q$ seguintes contendo a resposta para o seu respectivo desafio.

#### Restrições
As restrições do exercício deve ser informada através de listas, conforme o exemplo abaixo:

* $1 \leq N \leq 5*10^{5}$
* $0 \leq Q \leq 5*10^5$
* $1 \leq c_i \leq 10^9$

#### Informações sobre a pontuação
A tarefa vale 100 pontos. Estes pontos estão distribuídos em subtarefas, cada uma com suas restrições adicionais às definidas acima.

* __Subtarefa 1 (25 Pontos):__ $Q = 0$
* __Subtarefa 2 (25 Pontos):__ $N,Q \leq 10^{3}$
* __Subtarefa 3 (50 Pontos):__ Sem restrições adicionais 
##### Exemplos de Entrada adicionais
Para a a subtarefa 1 funcionar, os exemplos de entrada só podem ser do tipo $Q = 0$. Acesse aqui outro exemplo de entrada: https://pastebin.com/UKd5ihky


#### Exemplo 1 — entrada
```
4 0
4 8 8 1
```
#### Exemplo 1 — saída
```
11
```

#### Exemplo 2 — entrada
```
5 0
2 3 1 5 2
```
#### Exemplo 2 — saída
```
5
```

---

## C. C - Retângulos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*


Enzo está brincando com retângulos de novo. Agora, ele está brincando com um papel quadriculado que nem o plano real, e ele faz as seguintes operações:
* Operação 1: Adicionar um retângulo no plano. O retângulo é definido por 4 coordenadas $a, b, c, d$, criando o retângulo de pontos $(a, b), (a, d), (c, d), (c, b)$.
* Operação 2: Escolher um ponto $(x, y)$, traçar a reta entre os pontos $(0, 0)$ e $(x, y)$, e então, responder quantos retângulos passam por essa reta (Perceba que a reta se prolonga, ou seja, se encostar em um retângulo depois do ponto $(x, y)$, ainda participa da contagem).

Ele se cansou de jogar o jogo sozinho, e pediu para você fazer um código que joga o jogo por ele.

#### Entrada
Você recebe um inteiro $Q$, a quantidade de interações do jogo. Nas próximas linhas, você vai receber um inteiro $t$:
* Se $t = 1$, então você vai receber quatros inteiros $a, b, c, d$, que representa o retângulo mostrado no enunciado.
* Se $t = 2$, então você vai receber dois inteiros $x, y$, que representam os pontos da reta.

#### Saída
Imprima, para cada linha com $t = 2$, quantos retângulos passam pela reta $(0, 0), (x, y)$

#### Restrições
* $Q \le 10^5$
* $1 \le a, b, c, d, x, y \le 10^9$ para todas as interações.
* A primeira interação é colocando um retângulo.
* Tem pelo menos uma interação do tipo $2$.

#### Informações sobre a pontuação
* (25 pontos) $1 \le a, b, c, d, x, y \le 10$
* (25 pontos) $Q \le 100$
* (50 pontos) Sem restrições adicionais.

#### Explicação do caso teste
O retângulo azul é o primeiro retângulo adicionado, o vermelho é o segundo retângulo, e a reta é a reta em qual fazemos as perguntas.

![50%](https://raw.githubusercontent.com/pagodepaiva/Noic/refs/heads/main/Screenshot%20from%202024-09-15%2022-02-03.png)



#### Exemplo 1 — entrada
```
5
1 1 1 4 3
2 1 2
1 3 2 2 5
2 1 2
2 7 1
```
#### Exemplo 1 — saída
```
1
2
0
```

---

## D. D - Mágico

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 70*

Dorothy planeja passar as férias em Oz, e para não ter problemas como da última vez, ela anota um mapa do país.
Existem $N$ cidades numeradas de $1$ até $N$. Ela sabe que em algumas cidades existem pontos turísticos de determinados tipos, e o plano dela é começar na cidade $X$, andar até a cidade $1$ por um caminho simples (sem repetir cidades) e passar por pelo menos uma cidade com um ponto turístico do tipo $C$, para então voltar para o Kansas com magia.
Coincidentemente o formato do grafo formado pelas ruas/cidades é exatamente o de uma árvore enraizada no vértice $1$.
Escreva um programa que ajude Dorothy a descobrir se é possível seguir o plano dela! Ela vai te dar o mapa do país, e então $Q$ operações, podendo ser de uma das seguintes formas:
- $!~X~C~\rightarrow$ ela lembrou que existe um ponto turístico do tipo $C$ na cidade $X$ (podem existir vários de tipos diferentes na mesma cidade).
- $?~X~C~\rightarrow$ ela quer saber se é possível seguir o plano começando na cidade $X$ e passando por um ponto turístico do tipo $C$.

Você deve responder as perguntas do segundo tipo considerando **somente** com os pontos turísticos que Dorothy lembrou **antes** dessa pergunta.
## Entrada
A primeira linha contém dois inteiros $N$ e $Q$. Sendo $N$ a quantidade de cidades no mapa, e $Q$ a quantidade de operações realizadas por Dorothy.
A segunda linha contém uma lista de tamanho $N - 1$, onde o número na i-ésima posição indica o pai (na árvore enraizada no $1$) do vértice $i + 1$.
Por fim, cada uma das $Q$ linhas seguintes contém um caractere:
- $!$ caso for uma operação de adicionar um ponto turístico.
- $?$ caso for uma operação de checar se um dado plano é válido.
e dois inteiros $X$ e $C$.
## Saída
Para cada uma das operações de checagem de plano (tipo $?$), imprima em uma linha separada "S" caso seja um plano válido, e "N" caso contrário. 
## Restrições
- $2 \leq N, Q \leq 10^5$
- $1 \leq X \leq N$
- $1 \leq C \leq Q$
## Informações Sobre pontuação
(20 pontos) $N, Q \leq 1000$
(20 pontos) Pegue o grafo formado pelas ruas/cidades. É garantido que (enraizando a árvore no $1$) todos os vértices tem $0$ ou $2$ filhos. E ainda, todos que tem $0$ filhos tem a mesma distância do $1$.
(20 pontos) Após a primeira operação do tipo $?$, não haverá nenhuma operação do tipo $!$.
(40 pontos) Sem restrições adicionais.

#### Exemplo 1 — entrada
```
6 3
1 1 2 3 3
! 3 2
? 6 2
? 4 2
```
#### Exemplo 1 — saída
```
S
N
```

---

## E. E - OboiOboi

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 70*

Henrique tem um vetor $v$ de tamanho $2N$. Nesse vetor, todo $v_i$ é um inteiro entre $1$ e $N$, e cada inteiro aparece um número par de vezes em $v$.
Henrique quer transformar seu vetor em semi-palíndromo, um vetor no qual a primeira metade é igual à segunda metade. Mais formalmente, um vetor $a$ de tamanho $2N$ é semi-palíndromo se $a_i = a_{i+N}$ para todo $i$ tal que $1 \leq i \leq N$.
Para tanto, Henrique pode aplicar a seguinte transformação **exatamente uma vez**:
* Primeiro, Henrique escolhe uma permutação $p$ dos números de $1$ a $2N$;
* Depois, ele simultaneamente seta $v_{p_i} := v_i$ para todo $1 \leq i \leq 2N$;
* O custo dessa transformação será $\sum_{1}^{2N} |p_i - i|$.

Por exemplo, para o vetor $v = [1, 3, 1, 3, 1, 1]$, uma transformação possível é a seguinte: 
* Henrique escolhe $p = [3, 2, 1, 5, 4, 6]$;
* Ele seta os números de acordo com essa permutação, e o vetor $v$ vira $v = [1, 3, 1, 1, 3, 1]$;
* O custo dessa transformação é $|3 - 1| + |2 - 2| + |1 - 3| + |5 - 4| + |4 - 5| + |6 - 6| = 2 + 0 + 2+ 1 + 1 + 0 = 6$.

Henrique quer saber qual o mínimo custo para transformar o seu vetor em semi-palíndromo, mas ele está muito ocupado assistindo _brainrot_. Então, cabe a você criar um código que ache, dados o $N$ e o $v$, o mínimo custo para transformar $v$ em semi-palíndromo.

#### Entrada
Na primeira linha da entrada, você recebe $N$, o tamanho de cada metade da vetor.
Na segunda linha, você recebe $2N$ inteiros, $v_1, v_2, v_3, ..., v_{2N}$
#### Saída
A saída deve conter um único inteiro: o mínimo custo para transformar o vetor em semi-palíndromo.

#### Restrições
* $1 \leq N \leq 10^{5}$
* $1 \leq v_i \leq N$ para todo $i$ tal que $1 \leq i \leq 2N$
* Todo inteiro aparece um número par de vezes em $v$
#### Informações sobre a pontuação
A tarefa vale 100 pontos. Estes pontos estão distribuídos em subtarefas, cada uma com suas **restrições adicionais** às definidas acima.
* __Subtarefa 1 (5 pontos):__ $1 \leq N \leq 8$
* __Subtarefa 2 (5 pontos):__ $1 \leq N \leq 20$, cada $x$ aparece exatamente duas vezes em $v$ para $1 \leq x \leq N$
* __Subtarefa 3 (15 pontos):__ $1 \leq N \leq 20$
* __Subtarefa 4 (20 pontos):__ cada $x$ aparece exatamente duas vezes em $v$ para $1 \leq x \leq N$
* __Subtarefa 5 (10 pontos):__ os $N$ últimos elementos são uma permutação dos $N$ primeiros elementos, ou seja, $v_{N+1}, v_{N+2}, ...,  v_{2N}$ é uma permutação de $v_1, v_2, ..., v_N$
* __Subtarefa 6 (45 pontos):__ Sem restrições adicionais

#### Exemplo 1 — entrada
```
3
1 3 1 3 1 1
```
#### Exemplo 1 — saída
```
2
```

#### Exemplo 2 — entrada
```
5
1 1 4 4 5 1 5 5 1 5
```
#### Exemplo 2 — saída
```
10
```

#### Exemplo 3 — entrada
```
5
5 3 5 1 1 1 5 1 3 5
```
#### Exemplo 3 — saída
```
10
```
