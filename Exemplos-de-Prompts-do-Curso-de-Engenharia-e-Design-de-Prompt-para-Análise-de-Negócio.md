<B>Lista de Exemplos de Prompts do Curso de Engenharia e Design de Prompt para Análise de Negócio**</B><BR>
Última atualização: 11ago24<BR>
<BR>

<B>Técnica: Zero-shot Prompt(Sem Exemplos)</B><BR>

Prompt 1 – Tomada de Decisão<BR>
Como posso aprender mais sobre tomada de decisão em Análise de Negócio?<BR>

Prompt 2 – Requisitos de Transição<BR>
Defina o que é Requisitos de Transição e dê pelos menos 3 exemplos<BR>

Prompt 3 – 3 Técnicas<BR>
Apresente uma lista de 3 Técnicas, segundo o Guia BABOK 3.0, mais usuais de Análise de Negócio em formato de tabela.<BR>

Prompt 4 – Resumo do Livro A Meta<BR>
Faça uma resumo do livro A Meta de Eliyahu M. Goldratt, que dê um entendimento pleno do livro e destacando os pontos mais importantes.<BR>
<BR>
Bônus:<BR>
Exemplo de prompt para criar um template (modelo) para resumo de livros<BR>
Faça uma resumo do livro {coloque aqui o nome do livro que será resumido} de {coloque aqui nome(s) do autor(es) do livro que será resumido}, que dê um entendimento pleno do livro e destacando os pontos mais importantes.<BR>

Prompt 5 – Período de Transição (Contexto + Instrução + Formato de saída)<BR>
Contexto:<BR>
Em qualquer tipo de negócio o período de transição é uma fase crítica da Gestão de Mudança, principalmente quando estamos mudando a ferramentas de trabalho, processos e regras de negócio que impactam as áreas e profissionais envolvidos. Garantir uma transição tranquila e com menor impacto é o ideal. Na Análise de Negócio o responsável por articular, planejar e monitorar as mudanças é o Analista de Negócio.<BR>
Instrução:<BR>
Fazer um Plano de Transição para as mudanças que impactam áreas e profissionais. O plano deve ser objetivo, claro e de fácil entendimento.  Gerar a saída no formato docx (word).<BR>

<B>Técnica: Few-Shot (Alguns Exemplos)</B><BR>

Prompt 6 -  Requisitos Funcionais e Não Funcionais (Contexto + Exemplos + Instrução)<BR>
Contexto: <BR>
Em uma empresa de desenvolvimento de produto de software para área de saúde é necessário ter a atenção especial aos requisitos do produto, pois, uma falha pode comprometer o atendimento, o agendamento e execução de exames e procedimentos e até o cancelamento de cirurgias.<BR>
Exemplos: <BR>
'- Requisitos funcionais: São funcionalidades que o produto de software deve ter. Exemplos: Cadastro de Pacientes, Cadastro de Profissionais de Saúde; Agendamento de Exames e etc<BR>
'- Requisitos não funcionais: São requisitos de qualidade e restrições que o produto de software deve ter, eles representam o comportamento do produto. Exemplos: Segurança de acesso, facilidade de uso, tolerância as falhas, recuperabilidade etc<BR>
Instrução:<BR>
Fazer uma lista de requisitos funcionais e não funcionais de produto de software para área de saúde.<BR>

Prompt 7 – Necessidades x Desejos (Contexto + Exemplos + Instrução + Formato de Saída)<BR>
Contexto: <BR>
Elicitação de Requisitos é uma atividade de alta interação humana entre o pessoal de negócio e desenvolvedores mediada pelo Analista de Negócio com objetivo de  identificar, classificar e especificar as funcionalidades que serão implementadas na próxima release do produto.
Nesta fase é natural que exista uma certa confusão entre  o que é necessidade e o que é desejo. Cabe ao Analista de Negócio facilitar a discussão junto as partes interessadas para chegar em um claro entendimento das necessidades reais que serão implementadas.<BR>
Exemplos: <BR>
'- Identificamos como desejo algo que tem baixo valor de negócio, às vezes nulo, que atende somente uma pequena parcela dos usuários e tem baixa frequência de uso.<BR>
'- Identificamos como necessidade algo que tem alto valor de negócio – aquilo que é necessário para realizar uma transação de negócio  ou fluxo de valor, exemplo: do pedido a entrega de produtos (Order to Delivery), atende a maioria dos usuários e tem alta frequência de uso.<BR>
Instrução:<BR>
Criar um check-list para ajudar na identificação e classificação de necessidades e desejos no formato de lista <BR>

<B>Técnicas: Few-Shot (Alguns Exemplos),  One-Shot (Um Exemplo) e Chain-of-thought (Cadeia de Pensamento)</B><BR>

