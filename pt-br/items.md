# Itens

Os **“itens”** são os verdadeiros conteúdos do repositório Tainacan, que são representados por pinturas, filmes, livros e, assim por diante. No Tainacan, os “itens” são organizados por **“coleções”** e, cada “coleção”, possui um conjunto de metadados, que são configurados conforme as características dos “itens” que irão fazer parte dela.

> Na linguagem do WordPress, cada “item” é um “post” e, seu tipo de postagem, representa sua “coleção”

O “Item” é o conjunto de um documento (“mídia”, “texto” ou “URL”), metadados e, também, eventuais documentos em anexo.

<!-- tabs:start -->

#### ** Criar **
## Criar Itens


1. Acesse o painel de controle do *WordPress*;

   ![Acesse o painel de controle](\_assets\images\050.png)

2. Na barra lateral esquerda, clique em “Tainacan”;

   ![Acesse o painel de controle do WordPress e selecione Tainacan no menu lateral](\_assets\images\abrir-tainacan.png)

3. Na seção “Coleções”, clique na “coleção” desejada;

   ![Acesse o painel de controle](\_assets\images\Selecao_Colecao.png)

4. Clique em “Adicionar novo(a)”, no canto superior esquerdo e, selecione a opção desejada:

   ● Clique em “Adicionar um item” para enviar apenas um “item”;

   ![Acesse o painel de controle](\_assets\images\Criar_Itens_Adicionar_novo.png)

   ● Clique em “Adicionar itens em massa”, para adicionar “itens” em lote. Consulte Ações em Massa para saber mais; 

   ● Clique em “Importar itens”, para adicionar um grande lote de “itens”. Consulte Ações em Massa para saber mais;

5. Escolha o tipo de mídia que irá compor o “item”:

   ● **“Arquivo”**: Faça o upload de um arquivo como “imagens”, “áudios”, “arquivos de texto”, “vídeos”, etc., a partir do seu computador, ou selecione a partir da “biblioteca de mídia” do WordPress. Consulte este artigo sobre a compatibilidade de arquivos do WordPress para saber mais;

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/LSNu9qV-htM" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

   ● **“Texto simples”**: Um campo para inserção de texto sem formatação;

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/v_wOBFRtb1Y" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

   ● **“URL”**: Permite a incorporação de links (embed) multimídia de vários sites, como YouTube, Vimeo e etc.;

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/fh5KLS70Z-o" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

6. Defina uma miniatura para o “item”

   > Nota: Documentos principais nos formatos “PDF”, “imagens”, “vídeos”, “URL”, geram sua própria miniatura automaticamente.

   > Nota: Mesmo nestes casos, é possível alterar a miniatura normalmente.
   >
   > i. Clique no “ícone lápis” no quadrado que ilustra a miniatura;
   >
   > ii. Selecione o arquivo da “biblioteca de mídia” ou faça o upload a partir do seu computador.

7. Determine o status do item:

   ● **“Público”**: O “item” poderá ser visualizado por todos;

   > ○ Nota: O controle de visibilidade do “item” para o público externo é definido pelo “status da coleção”. 

   ● **“Privado”:** O “item” fica visível apenas para quem o criou e para quem tem permissão de ver itens privados de outras pessoas. Consulte Permissões de Usuários para saber mais;

   ● **“Pendente”**: O “item” ainda não é publicado, nem de forma privada, e não tem endereço (URL) próprio. Serve para indicar que o “item” está pronto para ser revisado e publicado por alguém com permissão para isso. Disponível a partir da versão 0.21.14.

   > Nota: Ao contrário do “rascunho”, um “item” pendente só pode ser salvo com todos os metadados obrigatórios preenchidos.

   > Nota: Usuários que podem editar itens, mas não podem publicá-los, conseguem salvar seus próprios “itens” como “rascunho” ou “pendente”. Para publicar, é preciso a permissão de publicar itens. Para editar ou remover “itens” privados, há permissões próprias, separadas da permissão de editar itens de outras pessoas. Consulte Permissões de Usuários para saber mais.

   > Nota: Na lista de “itens” da “coleção”, os “itens” pendentes aparecem na aba “Pendente”.

   ![Acesse o painel de controle](\_assets\images\Criar_Itens_Status_item.png)

8. Defina se o “item” poderá receber comentários;

   a. Só é possível, permitir ou não comentários em “itens”, se a função estiver ativada nas configurações da coleção;

   b. Os comentários podem ser gerenciados na seção de comentários do “painel do WordPress”. Saiba mais na documentação do WordPress;

   ![Acesse o painel de controle](\_assets\images\Criar_Itens_Permitir_Comentarios.png)

9. Preencha os campos disponíveis na seção de metadados:

   a. Cada “coleção” oferecerá um conjunto de metadados para preenchimento de acordo com as configurações de metadados do repositório e da “coleção”. Consulte Metadados e Coleções para saber mais;

   b. Metadados configurados como “obrigatórios”, não permitirão que o “item” seja salvo como “rascunho” ou “publicado”, caso não estejam preenchidos. Consulte Metadados e Coleções para saber mais.

   <iframe
       width="560"
       height="513" 
       src="https://www.youtube.com/embed/o8--OSPVm1Y" title="YouTube video player"
       frameborder="0"
       allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
       allowfullscreen>
   </iframe>

