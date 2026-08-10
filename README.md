<div align="center">

# 🤖 Automated Multi-Agent Data Pipeline & Analytics System

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

</div>
4.
Um pipeline autônomo de dados alimentado por Sistemas Multi-Agentes, projetado para extrair, limpar, transformar e visualizar dados provenientes de fontes heterogêneas (SQL/NoSQL, Google Sheets, Webhooks, arquivos Excel e Google Drive) com entrega direta de relatórios visuais por e-mail.

🎯 # Visão Geral

Este projeto demonstra a construção de um ecossistema inteligente e adaptável capaz de lidar com a rotina completa de um Analista de Dados. O sistema automatiza o fluxo desde a ingestão de dados não estruturados ou brutos até a consolidação de insights estratégicos em gráficos intuitivos.

FLUXO:
[Fontes de Dados] → (Agente Analista de Dados) → [Dados Limpos & Padronizados] → (Agente de Visualização) → [Relatório Visual por E-mail]

🚀 # Arquitetura e Funcionamento dos Agentes

O pipeline opera por meio de uma arquitetura baseada em divisão de papéis (Role-Based Multi-Agent System):

1. #Agente Analista de Dados (Data Ingestion & Cleaning Agent)
   
Conectividade Universal: Extrai dados de múltiplos formatos e origens:

Planilhas e Nuvem: Google Sheets, arquivos Excel (.xlsx/.csv), Google Drive.

Banco de Dados: Conexões com bases relacionais (SQL) e não-relacionais (NoSQL).

APIs e Requisições: Ingestão dinâmica via Webhooks e requisições HTTP.

Tratamento Autônomo:

Tratamento de valores nulos, duplicatas e inconsitências de tipagem.

Normalização e estruturação automatizada dos dados.

Geração de um dataset sanitizado e padronizado em alta velocidade.

2. #Agente de Visualização e Reporting (Visualization & Insights Agent)
   
Geração de Gráficos: Consome a tabela limpa fornecida pelo Agente 1 e determina o tipo de gráfico ideal (barras, linhas, pizza, dispersão) para os dados.

Comunicação por E-mail: Consolida a análise e envia o relatório com os gráficos diretamente para o e-mail do usuário final.

🧪 #Casos de Uso Testados e Validados

Para testar os limites de flexibilidade, tratamento de dados e performance do ecossistema, o sistema foi submetido a diferentes cenários do mundo real:

🛠️ #Caso 1: Performance de Vendas (Google Sheets)

Fonte: Integração direta via Google Sheets API.

Objetivo: Identificação rápida de produtos com maior volume de vendas e representatividade de receita.

Resultado: Tabela normalizada e gráfico resumido indicando os top sellers do período enviados automaticamente por e-mail.

🚰 #Caso 2: Indicadores Regionais de Saneamento (Extração via Webhook / URL)

Fonte: Payload/Endpoint via Webhook com dados de Prestadores de Água e Esgoto.

Objetivo: Mapeamento de assimetria financeira regional.

Resultado: Agrupamento geográfico identificando quais regiões apresentaram maior contribuição orçamentária versus maiores custos operacionais.

🏗️ #Caso 3: Análise Custos de Materiais de Construção (Excel / 100 m²)

Fonte: Planilha contendo especificações técnicas de materiais (Madeira, Steel Frame, Tijolos, etc.).

Objetivo: Avaliação do custo-benefício por padrão construtivo baseando-se em uma métrica padronizada de 100 m².

Resultado: O agente calculou o impacto financeiro de cada sistema construtivo, destacando a opção mais barata e a mais utilizada na amostra.

🛠️ #Tecnologias Utilizadas

Orquestração de LLMs: OpenAI API (Modelos GPT-5-mini / GPT-4o-mini).

Engenharia de Dados: Python (pandas, numpy), Leitura de APIs REST / Webhooks.

Conectores de Dados: Google Drive API, Google Sheets API, conectores SQL/NoSQL e bibliotecas de manipulação de planilhas (openpyxl).

Visualização de Dados: matplotlib / seaborn / plotly.

Notificação & Entrega: Protocolo SMTP / Envio automatizado de relatórios gráficos.

📊 #Habilidades Demonstradas neste Projeto

Engenharia de Prompt & Multi-Agent Systems: Estruturação de agentes com responsabilidades únicas e passagem de estado entre tarefas complexas.

Pipeline de Ingestão Genérico: Habilidade de adaptar estratégias de conversão de dados independentemente da origem (Data Agnostic Pipeline).

Tratamento & Sanitização de Dados: Automação de lógica de limpeza de dados bruta sem necessidade de intervenção humana contínua.

Comunicação de Dados (Data Storytelling): Transformação automatizada de dados brutos em representações visuais acionáveis para tomada de decisão.
