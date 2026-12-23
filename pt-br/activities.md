# Registro de Atividades

Todas as ações realizadas no Tainacan são registradas e podem ser consultadas a nível de “repositório”, “coleção”, em cada “item” e, a partir da versão 1.1, em cada “metadado” de um “item”.

> Nota: A partir da versão 1.1, as “atividades” são exibidas como uma **linha do tempo**, agrupadas por dia, com ícones para cada tipo de ação, links diretos para o que foi alterado e uma janela “Ver alterações” mais clara. Veja também [Histórico de valores de um metadado](#histórico-de-valores-de-um-metadado) e [Migração dos registros antigos](#migração-dos-registros-antigos).

Ao clicar em “Ver alterações”, em uma “atividade”, é exibida uma janela com:

![Acesse o painel de controle](_assets\images\103.png)

​	a. “**Descrição da atividade”**;

​	b. **“Data e hora das atividades”**;

​	c. **“Autor da atividade”**;

​	d. **“Duas listas”**:

​		○ À esquerda, o quadro reúne informações antes da alteração;

​		○ À direita, o quadro reúne as informações depois da alteração. 

​	e. O botão **“Fechar”**. Não é possível reverter a alteração por essa janela.

## Registro de atividades do Repositório

Reúne atividades como criação, edição e exclusão de “coleções”, “metadados” e “filtros a nível de repositório” e “taxonomias”. A partir da versão 1.0, os processos de importação, exportação e edição em massa são acompanhados numa página própria, “Processos”. Veja [Processos em segundo plano](#processos-em-segundo-plano).

1. Acesse o painel de controle do *WordPress*;

   ![Acesse o painel de controle](_assets\images\050.png)

2. Na barra lateral esquerda, clique em Tainacan;

   ![Acesse o painel de controle](_assets\images\051.png)

3. No menu lateral “Repositório”, clique em “Atividades”;

   ![Acesse o painel de controle](_assets\images\104.png)

4. Nesta página você pode filtrar as “atividades” por:

   a. **“Intervalo de Datas”**;

   b. **Usuário**, no campo “Pesquisar usuários para filtrar”;

   c. **Busca geral**, no campo “Digite e tecle Enter...”.

   ![Acesse o painel de controle](_assets\images\105.png)

   

## Registro de atividades da Coleção

Reúne “atividades” como criação, edição e exclusão de “itens”, configurações de “metadados” e “filtros a nível de coleção” e configurações da “coleção”.

1. Acesse o painel de controle do *WordPress*;

   ![Acesse o painel de controle](_assets\images\050.png)

2. Na barra lateral esquerda, clique em Tainacan

   ![Acesse o painel de controle](_assets\images\051.png)

3. No cartão da “Coleção” que você deseja, clique em “Lista de itens” e depois, no menu lateral da coleção, em “Atividades”;

   ![Acesse o painel de controle](_assets\images\106.png)

4. Nesta página você pode “filtrar as atividades” por:

   ![Acesse o painel de controle](_assets\images\107.png)

   ​	a. **“Intervalo de Datas”**;

   ​	b. **Usuário**, no campo “Pesquisar usuários para filtrar”;

   ​	c. **Busca geral**, no campo “Digite e tecle Enter...”.



## Registro de atividades do Item

Reúne “atividades” como criação, edição e exclusão de “valores no item”.

1. Acesse o painel de controle do *WordPress*;

   ![Acesse o painel de controle](_assets\images\050.png)

2. Na barra lateral esquerda, clique em Tainacan

   ![Acesse o painel de controle](_assets\images\051.png)

3. No cartão da “Coleção” que você deseja, clique em “Lista de itens” e, depois, abra o “Item” onde você deseja checar as “atividades”;

   ![Acesse o painel de controle](_assets\images\108.png)

4. No rodapé do “item”, clique em “Ver registro de atividades”;

   ![Acesse o painel de controle](_assets\images\109.png)

5. Nesta página você pode “filtrar as atividades” por:

   ![Acesse o painel de controle](_assets\images\110.png)
   
   a. **“Intervalo de Datas”**;
   
   b. **Usuário**, no campo “Pesquisar usuários para filtrar”;
   
   c. **Busca geral**, no campo “Digite e tecle Enter...”.

## Histórico de valores de um metadado

A partir da versão 1.1, depois que os registros antigos forem migrados (veja abaixo), a página do “item” no painel administrativo mostra um ícone ao lado do título de cada “metadado”. Ao clicar nele, abre-se uma janela com todos os valores que aquele “metadado” já teve, quem fez cada alteração e quando.

## Migração dos registros antigos

Até a versão 1.0, as “atividades” eram guardadas na mesma tabela do banco de dados dos posts do WordPress, o que deixava as consultas lentas. A partir da versão 1.1, elas passaram para uma tabela própria e, a partir da versão 1.5, essa tabela é sempre a usada. Por isso, em sites que vêm de versões anteriores, o histórico antigo pode parecer vazio até ser migrado.

Para migrar pelo painel (a partir da versão 1.5):

1. No menu do Tainacan, acesse “Outros” → “Ferramentas de manutenção”;
2. No cartão “Migração de registros legados”, defina o “Tamanho do lote”, ou seja, quantos registros são tratados por vez (padrão 500, máximo 1000);
3. Clique em “Executar”. A migração roda como um processo em segundo plano, que pode ser acompanhado em “Processos”. Executar de novo é seguro, porque os registros já migrados são pulados;
4. Confira o histórico. Só então, se quiser, rode de novo marcando a opção “Remover registros legados migrados da wp_posts”.

!>**Atenção**: Apagar os registros antigos é definitivo. Faça uma cópia de segurança do banco de dados antes.

A migração também pode ser feita pela linha de comando, com `wp tainacan logs migrate`. Veja [Tainacan CLI](/pt-br/tainacan-cli.md).

## Processos em segundo plano

Importações, exportações, edições em massa, indexação de documentos e migrações rodam em segundo plano, para não travar o navegador. A partir da versão 1.0, eles são acompanhados na página **“Processos”**, no menu do Tainacan. Lá aparecem o andamento de cada processo, o arquivo de registro e, em caso de erros, o arquivo de registro de erros.

A partir da versão 1.4, a tabela de processos mostra melhor o estado de cada um, e os processos que travam (como uma edição em massa interrompida) passam a ter mais tempo de espera, novas tentativas automáticas e uma vigilância que os retoma ou encerra com mais segurança.

> Nota: Se um processo parecer parado por muito tempo, confira primeiro a página “Processos” e o arquivo de registro. Problemas com o agendador de tarefas do servidor (WP-Cron) podem ser a causa. Consulte também as [Perguntas Frequentes](/pt-br/faq.md) e o [fórum da comunidade](https://tainacan.discourse.group ':ignore').
