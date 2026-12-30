# OBOI Segunda Fase Nível Júnior

- Fonte: https://neps.academy/br/competition/2205
- Data: 2024-09-21
- Problemas: 4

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

## D. D - Dois Passos à Frente

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 70*

Famoso por seus vídeos de Mukbang, Nikocado Avocado é reconhecido como um dos maiores youtubers da atualidade. Motivado a perder peso e chocar toda a internet, decide pré-gravar uma série de vídeos para publicar no seu canal enquanto emagrece secretamente.

Hoje, ele pretende ir à academia. Antes disso, porém, fará um rápido lanche pré-treino em sua cozinha. Na sua mesa, ele dispõe de $N$ ingredientes enfileirados, sendo o i-ésimo deles do tipo $a[i]$. Dessa vez, fará um simples “sanduíche”. Para o youtuber, um sanduíche consiste em qualquer quádrupla de ingredientes disponíveis na mesa $(i, j, k, f)$ tal que:

* $1 \leq i \lt j \lt k \lt f \leq N$;
* $a[i] = a[f]$; (iguais)
* $a[j] = a[k]$; (iguais)
* $a[i] $ != $a[j]$. (diferentes)

Em outras palavras, uma sequência de quatro ingredientes, tal que o primeiro ingrediente é do mesmo tipo que o quarto, o segundo é do mesmo tipo que o terceiro, e o primeiro ingrediente é diferente do segundo (na ordem quem aparecem na mesa), assim como duas fatias de pão recheadas com duas fatias de um outro ingrediente. Ajude Nikocado Avocado a contar quantos sanduíches diferentes ele poderia fazer! 

### Entrada
A primeira linha da entrada contém um inteiro $N$, o número de ingredientes na mesa. A segunda linha contém $N$ inteiros, sendo que o i-ésimo, $a[i]$, indica o tipo de ingrediente que se encontra na i-ésima posição da mesa. 

### Saída
Imprima um único inteiro, representando o numero de sanduíches diferentes que Nikocado Avocado pode fazer.

### Restrições
* $1 \leq N \leq 10^4$.
* $1 \leq a[i] \leq 10^9$, para todo $1 \leq i \leq N$.

### Pontuação Parcial
* Num conjunto de casos valendo $20$ pontos, $1 \leq N \leq 100$.
* Num conjunto de casos valendo mais $20$ pontos, $ 1 \leq N \leq 500$.
* Num conjunto de casos valendo mais $60$ pontos, sem restrições adicionais. 
 
#### Explicação do Primeiro Caso de Teste
Nikocado poderia fazer um sanduíche com as seguintes quádruplas de ingredientes: $(1, 2, 5, 6)$, $(1, 2, 5, 7)$, $(2, 6, 7, 8)$, $(5, 6, 7, 8)$.





#### Exemplo 1 — entrada
```
8
1 3 4 7 3 1 1 3
```
#### Exemplo 1 — saída
```
4
```

#### Exemplo 2 — entrada
```
10
2 7 2 7 19 5 19 7 19 2
```
#### Exemplo 2 — saída
```
12
```