Prompt 8 – Gerenciamento das Partes interessadas (Contexto + Exemplos + Dados + Instruções)<BR>
Contexto: <BR>
Na implementação de uma nova solução o Gerenciamento das Partes interessadas é importante, ele abrange a identificação, classificação e análise das partes interessadas. E ainda o gerenciamento das expectativas das Partes interessadas durante todo Ciclo de Análise de Negócio. <BR>
Exemplos: <BR>
'- Após a identificação é feito a classificação das partes interessadas em uma matriz 2 x 2. Exemplo de classificação das partes interessadas:
Apoiadores, Não Apoiadores, Detratores e  Neutros<BR>
'- A transformação de Não Apoiadores e Detratores em Apoiadores e/ou Neutros se dá pela influência e persuasão.<BR>
Exemplo de ação: Apresentar os ganhos e/ou benefícios do da nova solução que será implementada.<BR>
Dados:<BR>
A troca de solução de CRM, pois o software atual dá conta apenas do CRM operacional, mas é pobre na visão analítica, para contornar esse problema os dados são exportados para uma ferramenta de BI (Business Intelligence) para elaboração de relatórios analíticos.<BR>
A exportação de dados e elaboração dos relatórios consome tempo e acaba aumentando os custos. 
"""Partes-interessadas<BR>
Em alguns casos a confecção de relatórios chega a demorar mais de 14 dias, isso provoca insatisfação dos gestores das áreas de Vendas e Marketing com a situação atual,  eles são favoráveis a implementação da nova solução. Contudo, os gestores de Suprimentos e Novos Negócios são a favor da solução atual e são contra a mudança. O CEO  da empresa tem uma posição neutra.<BR>
"""<BR>
Instrução:<BR>
Pense passo a passo<BR>
Passo 1 - Fazer uma tabela alocando os gestores conforme descritos em """Partes-interessadas""" <BR>
Passos 2 - Fazer um plano para influenciar e persuadir os gestores que são contrários a implantação da nova solução de CRM descrito o em """Partes-interessadas""" <BR>
Executar primeiro o passo 1 e depois o passo 2<BR>
<BR>
Prompt 9 – Análise de Crédito (Contexto + Exemplo + Instrução)<BR>
Contexto: <BR>
O processo de Análise de Crédito geralmente envolve um encadeamento decisões (validações) para mitigar o risco de inadimplência.<BR>
Exemplo: <BR>
'- Ao descrever um processo com encadeamento de decisões (validações) normalmente utilizamos uma árvore de decisão para representar tal encadeamento.<BR>
Instrução:<BR>
Fazer uma árvore de decisão para o processo de Análise de Crédito para representar a situação: o cliente deve ser adimplente, ter renda mensal maior que 10 mil reais e possuir um score de crédito acima de 900 pontos. Gerar a saída no formato tabela.<BR>
<BR>
Prompt 10 – Pizzaria (Contexto + Instruções + Passos)<BR>
Contexto:<BR>
Em uma pizzaria o lead time, o tempo médio de entrega de pedido é de 30 minutos. Cycle Time da preparação do pedido é de 15 minutos e de 15 minutos para entrega. Considerando que as entregas são feitas em um raio de até 3km da Pizzaria, existem três entregadores, em cada entrega é atendido até 3 pedidos por vez.<BR>
Instruções:<BR>
Pense passo a passo<BR>
Passo 1: Elaborar 3 cenários para 6km, 5km, 4km, variando a quantidade de entregadores de 3 a 6 para cada cenário.<BR>
Passo 2: Selecionar e apresentar o melhor cenário seguindo o critério: Menor lead time e menor quantidade de entregadores<BR>
Faça primeiro o passo 1 e depois o passo 2.<BR>
<BR>
Prompt 11 – Business Case (Contexto + Exemplos + Dados + Instruções)<BR>
Contexto:<BR>
As empresas precisam reduzir os cursos operacionais para melhorar a saúde financeira e se manterem competitivas no mercado e ainda oportunizar iniciativas e projetos que melhoram a sustentabilidade ambiental.<BR>
<dados><BR>
A empresa X tem custo médio mensal de 84 mil reais com energia elétrica, o valor anual é acima de 1 milhão de reais. Para reduzir os custos com energia elétrica e contribuir com a sustentabilidade ambiental, foi decido em reunião do Conselho de Administração que seria implementado a energia solar baseada em placas fotovoltaicas. As estimativas iniciais é que a empresa deverá fazer um investimento de certa de 1,2 milhões para implementação do sistema, terá custo anual de 70.000 com manutenção e a previsão de duração do projeto é de 3 meses.
Segunda a política de governança quando o orçamento de um projeto supera a 1 milhão de reais é necessário o desenvolvimento de Business Case (Caso de Negócio) para justificar o investimento e demonstrar quando será o ROI (Retorno sobre Investimento).
<dados>.<BR>
Instruções:<BR>
Pense passo a passo<BR>
Fazer o Business Case para justificar o investimento considerando as informações descritas em <dados></dados><BR>
Passos 1 - Calcular a TIR (Taxa Interna de Retorno) e VPL (Valor Presente Líquido). A taxa de juros estimada é de 10% ao ano.<BR>
Passos 2 - Calcular o payback<BR>
Passos 3 - Levando em consideração o ROI (TIR) avaliar se o projeto é economicamente viável. <BR>
Executar o Passo 1, Passo 2 e Passo 3.<BR>
<BR>
<B><i>Observação:  Requer o uso do ChatGPT.o (Assinatura paga)</i></B><BR>
<BR>
<B>Técnica: Zero-Shot (Sem exemplos)</B><BR>
<BR>
Prompt 12 – Fluxo de Caixa<BR>
Contexto:<BR>
(o mesmo contexto do Business Case)<BR>
Instruções:<BR>
Gerar um gráfico de barras para demonstrar o Fluxo de Caixa do Projeto de 3 anos.<BR>
<BR>
Prompt 12 – Ponto de Equilibro<BR>
Contexto:<BR>
(o mesmo contexto do Business Case)<BR>
Instruções:<BR>
Gerar um gráfico de barras para demonstrar o Ponto de Equilibro (Break Even Point) em inglês<BR>
<BR>
Prompt 13 – OKR<BR>
Contexto:<BR>
(o mesmo contexto do Business Case)<BR>
Instrução:<BR>
Criar um OKR para o projeto. Um objetivo e três resultados-chave.<BR>





