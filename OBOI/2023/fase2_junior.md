# OBOI 2023 - Segunda Fase - Nível Júnior

- Fonte: https://neps.academy/br/competition/1730
- Data: 2023-09-24
- Problemas: 4

---

## A. Par de Palitinhos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 10*

Leo Paes é um menino apaixonado por comida birmanesa e, enquanto desfrutava de um delicioso prato, ele percebeu um detalhe incoveniente: os palitos usados para saborear sua refeição tinham alturas diferentes. Assim, ele decidiu procurar os dois palitos com a menor diferença de altura entre si.

Além disso, ele já colocou todos os palitos em ordem crescente de tamanho.

Escreva um programa que ajude Leo a encontrar a menor diferença de altura entre dois palitos.

#### Entrada
A primeira linha contém um número inteiro $N$, representando o número de palitos disponíveis.
A segunda linha contém $N$ números inteiros separados por espaços, $A_1, A_2, ..., A_N$, representando as alturas dos $N$ palitos.
Os palitos estão ordenados em ordem crescente de altura, ou seja, $A_1 \le A_2 \le ... \le A_N$

#### Saída
Seu programa deve imprimir uma única linha contendo um único inteiro: a resposta para o problema.

#### Restrições
* $2 \le N \le 10^5$
* $1 \le A_i \le 10^9$
* $A_1 \le A_2 \le ... \le A_N$

#### Informações sobre pontuação
* O primeiro conjunto de casos vale 20 pontos e tem $N \leq 500$
* O segundo conjunto de casos vale 80 pontos e não tem restrições adicionais


#### Exemplo 1 — entrada
```
5
1 4 4 6 10
```
#### Exemplo 1 — saída
```
0
```

#### Exemplo 2 — entrada
```
2
1 10
```
#### Exemplo 2 — saída
```
9
```

---

## B. B - Cifra

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

A cifra de César é um tipo simples de cifra de substituição na criptografia, em que cada letra em um texto é deslocada por um número fixo de posições no alfabeto. Isso significa que cada letra é substituída por outra letra que está a um certo número de posições de distância no alfabeto. Por exemplo, com um deslocamento de 3 posições, "A" seria substituído por "D", "B" se tornaria "E" e assim por diante.

A cifra de César é chamada assim devido ao imperador romano Júlio César, que é conhecido por ter usado essa técnica para proteger a comunicação militar. É uma das cifras mais simples e pode ser facilmente quebrada por métodos de força bruta, mas ainda é um exemplo importante na história da criptografia.

Dado duas strings $S$ e $T$ com o mesmo tamanho, diga se é possível transformar $S$ em $T$ utilizando a sifra de césar.

#### Entrada
A primeira linha contém a string $S$ e a segunda linha contém a string $T$.

#### Saída
Diga se é possível transformar $S$ em $T$ utilizando a sifra de césar.

#### Restrições
As restrições do exercício deve ser informada através de listas, conforme o exemplo abaixo:

* $1 \leq |S|,|T| \leq 100$
* $|S| = |T|$



#### Exemplo 1 — entrada
```
AAAABBAAAAA
CCCCDDCCCCC
```
#### Exemplo 1 — saída
```
S
```

#### Exemplo 2 — entrada
```
CCCCDDCCCCC
AAAABBAAAAA
```
#### Exemplo 2 — saída
```
S
```

#### Exemplo 3 — entrada
```
CCCCDDCCCCC
AAAABBAAAAZ
```
#### Exemplo 3 — saída
```
N
```

---

## C. C - Entrega de Mantimentos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Na cidade de Geovila, um grupo de voluntários dedicados está trabalhando arduamente para ajudar os idosos e pessoas com mobilidade reduzida a receber mantimentos essenciais durante a pandemia. Eles planejam fazer entregas eficientes para garantir que todos tenham acesso aos itens necessários.

