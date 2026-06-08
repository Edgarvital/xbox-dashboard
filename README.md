# 🎮 Dashboard de Vendas - Xbox Game Pass

## 📖 Visão Geral do Projeto
Este projeto marca a conclusão do bootcamp de "Análise de Dados com Excel e Copilot" da DIO. Optei por realizar a construção do Dashboard através do **Google Sheets**, focando na organização técnica em camadas (Extração, Transformação e Visualização) para criar um painel dinâmico de indicadores de vendas.

## 🔗 Acesse o Dashboard Interativo
Você pode visualizar e interagir com o projeto final diretamente pelo link abaixo:
**[👉 Clique aqui para acessar o Dashboard Finalizado] ([COLE_SEU_LINK_AQUI](https://docs.google.com/spreadsheets/d/1FnthDRRr2ob_JVyDpVmAQ0IUtq-vW9V5fI53aNcnJ0U/edit?usp=sharing))**

*(Nota: O Dashboard está configurado como somente leitura para preservar a integridade dos dados, mas os filtros interativos estão funcionais).*

## 🛠️ Arquitetura do Projeto
Para garantir boas práticas de organização de dados, a estrutura da planilha foi construída seguindo o modelo "Back-end / Front-end":

*   **Camada Oculta (Bases e Cálculos):** Onde residem os dados brutos e onde as Tabelas Dinâmicas operam como o "motor" de processamento, calculando a volumetria financeira.
*   **Camada Visível (Dashboard_Venda):** A interface limpa e focada exclusivamente na visualização de KPIs estratégicos, com um design "Dark Mode" alinhado à identidade visual da marca Xbox.

## 📊 Principais Indicadores Analisados
As Tabelas Dinâmicas foram parametrizadas para extrair três visões de negócios fundamentais da base de assinaturas:
1.  **Faturamento por Categoria:** Análise de receita entre as tiers Ultimate, Standard e Core.
2.  **Métrica de Retenção (Auto Renewal):** Proporção de receita garantida em assinaturas com renovação automática ativa.
3.  **Distribuição de Receita por Ciclo de Vida:** Análise do volume financeiro segmentado entre planos Mensais, Trimestrais e Anuais.

---
*Projeto desenvolvido por Edgar Vital para o desafio final da DIO. Stack focada em tratamento de dados e Business Intelligence.*
