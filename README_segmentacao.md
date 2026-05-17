# Segmentacao de Clientes — Varejo de Moda

**CRM Inteligente · 20.000 Clientes · Grande Sao Paulo · RFM + K-Means**

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](https://jupyter.org)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

> *"Voce tem 20.000 clientes cadastrados. Quantos compraram nos ultimos 3 meses?"*

Este projeto aplica **RFM (Recencia, Frequencia, Valor)** e **K-Means** para segmentar a base de clientes de uma loja fisica de moda na Grande Sao Paulo — identificando quem sao os melhores clientes, quem esta em risco de abandono e quanto de receita e possivel recuperar com acoes direcionadas.

---

## Resultados

| Segmento | Clientes | % Base | Recencia Media | Frequencia Media | Valor Medio | % Faturamento |
|----------|:--------:|:------:|:--------------:|:----------------:|:-----------:|:-------------:|
| Campeoes | 1.546 | 7,7% | 53 dias | 15,6x | R$ 7.249 | 29,8% |
| Prometedores | 3.679 | 18,4% | 203 dias | 10,6x | R$ 3.983 | 39,0% |
| Em Risco | 4.003 | 20,0% | 44 dias | 1,5x | R$ 421 | 4,5% |
| Hibernando | 5.764 | 28,8% | 414 dias | 5,3x | R$ 1.458 | 22,3% |
| Perdidos | 5.008 | 25,0% | 607 dias | 1,6x | R$ 329 | 4,4% |

> Faturamento total da base: **R$ 37.595.611**

### Simulador de Reativacao

| Segmento | Reativados | Receita Estimada | Custo | ROI |
|----------|:----------:|:----------------:|:-----:|:---:|
| Em Risco | 1.000 | R$ 279.760 | R$ 34.026 | 722% |
| Hibernando | 691 | R$ 501.886 | R$ 48.994 | 924% |
| Perdidos | 250 | R$ 50.000 | R$ 42.568 | 17% |
| **TOTAL** | **1.941** | **R$ 831.346** | **R$ 125.588** | **562%** |

![Dashboard Executivo](https://github.com/RoneyGalan/segmentacao-clientes-varejo/raw/main/images/08_dashboard_executivo.png)

---

## Insights Principais

**Campeoes sao poucos mas valem muito**
7,7% da base = 29,8% do faturamento. Cada campanha de retencao e critica.

**Prometedores sao a maior oportunidade**
18,4% da base com 39% do faturamento. Clientes recentes com alta frequencia — fidelizar agora custa pouco e retorna muito.

**Hibernando tem o melhor ROI de reativacao**
5.764 clientes, ROI de 924%. A campanha paga 9x o investimento.

**Paulista, Pinheiros e Itaim Bibi** concentram os melhores Prometedores — prioridade para acoes geograficas.

---

## Segmentos e Estrategias

### Campeoes (7,7% — 1.546 clientes)
Compram muito, com frequencia e recentemente. Os melhores clientes.
- Programa VIP com acesso antecipado a colecoes
- Programa de indicacao com beneficios para ambos
- Canal: WhatsApp personalizado | Frequencia: Mensal

### Prometedores (18,4% — 3.679 clientes)
Compraram recentemente mas com pouca frequencia. Alto potencial.
- Beneficio na 2a compra: desconto progressivo ou cashback
- Programa de fidelidade com pontos desde a 1a compra
- Canal: E-mail + SMS | Frequencia: Quinzenal

### Em Risco (20,0% — 4.003 clientes)
Foram bons clientes mas sumiram. Urgente reconquistar.
- Campanha "saudade" com oferta exclusiva de retorno
- Desconto de 20% valido por 15 dias
- Canal: WhatsApp + Ligacao direta | Frequencia: Imediato

### Hibernando (28,8% — 5.764 clientes)
Inativos ha muito tempo. Melhor ROI de reativacao da base.
- Campanha com desconto agressivo (30%+)
- Oferta baseada no historico de compras anterior
- Canal: E-mail + SMS | Frequencia: Mensal

### Perdidos (25,0% — 5.008 clientes)
Compras antigas, ticket baixo. Baixo investimento.
- Apenas campanhas de massa de baixo custo
- Avaliar exclusao da base apos 24 meses sem resposta
- Canal: E-mail automatizado | Frequencia: Trimestral

---

## Graficos

### EDA — Distribuicao das Variaveis RFM
![EDA](https://github.com/RoneyGalan/segmentacao-clientes-varejo/raw/main/images/01_eda_rfm.png)

### Top 10 Bairros por Faturamento
![Top Bairros](https://github.com/RoneyGalan/segmentacao-clientes-varejo/raw/main/images/02_top_bairros.png)

### Segmentacao RFM — Visao Geral
![Segmentacao](https://github.com/RoneyGalan/segmentacao-clientes-varejo/raw/main/images/03_segmentacao_rfm.png)

### Validacao do Numero de Clusters (Elbow + Silhouette)
![Validacao](https://github.com/RoneyGalan/segmentacao-clientes-varejo/raw/main/images/04_validacao_kmeans.png)

### Perfil Comparativo dos Segmentos
![Perfil](https://github.com/RoneyGalan/segmentacao-clientes-varejo/raw/main/images/05_perfil_segmentos.png)

### Faturamento por Bairro e Segmento
![Heatmap](https://github.com/RoneyGalan/segmentacao-clientes-varejo/raw/main/images/06_heatmap_bairro_segmento.png)

### Simulador de Receita Recuperavel
![Simulador](https://github.com/RoneyGalan/segmentacao-clientes-varejo/raw/main/images/07_simulador_receita.png)

---

## Estrutura do Notebook

```
segmentacao_clientes_varejo.ipynb
│
├── Secao 0  — Imports e configuracoes
├── Secao 1  — Geracao de dados sinteticos (20k clientes, 20 bairros SP)
├── Secao 2  — EDA — Exploracao da base
├── Secao 3  — RFM — Recencia, Frequencia, Valor
├── Secao 4  — Segmentacao por score RFM
├── Secao 5  — K-Means: Elbow + Silhouette
├── Secao 6  — K-Means: Clusterizacao final
├── Secao 7  — Perfil comparativo dos segmentos
├── Secao 8  — Mapa de calor por bairro (Folium)
├── Secao 9  — Simulador de receita recuperavel
├── Secao 10 — Playbook de acao por segmento
└── Secao 11 — Dashboard executivo final
```

---

## Dados Sinteticos

| Parametro | Valor |
|-----------|-------|
| Clientes | 20.000 |
| Bairros | 20 regioes da Grande SP |
| Ticket medio | R$ 280 |
| Faturamento total | R$ 37.595.611 |
| Periodo de historico | 2 anos |
| Data de referencia | 17/05/2026 |

---

## Stack

```
Python 3.11
├── pandas       — manipulacao de dados
├── numpy        — calculos vetoriais
├── matplotlib   — visualizacoes estaticas
├── seaborn      — heatmaps e estilo
├── scikit-learn — KMeans, StandardScaler, silhouette_score
└── folium       — mapas interativos
```

---

## Como Executar

```bash
git clone https://github.com/RoneyGalan/segmentacao-clientes-varejo.git
cd segmentacao-clientes-varejo
pip install pandas numpy matplotlib seaborn scikit-learn folium
jupyter notebook segmentacao_clientes_varejo.ipynb
```

---

## Proximos Passos

- **Modelo de propensao:** classificacao supervisionada para prever quais Hibernando reativam
- **Integracao com CRM:** atualizacao semanal automatica dos segmentos
- **A/B Test de campanhas:** medir impacto real vs grupo controle
- **Churn prediction:** antecipar quem esta saindo antes de virar Em Risco

---

## Autor

**Roney Galan**
Data Analyst · MBA Big Data & Analytics — FGV
[![LinkedIn](https://img.shields.io/badge/LinkedIn-roney--wesley--galan-blue?logo=linkedin)](https://linkedin.com/in/roney-wesley-galan-ba7aa194) [![GitHub](https://img.shields.io/badge/GitHub-RoneyGalan-black?logo=github)](https://github.com/RoneyGalan)

---

> *"Sem segmentacao, toda campanha e generica e cara. Com RFM, cada cliente recebe exatamente o que precisa."*
