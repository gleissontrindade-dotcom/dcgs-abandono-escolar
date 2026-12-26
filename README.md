# 🎓 Previsão do abandono e do sucesso académico no ensino superior

**Dados na Ciência, Gestão e Sociedade (DCGS)** · Licenciatura em Ciência de Dados (pós-laboral) · Iscte · 2026/27
Projeto de grupo CRISP-DM no Orange, Tema B (Educação) · **Nota: 19,3/20**

![Orange](https://img.shields.io/badge/Orange%20Data%20Mining-F48D2A?style=flat)
![CRISP-DM](https://img.shields.io/badge/CRISP--DM-555?style=flat)
![Machine Learning](https://img.shields.io/badge/classificação-ML-2E86C1?style=flat)

## Objetivo

Prever, no fim do 1.º semestre, se um estudante vai **abandonar** (Dropout), **continuar inscrito** (Enrolled) ou **diplomar-se** (Graduate). Assim a instituição tem tempo para oferecer tutoria ou apoio social.

Os dados vêm de um politécnico português, publicados no UCI Machine Learning Repository (Realinho et al., 2022, licença CC BY 4.0). Os docentes adaptaram-nos e introduziram problemas de qualidade: 4448 linhas e 24 variáveis explicativas.

## Questões de investigação

1. Se o modelo servir de alerta no fim do 1.º semestre, que parte dos abandonos consegue apanhar, e com quantos alertas falsos?
2. Quanto desempenho se perde ao tirar as variáveis sensíveis (género e estado civil)?
3. Quanto ajudam as notas do 1.º semestre, e quanto se ganharia esperando pelo 2.º?
4. Quem abandona apesar de ter bom desempenho académico?

## O que foi feito

- **Qualidade dos dados:** 8 problemas encontrados e corrigidos (grafias diferentes, códigos 999, "?" em vez de idade, linhas repetidas, alvo em falta, unidades por registar num curso).
- **Sem fuga de informação:** limpeza dividida em correções antes da divisão treino/teste (80/20) e remoções depois. As notas do 2.º semestre ficam fora do modelo principal.
- **Modelação:** 7 algoritmos comparados por validação cruzada (árvores, Random Forest, Gradient Boosting, regressão logística, Naive Bayes e kNN), contra um modelo de referência. Métricas principais: F1 médio e Recall de Dropout.
- **Cenários:** só matrícula · até ao 1.º semestre (principal) · sem variáveis sensíveis · com o 2.º semestre.

![Workflow no Orange](workflow_orange.png)

## Resultados

| Modelo (conjunto de teste, 801 estudantes) | AUC | F1 | Recall Dropout |
|---|---|---|---|
| **Random Forest 100** | **0,878** | **0,712** | **74,3%** |
| Referência (classe mais frequente) | 0,500 | 0,327 | 0% |

- Os sinais mais fortes de abandono são as **unidades aprovadas no 1.º semestre** e as **propinas em dia**.
- O modelo falha sobretudo nos estudantes com boas notas que abandonam: nesses casos o sinal é financeiro.

![Unidades aprovadas por resultado](fig_unidades_aprovadas.png)

## Ficheiros

| Ficheiro | Conteúdo |
|---|---|
| `relatorio.pdf` | Relatório completo (12 páginas) |
| `workflow_orange.ows` | Workflow do Orange, organizado pelas fases do CRISP-DM |
| `tB_education_dropout_dataset.csv` | Conjunto de dados adaptado pelos docentes |
| `apresentacao.pptx` | Apresentação à turma |

Para reproduzir: abre o `.ows` no [Orange](https://orangedatamining.com/) com o `.csv` na mesma pasta. Se o Orange pedir o ficheiro, indica o CSV no widget **File**.

## Equipa

Grupo 02 · Turma CDA1-PL: Afonso Martim Branco Nunes, Duarte Tavares Alexandre, Gleisson Trindade e Margarida Sofia Frade Godinho (contribuições iguais).
