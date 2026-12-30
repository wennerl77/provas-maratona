# OBOI 2023 - Segunda Fase - Nível Sênior

- Fonte: https://neps.academy/br/competition/1732
- Data: 2023-09-24
- Problemas: 6

---

## A. Cifra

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

## B. B - Permutação Máxima

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Andremfq é um programador talentoso e entusiasta de programação competitiva. Recentemente, ele se deparou com um problema fascinante envolvendo permutações e funções.

Dado um array $A$ de tamanho $N$ contendo os inteiros $A_1,A_2,...,A_N$, Andremfq definiu uma função intrigante chamada $f(A)$. Essa função é calculada da seguinte forma: $f(A) = |1-A_1| + |2-A_2| + |3-A_3| + ... + |N-A_N|$.

Ou seja, Andremfq soma as diferenças absolutas entre a posição de um elemento no array e o próprio valor desse elemento. Agora, ele está curioso para saber dentre todas as permutações $P_1,P_2,...,P_N$ de ${1,2,...,N}$, qual o maior valor de $f(P)$.

Uma permutação de  ${1,2,...,N}$ é uma sequência de números inteiros de 1 a $N$ na qual todos os números ocorrem exatamente uma vez. Por exemplo, $[1]$, $[3, 5, 2, 1, 4]$, $[1, 3, 2]$ são permutações, enquanto $[2, 3, 2]$, $[4, 3, 1]$ e $[0]$ não são.

Ajude Andremfq dizendo qual é o maior valor possível de $f(P)$.

#### Entrada
A entrada contém um único inteiro $N$, o tamanho da permutação.

#### Saída
Imprima um único valor: o maior valor possível de $f(P)$ entre todas as permutações de ${1,2,..,N}$.

#### Restrições

* $1 \leq N \leq 10^{5}$

#### Exemplo 1 — entrada
```
5
```
#### Exemplo 1 — saída
```
12
```

#### Exemplo 2 — entrada
```
10
```
#### Exemplo 2 — saída
```
50
```

---

## C. C - Frações Binárias

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Luca é um jovem apaixonado por programação competitiva. Certo dia, enquanto explorava uma lista de números, ele se deparou com algo intrigante: uma sequência de frações incomuns. 

Depois de observar as frações por alguns instantes ele notou um detalhe interessante: o numerador e o denominador são sempre potências de $2$.

Sua mente curiosa começou a borbulhar de ideias, e ele imediatamente viu isso como um desafio. Ele quer calcular qual é o produto máximo em intervalo da lista de frações.

Dada uma lista de frações, onde o numerador e denominador são potências de $2$, ajude Luca calculando o produto máximo que poderia ser obtido em um intervalo subsequente dessas frações. No entanto, ele não quer apenas a resposta, ele quer uma resposta módulo $10^9 + 7$.

Um intervalo vazio é uma escolha válida e seu produto é $1$.

#### Entrada
A primeira linha contém um inteiro $F$, representando a quantidade de frações.
A $i-$ésima das próximas $F$ linhas contém os inteiros $N_i$ e $D_i$, que representam o númerador e denominador da $i-$ésima fração. 

#### Saída
Imprima produto máximo em intervalo da lista de frações módulo $10^9+7$.

#### Restrições
* $1 \leq F \leq 10^{5}$
* $1 \leq N_i,D_i \leq 2^{15}$
* Ambos $N_i$ e $D_i$ são potências de $2$.

#### Informações sobre pontuação
* O primeiro conjunto de casos vale 10 pontos e $F \leq 20$ e $N_i,D_i \leq 4$
* O segundo conjunto de casos vale 10 pontos e $F \leq 1000$ e $N_i,D_i \leq 4$
* O terceiro conjunto de casos vale 30 pontos e $N_i,D_i \leq 4$
* O quarto conjunto de casos vale 50 pontos e não possui restrições  adicionais

#### Exemplo 1 — entrada
```
6
2 1
2 1
1 2
2 2
2 1
2 1
```
#### Exemplo 1 — saída
```
8
```

