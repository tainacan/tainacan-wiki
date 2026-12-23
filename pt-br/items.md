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

3. Na seção “Coleções”, clique em “Lista de itens” no cartão da “coleção” desejada;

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

   > Nota: Se a “coleção” estiver configurada para exigir documento (a partir da versão 1.5), o “item” pode ser salvo como “rascunho” sem documento, mas só pode ser publicado com um arquivo, texto ou URL de fato preenchido. Escolher apenas o tipo de documento não basta. Consulte Coleções para saber mais.

   > Nota: A partir da versão 1.5.2, também é possível arrastar um arquivo do computador e soltá-lo sobre a área do documento, vazia ou já preenchida. Enquanto o arquivo está sobre a área, aparece o aviso “Solte o arquivo aqui para defini-lo como documento do item.”, e uma barra mostra o andamento do envio. Se o “item” já tiver documento, o Tainacan pergunta antes de substituí-lo, e o arquivo anterior continua nos anexos. Se você soltar vários arquivos, só o primeiro vira documento. Esse recurso só aparece quando o tipo de documento “Arquivo” está habilitado na “coleção”.

   ![Área do documento com o aviso “Solte o arquivo aqui para defini-lo como documento do item.”](\_assets\images\area-do-documento-arrastar-e-soltar.png)

6. Defina uma miniatura para o “item”

   > Nota: Documentos principais nos formatos “PDF”, “imagens”, “vídeos”, “URL”, geram sua própria miniatura automaticamente.

   > Nota: Mesmo nestes casos, é possível alterar a miniatura normalmente.
   >
   > i. Clique no “ícone lápis” no quadrado que ilustra a miniatura;
   >
   > ii. Selecione o arquivo da “biblioteca de mídia” ou faça o upload a partir do seu computador.

7. Determine o status do item:

   > Nota: A partir da versão 0.21.12, o seletor de status fica no canto superior direito do formulário, acima do documento, e explica brevemente o que significa cada status. Em um “item” novo, o seletor mostra “Rascunho automático” e fica bloqueado: o status é escolhido na janela “Tudo pronto para criar este item?”, que abre ao clicar em “Criar item” (veja o passo 10). Depois de criado, o status pode ser trocado nesse seletor.

   ● **“Publicado”**: O “item” poderá ser visualizado por todos;

   > ○ Nota: O controle de visibilidade do “item” para o público externo é definido pelo “status da coleção”. 

   ● **“Privado”:** O “item” fica visível apenas para quem o criou e para quem tem permissão de ver itens privados de outras pessoas. Consulte Permissões de Usuários para saber mais;

   ● **“Pendente”**: O “item” ainda não é publicado, nem de forma privada, e não tem endereço (URL) próprio. Serve para indicar que o “item” está pronto para ser revisado e publicado por alguém com permissão para isso. Disponível a partir da versão 0.21.14.

   > Nota: Ao contrário do “rascunho”, um “item” pendente só pode ser salvo com todos os metadados obrigatórios preenchidos.

   > Nota: Usuários que podem editar itens, mas não podem publicá-los, conseguem salvar seus próprios “itens” como “rascunho” ou “pendente”. Para publicar, é preciso a permissão “Publicar itens”. Para editar ou excluir “itens” privados, há as permissões próprias “Editar itens privados” e “Excluir itens privados”, separadas da permissão de editar itens de outras pessoas. Consulte Permissões de Usuários para saber mais.

   > Nota: Na lista de “itens” da “coleção”, os “itens” pendentes aparecem na aba “Pendente”.

   ![Acesse o painel de controle](\_assets\images\Criar_Itens_Status_item.png)

