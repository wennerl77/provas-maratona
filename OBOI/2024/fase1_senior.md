# OBOI 2024 - Primeira Fase - Nível Sênior

- Fonte: https://neps.academy/br/competition/2007
- Data: 2024-08-03
- Problemas: 4

---

## A. Desconstrução de grafos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*


Após fechar o primeiro dia da IOI, Lobo ficou entediado durante a prova, e por isso, começou a criar um problema para ele se divertir. O problema é o seguinte: Você tem um grafo direcionado de $N$ vértices e $M$ arestas. Uma operação que você pode fazer é a seguinte:
* Escolher $3$ vértices $A, B, C$ (Não necessariamente distintos) de modo que existe uma aresta de $A$ para $B$ e de $B$ para $C$, e então, apagar essas duas arestas e colocar uma aresta de $A$ para $C$. Além disso, caso após algumas operações apareca algum self-loop (Uma aresta que liga um vértice para ele mesmo), você pode apaga-lo sem adicionar nenhuma aresta depois.

Qual que é a diferença máxima de arestas entre o grafo original e o grafo após alguma sequência de operações?

Lobo não conseguiu resolver esse problema, e por isso pediu a sua ajuda.

#### Entrada
A primeira linha consiste de $2$ inteiros $N$ e $M$, a quantidade de vértices e de arestas do grafo. Após isso, temos $M$ linhas, onde a $i$-ésima linha contém dois inteiros $a_i, b_i$, que representa uma aresta direcionada ligando $a_i$ para $b_i$. Perceba que pode ter arestas repetidas

#### Saída
Imprima um único inteiro,  a diferença máxima de arestas entre o grafo original e o grafo novo.

#### Restrições
* $2 \leq N \leq 10^5$
* $1 < M \leq 10^5$
* $a_i \neq b_i \forall i$

#### Informações sobre a Pontuação
* (25 pontos)  $N, M \le 10$
* (25 pontos) O grafo não contém ciclos.
* (50 pontos) Sem restrições adicionais.

#### Exemplo 1 — entrada
```
4 4
1 2
2 3
3 4
4 1
```
#### Exemplo 1 — saída
```
4
```

#### Exemplo 2 — entrada
```
3 2
1 2
2 3
```
#### Exemplo 2 — saída
```
1
```

#### Exemplo 3 — entrada
```
4 3
1 2
1 3
1 4
```
#### Exemplo 3 — saída
```
0
```

#### Exemplo 4 — entrada
```
2 2
1 2
2 1
```
#### Exemplo 4 — saída
```
2
```

---

## B. B - Palavras

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*


Sofia gosta de brincar com palavras. A mais nova brincadeira dela é pegar duas palavras, e ver quantas vezes uma palavra aparece na outra. Por exemplo, a palavra "na" aparece duas vezes na palavra "banana".
Porém, ela estava pegando umas palavras muito grandes para brincar, e ela queria que alguém conferisse seu resultado, então ela pediu a sua ajuda. Ela vai te dar duas palavras, e você tem que responder quantas vezes a segunda palavra aparece na primeira.

#### Entrada
A primeira linha contém uma string $s$, e a segunda linha contém uma string $t$.

#### Saída
Imprima quantas vezes a string $t$ aparece na string $s$.

#### Restrições
* A quantidade de letras na string não passa de $10^3$
* As strings são compostas somente por letras minúsculas.

#### Exemplo 1 — entrada
```
banana
na
```
#### Exemplo 1 — saída
```
2
```

#### Exemplo 2 — entrada
```
anticonstitucionalissimamente
a
```
#### Exemplo 2 — saída
```
3
```

#### Exemplo 3 — entrada
```
na
banana
```
#### Exemplo 3 — saída
```
0
```

---

## C. C - Pulos do Sapo

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*


O sapo Matheus está na reta real. Ele está no ponto $0$ e quer chegar no ponto $N$. Ele pode fazer pulos entre os números para chegar em $N$. Ele tem $k$ tipo de tamanhos de pulos possíveis, $a_1 < a_2 < \cdots < a_k$, além disso, como Matheus não gosta de variar o tamanho dos seus pulos, temos que $a_k-a_1 \le k+25$.
Matheus está curioso para saber de quantas maneiras diferentes ele consegue partir de $0$ até $N$ usando somente os pulos de tamanho $a_1, a_2, \cdots , a_k$. Por ele ser um sapo, ele não conseguiu responder, e pediu sua ajuda.

#### Entrada
A primeira linha contém $2$ inteiros $N$ e $k$, a casa em que Matheus quer chegar e quantos pulos distintos ele pode fazer.
A próxima linha contém $k$ inteiros $a_1, a_2, \cdots, a_k$, os tamanhos de pulos possíveis do sapo.

#### Saída
Imprima um único inteiro, a quantidade de maneiras que Matheus pode pular de $0$ a $N$. Como a resposta pode ser muito grande, imprima a resposta módulo $10^9 + 7$.

#### Restrições
As restrições do exercício deve ser informada através de listas, conforme o exemplo abaixo:

* $1 \leq N \leq 10^6$
* $1 \le k \leq 10^5$
* $1 \le a_1 < a_2 < \cdots < a_k \leq 10^6$
* $a_k-a_1 \le k+25$

#### Informações sobre a Pontuação
* (20 pontos) $N, k \le 20$
* (20 pontos) $N, k \le 10^3$
* (20 pontos) $a_k-a_1 \leq k-1$
* (40 pontos) Sem restrições adicionais

#### Exemplo 1 — entrada
```
3 2
1 3
```
#### Exemplo 1 — saída
```
2
```

#### Exemplo 2 — entrada
```
5 3
1 3 5
```
#### Exemplo 2 — saída
```
5
```

#### Exemplo 3 — entrada
```
7 5
1 2 3 4 5
```
#### Exemplo 3 — saída
```
61
```

#### Exemplo 4 — entrada
```
20 11
1 2 3 4 5 6 7 8 9 10 11
```
#### Exemplo 4 — saída
```
523008
```

---

## D. D - Pintando

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*


Pedro e seus amigos estão jogando um jogo. São $N$ pessoas no total. Eles estão na reta real, e cada um deles tem um canhão de potência $d$, no qual, se o canhão estiver na casinha $x$, ele atira para $x-d, x-d+1, \cdots , x-1, x, x+1, \cdots , x+d$, e cada canhão atira com uma cor diferente. Eles querem pintar pelo menos uma casinha com $N$ cores. 
Pedro está tentando descobrir qual é o menor $d$ possível tal que eles conseguem cumprir o objetivo. Ele não conseguiu descobrir, e por isso pediu sua ajuda.

#### Entrada
A primeira linha contém um inteiro positivo $N$, a quantidade de pessoas na reta real. Na próxima linha, temos $N$ inteiros positivos $x_1, x_2, \cdots, x_n$, onde $x_i$ representa onde a pessoa $i$ está com seu canhão.

#### Saída
Imprima um único inteiro positivo $d$, a menor potência possível tal que eles conseguem pintar uma casinha com $N$ cores.

#### Restrições
* $1 < N \leq 10^{5}$
* $x_i \leq 10^{15}$
(Nota: Perceba que pode ser necessário usar big inputs, como int long long)

#### Informações sobre a Pontuação
* (25 pontos) $N \le 15$
* (25 pontos) $x_i \le 10^5$
* (50 pontos) Sem restrições adicionais
 


#### Exemplo 1 — entrada
```
2
1 3
```
#### Exemplo 1 — saída
```
1
```

#### Exemplo 2 — entrada
```
5
1 2 3 4 5
```
#### Exemplo 2 — saída
```
2
```
