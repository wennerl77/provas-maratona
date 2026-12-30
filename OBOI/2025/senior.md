# OBOI 2025 - Nível Sênior

- Fonte: https://neps.academy/br/competition/3012
- Data: 2025-09-21
- Problemas: 5

---

## A. Maximizando o Capital

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*

Mathito recentemente ficou rico ao resolver alguns dos problemas do milênio. Agora ele quer investir na criptomoeda mais quente do mercado, a NOICoin, e assim maximizar seu capital. O mercado funciona da seguinte maneira: todo dia a moeda é negociada a um preço de $p$ dólares (que varia de acordo com o dia), e qualquer quantidade real da moeda pode ser comprada ou vendida por esse preço.
Felizmente, enquanto andava pelos corredores de sua nova faculdade ele espiou em uma reunião secreta que decidiu os preços dos próximos $N$ dias. Agora, sabendo dessa lista de preços $[p_1, p_2, p_3, ..., p_n]$ e que ele tem $D$ dólares antes do primeiro dia de negociação, qual a quantidade máxima de dinheiro (em dólares) que ele pode ter se comprar/vender a moeda de maneira ótima após esses $N$ dias?
### Entrada
A primeira linha contém dois inteiros: $N$ ($1 \leq N \leq 10^6$), a quantidade de dias de negociação, e $D$ ($1 \leq D \leq 10^9$), a quantidade de dólares que Mathito possui no início.
A segunda linha contém $N$ inteiros $p_i$ ($1 \leq p_i \leq 10^9$), que indicam o preço que a moeda é negociada no $i$-ésimo dia.
### Saída
Chame de $M$ a quantidade máxima de dinheiro que Mathito pode ter após os $N$ dias de negociação. Você deve imprimir $log_e(M)$ (o logaritmo natural, ou seja na base $e$, de $M$). Sua resposta vai ser considerada correta se o erro relativo dela for menor que $10^{-6}$.
Dica: a função `log(x)` no C++ calcula o logaritmo natural de `x`.
### Restrições
- **Parcial 1 (10 pontos)**: é garantido que $N = 3$.
- **Parcial 2 (20 pontos)**: é garantido que existe um índice $k$ ($1 \leq k \leq N$) tal que $p_1 \leq ... \leq p_k \geq ... \geq p_N$. Ou seja, o gráfico dos preços formam uma "montanha".
- **Parcial 3 (20 pontos)**: é garantido que para todo $i$, $1 \leq p_i \leq 3$.
- **Parcial 4 (50 pontos)**: sem restrições adicionais.

#### Exemplo 1 — entrada
```
4 10
1 5 2 3
```
#### Exemplo 1 — saída
```
4.3174881
```

---

## B. B - Números Vitorianos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*

Giovani adora bases númericas, ele ama principalmente a base decimal e a base binária, ama tanto que seus números favoritos são os números vitorianos. Um inteiro positivo é dito vitoriano se ele é formado apenas por 0 e 1 na base decimal. Ou seja números que parecem ser binários mas são da base decimal.

O vício do Giovani em números vitorianos chegou a um nivel incontrolável tanto que tudo na sua vida tinha que envolver eles, como por exemplo fazer 10 morangos do amor, andar apenas com 1 sapato, correr 1101 metros todo dia, até pra comprar qualquer coisa no shopping tem que ser em quantidades vitorianas (felizmente 1 é um número vitoriano, infelizmente 0 não é um número vitoriano).

Você é amigo do Giovani e quer ajudar ele a controlar seu vício, para isso você teve a ideia de mostrar que os outros números são também bem próximos dos números vitorianos. Você provou a ele que todo inteiro positivo tem um múltiplo  positivo vitoriano. Ele não acredita em você então você cria um programa que dado um número inteiro positivo $N$ retorna o menor múltiplo vitoriano.

#### Entrada
Um único inteiro $N$

#### Saída
Uma string $S$ que representa o menor múltiplo inteiro positivo vitoriano de $N$
- é possível provar que $|S| \leq N$ (ou seja a quantidade de caracteres na resposta não ultrapassa $N$).

