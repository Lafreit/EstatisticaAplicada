# 📈 Estatística Aplicada à Tecnologia da Informação

## 👨🏻‍🏫 Professor: Fidelis

### 📚 Aula 2 - Distribuição de Frequência - 23/02/2026

Obs.: Ditada pelo professor Fidelis.

---

##### A aula ditada pelo professor.

<table>
  <tr>
    <td>Aula 2</td>
    <td>Distribuição de Frequência</td>
  </tr>
    <tr>
        <td>23/02/2026</td>
        <td>Conceitos, construção e análise de distribuições de frequência, ROL (Array de Ordenação) e suas aplicações.</td>
    </tr>
</table>

### Conteúdo da Aula

##### Dados brutos: 
    
    - são dados desorganizados.

##### ROL (Array de Ordenação): 

    - são dados organizados em ordem crescente ou decrescente.

- "n" é o número total de dados no conjunto de dados.

##### Amplitude: 
- Existem três tipos de amplitude: 
    
   ##### Amostral: 
   
      - é a diferença entre o valor máximo e o valor mínimo em um conjunto de dados amostral.
    
    ##### de distribuição: 
    
      - é a diferença entre o valor máximo e o valor mínimo em um conjunto de dados organizado em classes ou intervalos.
    
    ##### de classe: 
    
      - é a diferença entre o limite superior e o limite inferior de uma classe ou intervalo em uma distribuição de frequência.

#####  Fórmula:
                ha = ls - li
                onde:
                ha = amplitude de classe
                ls = limite superior da classe
                li = limite inferior da classe
            
    - Observação: 
        - A quantidade de dados é a contagem deles.
        - A amplitude é o tamanho.
  
### Ponto médio

- Ponto médio é um valor que se encontra no meio da classe.

##### Fórmula:
                pm = (ls + li) / 2
                onde:
                pm = ponto médio
                ls = limite superior da classe
                li = limite inferior da classe

<blockquote style="background-color: #fdfdfdfd; border-left: 2px solid #007acc; padding: 10px; margin: 20px 0; font-style: italic; font-size: 14px; color: #333;">
    <h1 style="font-size: 14px; color: #007acc;">📄 <u>Anotações pessoais:</u></h1>
    <p>Ponto médio é o valor que representa o centro de uma classe ou intervalo em uma distribuição de frequência. Ele é calculado como a média entre o limite inferior e o limite superior da classe. O ponto médio é útil para representar a classe de forma mais precisa, especialmente quando os dados estão agrupados em classes. Ele pode ser usado para calcular medidas de tendência central, como a média, e para construir gráficos de frequência, como histogramas ou polígonos de frequência.</p>
</blockquote>

### Frequência absoluta

    - é a quantidade de dados que existe em uma classe. Indica-se por "fi".

### Frequência absoluta acumulada

    - é a acumulação do "fi". Indica-se por "fiac".

### Frequência relativa

- Frequência relativa é a razão entre cada "fi" e a soma dos "fi's". indica-se por "fr".

    <table style="width: 100%; border-collapse: collapse; margin-top: 20px;">
        <tr style="background-color: #f4fac0; border: 1px solid #ddd;">
            <td style="padding: 10px; border-right: 2px solid #ddd;"><strong>Fórmula</strong></td>
            <td style="padding: 10px;border-left: 2px solid #ddd;">fr = fi / Σfi</td>
        </tr>
    </table>

### Frequência relativa percentual

- Frequência relativa percentual é a transformação das frequências relativa em porcentagem. Indica-se por "fr%".

    <table style="width: 100%; border-collapse: collapse; margin-top: 20px;">
        <tr style="background-color: #f4fac0; border: 1px solid #ddd;">
            <td style="padding: 10px; border-right: 2px solid #ddd;"><strong>Fórmula</strong></td>
            <td style="padding: 10px;border-left: 2px solid #ddd;">fr% = (fi / Σfi) * 100</td>
        </tr>
    </table>

### Frequência relativa percentual acumulada

- Frequência relativa percentual acumulada é a acumulação da frequência relativa percentual. Indica-se por "fr%ac".

    <table style="width: 100%; border-collapse: collapse; margin-top: 20px;">
        <tr style="background-color: #f4fac0; border: 1px solid #ddd;">
            <td style="padding: 10px; border-right: 2px solid #ddd;"><strong>Fórmula</strong></td>
            <td style="padding: 10px;border-left: 2px solid #ddd;">fr%ac = Soma das fr% até a classe atual</td>
        </tr>
    </table>

