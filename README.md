# Power BI | Inspection Analytics

**Protótipo de dashboard interativo para acompanhamento de cronogramas de inspeções e indicadores operacionais, desenvolvido com dados fictícios.**

> **Projeto de portfólio.** Os dados apresentados são fictícios e destinam-se exclusivamente à demonstração de conceitos de análise de dados e Business Intelligence. O relatório não representa indicadores reais de uma organização.

## Sobre o projeto

O **Power BI Inspection Analytics** apresenta uma visão consolidada da execução de um cronograma de inspeções. O objetivo é facilitar o acompanhamento de atividades planejadas, realizadas e reagendadas, além de permitir a exploração dos dados por projeto, empresa, cidade e período.

O protótipo foi concebido para demonstrar a organização de informações operacionais em um painel visual, com foco em monitoramento e apoio à análise.

## Prévia do dashboard

![Prévia do dashboard de inspeções](imagens/dashboard_preview.png)

> A imagem acima será exibida após adicionar o arquivo `imagens/dashboard_preview.png` ao repositório.

## Funcionalidades

- **Indicador de execução:** visualização do percentual de avanço do cronograma.
- **Inspeções previstas, realizadas e reagendadas:** cartões de acompanhamento operacional.
- **Visão geográfica:** mapa para exploração da distribuição das atividades.
- **Filtros interativos:** segmentação por projeto, empresa, cidade e mês.
- **Visão consolidada:** totais de projetos, empresas e cidades contempladas no cenário demonstrativo.

## Tecnologias

| Tecnologia | Aplicação no projeto |
|---|---|
| Power BI Desktop | Construção do relatório e das visualizações |
| Power Query | Preparação e transformação dos dados, quando aplicável |
| DAX | Medidas e indicadores, quando aplicável |
| Excel | Fonte de dados fictícios do protótipo |

## Indicadores apresentados

| Indicador | Objetivo |
|---|---|
| Percentual de execução | Acompanhar o avanço do cronograma |
| Inspeções previstas | Visualizar o volume planejado |
| Inspeções realizadas | Acompanhar as atividades concluídas |
| Inspeções reagendadas | Identificar alterações no planejamento |
| Total de projetos | Contextualizar a abrangência do cenário |
| Total de empresas | Contextualizar as empresas fictícias consideradas |
| Total de cidades | Visualizar a cobertura geográfica |

**Observação:** a regra de cálculo de cada indicador deve ser conferida no arquivo Power BI antes de seu uso fora do protótipo.

## Estrutura sugerida do repositório

```text
powerbi-inspection-analytics/
├── dashboard/
│   └── Gestao_Inspecoes.pbix
├── dados/
│   └── Inspecoes_de_Seguranca.xlsx
├── imagens/
│   └── dashboard_preview.png
└── README.md
```

## Como explorar o projeto

1. Instale o **Power BI Desktop** em um computador compatível.
2. Baixe ou clone este repositório.
3. Abra o arquivo `.pbix` disponível na pasta `dashboard/`, caso tenha sido disponibilizado.
4. Se necessário, atualize a origem de dados no Power Query para apontar para a planilha da pasta `dados/`.
5. Explore os filtros de período, projeto, empresa e cidade para observar o comportamento dos indicadores.

> A disponibilização do `.pbix` depende de revisão prévia de conexões, consultas, parâmetros, dados incorporados e permissões de publicação.

## Escopo e limitações

- Este é um **protótipo demonstrativo**, não uma solução implantada em produção.
- Os registros utilizados são fictícios; não devem ser interpretados como resultados reais.
- A disponibilidade e o comportamento dos mapas podem depender da configuração do Power BI e de serviços externos.
- A imagem de prévia não substitui a interação com o arquivo `.pbix`.
- O arquivo `.pbix` pode conter dados importados, consultas e metadados. Revise-o antes de disponibilizá-lo publicamente.

---

**Objetivo do portfólio:** demonstrar habilidades em visualização de dados, construção de dashboards e análise de indicadores operacionais com Power BI.
