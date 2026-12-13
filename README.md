<img width="1600" style="height:auto; border-radius: 12px;" alt="banner" src="assets/banner.png" />

# 🧪 Testes de Hipótese por Dentro: t de Welch × Mann-Whitney

> Simulação de Monte Carlo que compara o teste t de Welch e o teste de Mann-Whitney no tempo até o merge de PRs abertos pelo Dependabot e por humanos no repositório `pallets/flask`, com dashboard interativo em Streamlit.

**Instituição:** PUC Minas
**Disciplina:** Laboratório de Experimentação de Software (LAB04)
**Turno / período:** Noite · 6º Período
**Professor:** Danilo Maia
**Integrantes:** Guilherme Vieira · Arthur Luiz · Marcos

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-%E2%89%A51.26-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-%E2%89%A51.12-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-%E2%89%A52.2-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-%E2%89%A55.20-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-%E2%89%A51.66-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-%E2%89%A58.0-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

---

## Sumário

- [Visão geral](#-visão-geral)
- [Objetivos](#-objetivos)
- [Pergunta de pesquisa e hipóteses](#-pergunta-de-pesquisa-e-hipóteses)
- [Dados reais](#-dados-reais)
- [Principais resultados](#-principais-resultados)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Ambiente e versões](#️-ambiente-e-versões)
- [Instalação](#-instalação)
- [Como executar](#️-como-executar)
- [Testes](#-testes)
- [Reprodutibilidade](#-reprodutibilidade)
- [Documentação e links](#-documentação-e-links)
- [Licença](#-licença)

---

## 🔎 Visão geral

O trabalho compara dois testes estatísticos num cenário real: o **tempo até o merge** (em horas) de PRs do `pallets/flask` abertos pelo **Dependabot** (grupo `com_bot`) e por **humanos** (grupo `sem_bot`).

- **Par de testes (P1):** t de Welch (compara médias) × Mann-Whitney (compara postos).
- **Dados reais:** 380 PRs merged, sendo 60 do Dependabot e 320 de humanos.
- **Simulação:** cada grupo é modelado como uma mistura de duas lognormais, com os parâmetros estimados dos dados reais.
- **Entrega final:** dashboard em Streamlit que responde às 15 perguntas oficiais do laboratório.

---

## 🎯 Objetivos

1. Coletar os dados reais de tempo até o merge pela API GraphQL do GitHub e descrevê-los.
2. Estimar os parâmetros de uma simulação a partir desses dados (`data/parametros_simulacao.json`).
3. **Q1:** medir o erro tipo I dos dois testes sob H₀ verdadeira.
4. **Q2:** medir o poder dos dois testes para efeitos de tamanho crescente.
5. **Q3:** repetir Q1 e Q2 sob violação de pressuposto (amostras pequenas e outliers extremos).
6. Aplicar os dois testes aos dados reais e recomendar um deles.

---

## ❓ Pergunta de pesquisa e hipóteses

> O tempo até o merge de PRs abertos pelo Dependabot difere do tempo até o merge de PRs abertos por humanos no `pallets/flask`?

Seja `T` o tempo até o merge, em horas. A H₀ comum é `F_bot = F_humano` (mesma distribuição nos dois grupos).

| Teste | H₀ | H₁ |
|---|---|---|
| t de Welch | `μ_bot = μ_humano` | `μ_bot ≠ μ_humano` |
| Mann-Whitney | `P(T_bot > T_humano) = P(T_bot < T_humano)` | `P(T_bot > T_humano) ≠ P(T_bot < T_humano)` |

- **Tipo:** bicaudal, com α = 0,05. A direção do efeito não foi escolhida depois de olhar os dados.
- **Expectativa inicial (escrita antes de simular):** o Mann-Whitney deveria se sair melhor, por causa da assimetria e dos outliers. Veja a verificação em [Principais resultados](#-principais-resultados).

O detalhamento completo está em [`docs/cenario.md`](docs/cenario.md).

---

## 📥 Dados reais

| Item | Valor |
|---|---|
| Repositório | [`pallets/flask`](https://github.com/pallets/flask) |
| API | GitHub GraphQL (`mergedAt`, `createdAt`, `author`) |
| Data de coleta | 2026-11-02 |
| Janela | PRs criados de 2021-04-28 a 2024-08-01 |
| Seleção | todos os PRs merged da janela, sem subamostragem |
| Arquivo | `data/dados_reais.csv` (380 observações: 60 `com_bot` e 320 `sem_bot`) |

Os dois grupos são fortemente assimétricos à direita: mediana de 0,77 h (bot) e 1,07 h (humanos), contra médias de 19,52 h e 153,06 h. Cerca de 58% dos PRs do bot e 49% dos humanos são mergeados em menos de 1 hora.

---

## 📊 Principais resultados

Todos os números abaixo vêm dos CSVs de `data/` (10.000 repetições, semente 42, α = 0,05).

**Erro tipo I (Q1 e Q3), com a referência de 5%:**

| Situação | t de Welch | Mann-Whitney |
|---|---|---|
| Base (n = 60 e 320) | 11,2% | 5,0% |
| Amostras pequenas (n = 10 por grupo) | 0,5% | 4,3% |
| Outliers extremos (σ de ln T × 1,5) | 8,5% | 4,9% |

**Poder na situação base (Q2):**

| d | t de Welch | Mann-Whitney |
|---|---|---|
| 0,3 | 3,8% | 70,0% |
| 0,5 | 16,2% | 98,3% |
| 1,0 | 54,5% | 100% |

**Dados reais** (seção 6 do dashboard, função `resultado_g5` de `src/graficos.py`):

| Teste | Estatística | p-valor | Tamanho de efeito | Decisão (α = 0,05) |
|---|---|---|---|---|
| t de Welch | t = −4,41 | 1,4 × 10⁻⁵ | Cohen's d = −0,27 | rejeita H₀ |
| Mann-Whitney | U = 9.582,5 | 0,983 | r = −0,001 | não rejeita H₀ |

**Leitura:** os testes discordam nos dados reais. O Welch rejeita porque a média do grupo humano é puxada por poucos PRs muito lentos. O PR típico dos dois grupos demora quase o mesmo. O grupo recomenda o **Mann-Whitney** para este cenário: erro tipo I perto de 5% e muito mais poder nos dados assimétricos.

**Ressalvas honestas:**

- Um único repositório (`pallets/flask`), então o resultado pode não valer para outros projetos.
- A simulação é estimada desses mesmos dados. A cauda simulada é mais pesada que a real (média teórica de cerca de 200 h contra 132 h nos dados combinados), o que prejudica o Welch. Uma sensibilidade com tempos truncados no máximo real (`data/simulacao_q2_sensibilidade.csv`) mostra o Welch bem melhor.
- 135 dos 320 PRs humanos são de uma única pessoa, e o regime rápido está ligado a esse autor.
- PRs do Dependabot chegam em lotes, então as observações não são totalmente independentes.
- A amostra só tem PRs merged. O limiar de 1 hora que separa os dois regimes é uma escolha do grupo.
- O d da simulação é `δ / σ_log_h0` e não é o d de Cohen, então as faixas usuais de efeito pequeno, médio e grande não se aplicam.

A lista completa de limitações está em [`docs/cenario.md`](docs/cenario.md#limitações).

---

## 🗂️ Estrutura do repositório

```
flask-pr-merge-time-hypothesis-tests/
├── assets/                  banners (topo e rodapé institucional)
├── data/                    dados reais (CSV), parâmetros (JSON) e saídas das simulações
│   └── kanban-snapshots/    snapshots do GitHub Projects (Kanban)
├── docs/                    cenário, roteiro de apresentação e imagem do Kanban
├── kanban/                  exportador dos snapshots (python -m kanban.snapshot)
├── scripts/                 pontos de entrada
│   ├── dashboard.py         dashboard interativo (entrega final)
│   └── executar_tudo.py     pipeline completo em um comando
├── src/                     coleta, simulação, testes estatísticos e gráficos
├── tests/                   testes automatizados (pytest)
├── .github/workflows/       CI (pytest no push para main e em PRs)
├── .streamlit/              configuração do dashboard
├── pytest.ini
├── requirements.txt
└── README.md
```

---

## ⚙️ Ambiente e versões

- **Python:** 3.11 ou superior. O CI usa 3.12.
- **Dependências** (`requirements.txt`): `numpy>=1.26`, `scipy>=1.12`, `pandas>=2.2`, `matplotlib>=3.8`, `seaborn>=0.13`, `plotly>=5.20`, `streamlit>=1.66`, `pytest>=8.0`.
- **Verificado com:** Python 3.12.16, numpy 2.5.5, scipy 1.18.1, pandas 3.1.2, matplotlib 3.11.2, seaborn 0.13.2, plotly 7.2.0, streamlit 1.68.0 e pytest 9.2.0.
- **GitHub CLI (`gh`):** só para recoletar os dados reais ou exportar o Kanban.

---

## 📦 Instalação

```bash
git clone https://github.com/marcosffp/flask-pr-merge-time-hypothesis-tests.git
cd flask-pr-merge-time-hypothesis-tests

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Os CSVs e o JSON de `data/` já estão versionados, então o dashboard roda sem token do GitHub.

---

## ▶️ Como executar

Execute todos os comandos na raiz do repositório.

### Pipeline completo

```bash
python -m scripts.executar_tudo
```

Regenera, em ordem, os parâmetros da simulação, os dados simulados, Q1, Q2, Q3 e a simulação complementar, e grava tudo em `data/`. Leva cerca de 9 minutos. Opções:

```bash
python -m scripts.executar_tudo --dashboard   # abre o dashboard no fim
python -m scripts.executar_tudo --coletar     # inclui a coleta dos dados reais (exige gh auth login)
```

### Dashboard

```bash
python -m scripts.dashboard
```

Lê os CSVs de `data/`, sem recalcular nada. Fica em `http://localhost:8501`, e o navegador não abre sozinho. Para encerrar, use `Ctrl+C`.

### Etapas individuais

| Etapa | Comando | Saída em `data/` |
|---|---|---|
| Coleta dos dados reais (exige `gh auth login`) | `python src/coletar_dados.py` | `dados_reais.csv` |
| Parâmetros da simulação | `python src/estimar_parametros.py` | `parametros_simulacao.json` |
| Dados simulados (H₀ e H₁) | `python src/simulacao.py` | `dados_simulados.csv` |
| Q1: erro tipo I | `python src/simulacao_q1.py` | `simulacao_q1_pvalores.csv`, `simulacao_q1_resumo.csv` |
| Q2: poder | `python src/simulacao_q2.py` | `simulacao_q2_poder.csv`, `simulacao_q2_sensibilidade.csv` |
| Q3: violação de pressuposto | `python src/simulacao_q3.py` | `simulacao_q3_poder.csv`, `simulacao_q3_comparacao.csv` |
| Complementar: efeitos negativos e α = 1% | `python src/simulacao_complementar.py` | `simulacao_complementar.csv` |
| Aplicar os dois testes a dados simulados (H₀ e H₁) | `python src/testes.py` | (impressão no terminal) |
| Snapshot do Kanban | `python -m kanban.snapshot` | `kanban-snapshots/` |

Para usar o gerador de dados em outro script, importe de `src/simulacao.py`:

```python
from simulacao import carregar_parametros, criar_rng, gerar

parametros = carregar_parametros()
bot, humano = gerar(parametros, h1=True, d=0.3, n_bot=60, n_humano=320, rng=criar_rng())
```

---

## ✅ Testes

```bash
python -m pytest
```

São 208 testes em `tests/`. O CI (`.github/workflows/ci.yml`) roda o mesmo comando em Python 3.12 a cada push na `main` e em cada PR.

---

## 🔁 Reprodutibilidade

- Todas as simulações usam a semente fixa `numpy.random.default_rng(42)`. Duas execuções do pipeline geram arquivos idênticos.
- Os dados reais estão versionados em `data/dados_reais.csv`. Recoletar exige autenticação no GitHub e pode trazer PRs novos.
- O texto do dashboard é gerado dos CSVs de `data/`, então ele acompanha qualquer nova execução.

---

## 📚 Documentação e links

- [`docs/cenario.md`](docs/cenario.md): cenário, hipóteses, fonte dos dados, modelo da simulação e limitações.
- [`docs/apresentacao.md`](docs/apresentacao.md): roteiro das 15 perguntas oficiais.
- [`docs/kanban_final.png`](docs/kanban_final.png): quadro Kanban ao final do projeto.
- **Dashboard publicado:** ainda não publicado (Streamlit Community Cloud).
- **Repositório do grupo na organização:** https://github.com/Laboratorio-Medicao/Lab04
- **GitHub Projects (Kanban):** https://github.com/orgs/Laboratorio-Medicao/projects/1

---

## 📄 Licença

Este repositório ainda não tem arquivo de licença.

---

---

<div align="center">
  <img width="70%" alt="pucminas" src="assets/banner-institucional.svg"/>
</div>
<p align="center">Fonte do banner: <a href="https://github.com/joaopauloaramuni">João Paulo Carneiro Aramuni</a></p>

---
