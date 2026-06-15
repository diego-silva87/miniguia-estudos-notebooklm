
# 📘 Miniguia de Estudos: Comércio Exterior com IA

## 🎯 Contexto e Objetivos

Este projeto foi desenvolvido como parte do bootcamp de GenAI, Dados  e Cibersegurança da DIO.
O objetivo é criar um Caderno Temático no NotebookLM sobre Comércio Exterior, utilizando IA como ferramenta de aprendizagem ativa.

Com este material, busco:

1.  Consolidar conceitos fundamentais de Comércio Exterior. 

2.  Criar resumos e guias práticos para estudantes e profissionais iniciantes. 

3.  Demonstrar como a IA pode apoiar o estudo e a revisão de conteúdos complexos.

##
## 📚 Curadoria de Fontes

As f    ontes selecionadas ara alimentae  o NotebookLM foram:

https://www.gov.br/receitafederal/pt-br/assuntos/aduana-e-comercio-exterior
https://www.wto.org/index.htm
https://www.iccbrasil.org/solucoes/incoterms/
https://iccwbo.org/business-solutions/incoterms-rules/incoterms-2020/
https://www.bcb.gov.br/
https://www.youtube.com/watch?v=40poJkm6A7Q
https://www.bcb.gov.br/content/estabilidadefinanceira/cambiocapitais/operacoes_cambio/Notas_auxiliares_Geral%20a%20partir%20de%20nov2023.pdf
https://www.bcb.gov.br/content/estabilidadefinanceira/cambiocapitais/operacoes_cambio/Notas_auxiliares_50k%20a%20partir%20de%20nov2023.pdf

##
## 🤖 Engenharia de Prompts e "Cicatrizes"

Durante o projeto, foram testados diferentes prompts para extrair informações claras e úteis. Exemplos:
##
#### Prompt inicial: Explique de forma simples o que são Incoterms e dê exemplos práticos.

Resposta: "Os Incoterms (sigla para International Commercial Terms, ou Termos Internacionais de Comércio) são um conjunto de regras padronizadas e reconhecidas mundialmente, utilizadas em contratos de compra e venda de mercadorias. Eles foram criados pela Câmara de Comércio Internacional (ICC) para facilitar o comércio entre diferentes países, garantindo que todos entendam exatamente o que foi combinado.

De forma simples, os Incoterms servem para definir quem faz o quê, quem paga o quê e quem assume os riscos em uma transação comercial. Eles determinam três pontos fundamentais:

Custos: Qual parte é responsável por pagar o frete, o seguro, as taxas portuárias e os impostos.

Riscos: Em que local e momento o vendedor transfere para o comprador a responsabilidade sobre a mercadoria (caso ela seja roubada ou sofra algum dano durante o transporte).

Obrigações de entrega: Onde exatamente o produto deve ser colocado à disposição do comprador (na porta da fábrica, dentro de um navio, no porto de destino, etc.).

Exemplos Práticos da Lógica dos Incoterms

Embora existam diversos termos específicos detalhados no manual oficial da ICC (como a versão atual Incoterms® 2020), a aplicação prática varia conforme a divisão de responsabilidades escolhida pelas partes no contrato:

Entrega na "porta da fábrica": Imagine que uma pequena empresa de artesanato no Brasil vende seus produtos para um comprador na Europa. Se utilizarem um termo de responsabilidade mínima para o vendedor, a obrigação da empresa brasileira termina ao deixar as caixas prontas no seu próprio depósito. O comprador europeu terá que contratar o caminhão, o navio, pagar o seguro e assumir todo o risco desde a saída da mercadoria da empresa no Brasil.

Entrega no navio (Porto): O vendedor pode concordar em levar a mercadoria até o Porto de Santos e garantir que ela seja colocada com segurança dentro do navio. Nesse caso, o vendedor paga o transporte interno no Brasil e as taxas para colocar a carga no navio. A partir do momento em que o produto está "a bordo", qualquer risco durante a travessia do oceano passa a ser do comprador.

Responsabilidade Total do Vendedor: Em outros casos, o vendedor assume quase tudo: ele paga o frete internacional, o seguro marítimo e só transfere o risco para o comprador quando a mercadoria chega ao porto ou aeroporto no país de destino.