8. Defina se o “item” poderá receber comentários;

   a. Só é possível, permitir ou não comentários em “itens”, se a função estiver ativada nas configurações da coleção;

   b. Os comentários podem ser gerenciados na seção de comentários do “painel do WordPress”. Saiba mais na documentação do WordPress;

   ![Acesse o painel de controle](\_assets\images\Criar_Itens_Permitir_Comentarios.png)

   > Nota: A partir da versão 0.21.12, o formulário pode exibir a seção “Data da publicação” (o rótulo pode ser alterado nas configurações da coleção), com o autor do “item”, o slug (a parte da URL que identifica o “item”), o status e a opção de comentários. Essa seção só aparece se o administrador da “coleção” ativar ao menos uma das opções “Permitir mudar o slug do item”, “Permitir mudar o autor do item” ou “Permitir habilitar comentários nos itens”, em “Opções do formulário de edição de item”, nas configurações da “coleção”. Ao trocar o autor, um aviso é exibido e a mudança só vale depois de confirmada. Atenção: o autor original pode perder a permissão de editar o “item”.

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

    ● **“Criar item”**: Abre a janela “Tudo pronto para criar este item?”, onde você escolhe o status (“Publicado”, “Privado”, “Pendente” ou “Rascunho”) e confirma em “Criar item”. Lembre-se de que a visibilidade do “item” também é restringida pelo status da “coleção”;

    ● **“Descartar”**: A criação do “item” é interrompida, e os campos preenchidos não serão salvos.

    ![Rodapé do formulário de criação de item, com os botões “Descartar” e “Criar item”](\_assets\images\Criar_Itens_Descastar_Rascunho_Salvar.png)

    ![Janela “Tudo pronto para criar este item?”, com a escolha do status](\_assets\images\janela-tudo-pronto-para-criar-item.png)

    > Nota: Até a versão 0.21.11, o rodapé tinha as opções “Publicar” e “Salvar como rascunho”. A partir da versão 0.21.12, o status é escolhido na janela de confirmação e, depois, no seletor do topo do formulário (veja o passo 7).

    
#### ** Editar **
## Editar Itens

1. Acesse o painel de controle do WordPress;

   ![Acesse o painel de controle](\_assets\images\050.png)

2. Na barra lateral esquerda, clique em “Tainacan”;

   ![Acesse o painel de controle do WordPress e selecione Tainacan no menu lateral](\_assets\images\abrir-tainacan.png)

3. Na seção “Coleções”, clique em “Lista de itens” no cartão da “coleção” desejada;

   ![Acesse o painel de controle](\_assets\images\Selecao_Colecao.png)

4. Clique no “ícone lápis”, localizado próximo às informações do “item” que deseja editar:

   ● Você pode utilizar filtros ou o campo de busca para localizar o “item”;

   ● Todos os campos do “item” podem ser alterados, inclusive o “documento”, “anexos” e “miniatura”;

   ● Os “itens” não podem ser migrados de uma “coleção” para outra

   ![Acesse o painel de controle](\_assets\images\Editar_Itens_Selecionar_Lapis.png)

5. Para concluir a edição do "item", escolha entre as opções do rodapé:

   ● **“Concluir”**: As alterações no “item” são salvas e o formulário é fechado;

   ● **“Enviar para lixeira”**: O “item” será enviado para a lixeira.

   > Nota: Para mudar o status do “item” (por exemplo, voltar para “Rascunho”), use o seletor de status no canto superior direito do formulário. Até a versão 0.21.11, o rodapé tinha as opções “Atualizar”, “Enviar para a lixeira” e “Voltar para rascunho”.

   ![Acesse o painel de controle](\_assets\images\Editar_itens_lixeira_rascunho_atualizar.png)

   
#### ** Excluir **
## Excluir Itens

1. Acesse o painel de controle do WordPress; 

   ![Acesse o painel de controle](\_assets\images\050.png)

2. Na barra lateral esquerda, clique em "Tainacan”;

   ![Acesse o painel de controle do WordPress e selecione Tainacan no menu lateral](\_assets\images\abrir-tainacan.png)

3. Na seção “Coleções”, clique em “Lista de itens” no cartão da “coleção” desejada;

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