## Histograma

- O histograma é um gráfico constituído de retângulos justapostos.

<blockquote style="background-color: #fdfdfdfd; border-left: 2px solid #007acc; padding: 10px; margin: 20px 0; font-style: italic; font-size: 14px; color: #333;">
    <h1 style="font-size: 14px; color: #007acc;">📄 <u>Anotações pessoais:</u></h1>
    <p>O histograma é um tipo de gráfico de barras que representa a distribuição de frequência de um conjunto de dados. Ele é utilizado para visualizar a frequência de valores ou intervalos de valores em um conjunto de dados, permitindo identificar padrões, tendências e a forma da distribuição dos dados. O histograma é construído com base na frequência absoluta ou relativa dos dados, onde o eixo horizontal representa os valores ou intervalos de valores e o eixo vertical representa a frequência correspondente. Ele é uma ferramenta importante para análise exploratória de dados e para entender a distribuição dos dados em um conjunto amostral ou populacional.
    </p>
</blockquote>

## Polígono de Frequência

- O polígono de frequência é um gráfico constituído de linhas quebradas, que ligam o ponto médio dos retângulos do histograma.

<blockquote style="background-color: #fdfdfdfd; border-left: 2px solid #007acc; padding: 10px; margin: 20px 0; font-style: italic; font-size: 14px; color: #333;">
    <h1 style="font-size: 14px; color: #007acc;">📄 <u>Anotações pessoais:</u></h1>
    <p> O polígono de frequência é um gráfico constituído por segmentos de reta que unem os pontos médios das classes ou intervalos de uma distribuição de frequência.</p>
    <p> Ele é utilizado para visualizar a forma da distribuição dos dados e para comparar diferentes distribuições de frequência. O polígono de frequência é construído com base na frequência absoluta ou relativa dos dados, onde o eixo horizontal representa os valores ou intervalos de valores e o eixo vertical representa a frequência correspondente. Ele é uma ferramenta importante para análise exploratória de dados e para entender a distribuição dos dados em um conjunto amostral ou populacional.
    </p>
    <p>O polígono de frequência é especialmente útil para identificar a forma da distribuição dos dados, como se os dados estão distribuídos de forma simétrica, assimétrica, ou se apresentam picos ou vales. Ele também pode ser utilizado para comparar diferentes conjuntos de dados, permitindo visualizar as diferenças na forma da distribuição entre eles.
    </p>
</blockquote>

## Ogiva

- A ogiva é um gráfico em forma de curva ascendente.

- <blockquote style="background-color: #fdfdfdfd; border-left: 2px solid #007acc; padding: 10px; margin: 20px 0; font-style: italic; font-size: 14px; color: #333;">
    <h1 style="font-size: 14px; color: #007acc;">📄 <u>Anotações pessoais:</u></h1>
    <p>A ogiva é um gráfico em forma de curva ascendente que representa a frequência acumulada de um conjunto de dados. Ela é utilizada para visualizar a acumulação da frequência ao longo dos valores ou intervalos, permitindo identificar a mediana e os quartis da distribuição. A ogiva é construída com base na frequência acumulada dos dados, onde o eixo horizontal representa os valores ou intervalos de valores e o eixo vertical representa a frequência acumulada correspondente. Ela é uma ferramenta importante para análise exploratória de dados e para entender a distribuição dos dados em um conjunto amostral ou populacional.</p>
</blockquote>

### Ramos e folhas

- O diagrama de ramos e folhas é uma representação gráfica que organiza os dados em ramos (representando as classes ou intervalos) e folhas (representando os valores individuais dentro de cada classe).

- Como se constroi um diagrama de ramos e folhas:
    1. Coletar os dados brutos.
    2. Organizar os dados em ramos (classes ou intervalos) e folhas (valores individuais).
    3. Representar o diagrama de ramos e folhas por meio de uma tabela ou gráfico.
    4. Analisar o diagrama de ramos e folhas para identificar padrões ou tendências nos dados.
    5. Interpretar os resultados do diagrama de ramos e folhas para tomar decisões informadas ou fazer inferências sobre a população a partir da amostra.
    6. Utilizar o diagrama de ramos e folhas para comparar diferentes conjuntos de dados ou para identificar outliers (valores atípicos) que podem influenciar a análise.
    7. Utilizar o diagrama de ramos e folhas para calcular medidas de tendência central, como a média, a mediana e a moda, e para calcular medidas de dispersão, como o desvio padrão e a variância.
    8. Utilizar o diagrama de ramos e folhas para identificar a forma da distribuição dos dados, como se os dados estão distribuídos de forma simétrica, assimétrica, ou se apresentam picos ou vales.

