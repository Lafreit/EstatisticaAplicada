Este é um caso clássico de **Média Aritmética Ponderada**, onde o valor do salário é o nosso $x_i$ e a quantidade de funcionários em cada cargo é a nossa frequência ($f_i$). 

Em empresas com grande disparidade salarial (como telemarketing vs. diretoria), a média costuma ser "puxada" para cima pelos salários mais altos, mesmo que o número de diretores seja pequeno.

---

### 1. Organização da Tabela de Frequências ($x_i$ e $f_i$)

| Categoria | Salário ($x_i$) | Qtd. Funcionários ($f_i$) | Total da Categoria ($x_i \cdot f_i$) |
| :--- | :---: | :---: | :---: |
| Telemarketing | R$ 950,00 | 63 | R$ 59.850,00 |
| Diretoria | R$ 9.500,00 | 5 | R$ 47.500,00 |
| **Total** | | **68** | **R$ 107.350,00** |

---

### 2. Cálculo da Média Salarial ($\bar{x}$)

Para encontrar a média, dividimos o total gasto com a folha de pagamento pelo número total de colaboradores:

$$\bar{x} = \frac{\sum (x_i \cdot f_i)}{\sum f_i}$$

$$\bar{x} = \frac{107.350}{68}$$

$$\bar{x} \approx 1.578,676...$$

**Resposta:** O salário médio pago aos funcionários é de aproximadamente **R$ 1.578,68**.

---

### Insights Estatísticos para DSM:
Como futuro desenvolvedor, é importante notar que neste conjunto de dados:
* A **Moda** e a **Mediana** seriam **R$ 950,00**.
* A **Média (R$ 1.578,68)** está bem acima da realidade da maioria (telemarketing), pois os salários da diretoria funcionam como *outliers* (valores atípicos) que distorcem a média para cima.



**Finalizamos a questão 9! Gostaria de continuar com a 10 ou quer que eu gere um gráfico de dispersão ou um script rápido em Python para visualizar esses dados da empresa?**