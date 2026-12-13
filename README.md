**Aluno:** Thiago Alves Lima **Turma:** Visualização de Dados e Business Intelligence T4

## Objetivo

Analisar a distribuição dos salários e a relação entre cargos e departamentos e os padrões de remuneração por região, para responder:

1. Qual o valor dos salários por departamento e cargo?
2. Qual o valor dos salários por distribuição geográfica (cidade, estado, país)?

## Base de dados

|Tabela|O que guarda| Fato ou dimensão|
| -- | -- | -- |
|HR.COUNTRIES| Informações de países| Dimensão|
|HR.DEPARTMENTS| Informações de departamentos/setores da empresa e código de gerentes| Dimensão|
|HR.EMPLOYEES| Informações cadastrais de funcionários, valor de salários e de comissão, data de contratação, gestor de cada colaborador| Fato|
|HR.JOBS| Informações dos cargos - salários máximo e mínimo| Dimensão|
|HR.JOB_HISTORY| Informações de histórico de cargo| Fato|
|HR.LOCATIONS| Informações de endereços| Dimensão|
|HR.REGIONS| Informações de regiões| Dimensão|

## Problemas a ser resolvido

A equipe de análise foi chamada para estudar os dados de RH da empresa com foco em funcionários, cargos, departamentos, salários, distribuição e distribuição geográfica. O Objetivo é entender melhor a distribuição dos salários, a relação entre cargos e departamentos e os padrões de remunerção por região.

## DESAFIO

A diretoria precisa de duas informações

**Query 1 -  Salário por departamento e cargo**
- Objetivo: analisar a distribuição dos salários por departamento e cargo

**Query 2 - Funcionários por Região (com localização)**
- Objetivo: analisar salários e distribuição geográfica (cidade, estado ou país)