##### Exemplo de Diagrama de Ramos e Folhas:

- Dados brutos: [60, 67, 73, 61, 73, 74, 71, 70, 72, 71, 84, 81, 92, 94, 92, 88, 72, 71, 70, 81]

- Dados organizados em ramos e folhas:

```Ramo | Folhas
----------------
6    | 0 1 7
7    | 0 0 1 1 2 2 3 3 4
8    | 1 1 4 8
9    | 2 2 4
```

- ROL (Array de Ordenação): [60, 61, 67, 70, 70, 71, 71, 72, 72, 73, 73, 74, 81, 81, 84, 88, 92, 92, 94]

- ROL representado em um diagrama de ramos e folhas:

```
Ramo | Folhas
----------------
6    | 0 1 7
7    | 0 0 1 1 2 2 3 3 4
8    | 1 1 4 8
9    | 2 2 4
```

##### Tabela com os dados ordenados pelo ROL:

<div>
<table>
    <tr>
        <td>60</td>
        <td>70</td>
        <td>72</td>
        <td>73</td>
        <td>84</td>
    </tr>
    <tr>
        <td>61</td>
        <td>70</td>
        <td>73</td>
        <td>60</td>
        <td>60</td>
    </tr>
    <tr>
        <td>67</td>
        <td>71</td>
        <td>73</td>
        <td>60</td>
        <td>60</td>
    </tr>
    <tr>
        <td>70</td>
        <td>71</td>
        <td>74</td>
        <td>60</td>
        <td>60</td>
    </tr>
    <tr>
        <td>70</td>
        <td>72</td>
        <td>81</td>
        <td>60</td>
        <td>60</td>
    </tr>
</table>
</div>



- <blockquote style="background-color: #fdfdfdfd; border-left: 2px solid #007acc; padding: 10px; margin: 20px 0; font-style: italic; font-size: 14px; color: #333;">
    <h1 style="font-size: 14px; color: #007acc;">📄 <u>Anotações pessoais:</u></h1>
    <p>O diagrama de ramos e folhas é uma representação gráfica que organiza os dados em ramos (representando as classes ou intervalos) e folhas (representando os valores individuais dentro de cada classe). Ele é utilizado para visualizar a distribuição dos dados, identificar padrões e tendências, e facilitar a análise de dados em conjuntos amostrais ou populacionais. O diagrama de ramos e folhas é construído com base nos dados brutos, onde os ramos representam as classes ou intervalos e as folhas representam os valores individuais dentro de cada classe. Ele é uma ferramenta importante para análise exploratória de dados e para entender a distribuição dos dados em um conjunto amostral ou populacional.</p>

## Tabela de Frequência

<div>
<table>
    <tr>
        <td><strong>Frequência Absoluta (fi)</strong></td>
        <td><strong>Frequência Absoluta Acumulada (fiac)</strong></td>
        <td><strong>Frequência Relativa (fr)</strong></td>
    </tr>
    <tr>
        <td>Quantidade de dados em uma classe</td>
        <td>Acumulação da frequência absoluta</td>
        <td>Razão entre a frequência absoluta e a soma das frequências absolutas</td>
    </tr>
</table>
</div>

---

<div style="background-color: #f0f0f0; padding: 10px; border-radius: 5px;">
  <h2>Resumo da Aula</h2>
  <p>Nesta aula, aprendemos sobre a distribuição de frequência, que é uma maneira de organizar e resumir um conjunto de dados, mostrando a frequência de cada valor ou intervalo de valores. Discutimos os passos para construir uma distribuição de frequência, incluindo a coleta de dados brutos, organização em classes ou intervalos, contagem da frequência, cálculo da frequência relativa e representação por meio de tabelas ou gráficos. Também abordamos o conceito de ROL (Array de Ordenação) e sua importância na análise de dados.</p>