#### Exemplo 2 — entrada
```
10
4 2048
16384 8192
16384 32
512 2
16384 32
4096 1
4096 16
16384 128
2048 16384
8 128
```
#### Exemplo 2 — saída
```
383381198
```

---

## D. D - Troca de Posição

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 70*

Andremfq é um programador talentoso e entusiasta de programação competitiva. Recentemente, ele se deparou com um problema fascinante envolvendo permutações e funções.

Dado um array $A$ de tamanho $N$ contendo os inteiros $A_1,A_2,...,A_N$, Andremfq definiu uma função intrigante chamada $f(A)$. Essa função é calculada da seguinte forma: $f(A) = |1-A_1| + |2-A_2| + |3-A_3| + ... + |N-A_N|$.

Ou seja, Andremfq soma as diferenças absolutas entre a posição de um elemento no array e o próprio valor desse elemento.

Ele já tem uma permutação uma permutação $P_1,P_2,...,P_N$ de ${1,2,..,N}$ e ele quer saber se, trocando no máximo 2 valores $i$ e $j$ de posição (ou seja, fazer $P_i := P_j$ e $P_j:= P_i$ simultaneamente) consegue fazer com que $F(P) = K$.

$1 \leq i,j \leq N$ e $i$ pode ser igual a $j$.

Dado um valor $K$, diga se é possível alcançar $f(P) = K$ realizando no máximo uma operação de troca.

#### Entrada
A primeira linha possui dois inteiros: $N$ e $K$, que representam o tamanho da permutação e o valor alvo.
A segunda linha contém $N$ inteiros: $P_1,P_2,...,P_N$, a permutação.

#### Saída
Imprima a letra 'S' (sem as aspas), se for possível chegar em f(P)= K com no máximo uma troca, e 'N' (sem as aspas), caso contrário.

#### Restrições
* $2 \leq N \leq 10^5$
* $0 \leq K \leq 10^{10}$
* $P$ é uma permutação de ${1,2,...,N}$

#### Informações sobre pontuação
* O primeiro conjunto de casos vale 10 pontos e tem $N \leq 1000$
* O segundo conjunto de casos vale 40 pontos e é garantido que $K > f(P)$
* O terceiro conjunto de casos vale 40 pontos e é garantido que $K < f(P)$
* O quarto conjunto de casos vale 10 pontos e não possui restrições adicionais.

#### Exemplo 1 — entrada
```
4 8
3 4 2 1
```
#### Exemplo 1 — saída
```
S
```

#### Exemplo 2 — entrada
```
8 5
7 3 5 2 6 8 1 4
```
#### Exemplo 2 — saída
```
N
```

#### Exemplo 3 — entrada
```
7 18
2 4 6 3 1 5 7
```
#### Exemplo 3 — saída
```
S
```

#### Exemplo 4 — entrada
```
6 8
2 6 3 1 4 5
```
#### Exemplo 4 — saída
```
S
```

---

## E. E - Árvore com Macacos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 70*

Wesley tem uma árvore com $N$ vértices, alguns desses vértices começam com macacos.

Em uma operação, Wesley pode fazer $1$ macaco da sua escolhase mover para um vértice vizinho não bloqueado.
Quando um vértice tem um macaco, ele se torna bloqueado (e nunca deixa de ser bloqueado). Ou seja, cada vértice só vai ser visitado por macacos 1 vez. Inicialmente, os vértices que tem macacos estão bloqueados e os outros não estão.

Wesley quer fazer seus macaquinhos passearem o máximo possível pela sua árvore, então ajude ele dizendo qual a maior quantidade total de vértices bloqueados depois de uma sequência de operações.

#### Entrada
A primeira linha contém um inteiro $N$, a quantidade de vértices.
A segunda linha contém $N$ inteiros $P_1,P_2,...,P_N$, em que $P_i = 1$ se o vértice $i$ começa com um macaco, e $P_i = 0$, caso contrário.
As próximas $N-1$ linhas contém 2 inteiros $U$ e $V$, representando que tem uma aresta entre $U$ e $V$.

