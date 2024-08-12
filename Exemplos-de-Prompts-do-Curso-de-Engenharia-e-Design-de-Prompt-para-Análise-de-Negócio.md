**Lista de Exemplos de Prompts do Curso de Engenharia e Design de Prompt para Análise de Negócio**

Última atualização: 11ago24

Exemplos de Prompts do curso de Engenharia e Design de Prompt para Análise de Negócio


Sem Exemplo (Zero-shot Prompt)

Prompt 1 – Tomada de Decisão
Como posso aprender mais sobre tomada de decisão em Análise de Negócio?

Prompt 2 – Requisitos de Transição
Defina o que é Requisitos de Transição e dê pelos menos 3 exemplos
Prompt 3 – 3 Técnicas
Apresente uma lista de 3 Técnicas, segundo o Guia BABOK 3.0, mais usuais de Análise de Negócio em formato de tabela.
Prompt 4 – Resumo do Livro A Meta
Faça uma resumo do livro A Meta de Eliyahu M. Goldratt, que dê um entendimento pleno do livro e destacando os pontos mais importantes.

Bônus:
Exemplo de prompt para criar um template (modelo) para resumo de livros
Faça uma resumo do livro {coloque aqui o nome do livro que será resumido} de {coloque aqui nome(s) do autor(es) do livro que será resumido}, que dê um entendimento pleno do livro e destacando os pontos mais importantes.

Prompt 5 – Período de Transição (Contexto + Instrução + Formato de saída)
Contexto:
Em qualquer tipo de negócio o período de transição é uma fase crítica da Gestão de Mudança, principalmente quando estamos mudando a ferramentas de trabalho, processos e regras de negócio que impactam as áreas e profissionais envolvidos. Garantir uma transição tranquila e com menor impacto é o ideal. Na Análise de Negócio o responsável por articular, planejar e monitorar as mudanças é o Analista de Negócio.
Instrução:
Fazer um Plano de Transição para as mudanças que impactam áreas e profissionais. O plano deve ser objetivo, claro e de fácil entendimento.  Gerar a saída no formato docx (word).

Técnica: Few-Shot (Alguns Exemplos)
Prompt 6 -  Requisitos Funcionais e Não Funcionais (Contexto + Exemplos + Instrução)
Contexto: 
Em uma empresa de desenvolvimento de produto de software para área de saúde é necessário ter a atenção especial aos requisitos do produto, pois, uma falha pode comprometer o atendimento, o agendamento e execução de exames e procedimentos e até o cancelamento de cirurgias.
Exemplos: 
- Requisitos funcionais: São funcionalidades que o produto de software deve ter. Exemplos: Cadastro de Pacientes, Cadastro de Profissionais de Saúde; Agendamento de Exames e etc
- Requisitos não funcionais: São requisitos de qualidade e restrições que o produto de software deve ter, eles representam o comportamento do produto. Exemplos: Segurança de acesso, facilidade de uso, tolerância as falhas, recuperabilidade etc
Instrução:
Fazer uma lista de requisitos funcionais e não funcionais de produto de software para área de saúde.
Prompt 7 – Necessidades x Desejos (Contexto + Exemplos + Instrução + Formato de Saída)
Contexto: 
Elicitação de Requisitos é uma atividade de alta interação humana entre o pessoal de negócio e desenvolvedores mediada pelo Analista de Negócio com objetivo de  identificar, classificar e especificar as funcionalidades que serão implementadas na próxima release do produto.
Nesta fase é natural que exista uma certa confusão entre  o que é necessidade e o que é desejo. Cabe ao Analista de Negócio facilitar a discussão junto as partes interessadas para chegar em um claro entendimento das necessidades reais que serão implementadas.
Exemplos: 
- Identificamos como desejo algo que tem baixo valor de negócio, às vezes nulo, que atende somente uma pequena parcela dos usuários e tem baixa frequência de uso.
- Identificamos como necessidade algo que tem alto valor de negócio – aquilo que é necessário para realizar uma transação de negócio  ou fluxo de valor, exemplo: do pedido a entrega de produtos (Order to Delivery), atende a maioria dos usuários e tem alta frequência de uso.
Instrução:
Criar um check-list para ajudar na identificação e classificação de necessidades e desejos no formato de lista