#### Restrições
* $1 \leq n \leq 10^6$

#### Informações Sobre a Pontuação
Essa tarefa é dividida em 3 subtarefas com diferentes pontuações:
- Subtarefa 1: $N \leq 20$ (16 pontos)
- Subtarefa 2: $N \leq 10^4$ (34 pontos)
- Subtarefa 3: Sem restrições adicionais (50 pontos)

#### Exemplo 1 — entrada
```
5
```
#### Exemplo 1 — saída
```
10
```

#### Exemplo 2 — entrada
```
1
```
#### Exemplo 2 — saída
```
1
```

#### Exemplo 3 — entrada
```
3
```
#### Exemplo 3 — saída
```
111
```

---

## C. C - Hotéis Infinitos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*

A cidade de Larbos é famosa mundialmente por ter a maior concentração de hotéis. Porém, o NOIC (Núcleo Oficial do Infinito Conforto) está perdendo espaço no mercado e precisa agir rápido.

Para encontrar uma solução, Pedro foi escolhido. Em sua pesquisa, ele descobriu que um ônibus com pessoas infinitas está a caminho da cidade. Esses visitantes exigem um hotel com andares infinitos, e para atraí-los Pedro teve uma ideia: tirar uma foto de seus hotéis de forma que pareça que eles não têm fim em altura. Ou seja, a foto não pode mostrar espaço vazio acima dos prédios.

Na rua em que o NOIC atua existem N hotéis alinhados, cada um com altura A[i] metros. Pedro quer descobrir quantas fotos diferentes podem ser tiradas de modo que não sobre espaço vazio na primeira linha da imagem. Pedro está muito ocupado jogando Hollow Knight: Silksong e ele sabe que você é o melhor programador de Larbos, por isso pede sua ajuda para criar um programa que dado as alturas dos prédios retorna a quantidade de fotos que podem ser tiradas. (A definição de uma foto nesse contexto se encontra abaixo).

Mais formalmente: podemos representar os hotéis como uma matriz com N colunas (uma para cada prédio) e $Max(a[1],a[2], \ldots, a[N-1], a[N])$ linhas correspondendo a 1 metro de altura. Definimos M[i][j] = 1 se, e somente se, o prédio j tem altura maior ou igual a i.
Uma foto corresponde a uma submatriz desse arranjo.

Uma submatriz é obtida ao remover zero ou mais linhas/colunas do início ou do fim da matriz.

