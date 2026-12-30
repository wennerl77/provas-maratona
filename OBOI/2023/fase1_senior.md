# OBOI 2023 - Primeira Fase - Nível Senior

- Fonte: https://neps.academy/br/competition/1661
- Data: 2023-08-13
- Problemas: 4

---

## A. Baixinhos vs Lúcio

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Luca, Leo e Lúcio são três amigos que adoram estudar programação  e tocar instrumentos. Hoje, eles estão muito ricos trabalhando nos Estados Unidos. Juntos, eles já passaram por muitos altos e baixos.

Falando em altos e baixos, Luca e Leo são baixinhos, enquanto Lúcio é um cara bem alto. Isso faz com que os dois baixinhos fiquem sempre pensando em como fazer para ficar mais alto que o grandalhão.

A mais nova ideia mirabolante é que o Luca suba em cima da cabeça de Leo, fazendo com que os dois juntos tenham uma altura igual a soma da altura de cada um. Ou seja, se Luca tem uma altura $H_{Luca}$ e Leo tem $H_{Leo}$, a altura quando um subir no outro será $H_{Luca}+H_{Leo}$.

Dado a altura dos 3 amigos fora de ordem, diga se o plano dos baixinhos vai fazer com que eles, juntos, fiquem **estritamente** mais altos que o grandalhão Lúcio.

#### Entrada
A entrada possui três valores separados por um espaço em uma única linha: $A$, $B$ e $C$, que representam as alturas dos amigos fora de ordem (ou seja, **não** é garantido que $A < B < C$). É garantido que os 3 valores são diferentes entre si.

#### Saída
Imprima 'S' (sem as aspas), caso o plano funcione, e 'N' (sem as aspas), caso ele não funcione.

#### Restrições
* $ 1 \leq A < 100$
* $ 1 \leq B < 100$
* $ 1 \leq C < 100$
* $ A \neq B$
* $ A \neq C$
* $ B \neq C$

#### Informações sobre pontuação
* Para um conjunto de casos de teste valendo $25$ pontos, $A < B < C$.
* Para um conjunto de casos de teste valendo $75$ pontos, Sem restrições adicionais.


#### Exemplo 1 — entrada
```
3 5 7
```
#### Exemplo 1 — saída
```
S
```

#### Exemplo 2 — entrada
```
2 3 5
```
#### Exemplo 2 — saída
```
N
```

---

## B. B - Martelo do Veigola

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Veigola é um jovem que adora jogar craftMine e construir casas magníficas em seu mundo virtual. Nosso grande aventureiro acabou de construir uma casa das boas, mas ainda falta terminar seu acabamento.

Para fazer o acabamento da casa ficar impecável, Veigola precisa ter vários Martelos de Diamante e ele mesmo vai craftá-los (construí-los). Na verdade, ele quer fazer a maior quantidade de Martelos de Diamante que ele conseguir.

Para fazer um Martelo de Diamante, ele precisa de exatamente $6$ diamantes e $1$ graveto. Ou seja, com $18$ diamantes e $3$ gravetos, ele consegue fazer $3$ Martelos, enquanto com $19$ diamantes e $2$ gravetos, ele consegue fazer apenas $2$, pois faltaria $1$ graveto (isso sem considerar as trocas com o aldeão que serão explicadas em seguida).

