Este é um exercício clássico de estatística aplicada, onde a frequência ($f_i$) não é dada diretamente, mas sim através de uma função quadrática. Vamos construir a tabela passo a passo para encontrar a Média, a Mediana e a Moda.

### 1. Construção da Tabela de Frequências ($x_i$ e $f_i$)
Aqui, o nosso $x_i$ é o número de reclamações (de 0 a 6) e o $f_i$ é o número de dias em que isso ocorreu, calculado pela fórmula $f_i = -i^2 + 8i + 12$.

*Importante:* Como você bem notou, $-i^2$ significa que elevamos ao quadrado e **depois** aplicamos o sinal de menos.

| $x_i$ (Reclamações) | Cálculo: $-i^2 + 8i + 12$ | $f_i$ (Dias) | $x_i \cdot f_i$ | $F_i$ (Acumulada) |
| :---: | :--- | :---: | :---: | :---: |
| 0 | $-(0)^2 + 8(0) + 12$ | 12 | 0 | 12 |
| 1 | $-(1)^2 + 8(1) + 12 = -1 + 8 + 12$ | 19 | 19 | 31 |
| 2 | $-(2)^2 + 8(2) + 12 = -4 + 16 + 12$ | 24 | 48 | 55 |
| 3 | $-(3)^2 + 8(3) + 12 = -9 + 24 + 12$ | 27 | 81 | 82 |
| 4 | $-(4)^2 + 8(4) + 12 = -16 + 32 + 12$ | 28 | 112 | 110 |
| 5 | $-(5)^2 + 8(5) + 12 = -25 + 40 + 12$ | 27 | 135 | 137 |
| 6 | $-(6)^2 + 8(6) + 12 = -36 + 48 + 12$ | 24 | 144 | 161 |
| **Total** | | **161** | **539** | |

---

### 2. Cálculo das Medidas

#### **A) Moda ($Mo$)**
A moda é o valor de $x_i$ que possui a **maior frequência** ($f_i$).
* Olhando a tabela, a maior frequência é **28**, que corresponde a $x_i = 4$.
* **$Mo = 4$**

#### **B) Mediana ($Md$)**
Como temos $n = 161$ dias (ímpar), a posição da mediana é:
$$Posição = \frac{n + 1}{2} = \frac{162}{2} = 81ª \text{ posição}$$
* Olhando a frequência acumulada ($F_i$):
    * Até $x_i = 2$, temos 55 dias.
    * Até $x_i = 3$, temos 82 dias.
* Como a 81ª posição cai dentro do grupo onde $x_i = 3$:
* **$Md = 3$**

#### **C) Média Aritmética ($\bar{x}$)**
$$\bar{x} = \frac{\sum (x_i \cdot f_i)}{\sum f_i} = \frac{539}{161} \approx 3,3478$$
Arredondando para duas casas decimais:
* **$\bar{x} \approx 3,35$**

---

### 3. Resultado Final
O exercício pede a **soma** dos valores:
$$Soma = \bar{x} + Md + Mo$$
$$Soma = 3,35 + 3 + 4 = 10,35$$

**Resposta:** A soma é aproximadamente **10,35**.



---

**Podemos passar para o exercício 3 ou ficou alguma dúvida no cálculo dessa função quadrática?**