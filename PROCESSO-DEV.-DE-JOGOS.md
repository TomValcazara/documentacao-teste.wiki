# 1) CONTEXTO INICIAL

**1.1) Proposta:**
> A proposta e análise de contexto para um novo jogo envolvem a definição das expectativas, seja individualmente ou em grupo, com o objetivo de criar um conceito sólido para o jogo. Esse processo inclui uma análise de um segmento específico do público-alvo, identificando as habilidades que serão trabalhadas, o estilo e o contexto desejados, além de determinar a tecnologia mais adequada para o desenvolvimento.

> Essa proposta geralmente é iniciada por um membro do time de gamificação ou do time científico e é discutida em uma reunião inicial (daily) com o restante da equipe.

**1.2) Ambiente de compartilhamento do projeto:**
> Etapa destinada à criação da pasta de compartilhamento interno do projeto na nuvem (Google Drive), com a respectiva estrutura e documentos modelo:
> Nome do Projeto (Pasta)
> Ficha Técnica (Documento Modelo)
> GDD (Documento Modelo)

***

# 2) GAME DESIGN DOCUMENT - GDD
> Elaboração e aprovação do Game Design Document (GDD): Este documento tem como objetivo detalhar as diretrizes de desenvolvimento, científicas e técnicas, funcionando como um guia essencial para todas as etapas subsequentes da criação de jogos.

**2.1) Desenvolvimento do GDD Inicial**
> Reunião para a elaboração do GDD inicial: Nesta reunião, será realizado o detalhamento das mecânicas, enredo, personagens, níveis, interface de usuário, arte, sons, wireframes e outros pilares essenciais para o desenvolvimento do jogo, conforme o modelo vigente do GDD.

**2.2) Apresentação do GDD Inicial:**
> Reunião entre os times científico e de gamificação, onde serão apresentados todos os pontos do GDD Inicial, recolhido feedbacks para implementações de novas demandas ou correções no GDD.

**2.3) Homologação do GDD:**
> Etapa de aprovação do GDD com as novas implementações e correções coletadas após a apresentação do GDD Inicial.
> Esta etapa pode ser cíclica, envolvendo várias requisições e correções, até que o GDD esteja em conformidade com as expectativas de todos os times e seja homologado como o guia definitivo para o desenvolvimento do jogo.

***

# 3) BANCO DE INFORMAÇÕES TÉCNICO-CIENTÍFICO
> Esta etapa pode ser desnecessária, dependendo das necessidades do jogo. No entanto, quando necessária, todos os arquivos devem ser armazenados na pasta de compartilhamento interno do projeto na nuvem (Google Drive).

> A elaboração do banco de dados que alimentará os desafios do jogo pode incluir arquivos sonoros ou apenas textos estruturados.

***

# 4) DESENVOLVIMENTO DO PROTÓTIPO
**4.1) Repositório para controle de versionamento:**
> Criação do ambiente de versionamento (GitHub) na conta “probrain-next”.
> Confirmar com o Victor como esta etapa será implementada, e se ela realmente existirá pelo (GitHub Releases).

> **4.1.1) Repositório:**
> > Nome do repositório: nomedogit_tipo_plataforma_nomedojogo

> > Sendo:
> > * Nome do GIT: neuron
> > * Tipos: comics, jogo, áudio, vr, lite
> > * Plataforma: godot, unreal, construct2, flash
> > * Exemplo: neuron_comics_godot_detetive

> **4.1.2) Branch de Protótipo:**
> > Branch destinada a receber o projeto padrão para servir como base do desenvolvimento inicial do jogo.
> > Nome da branch: Prototype
> > Pastas:
> > * Project (Código do Projeto Padrão)
> > * Images (Armazenamento de qualquer asset gráfico criado ou manipulado)
> > * Licenses (Armazenamento de licenças utilizadas para registro legal, tais como licenças tipográficas, de direito de sons e imagens)
> > * Sounds (Armazenamento de qualquer conteúdo sonoro utilizado)

> **4.1.3) Fluxo de Branches:**

> > **Feats:**

> > > Destinada para ser utilizada no desenvolvimento do projeto, ou em todo e qualquer nova funcionalidade a ser implementada, ao final da etapa emitirá um Pool Request para a branch “Dev”.

> > > Exemplo de nome da branch: feat/new-character | feat/version1.

> > **Fixes:**

> > > Destinada para ser utilizada na manutenção de problemas na funcionalidade do jogo, ou na inconsistência do código fonte, ao final da etapa emitirá um Pool Request para a branch “Dev”.

> > > Exemplo de nome da branch: fix/gray-button

> > **Dev:**

> > > Destinada a receber o código fonte de “Feats” e “Fixes”, sendo o HUB  de conexão do código das partes que trabalharam no projeto. Esta etapa possui como requisito o “code review” por um segundo integrante da equipe, que não seja o responsável original pela tarefa.

> > **Release:**

> > > Destinada a receber o código concluído, e testado.

> > > Exemplo da descrição da branch: Build Version: 1.2

**4.2) Desenvolvimento do Protótipo:**
> Elaboração do primeiro protótipo jogável, sem a necessidade de artes, efeitos, ou outros detalhes desnecessários para os testes da capacidade do jogo.

