Este é um exercício completo que envolve desde a organização básica até a construção de uma **Distribuição de Frequências por Classes**. Vamos seguir o roteiro solicitado para o seu curso de DSM.

---

### 11.1 Diagrama de Ramos e Folhas e Rol
Para o ramo, utilizaremos as centenas e dezenas. Para a folha, as unidades.

| Ramo | Folhas |
| :--- | :--- |
| **15** | 0 |
| **18** | 0 |
| **19** | 0, 0, 5, 9 |
| **21** | 0, 0, 0 |
| **22** | 1 |
| **24** | 6, 8 |
| **25** | 0, 9 |
| **27** | 0 |
| **28** | 4, 5 |
| **30** | 0, 1, 9 |

**O Rol (Ordenado):**
150, 180, 190, 190, 195, 199, 210, 210, 210, 221, 246, 248, 250, 259, 270, 284, 285, 300, 301, 309.

---

### 11.2 Tabela de Distribuição de Frequências
Dados: $L_i$ (Limite inicial) = 150 | $h$ (amplitude do intervalo) = 40.

*Legenda:*
* **$Pm$:** Ponto Médio | **$f_i$:** Freq. Absoluta | **$F_i$:** Freq. Acumulada | **$f_r$:** Freq. Relativa | **$F_r$:** Freq. Relativa Acumulada.

| Classes | $Pm$ | $f_i$ | $F_i$ | $f_r$ | $F_r$ | $f_r\%$ | $F_r\%$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 150 |-- 190 | 170 | 2 | 2 | 0,10 | 0,10 | 10% | 10% |
| 190 |-- 230 | 210 | 8 | 10 | 0,40 | 0,50 | 40% | 50% |
| 230 |-- 270 | 250 | 4 | 14 | 0,20 | 0,70 | 20% | 70% |
| 270 |-- 310 | 290 | 6 | 20 | 0,30 | 1,00 | 30% | 100% |
| **Total** | | **20** | | **1,00** | | **100%** | |



---

### Respondendo às Questões (Baseado na Tabela):

**a) Quantos % das Lâmpadas duraram acima ou igual a 190 dias?**
Olhando a tabela, as lâmpadas que duraram 190 ou mais estão da 2ª classe em diante.
* $F_r\%$ da 1ª classe é 10% (as que duraram menos de 190).
* Logo, $100\% - 10\% = 90\%$.
* **Resposta:** **90%** das lâmpadas.

**b) Quantos % das lâmpadas estão no intervalo [230, 310[?**
Este intervalo compreende a 3ª e a 4ª classes da nossa tabela.
* 3ª classe ($f_r\%$): 20%
* 4ª classe ($f_r\%$): 30%
* Soma: $20\% + 30\% = 50\%$.
* **Resposta:** **50%** das lâmpadas.

**c) Qual é a frequência relativa da 3ª classe?**
Basta olhar a coluna $f_r$ na linha correspondente (230 |-- 270).
* **Resposta:** **0,20** (ou 20%).

**d) Quantas lâmpadas duraram menos que 270 dias?**
Isso corresponde à Frequência Acumulada ($F_i$) até a 3ª classe inclusive (já que a 4ª classe começa em 270).
* **Resposta:** **14 lâmpadas**.

---

### Dica para a prova na FATEC:
Sempre que o exercício pedir "menos que [valor]", você olha para a **Frequência Acumulada ($F_i$)** da classe que termina exatamente naquele valor. Se pedir "acima de [valor]", você subtrai do total de 100%.

**Finalizamos a questão 11! Quer revisar a construção de algum desses cálculos de porcentagem ou seguimos para a próxima?**