10. Para concluir a “criação do item”, escolha entre as opções abaixo:

    ● **“Publicar”**: O “item” será publicado na “coleção”;

    ● **“Salvar como rascunho”**: O “item” adicionado ficará disponível apenas na seção “Rascunho” da “coleção”;

    ● **“Descartar”**: A criação do “item” é interrompida, e os campos preenchidos não serão salvos.

    ![Acesse o painel de controle](\_assets\images\Criar_Itens_Descastar_Rascunho_Salvar.png)

    
#### ** Editar **
## Editar Itens

1. Acesse o painel de controle do WordPress;

   ![Acesse o painel de controle](\_assets\images\050.png)

2. Na barra lateral esquerda, clique em “Tainacan”;

   ![Acesse o painel de controle do WordPress e selecione Tainacan no menu lateral](\_assets\images\abrir-tainacan.png)

3. Na seção “coleções”, clique na “coleção” desejada;

   ![Acesse o painel de controle](\_assets\images\Selecao_Colecao.png)

4. Clique no “ícone lápis”, localizado próximo às informações do “item” que deseja editar:

   ● Você pode utilizar filtros ou o campo de busca para localizar o “item”;

   ● Todos os campos do “item” podem ser alterados, inclusive o “documento”, “anexos” e “miniatura”;

   ● Os “itens” não podem ser migrados de uma “coleção” para outra

   ![Acesse o painel de controle](\_assets\images\Editar_Itens_Selecionar_Lapis.png)

5. Para concluir a edição do "item", escolha entre as opções abaixo:

   ● **“Atualizar”**: As alterações no “item” serão salvas;

   ● **“Enviar para a lixeira”**: O “item” será enviado para a lixeira;

   ● **“Voltar para rascunho”**: O “item” será transformado em “Rascunho”.

   ![Acesse o painel de controle](\_assets\images\Editar_itens_lixeira_rascunho_atualizar.png)

   
#### ** Excluir **
## Excluir Itens

1. Acesse o painel de controle do WordPress; 

   ![Acesse o painel de controle](\_assets\images\050.png)

2. Na barra lateral esquerda, clique em "Tainacan”;

   ![Acesse o painel de controle do WordPress e selecione Tainacan no menu lateral](\_assets\images\abrir-tainacan.png)

3. Na seção "coleções”, clique na “coleção” desejada;

   ![Acesse o painel de controle](\_assets\images\Selecao_Colecao.png)

4. Clique no "ícone lixeira”, localizado próximo as informações do “item” que deseja excluir:

   ● Você pode utilizar “filtros” ou o “campo de busca” para localizar o “item”;

   > Nota: A “exclusão do item” implica, também, na “exclusão do documento”, “informações nos metadados” e “anexos”.

   !>**Atenção**: Exclua o “item" somente se tiver certeza de que não haverá perdas graves de informação. Consulte Registro de atividades para saber mais.

   ![Acesse o painel de controle](\_assets\images\Editar_Itens_Selecionar_Lixeira.png)

### Restaurar itens da lixeira

Quando você exclui um *“item”* de uma *“coleção”* no Tainacan, ele é enviado para lixeira. Contudo, antes de excluir permanentemente um *“item”*, você pode restaurá-lo da lixeira. Para recuperar itens da lixeira em massa, consulte a seção Ações em Massa. 

1. Os arquivos enviados para a lixeira estão disponíveis na aba *“Lixo”* da coleção; 


   ![Acesse o painel de controle](\_assets\images\Restaurar_Item_da_Lixeira.png)

2. Clique na seta localizada à esquerda do *“ícone lixeira”* de cada *“item”* que deseja restaurar. Ao restaurar um *“item”* da lixeira, ele volta para o seu status anterior, *“publicado”* ou *“privado”*. 

   ![Acesse o painel de controle](\_assets\images\Restaurar_botão.png)

### Excluir permanentemente

Quando você exclui um *“item”* de uma *“coleção”* no Tainacan, ele é enviado para lixeira. Contudo, antes de excluir permanentemente um *“item”*, você pode restaurá-lo da lixeira. Para excluir permanentemente em massa *“itens”* que estão na lixeira, consulte a seção Ações em Massa. 

1. Os arquivos enviados para a lixeira estão disponíveis na aba *“Lixo”* da *“coleção”*; 

   ![Acesse o painel de controle](\_assets\images\Deletar_Item_da_Lixeira.png)

2. Clique no *“ícone lixeira”*, localizado à direita das informações do *“item”*. Ao deletar permanentemente um *“item”,* não será possível fazer sua recuperação. 

   ![Acesse o painel de controle](\_assets\images\Deletar_Permanente_Item.png)

   
<!-- tabs:end -->
