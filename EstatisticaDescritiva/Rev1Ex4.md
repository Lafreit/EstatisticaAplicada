Este é um excelente exercício para praticar a leitura de dados agrupados. O **Diagrama de Ramos e Folhas** (Stem-and-Leaf) é uma forma de organizar os dados onde o "ramo" (lado esquerdo) representa as dezenas/centenas e a "folha" (lado direito) representa a unidade.

Vamos seguir a sua dica: fazer o **rol**, aplicar a fórmula e encontrar a mediana.

---

### 1. Construindo o Rol (Dados em Ordem)
Para encontrar a mediana, precisamos listar todos os valores em ordem crescente. Note que alguns ramos se repetem (como o 9 e o 14), então devemos seguir a sequência das folhas:

* **6:** 60, 62
* **7:** 70, 70, 73
* **8:** 81
* **9:** 90, 90, 91, 91, 92, 92, 92, 93, 94, 94, 95, 97, 97, 97, 97, 97
* **10:** 100, 101, 103, 105, 105, 106, 107, 109
* **11:** 110, 110, 111, 111, 114, 115, 115, 115, 117
* **12:** 120, 120, 124, 125, 125, 125, 126
* **13:** 130, 133, 135
* **14:** 140, 141, 141, 141, 142, 142, 142, 145, 146, 147, 147, 148, 148, 149

---

### 2. Contagem do Número de Elementos ($n$)
Vamos contar quantas "folhas" existem no diagrama:
* Ramo 6: 2 folhas
* Ramo 7: 3 folhas
* Ramo 8: 1 folha
* Ramo 9: 10 + 6 = 16 folhas
* Ramo 10: 3 + 5 = 8 folhas
* Ramo 11: 5 + 4 = 9 folhas
* Ramo 12: 3 + 4 = 7 folhas
* Ramo 13: 2 + 1 = 3 folhas
* Ramo 14: 8 + 6 = 14 folhas

**Total ($n$) = $2 + 3 + 1 + 16 + 8 + 9 + 7 + 3 + 14 = 63$**

---

### 3. Aplicação da Fórmula da Mediana
Como $n = 63$ (um número ímpar), a mediana será o valor que ocupa a posição central exata:

$$Posição = \frac{n + 1}{2} = \frac{63 + 1}{2} = 32ª \text{ posição}$$

---

### 4. Localizando o 32º valor (Tabela de Frequência Acumulada $F_i$)
Vamos somar as folhas até chegar na 32ª:
1. Ramos 6, 7 e 8: $2 + 3 + 1 = 6$ valores.
2. Ramo 9: $6 + 16 = 22$ valores.
3. Ramo 10: $22 + 8 = 30$ valores.
4. **Ramo 11:** O próximo ramo (11) contém os valores da 31ª até a 39ª posição.

Precisamos da **32ª posição**:
* 31ª posição: 110 (primeiro "0" do ramo 11)
* **32ª posição: 110** (segundo "0" do ramo 11)

**Resposta: O valor mediano de X é 110.**



---

**Finalizamos a lista ou você tem mais algum exercício dessa série da FATEC para resolvermos?**