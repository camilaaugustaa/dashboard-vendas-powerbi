# 📊 Dashboard de Vendas — Faturamento e Quantidade Vendida

Dashboard desenvolvido em **Power BI** para acompanhar o faturamento e a quantidade vendida por marca, período e região, destacando o produto mais vendido.

> Meu primeiro dashboard: da planilha bruta ao relatório visual, com tratamento de dados no Power Query.

![Visão geral do dashboard](img/dashboard.png)

---

## 🎯 Objetivo

Transformar uma base de vendas com mais de 200 mil linhas em uma visão rápida e clara para responder perguntas como:

- Qual o faturamento total no período?
- Quais marcas mais vendem?
- Como o faturamento e a quantidade vendida evoluem ao longo do tempo?
- Em quais continentes estão concentradas as vendas?
- Qual é o produto mais vendido?

## 🛠️ Ferramentas

| Ferramenta | Uso |
|---|---|
| Power BI Desktop | Modelagem e visualização |
| Power Query | Tratamento e transformação dos dados |
| Excel (planilha) | Fonte dos dados |

## 🗂️ Fonte de dados

- **Origem:** planilha de vendas `[PREENCHER: nome do arquivo]`
- **Volume:** 203.888 linhas
- **Período:** junho/2017 a agosto/2019

| Coluna | Descrição |
|---|---|
| Data da Venda | Data da transação |
| Produto | Nome do produto |
| Categoria | Categoria do produto (ex.: Jogos de Tabuleiro, Games) |
| PrecoUnitario | Preço de venda por unidade |
| Custo Unitário | Custo por unidade |
| Marca | Marca do produto (ex.: Contoso, Litware) |
| Qtd. Vendida | Unidades vendidas na linha |
| País | País da venda |
| Continente | Continente da venda |
| Faturamento | Coluna calculada no Power Query `[CONFIRMAR: PrecoUnitario × Qtd. Vendida]` |

## 🔧 Tratamento de dados (Power Query)

![Visão geral do dashboard](img/power_query.png)

Todo o tratamento foi feito no Power Query, **sem uso de DAX**, na consulta `BaseVendas`.

| # | Etapa | Descrição |
|---|---|---|
| 1 | Fonte | Conexão com a planilha |
| 2 | Navegação | Seleção da tabela de vendas |
| 3 | Cabeçalhos Promovidos | Primeira linha usada como nome das colunas |
| 4 | Tipo Alterado | Definição dos tipos de dados |
| 5 | Dividir Coluna por Delimitador | `[CONFIRMAR: qual coluna foi dividida e por quê]` |
| 6 | Tipo Alterado1 | Ajuste dos tipos após a divisão |
| 7 | Colunas Renomeadas | Padronização dos nomes das colunas |
| 8 | Colunas Removidas | Remoção de colunas desnecessárias |
| 9 | Coluna Personalizada Adicionada | `[CONFIRMAR: qual coluna foi criada]` |
| 10 | Colunas Renomeadas1 | Renomeação da coluna criada |
| 11 | Multiplicação Inserida | `[CONFIRMAR: Preço Unitário × Qtd. Vendida = Faturamento]` |
| 12 | Colunas Renomeadas2 | Renomeação da coluna calculada |
| 13 | Colunas Removidas1 | Remoção da coluna `Nome Cliente`, desnecessária para a análise |

**Boas práticas aplicadas**

- Nomes de colunas padronizados e etapas organizadas
- Remoção de dados que não agregam à análise (como o nome do cliente), deixando o modelo mais leve
- Cálculos feitos direto no Power Query, mantendo o modelo simples

## 📈 Visuais do dashboard

| Visual | O que mostra |
|---|---|
| Cartão — Faturamento Total | Resultado geral do período: **$64,17 Mi** |
| Cartão — Produto mais Vendido | **DVD M360 Preto** |
| Gráfico de barras — por Marca | Faturamento por marca, ordenado do maior para o menor |
| Colunas e linha — por Ano e Mês | Faturamento (colunas) e quantidade vendida (linha) ao longo do tempo |
| Mapa — por Continente | Distribuição geográfica das vendas |

## 🎨 Decisões de design

- **Paleta:** tons de azul sobre fundo branco, para uma identidade visual coesa e boa legibilidade
- **Hierarquia visual:** números principais em cartões grandes no topo; gráfico de marcas em destaque
- **Gráfico combinado:** dois eixos (faturamento à esquerda, quantidade à direita) com cores diferentes para distinguir as métricas
- **Ordenação:** marcas ordenadas do maior para o menor, facilitando a comparação
- **Rótulos diretos:** valores nas barras e abreviações ("Mi", "Mil") para reduzir poluição visual

## 💡 Principais insights

- **Contoso** e **Litware** concentram mais da metade do faturamento (cerca de $36,4 Mi dos $64,17 Mi).
- Há um pico claro em **novembro de 2017**, tanto em faturamento quanto em quantidade, indicando sazonalidade de fim de ano.
- A **América do Norte** concentra o maior volume de vendas, seguida por Europa e Ásia.
- `[PREENCHER: algum insight seu]`

## 🧠 Aprendizados

- `[PREENCHER: o que você aprendeu e quais foram as dificuldades]`

## 🚀 Próximos passos

- [ ] Adicionar segmentações de dados (ano, categoria, continente)
- [ ] Calcular margem de lucro usando o Custo Unitário
- [ ] Criar uma segunda página com detalhamento por produto
- [ ] Ajustar títulos dos gráficos para ficarem mais curtos e objetivos

## 📁 Estrutura do repositório

```
├── README.md
├── dashboard-vendas.pbix
├── dados/
│   └── BaseVendas.xlsx
└── imagens/
    └── dashboard.png
```

## 👩‍💻 Autora

**Camila**
`[PREENCHER: link do LinkedIn]` · `[PREENCHER: link do portfólio]`
