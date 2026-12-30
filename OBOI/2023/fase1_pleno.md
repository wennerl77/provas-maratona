# OBOI 2023 - Primeira Fase - Nível Pleno

- Fonte: https://neps.academy/br/competition/1660
- Data: 2023-08-13
- Problemas: 4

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

## B. B - Matriz Maluca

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

---

## C. C - Forte Demais

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Na famosa academia *SmartCoder*™ as pessoas não guardam seus pesos após usá-los. Felizmente, Lobo é forte demais e pode aguentar qualquer carga desde que cada lado da barra tenha o mesmo peso (para se manter equilibrado).
Como o Lobo é uma pessoa extremamente ocupada, ele deseja descobrir a quantidade **mínima** de anilhas que ele vai ter que remover a fim de cumprir o requisito, sabendo que só é possível retirar aquelas que estejam na extremidade de um dos lados (uma anilha só pertence a um lado, ou seja, uma anilha inicialmente na esquerda nunca vai estar na extremidade da direita), e que não é possível colocá-las na barra, incluindo as já removidas. Tendo escutado sobre suas habilidades de programação, ele pede para você criar um programa que resolva essa tarefa.
Na figura abaixo temos o lado esquerdo como ${1, 7, 1}$, e o direito como ${8, 4, 1}$, sendo necessário remover 3 anilhas para igualar os lados.
![80%](https://i.postimg.cc/nrMZ47Vb/OBOI-Forte-Demais.png)
#### Entrada
A primeira linha tem dois inteiros $E$ e $D$ ($0 \leq E,D \leq 2 \cdot 10^5$), a quantidade de anilhas na esquerda e direita.
As duas linhas seguintes contém respectivamente $E$ e $D$ inteiros $a_i$ ($1 \leq a_i \leq 10^9$). Que indicam o peso das anilhas em cada lado.
#### Saída
Imprima um inteiro: a quantidade mínima de anilhas a serem removidas para igualar os lados.
#### Restrições
* Para um caso de teste valendo **20 pontos**, $0 \leq E,D \leq 10^2$ e $1 \leq a_i \leq 10^3$
* Para um caso de teste valendo **40 pontos**, $0 \leq E,D \leq 10^3$ e $1 \leq a_i \leq 10^3$
* Para um caso de teste valendo **40 pontos**, sem restrições adicionais.

#### Exemplo 1 — entrada
```
3 3
1 7 1
8 4 1
```
#### Exemplo 1 — saída
```
3
```

#### Exemplo 2 — entrada
```
5 1
8 3 1 2 1
1
```
#### Exemplo 2 — saída
```
4
```

---

## D. D - Medalhas

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Em uma determinada competição, os dois primeiros colocados ganham um prêmio: várias medalhas de uma certa cor e de vários tamanhos. Há medalhas de duas cores: azul e vermelho. O primeiro colocado deve receber a maior medalha e todas as outras medalhas da mesma cor da maior. O segundo colocado pega todas as medalhas da cor que sobrou.

Os organizadores já compraram as medalhas, todas de tamanhos distintos, mas decidiram que, para o segundo jogador não ficar triste, ele deveria ter, dentre todas as medalhas restantes, a segunda maior. Para resolver isso, eles vão descartar medalhas até que a maior medalha ainda não descartada seja de uma cor e a segunda maior seja de outra.

Como eles querem evitar desperdício, pediram para você calcular o menor número possível de medalhas descartadas. Então, dadas duas listas: uma com o tamanho das medalhas azuis e outra com o tamanho das medalhas vermelhas, calcule o menor número possível de medalhas a serem descartadas, considerando que você pode descartar qualquer medalha e quantas você quiser.

#### Entrada
A primeira linha contém dois inteiros: $A$ e $V$, o número de medalhas azuis e vermelhas, respectivamente. 
A segunda linha contém $A$ inteiros $a_1,a_2,..,a_A$: os tamanhos das medalhas azuis.
A terceira linha contém $V$ inteiros $v_1,v_2,..,v_V$: os tamanhos das medalhas vermelhas.
As medalhas são todas de tamanhos distintos, mesmo tendo cores diferentes.

#### Saída
Imprima uma única linha: o menor número possível de medalhas descartadas.

#### Restrições
$1\leq A,V\leq10^5$
$1\leq A_i,V_i\leq10^9$

#### Exemplo 1 — entrada
```
5 4
3 2 4 5 7
10 1 6 9
```
#### Exemplo 1 — saída
```
1
```

#### Exemplo 2 — entrada
```
4 6
4 6 5 7
1 2 3 8 9 10
```
#### Exemplo 2 — saída
```
2
```