Por exemplo no primeiro caso de entrada:
(as células pintadas de pretos são as que $M[i][j]=1$)
![Alt text](https://i.ibb.co/whQzq1qD/imagem-2025-09-09-085557429.png)
denote: $((x_1,y_1), (x_2,y_2))$ como a submatriz em que o canto superior esquerdo é $M[x_1][y_1]$ e o canto inferior direito é $M[x_2][y_2]$. Perceba que contar a quantidade de fotos é também contar quantos $x_1<=x_2,y_1<=y_2$ existem para os quais existe um $x_1<=x<=x_2$ tal que $M[x][y_1] = 1$, ou seja é o mesmo que contar a quantidade de retângulos tal que a primeira fileira não seja composta apenas por caras em branco.

alguns exemplos de fotos válida são ((1, 1),(2, 2)), ((2,4),(2,4)), ((1,2),(3,2))
e alguns exemplos de fotos não válidas são: ((1,3),(2,4)) -> pois 1,3 e 1,4 mostram espaço em branco na foto, ((1,3),(2,3))->nem prédio tem na foto

* Vale ressaltar que um submatriz vazia não é considerado uma foto.

#### Entrada
* Na primeira linha da entrada será dado um inteiro $N$ o número de hotéis
* Na segunda linha há $N$ inteiros que representam a altura do $i$-ésimo hotel

#### Saída
A quantidade de fotos distintas que podem ser tiradas que faça parecer que o NOIC tenha hotéis infinitos.
**como essa quantidade pode ser muito grande imprima o resto da divisão da resposta por $10^9 + 7$.**

#### Restrições
* $1 \le N \le 2\cdot 10^5$
* $1 \le A_i \le 10^9$

#### Informações sobre subtarefas
* Subtarefa 1: $N \le 20, A[i] \le 20$ (5 pontos)
* Subtarefa 2: $N \le 100$ (10 pontos)
* Subtarefa 3: $N \le 2000$ (25 pontos)
* Subtarefa 4: $A[i] > A[i-1] \forall 1 < i \le N$ (25 pontos)
* Subtarefa 5: Sem restrições adicionais (35 pontos)

  



#### Exemplo 1 — entrada
```
2
1 2
```
#### Exemplo 1 — saída
```
7
```

#### Exemplo 2 — entrada
```
4
2 3 1 2
```
#### Exemplo 2 — saída
```
46
```

#### Exemplo 3 — entrada
```
1
5
```
#### Exemplo 3 — saída
```
15
```

---

## D. D - Promoção da Nlogônia

*Limite de tempo: 2.0 s — Memória: 256 MB — Pontos: 50*

Na cidade da Nlogônia, há exatamente $N$ pontos turísticos, conectados por $N-1$ estradas bidirecionais, formando uma árvore enraizada no ponto turístico $1$, que também é a entrada da cidade.

Cada ponto turístico vende exatamente um produto, que custa $a_i$ reais.

Você decidiu fazer uma viagem pela Nlogônia para conhecer os pontos turísticos e comprar alguns desses produtos. Entretanto, ouviu boatos de que o prefeito da cidade pretende interditar uma das estradas durante sua estadia. 

Quando uma estrada é interditada, a cidade se divide em duas partes. Os pontos turísticos que ficam desconectados da entrada são considerados afetados pela interdição. Como consequência do isolamento e da queda no fluxo de visitantes, os comerciantes desses pontos turísticos oferecem a possibilidade de comprar dois produtos por $b_i$ reais, com $b_i \ge 2 \cdot a_i$. Note que ainda é possível comprar apenas um produto por $a_i$ e essa promoção é válida somente para os pontos afetados.

Sabendo disso, você preparou $Q$ perguntas, cada uma composta por dois inteiros $i$ e $k$, indicando que a $i$-ésima estrada (numerada conforme a ordem de entrada) será interditada e que você deseja comprar exatamente $k$ produtos. Seu objetivo é determinar, para cada pergunta, o menor custo possível para comprar exatamente $k$ produtos.

#### Entrada
A primeira linha contém o inteiro $N$, a quantidade de pontos turísticos. A segunda e terceira linhas contém $N$ inteiros, respectimante, $a_1, a_2, \dots a_n$ e $b_1, b_2, \dots b_n$. As próximas $n-1$ linhas contém dois inteiros cada, $u_i, v_i$, indicando as cidades que cada estrada conecta. A linha seguinte contém o inteiro $Q$, a quantidade de perguntas. As últimas $Q$ linhas contém dois inteiros $i, k$, representando o índice da estrada a ser removida e a quantidade de produtos que devem ser comprados.

#### Saída
Imprima $Q$ linhas, a $i$-ésima linha deve conter a resposta para a $i$-ésima pergunta.

#### Restrições
As restrições do exercício deve ser informada através de listas, conforme o exemplo abaixo:

* $2 \leq N \leq 10^5$
* $1 \leq Q \leq 10^5$
* $1 \leq a_i, b_i \leq 10^9, b_i \ge 2 \cdot a_i$
* Para todas as queries, $1 \le i \le n-1, 1 \le k \le n$
* $1 \leq u_i, v_i \leq n$

#### Informações sobre a Pontuação

- (10 pontos) $N, Q \leq 20$
- (10 pontos) $b_i \geq 2 \cdot A$, sendo $A$ o maior $a_i$.
- (20 pontos) Para arestas $1 \leq i \leq N-1$: $u_i=1$ e $v_i=i+1$ (o grafo é uma estrela)
- (20 pontos) $N, Q \le 2000$
- (40 pontos) Sem restrições adicionais


#### Exemplo 1 — entrada
```
4
1 2 3 4
9 9 9 9
1 2
2 3
1 4
4
1 2
2 3
3 4
1 1
```
#### Exemplo 1 — saída
```
3
6
10
1
```

#### Exemplo 2 — entrada
```
4
4 14 28 38 
19 57 89 78 
1 2
2 3
3 4
6
1 1
3 2
2 4
3 3
1 4
2 2
```
#### Exemplo 2 — saída
```
4
18
84
46
84
18
```

#### Exemplo 3 — entrada
```
8
3 2 2 1 2 1 4 2 
8 7 6 7 5 6 9 7 
1 2
2 3
3 4
3 5
4 6
1 7
7 8
4
1 4
4 7
5 2
3 5
```
#### Exemplo 3 — saída
```
6
13
2
8
```

---

## E. E - Árvore RGB

*Limite de tempo: 3.0 s — Memória: 256 MB — Pontos: 50*

Na lendária NOIClândia existem apenas 3 cores Vermelho(R), Verde(G) e Azul(B), esse ano eles querem fazer uma ávore muito especial para decorar a praça da cidade no natal. O problema é que essa árvore pode acabar sendo muito grande e demorando alguns meses para ser montada.

A construção dessa árvore funciona assim é enfileirado alguns cubos das cores R, G, B. e Então os cubos da próximas fileiras é colocado entre os cubos da fileira anterior, a cor de tal é depende da cor dos cubos de baixo: se forem diferentes a cor de cima é a terceira que falta, caso forem iguais a cor de cima será igual a desses dois cubos adjacentes em baixo (para mais detalhes veja a imagem ilustrativa abaixo).

Caique, quer fazer uma estrela bem bonita pra colocar no topo da árvore de natal pra combinar com o topo ela deve ter a mesma cor que o cubo do topo da pirâmide. Para ajudar a NOIClândia a construir sua árvore com sucesso você foi chamado para criar um programa para ajudar a descobrir a cor da estrela de natal que deve ser colocada no topo da árvore.

Você receberá uma fileira de $N$ cubos, cada um com uma cor: Vermelha (R), Verde (G) ou Azul (B), então você deve responder $Q$ consultas da seguinte forma:
considerando que será montado uma árvore usando os cubos $A[L], A[L+1], \ldots, A[R-1], A[R]$ na base nessa ordem, qual será a cor da estrela que vai ser inserido no topo, ou seja a cor do cubo do topo de tal árvore.

***

Aqui está um exemplo de construção da árvore com a seguinte base:
**G R B G B R**
![50%](https://i.ibb.co/F4H7m8J4/rgb-pyramid.png)

#### Entrada
* Dois inteiros $N$ e $Q$, respectivamente, representando o número de cubos na linha inicial e o número de consultas.
* Uma string de comprimento $N$, composta apenas pelos caracteres 'R', 'G' e 'B', representando as cores dos cubos da base.
* $Q$ linhas com dois inteiros $L$ e $R$ em cada.

#### Saída
* $Q$ linhas, para cada consulta: Um único caractere: 'R', 'G' ou 'B', representando a cor do cubo no topo da pirâmide se considerarmos apenas os elementos no intervalo $[L,R]$.

#### Restrições
- $1 \le N,Q \le 10^5$
- $S[i] \in $ {'R', 'G', 'B' } $\forall 0 \le i \le N-1$, ou seja cada caractere $i$ da string $S$ é ou 'R', ou 'G' ou 'B' representando que o $i$-ésimo cubo tem as cores vermelho, verde ou azul respectivamente.
- $1 \le L \le R \le N$

#### Informações Sobre Pontuação
- Subtarefa 1: $N,Q \le 500$ (10 pontos)
- Subtarefa 2: $N \le 2000$ (10 pontos)
- Subtarefa 3: $Q=1$ (40 pontos)
- Subtarefa 4: Sem restrições adicionais (40 pontos)


#### Exemplo 1 — entrada
```
6 2
GRBGBR
1 6
1 2
```
#### Exemplo 1 — saída
```
G
B
```