**4.3) Análise clínica:**
> Etapa destinada a testes do protótipo pelo time científico com pacientes, e testes de qualidade pelo time de gamificação, com o intuito de recolher feedbacks e melhorias para o jogo.

**4.4) Homologação do Protótipo Jogável:**
> Com o protótipo devidamente analisado o mesmo será aprovado pelos times para dar continuidade ao seu desenvolvimento.

***

# 5) ASSETS DO JOGO
> Elaboração dos assets do jogo, tais como personagens, telas, botões, tipografias e demais necessidades.

**5.1) Criação e edição:**
> * a) Peças gráficas:
> > As peças gráficas criadas serão sempre sincronizadas com o seu respectivo repositório (GitHub). Para arquivos grandes será utilizado o GIT LFS.
> * b) Edição de áudios:
> > Os áudios criados serão sempre sincronizados com o seu respectivo repositório (GitHub).
> > c) Licenças:
> * As licenças de assets externos serão sempre sincronizados com o seu respectivo repositório (GitHub).

**5.2) Homologação dos elementos:**
> Com as ilustrações, áudios, e licenças devidamente analisadas, as mesmas serão aprovadas pelos times para dar continuidade ao desenvolvimento do projeto.

***

# 6) DESENVOLVIMENTO DO PROJETO
> Estruturação lógica do jogo com a junção do protótipo e seus respectivos assets.

**6.1) Programação:**
> Etapa dedicada à implementação de ilustrações, áudios, efeitos sonoros e visuais, assim como às demandas de programação necessárias para integrar todas as telas do jogo. Esta fase pode ser cíclica, com base nos resultados dos testes do jogo.

**6.2) Revisão de textos:**
> Etapa de correção e elaboração de novos textos necessários para o jogo.

**6.3) Testes:**
> **a) Testes de QA:**

> > Testes focados na identificação de problemas técnicos no jogo (bugs), além de inconsistências no código-fonte que possam causar erros ou comportamentos inesperados, comprometendo a funcionalidade fluida do jogo.

> **b) Testes clínicos:**

> > Análise realizada pelo time científico, incluindo estudo de público-alvo, pesquisa de satisfação e coleta de feedbacks sobre usabilidade.

***

# 7) CONTEÚDOS DA PLATAFORMA
> Etapa destinada à criação dos conteúdos que serão utilizados na plataforma de lançamento.

> **a) Ficha Técnica:**

> > Levantamento e formatação dos dados técnico-científicos do jogo e seus textos informativos. Assim como as suas propriedades que serão alimentadas na plataforma final.

> **b) Elementos Gráficos Complementares:**

> > b.1 ) Ambiente de rewards

> > > Criação de elementos gráficos para possíveis conteúdos extras para a Loja do Afinando (Sistema monetário interno da plataforma).

> > b.2 ) Ambiente de Achievements

> > > Medalhas aplicáveis ao novo jogo, ou a grupo de jogos.

> > b.3 ) Banner de lançamento

> > > Arte do Banner de divulgação interno da plataforma.

***

# 8) PREPARAÇÃO DO AMBIENTE DE HOMOLOGAÇÃO
> Etapa destinada para a configuração do jogo em ambiente de testes controlado.
> * a) Estruturação de dados de Jogos:
> > > Alimentação da estrutura de dados dos jogos em formato JavaScript Object Notation (JSON), facilitando a transmissão simplificada de dados entre aplicações web. Esses dados são fornecidos pela Ficha Técnica previamente construída.
> * b) Estruturação de dados de Medalhas:
> > > Alimentação da estrutura de dados das Medalhas em formato JavaScript Object Notation (JSON), facilitando a transmissão simplificada de dados entre aplicações web. Esses dados são fornecidos pela Ficha Técnica previamente construída.
> * c) Transferência de arquivos:
> > > Os arquivos do jogo, incluindo imagens, ficha técnica, JSONs, banners, medalhas e outros elementos relacionados, serão armazenados nos servidores do ambiente de homologação.

***
		
# 9) HOMOLOGAÇÃO DO JOGO:
> Etapa destinada para a homologação do jogo no ambiente de testes controlado. O jogo deverá receber a aprovação pelo time de QA, e do time técnico-científico para prosseguir.

> * a) Homologação de QA:
> > > Testes finais de comportamento do jogo dentro do ambiente de homologação da plataforma, como medalhas, banners de lançamento, e salvamento de dados.
> * b) Homologação técnica-científica:
> > > Verificação final da estrutura de textos informativos no ambiente de homologação.

***

# 10) CAMPANHA DE MARKETING
> O time de marketing será notificado sobre a homologação do jogo para que seja planejado a data do seu lançamento e campanhas de divulgação.

***

# 11) LANÇAMENTO
> Etapa de conclusão do ciclo de criação do jogo, onde o mesmo é liberado em ambiente de produção. Onde seguirá sendo monitorado para possíveis futuras melhorias e manutenção quando necessário a partir de outros ciclos de processos.

***

# FLUXOGRAMA
[LINK GDRIVE](https://drive.google.com/file/d/1gCAWpNTxZTDk7SuzvN79HtJ284UQDnv2/view?usp=drive_link)

