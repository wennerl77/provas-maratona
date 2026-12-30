# OBOI 2023 - Primeira Fase - Nível Júnior

- Fonte: https://neps.academy/br/competition/1653
- Data: 2023-08-13
- Problemas: 3

---

## A. Gohan, Feijão e Média

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 10*

Hassui e Pedra estavam discutindo se comer arroz japonês (gohan) com feijão era moralmente aceitável ou não. Hassui defendia que era aceitável. Pedra defendia que não era aceitável. Para decidir esse impasse, vão comparar a média das $N$ notas que tiraram na escola. Quem tiver uma média maior ganha a discussão. Se as duas médias forem iguais, o impasse continua. Nesse problema, estamos usando a média aritmética: $\frac{a_1 + a_2 + ... +a_n}{n}$.
#### Entrada
A primeira linha contém um inteiro $N$, a quantidade de notas.
As próximas $N$ linhas contém 2 inteiros: $P_i$ e $H_i$, a $i$-ésima nota da Pedra e do Hassui, respectivamente.
#### Saída
Imprima exatamente 1 linha: ":0 <- Gohan e Feijao", se a média do Hassui for maior, ":0 <-X- Gohan e Feijao", se a média da Pedra for maior e "Impasse" se as duas médias forem iguais. Imprima a resposta sem as aspas.
#### Restrições
$1\leq N\leq100$
$0\leq P_i,H_i\leq10¹⁵$


#### Exemplo 1 — entrada
```
4
1 2
2 3
3 4
4 5
```
#### Exemplo 1 — saída
```
:0 <- Gohan e Feijao
```

#### Exemplo 2 — entrada
```
2
1 1
1 1
```
#### Exemplo 2 — saída
```
Impasse
```

#### Exemplo 3 — entrada
```
2
1 1
5 1
```
#### Exemplo 3 — saída
```
:0 <-X- Gohan e Feijao
```

---

## B. B - Óculos de Enzo

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 10*

Na última aula de matemática, Enzo não conseguiu fazer nenhum problema, e seus amigos foram confrontá-lo, pois ele é conhecido por ser muito bom em matemática, então, Enzo falou que foi porque sua visão estava ruim, e ele ia trocar de óculos.

Para manter sua mentira, ele foi no oftamologista, e viu que seu grau realmente tinha aumentado! Então, ele foi comprar um novo óculos.

Na loja de óculos, tem $N$ óculos enfileirados, e eles são numerados de 1 a $N$. O óculos $i$ tem grau do olho esquerdo $e_i$ e grau do olho direito $d_i$, e o grau que Enzo está precisando é $E$ no olho esquerdo e $D$ no olho direito. Dizemos que a pontuação do óculos $i$ é $|e_i - E| + |d_i-D|$, e quanto menor a pontuação do óculos, melhor. 

Dados os $N$ óculos e sabendo que o melhor óculos é aquele com a menor pontuação, qual é a pontuação do melhor óculos que o Enzo pode pegar?

* $|x|$, ou "módulo de $x$", é o valor absoluto de $x$. Ou seja, $|-3| = 3$ e $|5| = 5$

#### Entrada
A primeira linha terá 3 inteiros $N, E, D$, que representam a quantidade de óculos, o grau de Enzo no olho esquerdo e direito, respectivamente. Nas próximas $N$ linhas, vamos ter o grau dos óculos. Na linha $i+1$, temos dois valores $e_i, d_i$, os graus das lentes esquerdas e direitas respectivamente do óculos $i$.

#### Saída
Imprima qual a pontuação do melhor óculos que Enzo pode pegar.

#### Restrições
* $1 \le N \le 10^5$
* $0 \le E,D \le 10^5$
* $0 \le e_i,d_i \le 10^5$, para todo $1 \le i \le N$

#### Informações sobre Pontuação
* Para um conjunto de casos de teste valendo 20 pontos, $E = 0$ e $D = 0$.
* Para um conjunto de casos de teste valendo 20 pontos, $D = 0$ e $d_i = 0$ para todo $1 \le i \le N$.
* Para um conjunto de casos de teste valendo 60 pontos, sem restrições adicionais.