Dadas as coordenadas das casas de idosos, sua tarefa é encontrar a melhor localização (representada por coordenadas $(a,b)$) para um novo centro de distribuição de mantimentos. O objetivo é minimizar o somatório das distâncias às casas dos idosos.

A cidade é dividida em quarteirões, então as distâncias são calculadas usando a distância de Manhattan. Lembre-se que a distância de Manhattan entre dois pontos $(a,b)$ e $(x,y)$ é calculada como $|a-x|+|b-y|$.

A cidade conta com a sua ajuda!

#### Entrada
A primeira linha contém um inteiro $N$, o número de casas de idosos.
Em seguida seguem $N$ linhas.
A $i$-ésima ($1 \le i \le N$) linha possui 2 inteiros, $x_i$ e $y_i$ (as coordenadas da i-ésima casa idosos)

#### Saída
As coordenadas $(a, b)$ que minimizam $\sum distancia( (a,b), (x_i,y_i) )$.
Caso existam várias respostas, retorne o ponto de maior coordenada $X$ e, se ainda tiver empate, o de maior coordenada Y.

#### Restrições
* $ 1 \leq N \leq 10^5$
* $ 1 \leq x_i,y_i \leq 10^9$ 

#### Informações sobre pontuação
* Para um conjunto de casos de 30 pontos, $N,x_i,y_i \leq 100$
* Para um conjunto de casos de 70 pontos, sem restrições adicionais

#### Exemplo 1 — entrada
```
5
4 8
2 5
10 8
9 15
13 16
```
#### Exemplo 1 — saída
```
9 8
```

---

## D. D - Tomando Almas

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 40*

Enzo foi escolhido para participar do mundialmente famoso roteiro de treinos do __Núcleo Operacional de Inteligência de Combate__, que promete criar o soldado perfeito com uma mente inabalável. Para atingir esse objetivo os instrutores são extramamente rigídos, e só existe uma maneira de evitar ser confrontado por um instrutor: _tomar sua alma_, ou seja, impressionar ele ao ponto de fazer Enzo ganhar seu respeito.

Os instrutores só gostam de dois tipos de exercícios: as flexões abdominais (exercício A) e as flexões de braço (exercício B). Na avaliação geral cada cadete vai subir no palco e realizar quantas repetições de cada exercício (A e B) ele quiser para todos verem, e essa é sua única chance de tomar a alma dos seus instrutores.

Enzo sabe que o i-ésimo instrutor tem sua alma tomada com $a_i$ repetições do exercício A, **ou** $b_i$ repetições do exercício B (Enzo pode o impressionar em somente uma modalidade, ou ambas, o resultado é o mesmo), e também sabe que ele no máximo consegue realizar $k$ repetições no total. Como Enzo deseja sofrer o mínimo possível no processo, ele pede para você escrever um programa que calcule o máximo de instrutores que podem ter suas almas tomadas tendo em vista o limite de $k$.

#### Entrada
A entrada consiste de três linhas, com a primeira linha contendo o número de instrutores $n$ ($1 \leq n \leq 2 \cdot 10^5$), seguido  do número de limite de repetições $k$ ($1 \leq k \leq 10^9$). A segunda linha contém $n$ valores de todos os $a_i$ ($1 \leq a_i \leq 10^9$), e a terceira outros $n$ valores de todos os $b_i$ ($1 \leq b_i \leq 10^9$).
#### Saída
Você deve imprimir um número: a quantidade máxima de instrutores que podem ter suas almas tomadas.
#### Restrições
- Para uma parcial valendo 33 pontos $n \leq 10^3$ e $k, a_i, b_i \leq 10^3$
- Para uma parcial valendo 33 pontos $k, a_i, b_i \leq 10^3$
 - Para uma parcial valendo 34 pontos, sem restrições adicionais.

#### Exemplo 1 — entrada
```
3 1
3 1 1
1 1 2
```
#### Exemplo 1 — saída
```
2
```

#### Exemplo 2 — entrada
```
3 6
4 9 5
10 1 2
```
#### Exemplo 2 — saída
```
3
```
