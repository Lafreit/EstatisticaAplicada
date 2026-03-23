Este exercício da ESAF é excelente para praticar a **Estatística Descritiva com dados agrupados em classes**.

Um detalhe fundamental aqui: a coluna **P(%)** representa a **Frequência Relativa Acumulada ($Fr\%ac$)**. Precisamos primeiro encontrar a frequência absoluta de cada classe ($f_i$) para realizar os cálculos, já que o total de itens ($n$) é **200**.

---

### Passo 1: Reconstrução da Tabela ($f_i$ e $x_i$)

Para a média de classes, usamos o **ponto médio ($x_i$)** de cada intervalo: $x_i = \frac{\text{Limite Inferior} + \text{Limite Superior}}{2}$.

| Classes | $P(\%)$ (Acum.) | $f_i$ (Cálculo) | $f_i$ (Absoluta) | $x_i$ (Ponto Médio) | $f_i \cdot x_i$ |
| :--- | :---: | :--- | :---: | :---: | :---: |
| 70 |-- 90 | 14% | $0,14 \cdot 200$ | 28 | 80 | 2.240 |
| 90 |-- 110 | 33% | $(0,33 - 0,14) \cdot 200$ | 38 | 100 | 3.800 |
| 110 |-- 130 | 53% | $(0,53 - 0,33) \cdot 200$ | 40 | 120 | 4.800 |
| 130 |-- 150 | 75% | $(0,75 - 0,53) \cdot 200$ | 44 | 140 | 6.160 |
| 150 |-- 170 | 85% | $(0,85 - 0,75) \cdot 200$ | 20 | 160 | 3.200 |
| 170 |-- 190 | 92% | $(0,92 - 0,85) \cdot 200$ | 14 | 180 | 2.520 |
| 190 |-- 210 | 100% | $(1,00 - 0,92) \cdot 200$ | 16 | 200 | 3.200 |
| **Total** | | | **200** | | **25.920** |

---

### a) Média amostral das classes ($\bar{x}$)

A média para dados agrupados é a soma dos produtos do ponto médio pela frequência, dividida pelo total de observações:

$$\bar{x} = \frac{\sum (f_i \cdot x_i)}{n}$$
$$\bar{x} = \frac{25.920}{200} = 129,60$$

**Resposta:** A média amostral é **R$ 129,60**.

---

### b) Em que classe fica a Moda?

A **Classe Modal** é aquela que apresenta a **maior frequência absoluta ($f_i$)**.

* Observando a coluna $f_i$ que calculamos:
    * A maior frequência é **44**.
    * Ela corresponde ao intervalo **130 |-- 150**.

**Resposta:** A moda fica na classe **130 |-- 150**.



---

### Dica de Prova (Concursos/ESAF):
Muitas vezes, em questões de múltipla escolha, você pode identificar a classe modal apenas olhando para os saltos na porcentagem acumulada ($P\%$). O maior salto indica a maior concentração de dados:
* De 53% para 75%, o salto foi de **22 pontos percentuais**, o maior de toda a tabela. Isso confirma que a classe **130 |-- 150** é a modal.

**Finalizamos esta questão! Tem mais algum desafio de estatística ou quer que eu mostre como implementar essa tabela em um DataFrame no Python para o seu curso de DSM?**