# atv_PCD_13-03

# Relatório ATIVIDADE 11-03

**Disciplina:PARALELIZAÇÃO DE SOMA DE VETO 
**Aluno(s): Maria Eduarda Paim
**Turma:ADS 4 SEMESTRE
**Professor:Rafael
**Data:13/03/2026

---

# 1. Descrição do Problema

Qual é o objetivo do programa?

Calcular a soma de um vetor de números e comparar o desempenho da execução serial com a execução paralela.

Qual o volume de dados processado?

Um vetor contendo vários elementos numéricos.

Qual algoritmo foi utilizado?

Algoritmo de soma de vetor com divisão de trabalho entre múltiplas threads.

Qual a complexidade aproximada do algoritmo?

A complexidade do algoritmo é aproximadamente:

O(n)

onde n representa o número de elementos do vetor.
---

# 2. Ambiente Experimental

Descreva o ambiente em que os experimentos foram realizados.

## Orientações

Informar as características do hardware e software utilizados na execução dos testes.

| Item                        | Descrição |
| --------------------------- | --------- |
| Processador                 |   CPU x86 
| Número de núcleos           |   6       |
| Memória RAM                 |   8GB     |
| Sistema Operacional         |   Windows        |
| Linguagem utilizada         |   Python        |
| Biblioteca de paralelização |    threading       |
| Compilador / Versão         |  Python 3.x         |

---

# 3. Metodologia de Testes

Os experimentos foram conduzidos executando o programa com diferentes quantidades de threads e medindo o tempo total de execução.

Orientações
Como o tempo de execução foi medido

O tempo de execução foi medido utilizando funções de temporização da linguagem Python.

Quantas execuções foram realizadas

Foi realizada uma execução para cada configuração de threads.

Se foi utilizada média dos tempos

Foi utilizado o tempo obtido na execução como referência para comparação.

Qual tamanho da entrada foi usado

Foi utilizado um vetor grande para permitir avaliar o desempenho da paralelização.--

# 4. Resultados Experimentais

Preencha a tabela com os **tempos médios de execução** obtidos.

## Orientações

* O tempo deve ser informado em **segundos**
* Utilizar a **média das execuções**

| Nº Threads/Processos | Tempo de Execução (s) |
| -------------------- | --------------------- |
|
            1               	1.739230
            2	                1.567592
            4                 1.631654
           8	                1.370706
          12                	1.661051
---

# 5. Cálculo de Speedup e Eficiência

## Fórmulas Utilizadas

### Speedup

```
Speedup(p) = T(1) / T(p)
```

Onde:

* **T(1)** = tempo da execução serial
* **T(p)** = tempo com p threads/processos

### Eficiência

```
Eficiência(p) = Speedup(p) / p
```

Onde:

* **p** = número de threads ou processos

---

# 6. Tabela de Resultados

Preencha a tabela abaixo utilizando os tempos medidos.

| Threads/Processos | Tempo (s) | Speedup | Eficiência |
| ----------------- | --------- | ------- | ---------- |
| 1                  1.73        1.0        1.0        
| 2                  1.56        1.11       0.55             
| 4                  1.63        1.07       0.27             
| 8                  1.37        1.27       0.16           
| 12                 1.66        1.05       0.09           

---

# 7. Gráfico de Tempo de Execução

Construa um gráfico mostrando o **tempo de execução em função do número de threads/processos**.

## Orientações

* Eixo X: número de threads/processos
* Eixo Y: tempo de execução (segundos)

Inserir o gráfico abaixo:

![Gráfico Tempo Execução](<img width="445" height="211" alt="Captura de tela 2026-03-13 102407" src="https://github.com/user-attachments/assets/ab812459-5edf-449a-9f03-0e6fdafa7489" />
)

---

# 8. Gráfico de Speedup

Construa um gráfico mostrando o **speedup obtido**.

## Orientações

* Eixo X: número de threads/processos
* Eixo Y: speedup
* Incluir também a **linha de speedup ideal (linear)** para comparação

Inserir o gráfico abaixo:

![Gráfico Speedup](<img width="442" height="204" alt="Captura de tela 2026-03-13 102157" src="https://github.com/user-attachments/assets/830818c3-7d6b-4961-9096-813276ac11c0" />
)

---

# 9. Gráfico de Eficiência

Construa um gráfico mostrando a **eficiência da paralelização**.

## Orientações

* Eixo X: número de threads/processos
* Eixo Y: eficiência
* Valores entre 0 e 1

Inserir o gráfico abaixo:

![Gráfico Eficiência](<img width="445" height="211" alt="Captura de tela 2026-03-13 102407" src="https://github.com/user-attachments/assets/20671ea7-598f-4d94-9c0d-4ae40572c798" />
)

---

# 10. Análise dos Resultados

Observando os resultados obtidos, percebe-se que o ganho de desempenho com a paralelização foi relativamente pequeno.

O maior speedup obtido foi aproximadamente 1.27, utilizando 8 threads.

A eficiência diminui conforme o número de threads aumenta, o que indica que o programa não escala de forma ideal.

A queda de desempenho pode ser causada por alguns fatores:

Overhead de paralelização

A criação e gerenciamento de múltiplas threads gera um custo adicional no sistema.

Sincronização entre threads

A necessidade de combinar resultados pode gerar pequenos atrasos.

Contenção de memória

Várias threads acessando memória ao mesmo tempo podem causar disputas por cache ou largura de banda da memória.

Número elevado de threads

Quando o número de threads aumenta muito, o custo de gerenciamento pode superar os benefícios da paralelização.

---

# 11. Conclusão

O experimento demonstrou que a paralelização pode melhorar o desempenho de um programa, porém o ganho obtido depende de vários fatores.

O melhor desempenho foi obtido utilizando 8 threads, com tempo de execução de aproximadamente 1.37 segundos.

Apesar do ganho de desempenho, a eficiência diminuiu conforme o número de threads aumentou, indicando limitações na escalabilidade da aplicação.

Entre possíveis melhorias estão:

aumentar o tamanho do conjunto de dados

melhorar a divisão de tarefas entre threads

reduzir overhead de sincronização

utilizar bibliotecas de paralelização mais eficientes

O experimento permitiu compreender melhor conceitos importantes da computação paralela como speedup, eficiência e escalabilidade.
---
