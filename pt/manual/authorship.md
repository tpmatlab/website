---
title: <i class="fa-solid fa-file-signature title-fa"></i>Política de autoria
---

<div class="lead">

Atualmente, não há assunto mais importante na ciência do que **autoria**. Esta
página resume a nossa forma de **definir a autoria** nos trabalhos
científicos do grupo além da **política de uso de LLMs**.

</div>

# Princípios de autoria
- A definição dos autores dos trabalhos deve ser planejada **desde o início do
  trabalho** considerando os papéis presentes no
  [**CRediT**](https://credit.niso.org) e a contribuição de cada membro do
  grupo;
- Propostas de **modificações na autoria** devem ser discutidas com todos os
  coautores do trabalho **antes de serem implementadas**;
- Compartilhamento de ideias e/ou informações gerais entre os membros do grupo
  **não implica coautoria**;
- Contribuições concretas que **resultam em autoria** incluem: **desenvolvimento
  de códigos**, **realização de experimentos** e **resolução de problemas**;
- **Todos os coautores** devem contribuir com a **escrita de texto**, seja na
  etapa de redação ou na revisão;
- Projetos externos já desenvolvidos pelos membros **não necessitam** de
  inclusão automática de nenhum dos membros do TPMaT nas publicações
  resultantes;
- Se os recursos do laboratório forem utilizados nesses projetos externos, é
  recomendável adicionar tal informação na **seção de agradecimentos** do
  trabalho, citando também todos os financiamentos que permitiram a realização
  do mesmo;
- Mantenha o Murilo **ciente dos projetos externos** de maneira geral.

# Divulgação de autoria
A fim de manter a autoria transparente nos códigos do grupo, **todos os
repositórios** devem conter um arquivo `AUTHORS.md` com a lista de autores do
projeto. Este arquivo deve conter i) o nome completo do autor, ii) sua afiliação
e iii) seu ORCID. Além disso, **em cada arquivo de código-fonte**, comentários
devem ser adicionados no  início do arquivo com o nome do autor. Caso o arquivo
seja **modificado por outro autor**, este deve adicionar seu nome no mesmo
comentário.

