# Zeus 360 Chef Comments

Construí algo bastante similar com a [GerentIA](https://gerent.app), acho que tenho alguns comentários úteis de UI/UX.

## UI/UX

- Para enfatizar a marca, eu deixaria o logo e nome da plataforma fixos no topo esquerdo, a rolagem seria no resto dos itens.
- Para ajudar o usuário a se achar na listagem de menus, seria interessante criar "famílias de abas".
  - A família da GerentIA poderia ter uma indentação também.
    ![Família de Abas](./screenshots/ui_ux/familias_de_abas.png)
  - Seria bacana também habilitar uma maneira de o usuário poder ordenar as abas e colapsar as famílias.
- Todos os negócios utilizariam todas as abas? E com todas as complexidades internas? Caso contrário, para simplificar a vida de quem utiliza a plataforma, eu recomendaria que somente o essencial viesse pré-instalado. O resto o usuário adicionaria conforme a necessidade.
- Quando colapsados, a sombra no item ativo não possui folga (_padding_).
- Adicionar um tema escuro se possível.
  - Opções de personalização de tema seriam legais também.
- Uma "Central de Comando" é algo interessante como dashboard.
  - Um amigo meu, que desenvolve uma plataforma internamente para um setor de vendas (à la [Forward Deployed Engineer](https://en.wikipedia.org/wiki/Forward_deployed_engineer)) me disse que esse painel é muito útil para motivar a equipe, e possui animações referentes a metas.
    ![Central de Comando](./screenshots/ui_ux/central_de_comando.png)
- Uma barra de pesquisa no topo esquerdo, que seja capaz de pesquisar por todos os elementos de UI seria muito útil.
  - Algo como o que se faz dentro das configurações do Android, iOS ou Windows.
  - Creio que a IA possa também fazer essa função, mas algo mais determinístico seria bom ter também.
- Um "slider" para o container de navegação também seria uma melhoria.

### Tutoriais e Documentação

- É muito útil ter vídeos tutoriais para a plataforma, no YouTube e dentro dela mesmo.
- Documentação em texto também ajuda muito.
- Claro, como estamos no início da plataforma, talvez ainda não seja a hora de criar algo assim.

## Funcionalidades

### Estoque

- Eu estava esperando uma tabela na página de estoque, especialmente porque presumo que restaurantes precisariam priorizar verificar quais produtos estão próximos da validade.

### Canais

- Adicionar o canal Google Maps, já que há gente que deixa avaliação por lá para restaurantes.
- Seria interessante ter as avaliações listadas na integração do iFood e outros serviços.

### Permissões

- Ainda não vi uma página de sistema de permissões, isto é, uma página em que se dá diferentes permissões para diferentes contas dentro da plataforma.
  - Na verdade, isso está na página de cadastros. Mas acho que o sistema não é tão granular ao ponto de existirem permissões por página.
    ![Sistema de Permissões](./screenshots/funcionalidades/permissoes.png)

## IA

- Tanto a [Blip](https://blip.ai) quanto a [Octadesk](https://octadesk.com) oferecem maneiras de se personalizar a IA.
  - Uma das mais agradáveis é a de fluxograma.
    ![Fluxograma de Personalização de IA](./screenshots/ia/fluxograma.png)
- Curioso esse nome _VeRi_, não me parece claro o motivo das maiúsculas. Mas pode ser que seja claro para quem está na área.
- A IA deu um relatório interessante quando perguntada sobre a saúde do estoque, mas não o fez com links para as páginas respectivas, o que teria sido extremamente mais prático.
- É possível criar novas conversas com a IA, mas onde posso ver o histórico e as conversas anteriores?
  - É uma interface já comum para ChatGPT, Claude, etc.
- Creio que faria mais sentido ter as configurações "VeRi e IA" na própria página de "Inteligência artificial".
  - Por que esse sistema de capitalização para títulos na plataforma? Não seria melhor "Inteligência Artificial"?
  - Além disso, não seria melhor simplesmente chamar essa página de "VeRi" para afirmar mais a marca? Ou "Veri (IA)"?

## Erros

- Erro em `Sistema -> Vendas e canais`
  ![Erro - Sistema - Vendas e Canais](./screenshots/erros/erro_sistema_vendas_e_canais.png)

## Referências

- Competidores
  - [Blip](https://blip.ai)
  - [Octadesk](https://www.octadesk.com/)
