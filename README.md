`markdown
# Previsão de solubilidade aquosa com machine learning

Projeto em construção para prever a solubilidade aquosa de moléculas
orgânicas a partir de descritores moleculares, usando o conjunto
ESOL/Delaney.

O alvo é o **logS**, o logaritmo decimal da solubilidade em mol/L.
Trata-se de um problema de **regressão**: o modelo estima um valor
contínuo de logS, e não apenas classifica moléculas como solúveis ou
insolúveis. Como a escala é logarítmica, uma diferença de 1 unidade
em logS corresponde a um fator de 10 na solubilidade.

## Rota do projeto

1. Explorar os dados e interpretar as relações entre descritores e logS.
2. Comparar um modelo linear simples com a equação clássica de Delaney.
3. Avaliar modelos de machine learning com validação adequada e análise
   de erros e limitações.
4. Transformar o modelo final em um programa de linha de comando testado.

Uma camada opcional, apenas se a versão principal estiver pronta e
testada, é aceitar uma molécula em formato SMILES e calcular seus
descritores com RDKit.

## Dados

Os dados brutos não são versionados neste repositório. A fonte, o nome
original do arquivo e a data de download estão registrados em
[`data/README.md`](data/README.md).

## Estrutura

- `data/raw/` — arquivo bruto local, fora do histórico do Git
- `notebooks/` — exploração e experimentos
- `figures/` — gráficos gerados
- `requirements.txt` — dependências do ambiente Python

## Ambiente

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt