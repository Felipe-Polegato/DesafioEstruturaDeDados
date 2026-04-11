# 🏥 Análise de Dados Hospitalares

> Projeto desenvolvido com foco em manipulação e integração de dados utilizando Python.

---

## Objetivo

> Processar dados de pacientes a partir de diferentes fontes e gerar uma análise final sobre batimentos cardíacos de pacientes com hipertensão na cidade de São Paulo.

---

## Estrutura do Projeto

* `dados_hospitalares.csv` → Dados principais dos pacientes
* `sensores.json` → Leituras de batimentos cardíacos
* `notas.txt` → Observações médicas dos pacientes
* `desafio_tipodados.ipynb` → Notebook com toda a solução

---

## Etapas do Projeto

### 🔹 Item 1 — Tratamento de Dados

* Leitura do CSV
* Limpeza da idade (valores inválidos → 0)
* Padronização da escolaridade

---

### 🔹 Item 2 — Integração de Dados

* Leitura do JSON de sensores
* Conversão de Hz para BPM
* Cálculo da média de batimentos
* Leitura do arquivo de notas (`.txt`)
* Identificação de pacientes com hipertensão

---

### 🔹 Item 3 — Análise Final

* Filtragem de pacientes:

  * Local: São Paulo
  * Com hipertensão
  * BPM válido
* Cálculo da média de BPM

---

## Tecnologias Utilizadas

* Python
* Pandas
* JSON
* Manipulação de Strings

---