</div>
    <div style="background-color: #f0f0f0; padding: 10px; border-radius: 5px;">
    <h2>Conceitos Importantes</h2>
    <ul>
        <li><strong>Distribuição de Frequência</strong>: Organização e resumo de dados mostrando a frequência de cada valor ou intervalo.</li>
        <li><strong>Dados Brutos</strong>: Dados desorganizados coletados diretamente da fonte.</li>
        <li><strong>Classes ou Intervalos</strong>: Categorias usadas para organizar os dados em uma distribuição de frequência.</li>
        <li><strong>Frequência</strong>: Número de vezes que um valor ou intervalo ocorre em um conjunto de dados.</li>
        <li><strong>Frequência Relativa</strong>: Proporção ou porcentagem de vezes que um valor ou intervalo ocorre em relação ao total de dados.</li>
        <li><strong>ROL (Array de Ordenação)</strong>: Representação dos dados brutos em ordem crescente ou decrescente.</li>
    </ul>
    </div>
    <div style="background-color: #f0f0f0; padding: 10px; border-radius: 5px;">
    <h2>Passos para Construir uma Distribuição de Frequência</h2>
    <ol>
        <li>Coletar os dados brutos.</li>
        <li>Organizar os dados em classes ou intervalos (se necessário).</li>
        <li>Contar a frequência de cada valor ou intervalo.</li>
        <li>Calcular a frequência relativa (opcional).</li>
        <li>Representar a distribuição de frequência por meio de tabelas ou gráficos.</li>
        <li>Analisar a distribuição de frequência para identificar padrões ou tendências nos dados.</li>
        <li>Interpretar os resultados da distribuição de frequência para tomar decisões informadas ou fazer inferências sobre a população a partir da amostra.</li>
        <td><strong>Frequência Relativa (fr)</strong></td>
    </tr>
    <tr>
        <td>Quantidade de dados em uma classe</td>
        <td>Acumulação da frequência absoluta</td>
        <td>Razão entre a frequência absoluta e a soma das frequências absolutas</td>
    </tr>
</table>
</div>

- Fórmula: fr = fi / Σfi





---

<div style="background-color: #f0f0f0; padding: 10px; border-radius: 5px;">
  <h2>Resumo da Aula</h2>
  <p>Nesta aula, aprendemos sobre a distribuição de frequência, que é uma maneira de organizar e resumir um conjunto de dados, mostrando a frequência de cada valor ou intervalo de valores. Discutimos os passos para construir uma distribuição de frequência, incluindo a coleta de dados brutos, organização em classes ou intervalos, contagem da frequência, cálculo da frequência relativa e representação por meio de tabelas ou gráficos. Também abordamos o conceito de ROL (Array de Ordenação) e sua importância na análise de dados.</p>
</div>
    <div style="background-color: #f0f0f0; padding: 10px; border-radius: 5px;">
    <h2>Conceitos Importantes</h2>
    <ul>
        <li><strong>Distribuição de Frequência</strong>: Organização e resumo de dados mostrando a frequência de cada valor ou intervalo.</li>
        <li><strong>Dados Brutos</strong>: Dados desorganizados coletados diretamente da fonte.</li>
        <li><strong>Classes ou Intervalos</strong>: Categorias usadas para organizar os dados em uma distribuição de frequência.</li>
        <li><strong>Frequência</strong>: Número de vezes que um valor ou intervalo ocorre em um conjunto de dados.</li>
        <li><strong>Frequência Relativa</strong>: Proporção ou porcentagem de vezes que um valor ou intervalo ocorre em relação ao total de dados.</li>
        <li><strong>ROL (Array de Ordenação)</strong>: Representação dos dados brutos em ordem crescente ou decrescente.</li>
    </ul>
    </div>
    <div style="background-color: #f0f0f0; padding: 10px; border-radius: 5px;">
    <h2>Passos para Construir uma Distribuição de Frequência</h2>
    <ol>
        <li>Coletar os dados brutos.</li>
        <li>Organizar os dados em classes ou intervalos (se necessário).</li>
        <li>Contar a frequência de cada valor ou intervalo.</li>
        <li>Calcular a frequência relativa (opcional).</li>
        <li>Representar a distribuição de frequência por meio de tabelas ou gráficos.</li>
        <li>Analisar a distribuição de frequência para identificar padrões ou tendências nos dados.</li>
        <li>Interpretar os resultados da distribuição de frequência para tomar decisões informadas ou fazer inferências sobre a população a partir da amostra.</li>
        <li>Utilizar a distribuição de frequência para comparar diferentes conjuntos de dados ou para identificar outliers (valores atípicos) que podem influenciar a análise.</li>
    </ol>
    </div>
    <div style="background-color: #f0f0f0; padding: 10px; border-radius: 5px;">
    <h2>Passos para Construir um ROL (Array de Ordenação)</h2>
    <ol>
        <li>Coletar os dados brutos.</li>
        <li>Organizar os dados em ordem crescente ou decrescente.</li>
        <li>Representar o ROL por meio de uma lista ou array.</li>
        <li>Analisar o ROL para identificar valores extremos, calcular medidas de tendência central e dispersão, e facilitar a construção da distribuição de frequência.</li>
        <li>Utilizar o ROL para comparar diferentes conjuntos de dados ou para identificar outliers (valores atípicos) que podem influenciar a análise.</li>
    </ol>
    </div>
    

