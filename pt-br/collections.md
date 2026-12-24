# Coleções

Uma “coleção” é um grupo de “itens” que compartilham um mesmo conjunto de metadados. Cada item enviado para seu repositório digital pertencerá a uma única “coleção”.

> Por exemplo: você pode ter uma “coleção” de “pinturas” com metadados como “Título”, “Autor”, “País”, “Técnica”, e etc., e, outra “coleção” para “filmes”, com metadados “Título”, “Diretor”, “País”, “Duração” e “Gênero”.

Para cada “coleção” você pode configurar um conjunto diferente de metadados, entretanto, eles podem compartilhar taxonomias em comum, o que significa, por exemplo, que você pode navegar por itens de um “País” e obter resultados de “pinturas” e de “filmes” nos resultados.

> [!TIP] Consulte a seção [Taxonomias](#taxonomias) para saber mais



## Criar Coleções

1. Acesse o “Painel de Controle” do *WordPress*;

   ![Tela de login do WordPress, com os campos para acesso](\_assets\images\050.png)

2. Na barra lateral esquerda, clique em *Tainacan*;

   ![Acesse o painel de controle do WordPress e selecione Tainacan no menu lateral](\_assets\images\abrir-tainacan.png)

3. Clique em “Nova coleção” no cartão “Coleções”;

   ![Tela do Tainacan destacando o botão usado para criar uma nova coleção](\_assets\images\nova-colecao.png)

  4. Nomeie a “coleção” no campo “Nome”;

     ![Digite o nome da coleção no campo Nome](\_assets\images\nomeando-colecao.png)

  5. Defina seu status entre "publicado", "privado", ou "pendente". O status da “coleção” define a visibilidade dos seus itens. Veja a seguir:

     ○ **“Publicado”**: “coleções” definidas como “publicado”, podem ser acessadas pelo público com acesso ao site assim que criadas;

     ○ **“Privado”**: “coleções” com o status de “privado”, aparecem apenas para seu criador e usuários registrados do seu WordPress que estão com a permissão padrão configurada. Você pode definir quem pode acessar as “coleções privadas” em Permissões de Usuários;

     ○ **“Pendente”**: “coleções” com o status “pendente” serão visualizadas por usuários com permissão de acesso ao painel administrativo do Tainacan (por exemplo: “editores”, “moderadores” e “administradores”). Consulte Permissões de Usuários para saber mais.

     ![Campo de status da coleção, onde é possível escolher entre publicado, privado ou pendente](\_assets\images\status-da-colecao.png)

6. Defina uma “miniatura” e uma “imagem do cabeçalho” com imagens que representem o conteúdo que fará parte dessa “coleção”:

   ○ A “imagem de miniatura” representará a “coleção” em diferentes ambientes no plugin e no tema do repositório (assim como a foto de um perfil no Facebook);

   ![Escolha imagens para a miniatura e o cabeçalho que melhor representem o tema ou os itens da coleção](\_assets\images\cabecalho-miniatura-da-colecao.png)

   ○ A “imagem do cabeçalho”, aparece na visualização da “coleção”, dependendo das configurações e do layout adotado. O tema padrão do Tainacan exibe a “imagem do cabeçalho” na “página da coleção”.

   ![Tela da coleção com imagens inseridas nos campos de miniatura e de cabeçalho](\_assets\images\imagens-da-colecao.png)

7. Habilite a página de capa e adicione a URL específica caso esteja criando uma página com layout personalizado para exibir sua “coleção”. Essa configuração é opcional;

8. Insira uma descrição sobre o conteúdo que fará parte desta “coleção”;

   ![Campo de descrição da coleção, destinado ao resumo do conteúdo que ela reúne](\_assets\images\descricao-da-colecao.png)

9. Selecione um ou mais “modos de visualização” disponíveis no tema para a navegação na visualização da “coleção”;

   > Nota: Apenas os modos selecionados ficam disponíveis para “visualização da coleção”.

   ![Selecione um ou mais modos de visualização disponíveis no tema para exibir a coleção](\_assets\images\modos-de-visualizacao-da-colecao.png)

10. Defina um “modo de visualização padrão” para sua “coleção”. Você pode selecionar entre aqueles definidos no passo 9;

    ![Defina um modo de visualização padrão para a coleção. Escolha entre os modos configurados na etapa anterior](\_assets\images\padrao-modo-visualizacao-da-colecao.png)

11. Selecione se deseja “Permitir Comentários” na “coleção”. Os comentários podem ser geridos na seção de comentários do painel do WordPress. Saiba sobre o gerenciamento de comentários na documentação do WordPress; 

    ![Selecione se deseja permitir comentários na coleção](\_assets\images\comentarios-na-colecao.png)

12. O campo “Slug” permite alterar a URL desta “coleção”. Por padrão, ela é criada a partir do nome da “coleção”, mas pode ser alterada neste campo;

    ![O campo Slug permite alterar a URL da coleção](\_assets\images\slug-da-colecao.png)

    > Nota: O formulário da “coleção” também tem a seção “Opções do formulário de edição de item”. Nela ficam, entre outras: os “Tipos de documento habilitados” (Arquivo, URL, Texto simples); a opção “Edição de conteúdo do documento” (a partir da versão 1.2, veja [Inserir e editar arquivos](/pt-br/inserir-e-editar-arquivos.md)); e, a partir da versão 0.21.12, as opções “Permitir mudar o slug do item”, “Permitir mudar o autor do item” e “Permitir habilitar comentários nos itens”, que fazem aparecer nos “itens” a área de publicação, cujo nome pode ser trocado em “Rótulo da área de publicação”. A partir da versão 1.5, a opção “Exigir documento” impede que um “item” seja publicado sem documento (ele ainda pode ser salvo como “rascunho”). Essa regra vale também para o bloco de Submissão de Itens. Consulte Itens para saber mais.

13. Clique em “Salvar e ir para Metadados” para acessar a configuração de metadados desta “coleção”. Consulte Metadados para saber mais;

    ![Botão “Salvar e ir para Metadados”, que leva à configuração de metadados da coleção](\_assets\images\salvando-colecao.png)

14. Ou

15. Clique em “Salvar e ir para Filtros” para acessar a configuração de filtros desta “coleção”. Consulte Filtros para saber mais; 

    ![Botão “Salvar e ir para Filtros”, que leva à configuração de filtros da coleção](\_assets\images\salvando-colecao-2.png)

16. Clique em “Concluir” para terminar a configuração desta nova “coleção”. ![Botão “Concluir”, que finaliza a configuração da nova coleção](\_assets\images\salvando-colecao-3.png)

## Editar Coleções
1. Acesse o painel de controle do *WordPress*;

   ![Tela de login do WordPress, com os campos para acesso](\_assets\images\050.png)

2. Na barra lateral esquerda, clique em “Tainacan”;

   ![Acesse o painel de controle do WordPress e selecione Tainacan no menu lateral](\_assets\images\abrir-tainacan.png)

3. Clique em "Lista de coleções" para ver todas as coleções do seu repositório;

   ![Botão “Lista de coleções”, que você pode selecionar no menu lateral do Tainacan ou no cartão “Coleções” para acessar a lista de coleções](\_assets\images\lista-de-colecoes.png)

4. Na seção "Lista de coleções" clique no "ícone engrenagem" à direita para editar a "coleção" desejada.

   ![Selecione o "ícone de engrenagem" para editar a coleção desejada](\_assets\images\editar-colecao.png)

## Excluir Coleções

1. Acesse o painel de controle do *WordPress*;

   ![Tela de login do WordPress, com os campos para acesso](\_assets\images\050.png)

2. Na barra lateral esquerda, clique em *Tainacan*;

   ![Acesse o painel de controle do WordPress e selecione Tainacan no menu lateral](\_assets\images\abrir-tainacan.png)

3. Clique em "Lista de coleções" para ver todas as coleções do seu repositório;

   ![Botão “Lista de coleções”, que você pode selecionar no menu lateral do Tainacan ou no cartão “Coleções” para acessar a lista de coleções](\_assets\images\lista-de-colecoes.png)

4. Na listagem de coleções, clique no “ícone de lixeira” para excluir a coleção desejada;

   ![Selecione o "ícone de lixeira" para excluir a coleção desejada](\_assets\images\excluir-colecao.png)

5. As “coleções excluídas” vão para o status "Lixo", em "Lista de coleções".

   ![As coleções que você excluir ficam disponíveis no status “Lixo”, dentro de “Lista de coleções”](\_assets\images\lixeira-de-colecoes.png)

### Excluir coleções em lote

1. Acesse o painel de controle do *WordPress*;

   ![Tela de login do WordPress, com os campos para acesso](\_assets\images\050.png)

2. Na barra lateral esquerda, clique em *Tainacan*;

   ![Acesse o painel de controle do WordPress e selecione Tainacan no menu lateral](\_assets\images\abrir-tainacan.png)

3. Clique em "Lista de coleções" para ver todas as coleções do seu repositório;

   ![Botão “Lista de coleções”, que você pode selecionar no menu lateral do Tainacan ou no cartão “Coleções” para acessar a lista de coleções](\_assets\images\lista-de-colecoes.png)

4. Clique na caixa de seleção (localizada à esquerda das miniaturas das coleções) de cada uma que deseja excluir, ou clique em “Selecionar todas as coleções na página”; 

   ● Se desejar, também é possível selecionar todas as “coleções”. Para isso, primeiro clique em “Selecionar todas as coleções na página” e então clique em “Selecionar todas”.

   ![Caixas de seleção das coleções, que permitem escolher uma ou todas para excluir](\_assets\images\exclusão-de-colecoes-em-lote.png)

5. Clique em “Ações em massa” e, depois, clique em "Excluir coleções selecionadas”

   ![Opção “Ações em massa”, que você pode usar para acessar o comando Excluir coleções selecionadas”](\_assets\images\exclusao-em-massa-de-colecoes.png)

6. As “coleções excluídas” vão para a aba "Lixo", em "Lista de Coleções".

   ![Coleções excluídas ficam reunidas na aba “Lixo”, dentro da Lista de Coleções](\_assets\images\lixeira-das-colecoes.png)

### Recuperar Coleções excluídas

1. Acesse o “painel de controle” do WordPress;

   ![Tela de login do WordPress, com os campos para acesso](\_assets\images\050.png)

2. Na barra lateral esquerda, clique em “Tainacan”;

   ![Acesse o painel de controle do WordPress e selecione Tainacan no menu lateral](\_assets\images\abrir-tainacan.png)

3. Clique em "Lista de coleções" para ver todas as coleções do seu repositório;

   ![Botão “Lista de coleções”, que você pode selecionar no menu lateral do Tainacan ou no cartão “Coleções” para acessar a lista de coleções](\_assets\images\lista-de-colecoes.png)

4. Para desfazer a exclusão de “coleções”, acesse a aba “Lixo”;

    ![Coleções excluídas ficam reunidas na aba “Lixo”, dentro da Lista de Coleções](\_assets\images\lixeira-das-colecoes.png)

5. Na “lista de coleções” exibidas no lixo, clique no “ícone de engrenagem” à direita da coleção desejada;

   ![Ícone de engrenagem à direita da coleção listada no Lixo, que você pode selecionar para acessar suas opções.](\_assets\images\recuperando-colecao-do-lixo.png)

6. Edite a “configuração da coleção” alterando o status entre “Publicado”, “Privado” ou "Pendente" para a remover do “Lixo”:

   ○ **“Publicado”**: “Coleções” definidas como “Publicado” podem ser acessadas pelo público com acesso ao site assim que criadas;

   ○ **“Privado”**: “Coleções Privadas” aparecem apenas para seu criador e usuários registrados do seu WordPress, que estão com a permissão padrão configurada. Você pode definir quem pode acessar as “coleções privadas” em Permissões de Usuários.

   ○ **“Pendente”**: “coleções” com o status “pendente” serão visualizadas por usuários com permissão de acesso ao painel administrativo do Tainacan (por exemplo: “editores”, “moderadores” e “administradores”). Consulte Permissões de Usuários para saber mais.

   ![Área de configuração da coleção, onde é possível mudar o status para “Publicado”, “Privado” ou “Pendente” para restaurar a coleção do Lixo](\_assets\images\alterando-status-da-colecao.png)

7. Clique em “Concluir” para salvar a alteração.

   ![Botão “Concluir”, para salvar a alteração de status da coleção para removê-la do lixo](pt-br\_assets\images\salvar-alteracao-de-status-da-colecao.png)

### Excluir coleções permanentemente

1. Acesse o “painel de controle” do WordPress;

   ![Tela de login do WordPress, com os campos para acesso](\_assets\images\050.png)

2. Na barra lateral esquerda, clique em “Tainacan”;

   ![Acesse o painel de controle do WordPress e selecione Tainacan no menu lateral](\_assets\images\abrir-tainacan.png)

3. Clique em "Lista de coleções" para ver todas as coleções do seu repositório;

   ![Botão “Lista de coleções”, que você pode selecionar no menu lateral do Tainacan ou no cartão “Coleções” para acessar a lista de coleções](\_assets\images\lista-de-colecoes.png)

4. Para desfazer a “exclusão de coleções” acesse a aba “Lixo”;

   ![Coleções excluídas ficam reunidas na aba “Lixo”, dentro da Lista de Coleções](\_assets\images\lixeira-das-colecoes.png)

5. Clique no “ícone lixeira”, ao lado do “ícone engrenagem” e, depois, em “Confirmar para excluir permanentemente uma coleção”.

   ![Ícone de lixeira ao lado do ícone de engrenagem, que você pode usar para excluir a coleção e, em seguida, confirmar a exclusão definitiva](\_assets\images\excluir-permanentemente-a-colecao.png)