A figura abaixo mostra o craft de um martelo de diamante: $6$ diamantes e $1$ graveto.
![](https://api.neps.academy/image/1623.png)

Para a sorte de Veigola, um Aldeão (Huh) realiza trocas envolvendo diamantes e gravetos:
* $4$ gravetos por $1$ diamante (Veigola dá $4$ gravetos e ganha $1$ diamante)
* $1$ diamante por $4$ gravetos (Veigola dá $1$ diamante e ganha  $4$ gravetos)
* Ele pode realizar quantas trocar quiser.
![40%](https://api.neps.academy/image/1624.png) 
![40%](https://api.neps.academy/image/1625.png)

Considando as trocas, se Veigola tiver $19$ diamantes e $2$ gravetos, ele consegue fazer $3$ machados, pois ele pode realizar $1$ troca diamante $\rightarrow$ gravetos, ficando com $18$ diamantes e $6$ gravetos. 

Sabendo o número inicial $D$ de diamantes e $G$ de gravetos que o nosso aventureiro possui e dado que ele pode realizar as trocas, qual a maior quantidade de martelos de diamante que ele pode construir?

#### Entrada
A entrada possui apenas uma linha que contém os inteiros $D$ e $G$.

#### Saída
Escreva apenas um número na saída: a maior quantidade de martelos de diamante que ele pode construir.

#### Restrições
* $0 \leq D \leq 100$
* $0 \leq G \leq 100$

#### Informações sobre pontuação
* Para um conjunto de casos de teste valendo 40 pontos, $G = 0$
* Para um conjunto de casos de teste valendo 60 pontos, sem restrições adicionais.


#### Exemplo 1 — entrada
```
18 3
```
#### Exemplo 1 — saída
```
3
```

#### Exemplo 2 — entrada
```
14 0
```
#### Exemplo 2 — saída
```
2
```

#### Exemplo 3 — entrada
```
19 2
```
#### Exemplo 3 — saída
```
3
```

---

## C. C - Fliperama de Rafaik

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Rafaik é um jovem que adora jogar fliperamas, ele gosta tanto que comprou um fliperama novinho para a sua casa. Ele está a dias viciado nos jogos que a sua nova máquina tem a oferecer. O jovem jogador não dorme tem quase 1 semana.

Rafaik já está ficando de saco cheio de tanto zerar os jogos repetidas vezes, e agora quer fazer isso do melhor jeito possível. O jogo atual que ele está jogando se chama "Operações num Array" e consiste no seguinte:

É dado um inteiro $N$ e um array $A_1,A_2,...,A_N$, no qual $A_i \geq 1$ para todo $1 \le i \le N$

O jogador começa com um array $B$, também de tamanho $N$, que inicialmente é composto inteiramente de zeros. Você também começa com dois ponteiros nesse array, $L$ e $R$, que começam sendo $L=1$ e $R=N$.

Ao decorrer do jogo, o jogador pode pagar $1$ moeda, e fazer **exatamente** uma dessas operações:
* Mover $L$ para a direita (ou seja, fazer $L:= L+1$)
* Mover $R$ para a esquerda (ou seja, fazer $R = R-1$)
* Adicionar $1$ em $B_L$ e $B_R$ (ou seja, fazer $B_L:= B_L +1$ e $B_R:= B_R +1$).

Em especial, se $L = R$ e você realiza a terceira operação, então a posição que os dois ponteiros estão aumenta em $2$. Por exemplo, se $L = R = 3$ e $B_3 = 2$, depois de realizar a operação de adicionar em $L$ e $R$, $B_3$ vira $4$.

O jogador ganha quando o array $B$ é inteiramente igual ao array $A$, ou seja, $A_i = B_i$ para todo $1 \le i \le N$.

Ajude Rafaik a saber se a solução dele é a melhor possível respondendo essas 2 perguntas: É possível fazer $B$ ficar igual a $A$? Se sim, qual a menor quantidade de moedas a serem pagas para fazer o array $B$ ficar igual ao array $A$?

#### Entrada
A primeira linha possui um único inteiro $N$, que representa o tamanho do array $A$.
A segunda linha contém $N$ inteiros: $A_1,A_2,...,A_N$.

#### Saída
Caso não seja possível fazer os dois arrays ficarem iguais, imprima $-1$. Caso seja possível, imprima a menor quantidade de moedas a serem pagas para fazer o array $B$ ficar igual ao array $A$.

#### Restrições
* $1 \leq N \leq 10^5$
* $1 \leq A_i \leq 10^9$

#### Informações sobre Pontuação
* Para um conjunto de casos de teste valendo 20 pontos, $A_i = 1$, para todo $1 \le i \le N$.
* Para um conjunto de casos de teste valendo 20 pontos, $A_i \le 10^2$, para todo $1 \le i \le N$.
* Para um conjunto de casos de teste valendo 60 pontos, sem restrições adicionais.

#### Exemplo 1 — entrada
```
5
1 1 2 1 1
```
#### Exemplo 1 — saída
```
7
```

#### Exemplo 2 — entrada
```
10
3 5 10 3 6 10 4 6 2 5
```
#### Exemplo 2 — saída
```
35
```

#### Exemplo 3 — entrada
```
5
1 1 1 1 1
```
#### Exemplo 3 — saída
```
-1
```

---

## D. D - Tesouro de TurTur

*Limite de tempo: 3.0 s — Memória: 256 MB — Pontos: 40*

TurTur possui um grande medo de ter seu tesouro secreto roubado pela Organização Brasileira de Intrujões (OBI), por isso inaugurou um labirinto com $N$ salas e $M$ corredores visando proteger seu patrimônio. Instalando a tecnologia mais avançada do mercado, cada corredor $i$ só pode ser percorrido caso se esteja segurando o cartão de segurança de tipo $d_i$. Além disso, TurTur fez questão que todos os corredores necessitassem de um cartão de segurança, visando maximizar a segurança do complexo. No total, o labirinto possui $K$ tipos de chaves.

Porém, para a infelicidade de TurTur, a agência Cassadora de Lobos (sim, com dois Ss) conseguiu uma informação privilegiada sobre o labirinto. Não só foi obtido o layout do labirinto (todos os corredores, sua distância, e a chave que elas necessitam), como foi descoberto que TurTur escondeu o tesouro na sala $N$. E como se não fosse suficiente, foi descoberto que o desajeitado do TurTur deixou cair cartões de segurança no chão de algumas salas! Misteriosamente, em cada sala, TurTur deixou cair no máximo um cartão de segurança.

Satisfeito com a informação da Cassadora, Leonardo roubará o tesouro de TurTur. Ele conseguiu se infiltrar na sala $1$, infelizmente sem nenhum cartão de segurança, e agora quer saber o caminho mínimo entre a sala $1$ e a sala $N$. Lamentavelmente, o sistema dos corredores é muito complexo, e assim Leonardo consegue transportar apenas um cartão de cada vez. 

Entretanto, Leonardo consegue usar um mesmo cartão mais de uma vez **seguida**. Por exemplo, ele pode pegar um cartão do tipo $5$ na sala $1$, utilizá-lo para ir até a sala $2$, não trocar o cartão nela, e utilizar o cartão $5$ novamente para ir para a sala $3$.

Além disso, seguindo o protocolo de confidencialidade da OBI, ele é obrigado a incinerar o cartão antigo toda vez que pegar um cartão novo do chão. Ou seja, Leonardo consegue carregar apenas um cartão de cada vez, e ele descarta o antigo em todas as trocas.

#### Entrada
A primeira linha contém três inteiros: $N$, $M$ e $K$, que representam  o número de salas, o número de corredores e e o maior identificador númerico de uma chave.
A segunda linha contém $N$ inteiros: $k_1,k_2,...,k_N$, descrevendo o tipo de chave que TurTur deixou cair na sala $i$. Caso $k_i=0$, TurTur foi cuidadoso e não deixou cair nenhum cartão na sala $i$.
Cada uma das próximas $M$ linhas possuem 4 inteiros: $a_i$, $b_i$, $c_i$, $d_i$, dizendo que o corredor da sala $a_i$ e $b_i$ possui um tamanho $c_i$ e necessita de um cartão $d_i$. Todos os corredores são bidirecionais e precisam de exatamente um cartão para ser atravessado.
Além disso, na sala $1$ sempre existe um cartão de seguranca no chão.

#### Saída
Imprima um inteiro numa única linha: o caminho minimo entre a sala $1$ e $N$. Caso seja impossivel chegar no tesouro, imprima $-1$.

#### Restrições 
* $ 1 \leq N \leq 2*10^5$
* $ 1 \leq M \leq 2*10^5$
* $ 1 \leq K  \leq 10^9$
* $ 0 \leq k_i  \leq K$
* $ 1 \leq a_i,b_i  \leq N$
* $ 1 \leq c_i \leq 10^9$
* $ 1 \leq d_i \leq K$


#### Caso de teste 1 (33 pontos):
* $K=1$
#### Caso de teste 2 (33 pontos):
* $1\leq K \leq 100$
#### Caso de teste 3 (34 pontos):
* Sem restrições adicionais.


#### Exemplo 1 — entrada
```
4 5 3
2 0 1 0
2 4 1 1
1 2 10 2
2 3 100 2
3 1 1000 1
1 2 10000 1
```
#### Exemplo 1 — saída
```
11111
```

#### Exemplo 2 — entrada
```
2 1 2
2 1
1 2 1 1
```
#### Exemplo 2 — saída
```
-1
```

#### Exemplo 3 — entrada
```
6 7 1
1 0 0 0 0 0
1 2 4 1
1 3 5 1
2 4 9 1
2 5 7 1
3 5 3 1
4 6 2 1
5 6 6 1
```
#### Exemplo 3 — saída
```
14
```
