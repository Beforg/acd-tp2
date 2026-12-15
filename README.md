# TP2 — Representações de Grafos, Algoritmos Clássicos e Análise Experimental

Projeto desenvolvido para a disciplina de **Algoritmos e Classificação de Dados (ACD)** na **Universidade Federal do Pampa (UNIPAMPA)**.

O trabalho implementa duas representações clássicas de grafos em **Java** (**Lista de Adjacência** e **Matriz de Adjacência**), nove algoritmos fundamentais sobre grafos e uma bateria experimental para avaliar o impacto da representação e da densidade do grafo no tempo de execução e no consumo de memória, com análise estatística e geração de gráficos em **Python**.

---

## Estruturas de Dados (`src/grafos`)

Todas as representações compartilham um contrato comum por meio da interface `IGraph`, permitindo executar os mesmos algoritmos de forma transparente sobre ambas as estruturas:

| Arquivo | Responsabilidade |
| :--- | :--- |
| `IGraph.java` | Interface base com as operações comuns de grafos. |
| `AdjListGraph.java` | Implementação baseada em **Lista de Adjacência (LA)**. |
| `AdjMatrixGraph.java` | Implementação baseada em **Matriz de Adjacência (MA)**. |
| `Vertex.java` / `Edge.java` | Modelagem de vértices e arestas ponderadas. |
| `GraphType.java` | Enumeração dos tipos de grafo (direcionado / não direcionado). |
| `LeitorGrafo.java` | Parser para leitura dos arquivos de entrada no formato `.gr` (DIMACS). |
| `GrafosExemplo.java` | Grafos auxiliares de exemplo para testes e demonstrações. |

---

## Algoritmos Implementados (`src/algoritmos`)

| Categoria | Algoritmo | Classe | Classe de Resultado |
| :--- | :--- | :--- | :--- |
| **Busca em Grafos** | Busca em Largura | `BFS.java` | — |
| **Busca em Grafos** | Busca em Profundidade | `DFS.java` | — |
| **Ordenação** | Ordenação Topológica | `OrdenacaoTopologica.java` | — |
| **Árvore Geradora Mínima (AGM)** | Kruskal (com *Union-Find / DSU*) | `Kruskal2.java` | `ResultadoAGM.java` |
| **Árvore Geradora Mínima (AGM)** | Prim | `Prim.java` | `ResultadoAGM.java` |
| **Caminho Mínimo (Origem Única)** | Dijkstra | `Dijkstra.java` | `ResultadoCaminhoMinimo.java` |
| **Caminho Mínimo (Origem Única)** | Bellman-Ford | `BellmanFord.java` | `ResultadoCaminhoMinimo.java` |
| **Caminho Mínimo (Todos os Pares)** | Floyd-Warshall | `FloydWarshall.java` | `ResultadoTodosPares.java` |
| **Fluxo Máximo** | Ford-Fulkerson | `FordFulkerson.java` | `ResultadoFluxoMaximo.java` |

---

## Conjunto de Dados e Experimento (`dados/` e `src/experimento`)

Os testes de desempenho utilizam **15 grafos sintéticos** no formato `.gr` (`sample<V>-<E>.gr`), combinando 3 ordens de vértices e 5 níveis de densidade nominal ($0{,}2;\ 0{,}4;\ 0{,}6;\ 0{,}8;\ 1{,}0$):

| Vértices ($\Vert{}V\Vert{}$) | Quantidade de Arestas ($\Vert{}E\Vert{}$) | Arquivos em `dados/` |
| :---: | :---: | :--- |
| **100** | 1.980 · 3.960 · 5.940 · 7.920 · 9.900 | `sample100-*.gr` |
| **200** | 7.960 · 15.920 · 23.880 · 31.840 · 39.800 | `sample200-*.gr` |
| **500** | 49.900 · 99.800 · 149.700 · 199.600 · 249.500 | `sample500-*.gr` |

A classe `ExperimentoRunner.java` automatiza a execução controlada das configurações, exportando os dados brutos para `resultados/`:
- `tempos_experimento.csv`: tempos de execução coletados por configuração e repetição.
- `memoria_estruturas.csv`: consumo de memória das representações em Lista vs. Matriz de Adjacência.

---

## Análise Estatística e Visualizações (`analise/` e `resultados/analise/`)

O script `analise/analise.py` processa os CSVs gerados pelo experimento em Java (usando `pandas`, `numpy`, `scipy` e `seaborn`) e produz:

- **Tabelas estatísticas (CSV):**
  - `resumo_descritivo.csv` — medidas descritivas por algoritmo, estrutura e densidade.
  - `teste_fator_a_LA_vs_MA.csv` — comparação estatística entre Lista de Adjacência e Matriz de Adjacência (Fator A).
  - `teste_fator_b_kruskal.csv` e `teste_fator_b_extremos.csv` — efeito da densidade/tamanho do grafo via teste de Kruskal-Wallis e comparação de extremos (Fator B).
- **Tabelas LaTeX (`.tex`):**
  - `tabela_fator_a_dijkstra.tex` e `tabela_fator_a_bellman_ford.tex`.
- **Figuras (`resultados/analise/figuras/` em PNG e PDF):**
  - `comparacao_memoria` — comparação de uso de memória entre LA e MA.
  - `boxplot_dijkstra` e `boxplot_bellman_ford` — distribuição dos tempos de execução.

---

## Estrutura do Repositório

```text
tp2/
├── analise/
│   └── analise.py                  # Script de análise estatística e geração de figuras/tabelas
├── dados/                          # 15 grafos sintéticos no formato DIMACS (.gr)
├── resultados/
│   ├── memoria_estruturas.csv      # Dados brutos de memória
│   ├── tempos_experimento.csv      # Dados brutos de tempo de execução
│   └── analise/
│       ├── figuras/                # Gráficos gerados (.png e .pdf)
│       ├── *.csv                   # Resumo descritivo e testes de hipótese
│       └── *.tex                   # Tabelas formatadas para LaTeX
├── src/
│   ├── Main.java                   # Execução principal / demonstração dos algoritmos
│   ├── algoritmos/                 # 9 algoritmos de grafos e classes de resultado
│   ├── experimento/
│   │   └── ExperimentoRunner.java  # Executor automatizado do benchmark
│   └── grafos/                     # IGraph, AdjListGraph, AdjMatrixGraph e leitor .gr
└── README.md
```

---

## Como Compilar e Executar

### Pré-requisitos
- **Java JDK** (versão 17 ou superior recomendada — ajuste conforme o JDK usado no projeto)
- **Python 3** com `pandas`, `numpy`, `scipy`, `seaborn` e `matplotlib` (para reproduzir a análise)

### 1. Compilar o projeto Java

No **Linux / macOS**:
```bash
mkdir -p out
javac -d out $(find src -name "*.java")
```

No **Windows (PowerShell)**:
```powershell
mkdir out -Force
javac -d out (Get-ChildItem -Recurse -Filter *.java src).FullName
```

### 2. Executar o programa principal ou o experimento

```bash
# Programa principal / demonstração
java -cp out Main

# Bateria experimental (gera os CSVs em resultados/)
java -cp out experimento.ExperimentoRunner
```

### 3. Reproduzir a análise estatística e os gráficos

```bash
pip install pandas numpy scipy seaborn matplotlib
python3 analise/analise.py
```

---

## Autores

- **Bruno Forgiarini** ([@Beforg](https://github.com/Beforg))
- **Maria Eduarda Maia Almeida**

Universidade Federal do Pampa (UNIPAMPA) — Engenharia de Computação.
