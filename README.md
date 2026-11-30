# Zeus 360 Chef - Comentários

Comentários sobre a plataforma _Zeus 360 Chef_.

Construí algo bastante similar com a [GerentIA](https://gerent.app), acho que tenho alguns comentários úteis de UI/UX.

## Resumo

A plataforma é bem mais completa do que parece à primeira vista: a página "Hoje", o catálogo de relatórios e as respostas da VeRi são pontos fortes. As duas melhorias que eu priorizaria:

1. **Navegação e simplicidade.** Funcionalidades provavelmente recorrentes ficaram escondidas em submenus, como Equipe e Cardápio dentro de Cadastros, enquanto a barra lateral tem 20 itens e, numa tela de notebook, os últimos ficam fora da vista. Agrupar as páginas em famílias colapsáveis e mostrar só os módulos que cada loja usa simplificaria bastante. Na mesma linha, termos internos (chaves de configuração, IDs, códigos em inglês) deveriam ficar fora da vista de quem usa.
2. **Personalização da VeRi.** As configurações da IA estão espalhadas entre "Inteligência artificial", "Sistema → VeRi e IA" e "Autorizações do assistente". Eu juntaria tudo numa página da VeRi, com um editor em fluxograma (um para atendimento, outro para administração) e regras de segurança.

Como próximo passo, seria valioso passar alguns dias em restaurantes acompanhando o uso real, por exemplo num horário de pico, para ver quais telas a cozinha, o salão e a gerência realmente usam.

## Índice

- [Zeus 360 Chef - Comentários](#zeus-360-chef---comentários)
  - [Resumo](#resumo)
  - [Índice](#índice)
  - [1. UI/UX](#1-uiux)
    - [1.1. Barra de Navegação](#11-barra-de-navegação)
    - [1.2. Notificações](#12-notificações)
    - [1.3. Tutoriais e Documentação](#13-tutoriais-e-documentação)
  - [2. Funcionalidades](#2-funcionalidades)
    - [2.1. Equipe](#21-equipe)
    - [2.2. Estoque](#22-estoque)
    - [2.3. Canais](#23-canais)
    - [2.4. Permissões](#24-permissões)
  - [3. IA](#3-ia)
  - [4. Erros](#4-erros)
  - [5. Referências](#5-referências)

## 1. UI/UX

- Todos os negócios utilizariam todas as abas? E com todas as complexidades internas? Caso contrário, para simplificar a vida de quem utiliza a plataforma, eu recomendaria que somente o essencial viesse pré-instalado. O resto o usuário adicionaria conforme a necessidade.
- Adicionar um tema escuro se possível.
  - Opções de personalização de tema seriam legais também.
- Uma "Central de Comando" é algo interessante como dashboard.
  - Um amigo meu, que desenvolve uma plataforma internamente para um setor de vendas (à la [Forward Deployed Engineer](https://en.wikipedia.org/wiki/Forward_deployed_engineer)) me disse que esse painel é muito útil para motivar a equipe, e possui animações referentes a metas. Abaixo, um exemplo da nossa plataforma, que é na verdade bastante simplório, precisando de muitas melhorias.
    ![Central de Comando](./screenshots/ui_ux/central_de_comando.png)
- A URL está com os caminhos em inglês.
- Poderíamos também melhorar as pré-visualizações OG.
- Há opções de cardápio em inglês.
- Seria interessante ter opções de traduzir a plataforma para inglês e espanhol, especialmente pois há imigrantes latinos que podem acabar usando a plataforma.
- A tela de login possui subtítulo em inglês.
- O título da aba está fixo como "Zeus 360 Chef — KDS". Como o espaço horizontal de abas é limitado, eu sugiro que este formato é mais útil na verdade: "_página_ - Zeus 360 Chef".
- O layout do cabeçalho da página de "Canais" é o único com design diferente.
- O ícone da página de pedidos é uma "casa".
- Não sei quais são os jargões de administração de cozinha, mas eu preferiria chamar "KDS" de "Cozinha" simplesmente.
  - E talvez seja melhor mover o cadastro de recursos da cozinha (e.g. facas, pratos, etc.) nessa área.
- Assim como selecionamos negócios, talvez tenhamos que selecionar a sede em questão. Caso contrário, não fica claro como lidar com a equipe por exemplo, já que isso é determinado por estabelecimento físico.
  - Com localização especificada, é possível trabalhar com os dados disponíveis no Google Maps por exemplo, o que pode ajudar a monitorar a atividade na região.

### 1.1. Barra de Navegação

- Para enfatizar a marca, eu deixaria o logo e nome da plataforma fixos no topo esquerdo, a rolagem seria no resto dos itens.
- Para ajudar o usuário a se achar na listagem de menus, seria interessante criar "famílias de abas".
  - A família páginas agrupadas da GerentIA poderia ter uma indentação também.
    <br><img src="./screenshots/ui_ux/familias_de_abas.png" alt="Família de Abas" width="200">
  - Seria bacana também habilitar uma maneira de o usuário poder ordenar as abas e colapsar as famílias.
- Quando colapsados, a sombra no item ativo não possui folga (_padding_).
- Uma barra de pesquisa no topo esquerdo, que seja capaz de pesquisar por todos os elementos de UI seria muito útil.
  - Algo como o que se faz dentro das configurações do Android, iOS ou Windows.
  - Creio que a IA possa também fazer essa função, mas algo mais determinístico seria bom ter também.
- Um "slider" para o container de navegação também seria uma melhoria.
- Desabilitar scroll para baixo e para cima na página depois de scroll máximo na aba de navegação.
- O cardápio não mereceria uma página própria? Com o sistema de famílias e colapso de famílias, uma página a mais seria mais utilidade sem muito acúmulo na barra de navegação.
  - Parece-me estranha a miscelânea de itens dentro da página de cadastros, muita diversidade para uma mesma página.
- Quando a página é atualizada, a aba não entra focada na página atual.

### 1.2. Notificações

- Visualmente, especialmente para uma maior consistência quando a aba de navegação é colapsada, eu preferiria o número pequeno no canto inferior-direito do ícone.
- Um sininho adicional no cartão superior, ao lado da conta, com todas as notificações, também seria útil como maneira alternativa de se lidar com elas.
  - Além disso, é bom ter um histórico de notificações em algum lugar. Pode ser crucial para se resolver conflitos entre funcionários com mesmas responsabilidades e diferentes contas na plataforma.

### 1.3. Tutoriais e Documentação

- É muito útil ter vídeos tutoriais para a plataforma, no YouTube e dentro dela mesmo.
- Documentação em texto também ajuda muito.
- Claro, como estamos no início da plataforma, talvez ainda não seja a hora de criar algo assim.

## 2. Funcionalidades

### 2.1. Equipe

- Dentro de um restaurante, gerenciar a equipe é um dos maiores desafios, creio. Nesse sentido, eu proporia pelo menos uma página separada, no mínimo para se administrar os turnos de cada pessoa.
  - Com uma boa diagramação aqui, a IA também poderia ter mais informações para administrar o negócio. Uma página de fluxograma ajudaria bastante.
  - Há páginas de equipe na verdade, mas elas acho que merecem páginas separadas.

### 2.2. Estoque

- Eu estava esperando uma tabela na página de estoque, especialmente porque presumo que restaurantes precisariam priorizar verificar quais produtos estão próximos da validade.
  - Essa tabela está atrás "Operações -> Inventário". Os produtos não são clicáveis por enquanto. E data de validade não é uma coluna padrão.

### 2.3. Canais

- Adicionar o canal Google Maps, já que há gente que deixa avaliação por lá para restaurantes.
- Seria interessante ter as avaliações listadas na integração do iFood e outros serviços.

### 2.4. Permissões

- Ainda não vi uma página de sistema de permissões, isto é, uma página em que se dá diferentes permissões para diferentes contas dentro da plataforma.
  - Na verdade, isso está na página de cadastros. Mas acho que o sistema não é tão granular ao ponto de existirem permissões por página.
    ![Sistema de Permissões](./screenshots/funcionalidades/permissoes.png)

## 3. IA

- Tanto a [Blip](https://blip.ai) quanto a [Octadesk](https://octadesk.com) oferecem maneiras de se personalizar a IA.
  - Uma das mais agradáveis é a de fluxograma.
    ![Fluxograma de Personalização de IA](./screenshots/ia/fluxograma.png)
  - O foco tanto da Blip quanto da Octadesk é o atendimento ao cliente final, o que é parte do Zeus 360 Chef. Mas, já que o foco do Z3C é muito mais administrativo, poderíamos ter dois fluxogramas, um para atendimento e outro para administração.
- Curioso esse nome _VeRi_, não me parece claro o motivo das maiúsculas. Mas pode ser que seja claro para quem está na área.
- A IA deu um relatório interessante quando perguntada sobre a saúde do estoque, mas não o fez com links para as páginas respectivas, o que teria sido extremamente mais prático.
- É possível criar novas conversas com a IA, mas onde posso ver o histórico e as conversas anteriores?
  - É uma interface já comum para ChatGPT, Claude, etc.
- Creio que faria mais sentido ter as configurações "VeRi e IA" na própria página de "Inteligência artificial".
  - Por que esse sistema de capitalização para títulos na plataforma? Não seria melhor "Inteligência Artificial"?
  - Além disso, não seria melhor simplesmente chamar essa página de "VeRi" para afirmar mais a marca? Ou "Veri (IA)"?
- Seria provavelmente essencial ter-se uma página para especificações adicionais de segurança para a IA, seja por texto ou fluxograma.
- Habilitar "Markdown" nos campos descritivos e de mensagem de IA.
- O painel de pedidos me parece ser uma funcionalidade em tempo real que poderia ser monitorada constantemente pela IA, com notificações ao gerente.
- Adicionar data de envio de mensagem nas conversas com a VeRi.
- Não sei até que ponto vocês gostariam de integrar o WhatsApp, mas posso ajudar com a experiência que tive com a GerentIA.

## 4. Erros

- Erro em `Sistema -> Vendas e canais`
  ![Erro - Sistema - Vendas e Canais](./screenshots/erros/erro_sistema_vendas_e_canais.png)

## 5. Referências

- Competidores
  - [Blip](https://blip.ai)
  - [Octadesk](https://www.octadesk.com/)
