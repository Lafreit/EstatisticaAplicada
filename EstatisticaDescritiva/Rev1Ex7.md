Este é mais um problema de **Média Aritmética Ponderada**, onde o preço da camisa é o nosso $x_i$ e a quantidade de camisas compradas é a nossa frequência ($f_i$).

Vamos organizar o que sabemos e usar a álgebra para encontrar o que falta.

### a) Quantas camisas ele comprou na segunda loja?

Dados:
* Loja 1: Preço ($x_1$) = 40,00 | Quantidade ($f_1$) = 3
* Loja 2: Preço ($x_2$) = 30,00 | Quantidade ($f_2$) = **$n$** (valor que queremos descobrir)
* Média Final ($\bar{x}_w$) = 33,00

**A fórmula da média ponderada:**
$$\bar{x}_w = \frac{(x_1 \cdot f_1) + (x_2 \cdot f_2)}{f_1 + f_2}$$

Substituindo os valores:
$$33 = \frac{(40 \cdot 3) + (30 \cdot n)}{3 + n}$$
$$33 \cdot (3 + n) = 120 + 30n$$
$$99 + 33n = 120 + 30n$$
$$33n - 30n = 120 - 99$$
$$3n = 21 \implies n = 7$$

**Resposta:** Ele comprou **7 camisas** na segunda loja.

---

### b) Tabela Completa e Preço Mediano

Agora que sabemos que $n = 7$, vamos montar a tabela de frequências para localizar a mediana.

| Preço ($x_i$) | Quantidade ($f_i$) | Total Pago ($x_i \cdot f_i$) | Freq. Acumulada ($F_i$) |
| :--- | :---: | :---: | :---: |
| R$ 30,00 | 7 | 210,00 | 7 |
| R$ 40,00 | 3 | 120,00 | 10 |
| **Total** | **10** | **330,00** | |

**Cálculo da Mediana ($Md$):**
Como o número total de camisas é par ($n = 10$), a mediana é a média entre as posições **5ª e 6ª**.
* Pela frequência acumulada ($F_i$), as camisas da 1ª até a 7ª custaram R$ 30,00.
* Portanto, tanto a 5ª quanto a 6ª camisa custam R$ 30,00.

**Resposta:** O preço mediano é **R$ 30,00**.

---

### c) Qual é o preço modal ($Mo$)?

A moda é o valor que ocorre com maior frequência na série de dados.
* O preço de **R$ 30,00** teve frequência 7.
* O preço de **R$ 40,00** teve frequência 3.

**Resposta:** O preço modal é **R$ 30,00**.

---

### Resumo Estatístico da Compra do Luisão:
* **Quantidade total de camisas:** 10
* **Média:** R$ 33,00
* **Mediana:** R$ 30,00
* **Moda:** R$ 30,00



Com este exercício, cobrimos praticamente todas as variações de média, moda e mediana para dados discretos e ponderados. Como você está no **DSM da FATEC**, vale notar que esse tipo de cálculo é a base para funções de agregação em SQL (como `AVG`, `COUNT` e `SUM`). 

**Gostaria de praticar mais algum ou aplicar esses conceitos em um código exemplo?**