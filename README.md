# 🐱 Gatito Petshop — Dashboard de Vendas (Power BI)

Dashboard interativo desenvolvido em **Power BI** para análise de vendas, clientes e produtos de um petshop fictício chamado **Gatito**.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)

## 📊 Sobre o projeto

Este projeto tem como objetivo praticar e demonstrar habilidades de **modelagem de dados, DAX e visualização de dados** no Power BI, construindo um painel de vendas para um petshop.

O relatório reúne, em uma única página, indicadores de faturamento, comportamento de clientes e desempenho de produtos.

## 🧱 Modelo de dados

O modelo é composto por 3 tabelas:

| Tabela | Conteúdo |
|---|---|
| **Vendas** | Registros de vendas (data da compra, quantidade, faturamento total) |
| **Clientes** | Dados dos clientes (bairro, gênero, quantidade de pets) |
| **Produtos** | Catálogo de produtos (nome, marca, imagem) |

## 📈 O que o dashboard mostra

- **KPIs principais** (cards): Faturamento total, Quantidade de vendas e Média de pets por cliente
- **Distribuição de clientes por gênero** (gráfico de pizza)
- **Comparativo por bairro/marca** (gráfico de barras)
- **Evolução do faturamento ao longo do tempo** (gráfico de área), com hierarquia de datas (ano, trimestre, mês, dia)
- **Galeria de produtos com imagens** (Image Grid)
- **Filtros interativos**: busca por texto, bairro e marca

## 🛠️ Tecnologias utilizadas

- Power BI Desktop
- DAX (medidas de agregação)
- Power Query (modelagem e tratamento dos dados)
- Visuais customizados: Text Filter e Image Grid (AppSource)

## 🖼️ Prévia do dashboard

> Adicione aqui screenshots do relatório. Sugestão de estrutura:
> 1. Tire um print da página completa do relatório no Power BI Desktop (ou publique no Power BI Service e use a opção "Exportar > PDF/Imagem")
> 2. Salve em uma pasta `/imagens` no repositório
> 3. Insira abaixo:

```markdown
![Visão geral do dashboard](imagens/dashboard-overview.png)
```

## 📁 Estrutura do repositório

```
gatito-petshop-dashboard/
├── Gatito_Petshop.pbix
├── imagens/
│   └── dashboard-overview.png
└── README.md
```

## 🚀 Como visualizar

1. Baixe o arquivo `Gatito_Petshop.pbix`
2. Abra com o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito)
3. Interaja com os filtros e slicers para explorar os dados

## ✍️ Autor

Desenvolvido por **Carlos Rocha Barbosa** como projeto de prática em análise de dados com Power BI.

[LinkedIn](#) · [GitHub](#)