Ponto importante: Os Incoterms são atualizados a cada 10 anos para refletir as mudanças no comércio global, e a versão em vigor desde 1º de janeiro de 2020 é a Incoterms® 2020. Eles são essenciais para evitar confusões jurídicas e custos inesperados para importadores e exportadores."

Cicatriz: Não houve menção de sigla de Incoterm nos exemplos apresentados.
##
#### Prompt refinadoo: Crie um resumo em tópicos dos principais Incoterms, como se fosse para um estudante iniciante.

Resposta: "Para um estudante iniciante, o mais importante é entender que os Incoterms (regras da Câmara de Comércio Internacional - ICC) funcionam como uma "divisão de tarefas" entre quem vende e quem compra. Eles determinam o momento exato em que a mercadoria muda de dono no que diz respeito aos custos e aos riscos de transporte.
Como os documentos fornecidos não detalham a lista completa de siglas, os exemplos abaixo baseiam-se nos termos mais comuns utilizados no mercado e na lógica de responsabilidade crescente apresentada na nossa conversa anterior:
1. EXW (Ex Works) – Entrega na Origem
O que é: O vendedor apenas disponibiliza a mercadoria em seu próprio estabelecimento (fábrica ou armazém).
Responsabilidade: O comprador assume praticamente tudo: coleta, transporte interno no país de origem, trâmites de exportação, frete internacional e seguro.
Dica: É o termo com menor obrigação para o vendedor.
2. FOB (Free on Board) – Livre a Bordo
O que é: Muito usado no transporte marítimo. O vendedor é responsável por levar a carga até o porto e colocá-la dentro do navio escolhido pelo comprador.
Transferência de Risco: O risco passa do vendedor para o comprador no momento em que a carga está "a bordo".
Custos: O vendedor paga o transporte até o porto; o comprador paga o frete internacional em diante.
3. CIF (Cost, Insurance and Freight) – Custo, Seguro e Frete
O que é: Também exclusivo para transporte marítimo/aquaviário. O vendedor paga o transporte e o seguro até o porto de destino.
Atenção: Embora o vendedor pague o seguro e o frete, o risco de dano ou perda da mercadoria passa para o comprador assim que ela é colocada no navio no porto de origem.
4. DDP (Delivered Duty Paid) – Entregue com Direitos Pagos
O que é: O oposto do EXW. O vendedor assume todas as responsabilidades.
Custos e Riscos: O vendedor paga o frete internacional, o seguro e, inclusive, os impostos de importação no país do comprador. A entrega ocorre no endereço final indicado pelo comprador.
Dica: É o termo com maior nível de obrigação para quem vende.

Pontos Fundamentais para o Estudante:

Versão Atual: A regra vigente é a Incoterms® 2020, embora contratos antigos sob a regra de 2010 ainda possam ser válidos se acordado entre as partes.

Fiscalização: Independentemente do termo escolhido, a Receita Federal sempre atuará no controle aduaneiro para fiscalizar a entrada e saída desses produtos e garantir o pagamento dos tributos devidos à União.
Logística e Burocracia: O processo de liberação dessas cargas (desembaraço) geralmente envolve o despachante aduaneiro, que lida com os sistemas governamentais como o Siscomex.

Nota Informativa: Como as definições específicas de cada sigla (EXW, FOB, etc.) não constam integralmente nos trechos das fontes fornecidas, utilizei o conhecimento padrão de comércio exterior para detalhá-las. Recomenda-se consultar o manual oficial da ICC Brasil para o estudo aprofundado de todos os 11 termos."

Cicatriz: Notado que pedir "como se fosse para um iniciante" melhora a clareza. Considerando a Nota Informativa vinda na resposta, foi incluída mais uma fonte.
##
#### Prompt avançado: Quais as principais mudanças trazidas pelo Novo Marco Cambial e como impactam exportadores e importadores?

