## RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS
Data: [21 de Maio de 2026]  

Empresa: Abstergo Industries  

Responsável: [Juliana Melo]  

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por [Juliana Melo]. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar a diminuição de custos imediatos e otimizar a infraestrutura de dados da empresa.  

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

- Etapa 1:

- Nome da ferramenta: Amazon S3 (Simple Storage Service)

- Foco da ferramenta: Armazenamento de objetos escalável, seguro e de baixo custo.

- Descrição de caso de uso: Substituição de servidores de arquivos físicos e locais por um Data Lake centralizado no S3 para armazenar imagens de receitas médicas, relatórios de medicamentos e históricos de vendas. A redução imediata de custos ocorre através do uso de políticas de ciclo de vida (S3 Lifecycle), que movem automaticamente arquivos antigos e pouco acessados para camadas de arquivamento ultra baratas (como o S3 Glacier).

- Etapa 2:

- Nome da ferramenta: AWS Glue

- Foco da ferramenta: Integração de dados e catalogação automática via ETL (Extração, Transformação e Carga) de forma serverless.

- Descrição de caso de uso: Processamento, limpeza e padronização dos dados brutos recebidos das filiais da farmácia. Por ser um serviço serverless (sem servidor), a Abstergo Industries elimina totalmente os custos de manutenção com servidores ligados 24 horas por dia; a empresa paga apenas pelos segundos exatos em que os scripts de tratamento de dados estiverem sendo executados.

- Etapa 3:

- Nome da ferramenta: Amazon Redshift

- Foco da ferramenta: Data Warehouse na nuvem totalmente gerenciado, rápido e de alta performance para análise de dados.

- Descrição de caso de uso: Consolidação dos dados limpos para a realização de consultas analíticas complexas e geração de relatórios de Business Intelligence (BI). Ele permite prever demandas de estoque por filial e analisar o faturamento. O Redshift reduz custos imediatos ao evitar investimentos pesados em licenças de bancos de dados tradicionais e hardwares locais caros, oferecendo alta performance sob demanda.

## Conclusão
A implementação das ferramentas AWS na empresa Abstergo Industries tem como esperado a centralização inteligente dos dados, a eliminação de servidores físicos ociosos e a automação do fluxo de informações através de arquiteturas modernas. Como resultado direto, haverá uma redução imediata nos custos operacionais de TI, além de aumentar expressivamente a eficiência e a produtividade no processo de tomada de decisões da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias em nuvem que possam melhorar ainda mais os processos do negócio.

## Anexos
  
Arquitetura conceitual do pipeline de dados (S3 -> AWS Glue -> Amazon Redshift).

Tabela comparativa de custos de armazenamento local vs. Amazon S3.

Assinatura do Responsável pelo Projeto:

[Juliana Melo]