Essas informações também serão utilizadas para atribuição de autoria nos
repositórios do grupo do [**Zenodo**](https://zenodo.org/communities/tpmat/). A
ordem de autoria nos códigos, repositórios e trabalhos científicos será definida
**caso a caso**.

# Uso de LLMs
Para além dos desafios de autoria entre os humanos envolvidos em determinados
projetos, o advento das LLMs (_Large Language Models_, também conhecidas como
IA) trouxe novos problemas para a atribuição transparente de autoria, além das
questões de _propriedade intelectual_, _de formação acadêmica_, _questões
éticas_, _ambientais_ e _políticas_ envolvidas no **desenvolvimento** e no
**uso** dessas ferramentas. 

## Nossa posição
No TPMaT, encaramos estas ferramentas como [sistemas sociotécnicos, não neutros](https://portal.pucrs.br/wp-content/uploads/2026/12/2026_12_18-pucrs-01-guia_ia_ensino_pesquisa-v01.pdf).
Ou seja, são ferramentas com vieses e produtos de um contexto social complexo.
Além disso, elas são **caras** e podem **gerar dependência** e **inibir a
evolução de habilidades**. Por esse motivo, o uso de LLMs deve ser feito de
forma **transparente** e, sobretudo, **consciente**.

## Sobre os custos
Os custos dessas ferramentas são gigantescos: **são ambientais** - decorrentes
do consumo de energia para treinamento dos modelos; **de propriedade
intelectual** - devido ao uso de produções humanas para treinamento; **de
concentração de poder** - já que apenas um pequeno número de empresas detém os
modelos mais avançados, e **de dependência** - pois usuários dessas ferramentas
podem perder sua capacidade de resolver problemas por conta própria.

Devemos encarar que tais ferramentas são atalhos, **momentaneamente
disponíveis**, mas que podem ser facilmente retirados por essas empresas, seja
por questões de _custo_, de _estratégia_ ou _geopolítica_. Para tanto, o
conceito de [_"**intellectual
debt**"_](https://www.noemamag.com/intellectual-debt-after-generative-ai/) pode
ajudar a entender o que o uso de tais ferramentas representa no longo prazo. A
ideia é que qualquer ferramenta que você utiliza sem seu **total entendimento de
seu funcionamento**, gera uma "**dívida intelectual**" que você terá que pagar
eventualmente no futuro.

Aqui, não estamos nos referindo ao entendimento da própria LLM (o que é
simplesmente inconcebível), mas sim ao entendimento dos códigos feitos com
total ou parcial auxílio das LLMs, que podem gerar rapidamente enormes "dívidas
intelectuais".

Esse "_pagamento_" precisa ocorrer quando a ferramenta não consegue atender às
suas necessidades, ou quando surge um resultado inesperado, ou simplesmente
quando tal ferramenta "**quebra**" ou não estiver mais disponível. Esse último
cenário é bastante provável, especialmente considerando que a maioria das
empresas que fornecem as LLMs opera em modelo de negócio baseado em
assinaturas, e que essas empresas estão por vários anos fechando no vermelho,
levando a aumentos constantes nos preços dos tokens (a unidade de medida do uso
destas ferramentas).

**Assim, é crucial evitar a dependência dessas ferramentas e usá-las com
responsabilidade!**

<div class="callout">

**Regularmente teste a sua dependência:**
Uma forma rápida de testar o quanto sua atividade intelectual depende destas
ferramentas é tentar trabalhar durante um período com o computador no **modo
avião**. Se você _não conseguir realizar as suas atividades_ sem essas
ferramentas, é um sinal de que você precisa se  apropriar do entendimento do que
está fazendo e **reduzir a sua dívida intelectual**.

</div>


# Na pesquisa
Usar ou não LLMs é escolha de cada membro do TPMaT, sempre seguindo as [normas
existentes da
CAPES](https://www.gov.br/capes/pt-br/assuntos/noticias/capes-publica-portaria-com-diretrizes-para-o-uso-da-inteligencia-artificial-na-pos-graduacao-e-em-pesquisas)
e eventuais normas definidas pelo **PPGCEM** e pela **UFSCar**. É importante
deixar de lado qualquer tentativa de _antropomorfização_ das LLMs - nenhuma "IA"
é autora e todo e qualquer resultado gerado por uma LLM será **responsabilidade
do pesquisador que realizou o _prompt_**. Nos nossos códigos, seguimos o
protocolo desenvolvido por nós, chamado de
[**POSSE**](https://github.com/MuriloHMoreira/POSSE), que registra a **origem**
de cada arquivo e qual o seu "**nível de posse**" (i.e. nível de revisão) por um
ser humano.

O objetivo é que _qualquer pesquisador_ (independente de seu nível de
experiência) seja capaz de **explicar detalhadamente cada código
gerado/modificado por LLMs** e só a partir desse momento é que o código tem
**lastro de autoria** - ou seja, o pesquisador se apropriou da lógica do código
e é capaz de o _interpretar_ e o _aprimorar_. 

Nos textos, o uso de LLMs deve **sempre** ser declarado de **forma
transparente**, incluindo informações sobre qual ferramenta foi  utilizada, sua
versão, e a finalidade. Material sigiloso ou de terceiros **sem permissão
explícita** não pode fazer parte de prompts, nem ser inseridos em ferramentas
de LLMs **de qualquer natureza**.

Os alunos, **principalmente os ICs**, são incentivados a primeiro tentar
resolver os problemas por conta própria, antes de recorrer a ferramentas de
LLMs. Conforme proposto pelo 
[Dr. Altay de Souza](https://revistapesquisa.fapesp.br/curtir-o-caminho/) no
contexto de provas matemáticas obtidas por LLMs, elas podem ser consideradas
como uma espécie de bondinho, que te levam de maneira rápida ao objetivo final,
porém, não devemos esquecer "_só quem subiu a trilha sabe o que o cume
de fato representa_" 

Além disso, é proposto que os alunos sempre compartilhem suas conversas com LLMs
com o Murilo e os demais colegas do grupo para troca de **dicas** e
**orientações**.

Por fim, a posição dos **colaboradores externos** é **sempre priorizada**,
assim, se em seu projeto, qualquer pesquisador coautor se opor ao uso de
ferramentas de LLMs, o seu uso não é permitido dentro daquele projeto.

No TPMaT, usar ou não LLMs é uma **escolha de cada membro**, e recusá-las é tão
legítimo quanto adotá-las e _não representa desvantagem_. Porém, quem usa
**tenta primeiro por conta própria**, e **quando necessário**, faz o uso de
**forma consciente**, **respeitando as normas vigentes**, **conferindo o
resultado** e **respondendo por ele**. Toda vez que usa, também declara qual
ferramenta, a sua versão e a finalidade. Declarar o uso de LLMs não apaga os
seus pesados custos, mas permite que conversemos sobre eles com honestidade.


## Algumas referências sobre o tema

1. CAPES (2026). Portaria nº 494, de 10 de dezembro de 2026: diretrizes para o
   uso de inteligência artificial na pós-graduação e em pesquisas.
   [Notícia](https://www.gov.br/capes/pt-br/assuntos/noticias/capes-publica-portaria-com-diretrizes-para-o-uso-da-inteligencia-artificial-na-pos-graduacao-e-em-pesquisas)
   e [texto completo](https://www.gov.br/capes/pt-br/centrais-de-conteudo/documentos/portaria-ia-capes.pdf/@@display-file/file).
2. PUCRS (2026). _Guia Institucional de Inteligência Artificial da PUCRS para
   Ensino e Pesquisa_, versão 1.0.
   [PDF](https://portal.pucrs.br/wp-content/uploads/2026/12/2026_12_18-pucrs-01-guia_ia_ensino_pesquisa-v01.pdf)
   e [todos os guias](https://portal.pucrs.br/sobre-a-pucrs/guias-de-inteligencia-artificial/).
3. Nassi-Calò, L. (2026). _Avaliação por pares realizada por IA supera as
   melhores feitas por humanos_. SciELO em Perspectiva.
   [Link](https://blog.scielo.org/blog/2026/12/07/avaliacao-por-pares-realizada-por-ia-supera-as-melhores-feitas-por-humanos/).
   Discute King, G. e Worthington, S. (2026), _AI Article Reviews Dominate Human
   Peer Reviews at Their Best: Evidence and Policy Choices_ (artigo ainda sem
   revisão por pares).
4. O'Sullivan, J. (2026). _Intellectual Debt After Generative AI_. Noema (em
   inglês). [Link](https://www.noemamag.com/intellectual-debt-after-generative-ai/).
5. Alves, G. (2026). _Curtir o caminho_. Pesquisa FAPESP, edição 368.
   [Link](https://revistapesquisa.fapesp.br/curtir-o-caminho/).
6. Hufkens, K. (2024). _Good AI, bad AI_ (em inglês).
   [Link](https://khufkens.com/posts/good-AI-bad-AI/).