Resposta: "O Novo Marco Cambial (Lei nº 14.286/2021), em vigor desde o final de 2022, trouxe mudanças significativas com o objetivo de modernizar, simplificar e dar mais eficiência ao mercado de câmbio brasileiro.
As principais alterações e seus impactos para exportadores e importadores, conforme as fontes, são:
1. Responsabilidade pela Classificação das Operações
A mudança mais direta para quem opera no comércio exterior é que a responsabilidade pela classificação da finalidade da operação de câmbio (o motivo do envio ou recebimento do dinheiro) passou a ser exclusivamente do cliente.
Impacto: Isso dá maior autonomia ao importador ou exportador, mas exige maior atenção ao escolher os códigos corretos. As instituições financeiras, no entanto, têm o dever de oferecer orientação e suporte técnico para auxiliar nessa classificação.
2. Simplificação para Pequenas Operações
O Banco Central estabeleceu regras simplificadas para operações de até US$ 50 mil (ou equivalente em outras moedas).
Impacto: Para exportadores e importadores que lidam com valores menores, o processo de fechamento de câmbio torna-se menos burocrático, utilizando guias de classificação mais diretas que abrangem desde a compra de mercadorias até serviços de computação e informação.
3. Inclusão de Ativos Virtuais
A nova legislação passou a contemplar o pagamento ou recebimento por mercadorias utilizando ativos virtuais (como criptomoedas).
Impacto: Abre novas possibilidades de pagamento para transações internacionais, desde que não sejam enquadradas como operações de crédito externo.
4. Internacionalização do Real e Contas de Não Residentes
O Marco Cambial facilitou o uso da moeda brasileira em transações internacionais e a movimentação em contas de não residentes em reais.
Impacto: Isso pode reduzir a necessidade de conversão constante de moedas em certas operações, facilitando a gestão financeira de empresas estrangeiras que operam com o Brasil ou vice-versa.
5. Tratamento de Bens e Serviços Digitais
As fontes detalham códigos específicos para novos modelos de negócio, como software e assinaturas digitais.
Impacto: Importadores e exportadores de tecnologia têm maior clareza sobre o que é considerado "mercadoria" (software em meio físico) e o que é "serviço" (software entregue digitalmente ou por licença de uso), evitando erros tributários e burocráticos.

Em resumo, o impacto para quem atua no comércio exterior é uma redução da burocracia estatal e um aumento da agilidade, transferindo a decisão técnica da operação para as partes envolvidas, sob a supervisão regulatória do Banco Central do Brasil."

Cicatriz: A IA trouxe exemplos práticos de impacto para as empresas.
##
## 🔑 Resumos Estruturados
Incoterms: Regras internacionais que definem responsabilidades entre comprador e vendedor.

Logística Internacional: Planejamento de transporte, armazenagem e desembaraço aduaneiro.

Câmbio: Operações financeiras que viabilizam pagamentos internacionais.

Novo Marco Cambial (Lei 14.286/2021):

Simplificação das operações cambiais.

Instituições de pagamento autorizadas a operar câmbio.

Exportadores podem manter recursos no exterior.

Limite de porte de moeda em espécie ampliado para US$ 10 mil.

Pessoas físicas podem negociar até US$ 500 de forma eventual.

Barreiras Comerciais: Tarifárias (impostos) e não tarifárias (normas técnicas, cotas).
##
## 📘 Glossário

FOB (Free on Board): Vendedor entrega a mercadoria no porto de embarque.

CIF (Cost, Insurance and Freight): Vendedor cobre custos até o porto de destino.

Drawback: Regime aduaneiro que suspende ou elimina tributos na importação de insumos usados em produtos exportados.

Dumping: Venda de produtos abaixo do preço de mercado para ganhar competitividade.

Novo Marco Cambial: Conjunto de regras modernizadas que regulam o mercado de câmbio brasileiro, vigente desde 2022.
##
## 💡 Prompts Reutilizáveis

"Explique os principais Incoterms em linguagem simples."

"Crie um quadro comparativo entre FOB e CIF."

"Liste as etapas do processo de importação no Brasil."

"Resuma os principais regimes aduaneiros especiais."

"Explique como funciona o câmbio em operações de exportação."

"Quais as mudanças do Novo Marco Cambial e seus impactos práticos?"