#### Saída
Imprima a maior quantidade de vértices bloqueados depois de realizar uma sequência válida de operações.

#### Restrições
* $1 \leq N \leq 10^{5}$
* $0 \leq P_i \leq 1$
* O grafo da entrada é uma árvore.

#### Informações sobre pontuação dos casos de teste
* O primeiro conjunto vale 20 pontos e exatamente 1 vértice começa com um macaco.
* O segundo conjunto vale 10 pontos e exatamente 2 vértices começam com um macaco.
* O terceiro conjunto vale 10 pontos e $N \leq 15$.
* O quarto conjunto vale 20 pontos e existe uma aresta do vértice $i$ para $i+1$ para todo $1 \leq i < N$. Ou seja, o a árvore é uma linha.
* O quinto conjunto vale 40 pontos e não possui nenhuma restrição adicional.


#### Exemplo 1 — entrada
```
9
1 0 0 1 0 0 0 0 0
1 2
2 3
3 4
3 5
5 9
1 6
6 7
6 8
```
#### Exemplo 1 — saída
```
7
```

#### Exemplo 2 — entrada
```
12
0 0 0 0 1 0 0 1 0 0 0 0
1 2
2 3
3 4
4 5
5 6
6 7
7 8
8 9
9 10
10 11
11 12
```
#### Exemplo 2 — saída
```
10
```

---

## F. F - Vingança de Leonardo

*Limite de tempo: 3.0 s — Memória: 256 MB — Pontos: 70*

Após levar inúmeros TLs 66 pontos no Tesouro de TurTur (9 para ser mais exato), Leonardo finalmente roubou o tesouro, e agora ele planeja se vingar de TurTur. Ele instalou na porta do labirinto um cadeado que contém uma senha binária (isto é, uma string que consiste apenas de 0s e 1s). Esse cadeado possui 3 botões para a inserção da senha:

1) Insere um caractere (podendo ser tanto 0 quanto 1) no início da string.
2) Insere um caractere (podendo ser tanto 0 quanto 1) no final da string.
3) Transforma todos os caracteres 0 em 01, e transforma todos os caracteres 1 em 10.

Por exemplo, veja essa sequência de botões:
TurTur aperta o botão 1 e insere um caractere 1, assim a string vira "1".
TurTur aperta o botão 2 e insere um caractere 0, assim a string vira "10".
TurTur aperta o botão 3. A string vira "1001".
TurTur aperta o botão 3. A string vira "10010110".
TurTur aperta o botão 1 e insere um caractere 0, assim a string vira "010010110".

Leonardo criou uma senha super secreta para o cadeado, porém, desastrosamente, uma câmera de segurança registrou o momento que ele digitava a senha! Não querendo perder tempo com as bobagens de Leonardo, TurTur quer saber agora qual é a menor quantidade de botões que ele precisa apertar para gerar a string que foi lida pela câmera de segurança.

#### Entrada
A entrada consiste em uma string $S$, representando a senha que foi lida pela câmera de segurança.

#### Saída
A saída consiste no número mínimo de botões que TurTur deve apertar para gerar a senha $S$.

#### Restrições 
$1\leq|S|\leq10^5$

#### Caso de teste 1 (50 pontos):
* É garantido que existe uma solução ótima sem usar a operação 2. Além disso, é garantido que uma das duas restrições é verdadeira:
* A resposta ótima utiliza apenas a operação 1.
* A resposta ótima utiliza a operação 1 apenas 1 vez.
#### Caso de teste 2 (50 pontos):
* Sem restrições adicionais.




#### Exemplo 1 — entrada
```
010010110
```
#### Exemplo 1 — saída
```
5
```

#### Exemplo 2 — entrada
```
01
```
#### Exemplo 2 — saída
```
2
```

#### Exemplo 3 — entrada
```
0
```
#### Exemplo 3 — saída
```
1
```