Técnicas: Few-Shot (Alguns Exemplos),  One-Shot (Um Exemplo) e Chain-of-thought (Cadeia de Pensamento)
Prompt 8 – Gerenciamento das Partes interessadas (Contexto + Exemplos + Dados + Instruções)
Contexto: 
Na implementação de uma nova solução o Gerenciamento das Partes interessadas é importante, ele abrange a identificação, classificação e análise das partes interessadas. E ainda o gerenciamento das expectativas das Partes interessadas durante todo Ciclo de Análise de Negócio. 
Exemplos: 
- Após a identificação é feito a classificação das partes interessadas em uma matriz 2 x 2. Exemplo de classificação das partes interessadas:
Apoiadores, Não Apoiadores, Detratores e  Neutros
- A transformação de Não Apoiadores e Detratores em Apoiadores e/ou Neutros se dá pela influência e persuasão.
Exemplo de ação: Apresentar os ganhos e/ou benefícios do da nova solução que será implementada.
Dados:
A troca de solução de CRM, pois o software atual dá conta apenas do CRM operacional, mas é pobre na visão analítica, para contornar esse problema os dados são exportados para uma ferramenta de BI (Business Intelligence) para elaboração de relatórios analíticos.
A exportação de dados e elaboração dos relatórios consome tempo e acaba aumentando os custos. <partes-interessadas>
Em alguns casos a confecção de relatórios chega a demorar mais de 14 dias, isso provoca insatisfação dos gestores das áreas de Vendas e Marketing com a situação atual,  eles são favoráveis a implementação da nova solução. Contudo, os gestores de Suprimentos e Novos Negócios são a favor da solução atual e são contra a mudança. O CEO  da empresa tem uma posição neutra
</partes-interessadas>
Instrução:
Passo 1 - Fazer uma tabela alocando os gestores conforme descritos em <partes-interessadas> </partes-interessadas> 
Passos 2 - Fazer um plano para influenciar e persuadir os gestores que são contrários a implantação da nova solução de CRM descrito o em <partes-interessadas> </partes-interessadas> 
Executar primeiro o passo 1 e depois o passo 2

Prompt 9 – Análise de Crédito (Contexto + Exemplo + Instrução)
Contexto: 
O processo de Análise de Crédito geralmente envolve um encadeamento decisões (validações) para mitigar o risco de inadimplência.
Exemplo: 
- Ao descrever um processo com encadeamento de decisões (validações) normalmente utilizamos uma árvore de decisão para representar tal encadeamento.
Instrução:
Fazer uma árvore de decisão para o processo de Análise de Crédito para representar a situação: o cliente deve ser adimplente, ter renda mensal maior que 10 mil reais e possuir um score de crédito acima de 900 pontos. Gerar a saída no formato tabela.

Prompt 10 – Pizzaria (Contexto + Instruções + Passos)
Contexto:
Em uma pizzaria o lead time, o tempo médio de entrega de pedido é de 30 minutos. Cycle Time da preparação do pedido é de 15 minutos e de 15 minutos para entrega. Considerando que as entregas são feitas em um raio de até 3km da Pizzaria, existem três entregadores, em cada entrega é atendido até 3 pedidos por vez.
Instruções:
Passo 1: Elaborar 3 cenários para 6km, 5km, 4km, variando a quantidade de entregadores de 3 a 6 para cada cenário.
Passo 2: Selecionar e apresentar o melhor cenário seguindo o critério: Menor lead time e menor quantidade de entregadores
Faça primeiro o passo 1 e depois o passo 2.


Prompt 11 – Business Case (Contexto + Exemplos + Dados + Instruções)
Contexto:
As empresas precisam reduzir os cursos operacionais para melhorar a saúde financeira e se manterem competitivas no mercado e ainda oportunizar iniciativas e projetos que melhoram a sustentabilidade ambiental.
<dados>
A empresa X tem custo médio mensal de 84 mil reais com energia elétrica, o valor anual é acima de 1 milhão de reais. Para reduzir os custos com energia elétrica e contribuir com a sustentabilidade ambiental, foi decido em reunião do Conselho de Administração que seria implementado a energia solar baseada em placas fotovoltaicas. As estimativas iniciais é que a empresa deverá fazer um investimento de certa de 1,2 milhões para implementação do sistema, terá custo anual de 70.000 com manutenção e a previsão de duração do projeto é de 3 meses.
Segunda a política de governança quando o orçamento de um projeto supera a 1 milhão de reais é necessário o desenvolvimento de Business Case (Caso de Negócio) para justificar o investimento e demonstrar quando será o ROI (Retorno sobre Investimento).
<dados>.
Instruções:
Fazer o Business Case para justificar o investimento considerando as informações descritas em <dados></dados>
Passos 1 - Calcular a TIR (Taxa Interna de Retorno) e VPL (Valor Presente Líquido). A taxa de juros estimada é de 10% ao ano.
Passos 2 - Calcular o payback
Passos 3 - Levando em consideração o ROI (TIR) avaliar se o projeto é economicamente viável. 
Executar o Passo 1, Passo 2 e Passo 3.
Observação:  Requer o uso do ChatGPT.o (Assinatura paga)
 
Técnica: Zero-Shot

Prompt 12 – Fluxo de Caixa

Contexto:
(o mesmo contexto do Business Case)
Instruções:
Gerar um gráfico de barras para demonstrar o Fluxo de Caixa do Projeto de 3 anos.

Prompt 12 – Ponto de Equilibro
Contexto:
(o mesmo contexto do Business Case)
Instruções:
Gerar um gráfico de barras para demonstrar o Ponto de Equilibro (Break Even Point) em inglês

Prompt 13 – OKR
Contexto:
(o mesmo contexto do Business Case)
Instrução:
Criar um OKR para o projeto. Um objetivo e três resultados-chave.