<div style="background-color: #f0f0f0; padding: 10px; border-radius: 5px;"> 
<h2>Distribuição de Frequência</h2>
- **Distribuição de Frequência**: é uma maneira de organizar e resumir um conjunto de dados, mostrando a frequência (número de ocorrências) de cada valor ou intervalo de valores.
- Ela é útil para entender a distribuição dos dados e identificar padrões ou tendências.
- Existem diferentes tipos de distribuições de frequência, como a distribuição de frequência simples, a distribuição de frequência acumulada e a distribuição de frequência relativa.
- A distribuição de frequência pode ser representada por meio de tabelas, gráficos de barras, histogramas ou polígonos de frequência.
- A construção de uma distribuição de frequência envolve os seguintes passos:
  1. Coletar os dados brutos.
  2. Organizar os dados em classes ou intervalos (se necessário).
  3. Contar a frequência de cada valor ou intervalo.
  4. Calcular a frequência relativa (opcional).
  5. Representar a distribuição de frequência por meio de tabelas ou gráficos.
  6. Analisar a distribuição de frequência para identificar padrões ou tendências nos dados.
  7. Interpretar os resultados da distribuição de frequência para tomar decisões informadas ou fazer inferências sobre a população a partir da amostra.
  8. Utilizar a distribuição de frequência para comparar diferentes conjuntos de dados ou para identificar outliers (valores atípicos) que podem influenciar a análise.
- **Dados Brutos**: são dados desorganizados.
- São os dados coletados diretamente da fonte, sem qualquer tipo de organização ou processamento. Eles podem ser difíceis de interpretar e analisar devido à sua natureza desorganizada.
- Exemplo de dados brutos: [5, 3, 8, 2, 7, 4, 6, 1, 9, 10]
- **Classes ou Intervalos**: são categorias ou faixas de valores usadas para organizar os dados em uma distribuição de frequência.
- Eles ajudam a agrupar os dados em categorias significativas, facilitando a análise e a interpretação dos dados.
- Exemplo de classes ou intervalos: [0-2, 3-5, 6-8, 9-11]
- **Frequência**: é o número de vezes que um valor ou intervalo de valores ocorre em um conjunto de dados.
- A frequência é usada para construir a distribuição de frequência e pode ser representada por meio de tabelas ou gráficos.
- Exemplo de frequência: Se o valor 5 ocorre 3 vezes em um conjunto de dados, a frequência do valor 5 é 3.
- **Frequência Relativa**: é a proporção ou porcentagem de vezes que um valor ou intervalo de valores ocorre em relação ao total de dados.
- A frequência relativa é calculada dividindo a frequência de um valor ou intervalo pelo total de dados e multiplicando por 100 para obter a porcentagem.
- Exemplo de frequência relativa: Se o valor 5 ocorre 3 vezes em um conjunto de dados com um total de 20 dados, a frequência relativa do valor 5 é (3/20) * 100 = 15%.
## ROL (Array de Ordenação)
- O ROL (Array de Ordenação) é uma representação dos dados brutos em ordem crescente ou decrescente.
- Ele é útil para identificar valores extremos, calcular medidas de tendência central e dispersão, e facilitar a construção da distribuição de frequência.
- Exemplo de ROL: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
- O ROL é uma etapa importante na análise de dados, pois permite organizar os dados de forma estruturada e facilita a identificação de padrões ou tendências nos dados. Ele também é útil para calcular medidas estatísticas, como a mediana, o quartil e o percentil, que são importantes para entender a distribuição dos dados.
- A construção do ROL envolve os seguintes passos:
  1. Coletar os dados brutos.
  2. Organizar os dados em ordem crescente ou decrescente.
  3. Representar o ROL por meio de uma lista ou array.
  4. Analisar o ROL para identificar valores extremos, calcular medidas de tendência central e dispersão, e facilitar a construção da distribuição de frequência.
  5. Utilizar o ROL para comparar diferentes conjuntos de dados ou para identificar outliers (valores atípicos) que podem influenciar a análise.
  
  - "n" é o número total de dados no conjunto de dados.
  - "k" é o número de classes ou intervalos que serão usados para organizar os dados na distribuição de frequência.
  - A fórmula para calcular o número de classes (k) é: k = 1 + 3.322 * log10(n)
  - A fórmula para calcular a amplitude (A) é: A = (Valor Máximo - Valor Mínimo) / k
  - A fórmula para calcular a frequência relativa (fr) é: fr = (Frequência / Total de Dados) * 100
  - A fórmula para calcular a frequência acumulada (fa) é: fa = Soma das frequências até a classe atual
  - A fórmula para calcular a frequência relativa acumulada (fra) é: fra = Soma das frequências relativas até a classe atual
  - A fórmula para calcular a porcentagem acumulada (pa) é: pa = Soma das porcentagens até a classe atual
  - A fórmula para calcular a média (μ) é: μ = (Σx) / n
  - A fórmula para calcular a mediana (Md) é: Md = (n + 1) / 2
  - A fórmula para calcular a moda (Mo) é: Mo = Valor que ocorre com maior frequência
  - A fórmula para calcular o desvio padrão (σ) é: σ = √(Σ(x - μ)² / n)
  - A fórmula para calcular a variância (σ²) é: σ² = Σ(x - μ)² / n
  - A fórmula para calcular o coeficiente de variação (CV) é: CV = (σ / μ) * 100
  - A fórmula para calcular o intervalo interquartil (IQR) é: IQR = Q3 - Q1
  - A fórmula para calcular o coeficiente de assimetria (Sk) é: Sk = (3 * (μ - Md)) / σ
  - A fórmula para calcular o coeficiente de curtose (K) é: K = (Σ(x - μ)⁴ / n) / (σ⁴)
  - A fórmula para calcular o erro padrão (SE) é: SE = σ / √n
  - A fórmula para calcular o intervalo de confiança (IC) é: IC = μ ± (Z * SE)
  - A fórmula para calcular o valor crítico (Z) é: Z = (X - μ) / σ
  - A fórmula para calcular o valor-p (p) é: p = P(Z > |Z|) * 2
  - A fórmula para calcular o poder do teste (1 - β) é: Poder = 1 - P(Z < Zα)
  - A fórmula para calcular o tamanho da amostra (n) é: n = (Z² * σ²) / E²
  - A fórmula para calcular o erro amostral (E) é: E = Z * (σ / √n)

