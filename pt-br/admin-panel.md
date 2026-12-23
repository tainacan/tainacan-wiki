# Conhecendo o Painel Administrativo

A versão 1.0 do Tainacan trouxe uma interface administrativa nova. Esta página apresenta as partes do painel e como navegar por ele. Para personalizar o que cada função de usuário vê, consulte [Aparência do Admin](/pt-br/admin-appearance.md).

Para abrir o painel, acesse o painel de controle do WordPress e clique em “Tainacan”, na barra lateral esquerda.

## Início

A tela inicial do Tainacan (o link “Início” do menu, também chamada de painel ou Dashboard) é formada por **cartões**:

- Um cartão **Repositório**, com atalhos para “Taxonomias”, “Metadados”, “Filtros” e “Importadores”. As demais áreas do repositório, como “Atividades” e “Exportadores”, ficam no menu lateral;
- Um cartão **Coleções**, com atalhos para “Lista de coleções”, “Lista de itens”, “Nova coleção” e “Lista dos meus itens”;
- Um cartão para **cada coleção**, com atalhos para a lista de itens, os metadados e as configurações dela, e um link para a página pública;
- Um cartão com **conteúdos de apoio**, com links para esta Wiki e para o fórum da comunidade;
- Um cartão com as **notícias de lançamento** do Tainacan.

![Tela inicial do Tainacan, com os cartões Repositório, Coleções, Conteúdo de ajuda e tutoriais, Novidades e eventos e o cartão de uma coleção](_assets/images/painel-inicio.png)

Os cartões podem ser recolhidos e reordenados, e a arrumação fica salva para cada usuário. Para esconder um cartão, use as “Opções de tela”, no canto superior direito, e desmarque o cartão. Desenvolvedores podem acrescentar cartões próprios.

![Opções de tela abertas na tela inicial, com a escolha dos cartões e a integração com o painel do WordPress](_assets/images/painel-opcoes-de-tela.png)

## Menu lateral

Todo o Tainacan é acessado por um menu lateral único, organizado em seções:

- **Início**: a tela inicial, descrita acima;
- **Repositório**: “Metadados”, “Filtros”, “Taxonomias”, “Atividades”, **“[Processos](/pt-br/activities.md#processos-em-segundo-plano)”** (importações, exportações e outras tarefas em segundo plano), “Permissões”, “[Relatórios](/pt-br/reports.md)”, “Importadores” e “Exportadores”;
- **Coleções**: “Lista de coleções”, “Todos os itens” e **“Meus itens”**. Quando uma coleção é aberta, o menu passa a mostrar os links dessa coleção (itens, meus itens, configurações, metadados, filtros, atividades, permissões, exportadores e relatórios);
- **Outros**: “[Configurações](/pt-br/settings-page.md)”, “Funções de usuário” (onde também fica a [Aparência do Admin](/pt-br/admin-appearance.md) de cada função), “Diagnóstico do Sistema” e “Ferramentas de manutenção”.

![Menu lateral do Tainacan, com a seção Repositório aberta](_assets/images/painel-menu-lateral.png)

A tela “Processos” lista as importações, exportações e outras tarefas em segundo plano:

![Tela Processos, com processos de importação e exportação concluídos](_assets/images/painel-processos.png)

O menu pode ser recolhido; nesse caso, os submenus abrem como painéis flutuantes ao clicar. No modo de tela cheia, o menu mostra também um link de volta para o painel do WordPress e um link para o site público.

> Nota: Cada usuário pode esconder a navegação do WordPress e ficar só com a do Tainacan. A opção fica em “Opções de tela”, na parte de integração com o painel do WordPress.

## Meus itens

O link **“Meus itens”**, no nível do repositório e de cada coleção, mostra apenas os itens criados pelo usuário atual, com os filtros e as abas de status disponíveis. Funções de usuário podem ser configuradas para esconder o botão “Todos os itens”; nesse caso, ao terminar de editar um item, o usuário volta para “Meus itens”.

## Links para o site público

Em várias telas, no canto superior direito da área branca, há **links de acesso externo**, que abrem a versão pública do conteúdo que está sendo visto (a coleção, o item, o termo etc.).

## Listas, ordenação e status

- As listas têm um único botão de **“Ordenação”**, que abre uma janela para escolher o metadado e a direção da ordem;
- Os formulários de itens, coleções e taxonomias têm um seletor de **status** que explica brevemente o que significa cada um (veja [Itens](/pt-br/items.md));
- As janelas de confirmação de exclusão dizem o nome do que será removido.

## Paleta de comandos

A partir da versão 1.0.2, com o WordPress 6.9 ou superior, é possível navegar pelo teclado: em qualquer tela do painel do WordPress, pressione `Ctrl` + `K` (ou `Cmd` + `K` no Mac), digite o nome de uma tela do Tainacan e pressione Enter para ir até ela.
