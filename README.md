# Estrutura de Dados - Algoritmos de Ordenação

Implementações de algoritmos fundamentais de ordenação (sorting) em linguagem C, desenvolvidas como trabalho acadêmico em Estrutura de Dados.

## 📋 Descrição

Este repositório contém implementações de diversos algoritmos de ordenação, com análise de complexidade e performance. Cada algoritmo é implementado com exemplos de uso e programas principais (main) para teste.

## 🎯 Algoritmos Implementados

### 1. **Bubble Sort**
- Algoritmo simples de ordenação
- Complexidade: O(n²)
- Estável: Sim
- In-place: Sim
- Ideal para listas pequenas

### 2. **Insertion Sort**
- Ordenação por inserção
- Complexidade: O(n²)
- Estável: Sim
- In-place: Sim
- Melhor para listas semi-ordenadas

### 3. **Merge Sort**
- Algoritmo de divisão e conquista
- Complexidade: O(n log n)
- Estável: Sim
- In-place: Não
- Desempenho previsível

### 4. **Quick Sort**
- Algoritmo de divisão e conquista
- Complexidade: O(n log n) em média, O(n²) no pior caso
- Estável: Depende da implementação
- In-place: Sim
- Muito eficiente na prática

## 📁 Estrutura do Projeto

```
estrutura/
├── TAD_sort.h              # Header com definições de tipos e funções
├── float_vector.c          # Implementação de vetores de ponto flutuante
├── bubblesort.c            # Implementação do Bubble Sort
├── bubblesortmain.c        # Programa principal - Bubble Sort
├── insertionmain.c         # Programa principal - Insertion Sort
├── mergesort.c             # Implementação do Merge Sort
├── mergesortmain.c         # Programa principal - Merge Sort
├── quickmain.c             # Programa principal - Quick Sort
└── README.md               # Este arquivo
```

## 🛠️ Requisitos

- **Compilador C**: gcc ou clang
- **Padrão C99 ou superior**

## 📦 Compilação

Para compilar um programa específico:

```bash
# Compilar Bubble Sort
gcc -o bubblesort bubblesortmain.c bubblesort.c float_vector.c -lm

# Compilar Insertion Sort
gcc -o insertionsort insertionmain.c float_vector.c -lm

# Compilar Merge Sort
gcc -o mergesort mergesortmain.c mergesort.c float_vector.c -lm

# Compilar Quick Sort
gcc -o quicksort quickmain.c float_vector.c -lm
```

## ▶️ Execução

```bash
# Executar qualquer um dos programas
./bubblesort
./insertionsort
./mergesort
./quicksort
```

## 📊 Análise de Complexidade

| Algoritmo | Melhor Caso | Caso Médio | Pior Caso | Espaço |
|-----------|-------------|-----------|----------|--------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |

## 💡 Uso

Cada arquivo main.c contém um exemplo de uso do algoritmo correspondente. Os programas:

- Criam um vetor de números aleatórios
- Aplicam o algoritmo de ordenação
- Exibem o resultado

## 📝 Notas Importantes

- Os algoritmos trabalham com vetores de ponto flutuante (`float`)
- A função `float_vector.c` fornece utilitários para manipulação de vetores
- `TAD_sort.h` define as estruturas e protótipos de funções

## 👨‍💻 Autor

**Vinicius Mariano**

## 📄 Licença

Este projeto é fornecido como material acadêmico.

---

**Desenvolvido como trabalho acadêmico de Estrutura de Dados**
