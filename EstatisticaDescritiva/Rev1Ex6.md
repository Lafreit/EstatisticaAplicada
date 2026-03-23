Este exercício exige atenção na divisão dos grupos, pois as medidas de tendência central serão calculadas separadamente para quem passou e para quem não atingiu a nota mínima.

Primeiro, vamos listar os dados brutos em ordem (Rol) para facilitar a contagem:
**Rol completo:** 3, 3, 4, 4, 4, 4, 4, 4, 4, 5, 5, 5, 5, 5, 5, 5, 5, 6, 6, 6, 6, 6, 6, 7, 8, 8.
*(Note que há 26 notas no total, mas vamos recontar conforme a sua lista original para garantir a precisão).*

Recontando da sua lista:
* **3:** aparece 2 vezes
* **4:** aparece 7 vezes
* **5:** aparece 8 vezes
* **6:** aparece 6 vezes
* **7:** aparece 1 vez
* **8:** aparece 2 vezes
**Total de alunos ($n$): 26**

---

### a) Tabelas de Frequência ($x_i$ e $f_i$)

#### **Grupo 1: Reprovados (Nota < 5)**
| Nota ($x_i$) | Frequência ($f_i$) | $x_i \cdot f_i$ | $F_i$ (Acumulada) |
| :---: | :---: | :---: | :---: |
| 3 | 2 | 6 | 2 |
| 4 | 7 | 28 | 9 |
| **Total** | **9** | **34** | |

#### **Grupo 2: Aprovados (Nota $\ge$ 5)**
| Nota ($x_i$) | Frequência ($f_i$) | $x_i \cdot f_i$ | $F_i$ (Acumulada) |
| :---: | :---: | :---: | :---: |
| 5 | 8 | 40 | 8 |
| 6 | 6 | 36 | 14 |
| 7 | 1 | 7 | 15 |
| 8 | 2 | 16 | 17 |
| **Total** | **17** | **99** | |

---

### b) Medidas de Tendência Central por Grupo

#### **1. Grupo dos Reprovados ($n = 9$)**
* **Média ($\bar{x}$):** $34 / 9 \approx \mathbf{3,78}$
* **Moda ($Mo$):** A nota que mais aparece é **4** (7 vezes).
* **Mediana ($Md$):** Como $n=9$ (ímpar), a posição é $(9+1)/2 = 5ª$. Olhando a acumulada, a 5ª nota é **4**.

#### **2. Grupo dos Aprovados ($n = 17$)**
* **Média ($\bar{x}$):** $99 / 17 \approx \mathbf{5,82}$
* **Moda ($Mo$):** A nota que mais aparece é **5** (8 vezes).
* **Mediana ($Md$):** Como $n=17$ (ímpar), a posição é $(17+1)/2 = 9ª$.
    * Até a nota 5, temos 8 alunos.
    * O 9º aluno já tirou nota 6.
    * Logo, **$Md = 6$**.

---

### Resumo Comparativo

| Medida | Reprovados | Aprovados |
| :--- | :---: | :---: |
| **Média** | 3,78 | 5,82 |
| **Mediana** | 4,00 | 6,00 |
| **Moda** | 4,00 | 5,00 |



**Conseguimos finalizar toda a sua lista de exercícios!** Como você está no curso de DSM, essa lógica de "separar grupos" (como aprovados/reprovados) é exatamente o que fazemos em filtragem de dados (*filter*) e agregações (*reduce*) em programação.

**Gostaria que eu explicasse como automatizar esses cálculos usando um script ou tem mais alguma dúvida sobre a matéria?**