### Tabela resumo de frequências:

<div style="background-color: #f0f0f0; padding: 10px; border-radius: 5px;">
<table>
    <tr>
        <td><strong>Frequência Absoluta (fi)</strong></td>
        <td><strong>Frequência Absoluta Acumulada (fiac)</strong></td>
        <td><strong>Frequência Relativa (fr)</strong></td>
        <td><strong>Frequência Relativa Acumulada (frac)</strong></td>
        <td><strong>Frequência Relativa Percentual (fr%)</strong></td>
        <td><strong>Frequência Relativa Percentual Acumulada (fr%ac)</strong></td>
    </tr>
    <tr>
        <td>Quantidade de dados em uma classe</td>
        <td>Acumulação da frequência absoluta</td>
        <td>Razão entre a frequência absoluta e a soma das frequências absolutas</td>
        <td>Acumulação da frequência relativa</td>
        <td>Frequência relativa multiplicada por 100 para obter a porcentagem</td>
        <td>Acumulação da frequência relativa percentual</td>
    </tr>
</table>
</div>


---

## Referências
- Livro: "Estatística Aplicada à Tecnologia da Informação" - Autor: Fidelis
- Artigo: "Distribuição de Frequência: Conceitos e Aplicações" - Autor: Dr. João Silva
- Vídeo: "Como Construir uma Distribuição de Frequência" - Canal: Estatística para Todos
- Site: [www.estatisticaparatodos.com](http://www.estatisticaparatodos.com) - Seção: Distribuição de Frequência
- Curso Online: "Estatística Aplicada à Tecnologia da Informação" - Plataforma: Coursera - Instrutor: Dr. Maria Oliveira
- Podcast: "Estatística em Foco" - Episódio: "Entendendo a Distribuição de Frequência" - Host: Carlos Mendes
- Ferramenta de Software: Excel - Função: Tabela Dinâmica - Utilizada para criar distribuições de frequência a partir de dados brutos.
- Ferramenta de Software: R - Pacote: dplyr - Utilizado para manipulação de dados e construção de distribuições de frequência em análises estatísticas.
- Ferramenta de Software: Python - Biblioteca: pandas - Utilizada para análise de dados e construção de distribuições de frequência em projetos de ciência de dados.
</div>