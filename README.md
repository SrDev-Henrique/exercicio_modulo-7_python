# Módulo 07 — Python: Módulos, Pacotes e Análise de Dados

Exercício prático do curso EBAC sobre importação de pacotes, manipulação de dados com **pandas** e visualização com **seaborn**, usando a base [Dow Jones Index](https://archive.ics.uci.edu/ml/datasets/Dow+Jones+Index) do UCI Machine Learning Repository.

## Sobre o exercício

O notebook `Python_M7_support material07_exercise.ipynb` conduz um fluxo completo de trabalho com dados:

1. **Preparação do ambiente** — download, descompactação e organização dos arquivos
2. **Pandas** — leitura, filtragem e limpeza de um CSV
3. **Seaborn** — gráficos de linha e exportação de imagens
4. **Insights** — interpretação visual dos resultados

As empresas analisadas foram **McDonald's (MCD)** e **Coca-Cola (KO)**, com dados semanais do 1º trimestre de 2011.

## Estrutura do projeto

```
modulo-7/
├── Python_M7_support material07_exercise.ipynb   # Caderno de exercícios
├── dados/
│   ├── dow_jones_index.csv                     # Dados das ações (750 linhas)
│   └── dow_jones_index.names                   # Descrição das colunas
├── dados.zip                                   # Arquivo baixado (opcional)
├── mcd.png                                     # Gráfico gerado — McDonald's
├── ko.png                                      # Gráfico gerado — Coca-Cola
└── README.md
```

## Como executar

1. Abra o notebook no Jupyter, VS Code ou Google Colab
2. Execute as células em ordem, a partir da seção **0. Preparação do ambiente**
3. Se a pasta `dados/` já existir com o CSV, você pode pular o download e ir direto para a leitura com pandas

**Dependências utilizadas:**

| Pacote   | Uso                                      |
|----------|------------------------------------------|
| `wget`   | Download do arquivo `.zip`               |
| `zipfile`| Descompactação (módulo nativo)           |
| `os`     | Renomear arquivo (módulo nativo)         |
| `pandas` | Leitura e tratamento do DataFrame        |
| `seaborn`| Gráficos de linha                        |

Instalação rápida:

```bash
pip install wget pandas seaborn
```

## O que foi feito

### Preparação dos dados

- Download do dataset com `wget.download()`
- Extração com `zipfile.ZipFile().extractall()`
- Renomeação de `dow_jones_index.data` para `.csv` com `os.rename()`

### Tratamento com pandas

- Leitura do CSV: `pd.read_csv()`
- Exploração inicial: `head()`, `columns`, `shape`
- Filtro por ticker: `df[df['stock'] == 'MCD']`
- Seleção de colunas: `df[['date', 'open', 'high', 'low', 'close']]`
- Limpeza de valores monetários com `apply()` e `lambda`, removendo o `$` e convertendo para `float`

### Visualização com seaborn

- Gráficos individuais de abertura e fechamento com `sns.lineplot()`
- Gráfico combinado com `pd.melt()` para comparar open, high, low e close na mesma figura
- Exportação com `plot.figure.savefig()`

## Aprendizados

### Módulos e pacotes

- **`import`** traz um módulo ou pacote inteiro para o código (`import pandas as pd`)
- **`from ... import`** importa apenas o que você precisa (`from zipfile import ZipFile`)
- **Alias (`as`)** encurta nomes longos e segue convenções da comunidade (`pd`, `sns`)
- Pacotes **nativos** (`os`, `zipfile`) já vêm com Python; pacotes **externos** (`wget`, `pandas`, `seaborn`) precisam ser instalados com `pip`

### DataFrames

- Um DataFrame é uma tabela com linhas e colunas, similar a uma planilha
- Dados reais raramente vêm prontos: neste exercício, os preços tinham `$` e eram texto — precisaram ser convertidos para número antes de qualquer análise
- Filtrar (`df[condição]`) e selecionar colunas são operações básicas e muito usadas no dia a dia

### Limpeza de dados

- Sempre verificar tipos com `.dtypes` antes de calcular ou plotar
- `apply()` com `lambda` é uma forma prática de transformar cada valor de uma coluna
- O padrão `value.split('$')[-1]` remove o símbolo de moeda e mantém só o número

### Visualização

- Gráficos de linha ajudam a enxergar tendências ao longo do tempo
- `pd.melt()` reorganiza colunas em formato longo, facilitando comparar várias variáveis no mesmo gráfico com `hue`
- Salvar figuras com `.savefig()` permite documentar e compartilhar resultados fora do notebook

### Insights

Comparando os gráficos de MCD e KO:

> Pelo que dá para ver nos gráficos, as ações do McDonald's (MCD) foram subindo ao longo do tempo — as linhas começam mais embaixo e terminam mais em cima. Já as da Coca-Cola (KO) ficaram bem mais estáveis, sem uma subida ou queda tão clara. Também dá para notar que os valores do MCD são mais altos que os da KO durante quase todo o período.

## Notas

- O dataset contém **750 registros** (25 semanas × 30 ações) e **16 colunas**
- Cada linha representa uma semana; os preços incluem abertura, máximo, mínimo e fechamento
- Os gráficos usam datas no eixo X com rotação de 90° para melhor legibilidade
- O aviso `set_ticklabels() should only be used with a fixed number of ticks` ao rotacionar labels é esperado e não impede a execução

## Referências

- [Documentação pandas](https://pandas.pydata.org/docs/)
- [Documentação seaborn](https://seaborn.pydata.org/)
- [Dow Jones Index — UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/Dow+Jones+Index)