#### Exemplo 1 — entrada
```
4 10 7
4 7
6 10
12 4
34 7
```
#### Exemplo 1 — saída
```
5
```

#### Exemplo 2 — entrada
```
7 3 7
2 5
4 3
10 7
3 7
2 2
1 5
2 15
```
#### Exemplo 2 — saída
```
0
```

#### Exemplo 3 — entrada
```
5 5 0
2 0
9 0
3 0
8 0
10 0
```
#### Exemplo 3 — saída
```
2
```

---

## C. C - Matriz Maluca

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 10*

Enzo e Lobo criaram um jogo chamado Matriz Maluca, o qual funciona da seguinte maneira:

* Em uma matriz $n \times m$ preenchido com números inteiros, os jogadores realizam a seguinte jogada alternadamente: o jogador escolhe uma casa $(i, j)$, soma todos os números que estão na mesma coluna e na mesma linha que $(i, j)$ (dando um valor $x$), e transforma todos esses números em 0. Nessa jogada, ele ganha $x$ pontos, e passa o turno para o próximo jogador. Enzo começa.

Obs: $(i,j)$ representa a posição na $i-$ésima linha e $j-$ésima coluna.

Veja o caso abaixo

![50%](https://noic.com.br/wp-content/uploads/2023/08/Screenshot-from-2023-08-09-09-09-06.png)

Enzo começa jogando na casa $(2, 2)$, então, ele ganha $7+6+2+3+2+5+3 = 28$ pontos nessa jogada, e o tabuleiro fica assim: (Veja que o valor de $(i, j)$ só é contado uma vez na soma).

![50%](https://noic.com.br/wp-content/uploads/2023/08/Screenshot-from-2023-08-09-09-11-58.png)

Então, Lobo joga na casa $(1, 4)$ (canto superior direito) e ganha $5+0+7+6+0+9+0 = 27$ pontos. E assim o jogo continua.

Mas Enzo e Lobo estão muito cansados de fazer tantas somas quando vão jogar esse jogo. Ainda assim, eles não conseguem parar de jogar, e por isso eles pediram a sua ajuda!

Dado o tabuleiro no começo do jogo e as jogadas que eles fizeram, escreva um código que diga quem ganhou o jogo, ou seja, quem fez mais pontos.

#### Entrada
Na primeira linha, temos 3 inteiros, $N, M, P (1 \le N, M, P \le 20)$, onde $N$ é a largura da matriz, $M$ é o comprimento, e $P$ é a quantidade de jogadas (É garantido que $P$ é sempre par).

Depois disso, temos $N$ linhas, cada uma com $M$ inteiros, representando a matriz $V$ que eles começaram jogando $(0 \le V_{i,j} \le 100)$

Por último, temos $P$ linhas. Na $i$-ésima dessas linhas, vamos ter 2 valores $l_i, c_i$, ($1\le l_i \le N, 1 \le c_i \le M$), que representa a posição da jogada do jogador atual, ou seja, ele jogou na posição $(l_ i,c_i)$ ($l_i-$ésima linha e $c_i-$ésima coluna). Perceba que as jogadas na linhas ímpares são as de Enzo, enquanto as da linhas pares são as de Lobo.

#### Saída
Imprima uma palavra, representando quem ganhou. Imprima "Enzo" se foi Enzo que ganhou, imprima "Lobo" se foi Lobo que ganhou, e imprima "Empate" se o jogo empatar.



#### Exemplo 1 — entrada
```
4 4 2
5 2 7 6
7 6 2 3
6 5 1 9
3 3 9 0
2 3
4 4
```
#### Exemplo 1 — saída
```
Enzo
```

#### Exemplo 2 — entrada
```
2 3 2
1 1 2
2 2 7
1 2
2 1
```
#### Exemplo 2 — saída
```
Lobo
```

#### Exemplo 3 — entrada
```
4 4 4
0 0 0 0
0 0 0 0
0 0 0 0 
0 0 0 0
1 1
2 2
3 3
4 4
```
#### Exemplo 3 — saída
```
Empate
```
