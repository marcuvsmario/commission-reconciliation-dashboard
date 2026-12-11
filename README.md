Batimento Geral de Comissões Recebidas (Competência Novembro/2026)

1. Contexto e Motivação do Projeto

Este projeto foi desenvolvido com o objetivo de transformar o relatório operacional bruto extraído do sistema de gestão SGCOR (relatório RR01 - Parcelas Recebidas) em um painel analítico interativo voltado para reuniões de diretoria e auditoria financeira.

Nos processos tradicionais de fechamento mensal, a leitura de relatórios extensos em formato PDF dificulta a visualização imediata da rentabilidade por carteira, a distinção entre linhas de receita e o rateio entre operações distintas. A criação deste dashboard resolve essa lacuna ao estruturar os 57 lançamentos financeiros do período de 01/11/2026 a 30/11/2026 em uma interface gerencial clara, permitindo filtragem instantânea, consolidação automática de recebimentos recorrentes e rastreabilidade completa de cada apólice.

<img width="1862" height="1401" alt="image" src="https://github.com/user-attachments/assets/d45da76a-9910-4e9c-8299-c75223767103" />


2. Arquitetura de Dados e Regras de Negócio Aplicadas

Para garantir fidedignidade contábil e alinhamento com a estrutura societária e comercial da operação, a base de dados foi auditada e submetida às seguintes regras de tratamento:

Segregação por Corretora (GeP e Natuseg): A base distingue automaticamente as carteiras operacionais a partir da identificação do extrato bancário de repasse. Lançamentos vinculados ao lote EXT_NATUSEG_26.11.2026 são atribuídos à corretora Natuseg, enquanto todos os demais extratos são consolidados sob a corretora GeP.

Classificação de Seguradoras e Operadoras: As companhias presentes no relatório foram padronizadas em seis grupos distintos para facilitar a análise de concentração de receita: Amil, Bradesco, Seguros Unimed (referente à apólice de Ivonete Pereira Gama Romano), Central Nacional (Unimed Nacional), SulAmérica e Odontoprev.

Segmentação por Ramo de Atuação: Os contratos foram divididos entre Plano de Saúde e Plano Dental, permitindo avaliar o desempenho isolado de cada produto e sua representatividade no faturamento mensal.

Consolidação Inteligente por Segurado: Clientes que apresentaram múltiplas parcelas ou endossos liquidados no mesmo mês têm seus valores de prêmio líquido e comissão somados automaticamente na visão agrupada, evitando distorções na análise de receita por cliente, mas mantendo a opção de visualização analítica parcela a parcela.

3. Indicadores Relevantes para Tomada de Decisão

O painel disponibiliza métricas essenciais para o acompanhamento estratégico da diretoria:

Receita Total de Comissões e Prêmio Líquido: Confronto direto entre o volume financeiro movimentado pelos clientes (Prêmio Líquido) e o retorno efetivo gerado para a corretora (Comissão Recebida), acompanhado da taxa média efetiva de comissionamento.

Composição entre Vitalício e Agenciamento: A estrutura de dados evidencia o impacto das parcelas de implantação/agenciamento (com percentuais entre 49,98% e 100,00%) frente à carteira recorrente vitalícia (percentuais entre 2,00% e 2,50%), auxiliando na previsibilidade de fluxo de caixa.

Participação por Operadora: Os cartões interativos demonstram o peso percentual de cada seguradora no resultado mensal, permitindo identificar dependências comerciais e oportunidades de expansão em linhas odontológicas (cross-selling) na base já ativa de saúde.

Fluxo Diário de Liquidação: O gráfico cronológico mapeia as datas de maior concentração de entrada de recursos ao longo de novembro, apoiando o planejamento financeiro e a conciliação bancária.

4. Resultados Consolidados Obtidos (Novembro/2026)

A auditoria integral dos 57 documentos liquidados no período resultou nos seguintes números oficiais:

Visão Geral da Operação

Total de Documentos Liquidados: 57 parcelas

Prêmio Líquido Total Movimentado: R$ 207.061,49

Comissão Total Recebida: R$ 16.276,99 (taxa efetiva média de 7,86%)


Distribuição por Ramo <br>

Planos de Saúde: R$ 16.057,26 (98,65% da receita total)

Planos Dental: R$ 219,73 (1,35% da receita total)

Distribuição por Corretora

GeP: 54 documentos | Prêmio Líquido de R$ 183.716,49 | Comissão Recebida de R$ 15.810,09

Natuseg: 3 documentos | Prêmio Líquido de R$ 23.345,00 | Comissão Recebida de R$ 466,90


Desempenho por Seguradora  

Amil: R$ 8.532,37 (21 documentos, sendo R$ 8.479,35 em Saúde e R$ 53,02 em Dental)

Bradesco: R$ 5.130,78 (13 documentos, integralmente em Saúde)

Seguros Unimed: R$ 1.108,57 (1 documento, integralmente em Saúde)

Central Nacional (Unimed): R$ 786,26 (7 documentos, integralmente em Saúde)

SulAmérica: R$ 577,54 (8 documentos, sendo R$ 575,11 em Saúde e R$ 2,43 em Dental)

Odontoprev: R$ 141,47 (7 documentos, integralmente em Dental)


5. Estrutura Técnica e Utilização

A solução foi construída em arquivo único (dashboard_batimento_11_2026.html) utilizando HTML5, Tailwind CSS e JavaScript puro integrado à biblioteca Chart.js. Essa arquitetura dispensa a instalação de servidores ou bancos de dados externos, permitindo que o arquivo seja executado localmente em qualquer navegador moderno com total segurança e velocidade, além de contar com recurso nativo de exportação da visão filtrada para planilhas em formato CSV.
