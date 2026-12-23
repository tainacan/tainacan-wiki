# Blocos Gutenberg

## O que é esse tal Gutenberg?

No final de 2018, o WordPress 5.0 apresentou ao mundo seu novo editor de Posts e Páginas, apelidado de Gutenberg:

<div style="text-align: center; font-size: 1.5rem;">

[https://br.wordpress.org/gutenberg/](https://br.wordpress.org/gutenberg/ ":ignore").

</div>

Focado em fornecer uma maneira dinâmica e visual para a editoração de conteúdo. Neste editor, todos os elementos de uma página, desde os mais simples parágrafos até a mais complexa galeria de imagens, são denominados **"Blocos"**. Com ele, fica fácil construir um post de lançamento de uma coleção, usando de imagens com diferentes alinhamentos, colunas, grades de texto, mapas, títulos ou botões mais chamativos. Além disso, [são diversos os plugins existentes](https://br.wordpress.org/plugins/browse/blocks/ ":ignore") para o WordPress que te oferecem novos blocos ricos e atraentes.

![Lista de Blocos Gutenberg do Tainacan](/_assets/images/gutenberg-blocks-list.png ':size=450 :class=alignright')

## Os Blocos Tainacan

O Tainacan não poderia ficar de fora, e usa desta ferramenta para fornecer blocos dedicados ao conteúdo gerado no seu repositório.

> Combinando os blocos Gutenberg com seu conteúdo Tainacan, fica simples criar narrativas, contar histórias e apresentar o seu acervo digital de maneira acessível ao mundo.

Para usar algum dos blocos, basta editar um post ou uma página e procurar na lista de blocos disponíveis por um dos nosso blocos. São eles:

- [Lista de Coleções](/pt-br/blocks-collections#lista-de-coleções) _(estático)_;
- [Lista de Termos](/pt-br/blocks-terms#lista-de-termos) _(estático)_;
- [Lista de Itens da Coleção](/pt-br/blocks-items#lista-de-itens-da-coleção);
- [Galeria de Mídias do Item](/pt-br/blocks-item#galeria-de-midias-do-item);
- [Formulário de Submissão de Itens](/pt-br/blocks-item#formulário-de-submissão-de-itens);
- [Barra de Busca](/pt-br/blocks-items#barra-de-busca-tainacan) Tainacan;
- [Busca Facetada](/pt-br/blocks-items#busca-facetada) - _(A Lista de Itens Completa)_;
- [Lista de Facetas](/pt-br/blocks-facets#lista-de-facetas);
- [Carrossel de Itens](/pt-br/blocks-items#carrossel-de-itens);
- [Carrossel de Coleções](/pt-br/blocks-collections#carrossel-de-coleções);
- [Carrossel de Termos](/pt-br/blocks-terms#carrossel-de-termos);
- Galeria de Itens Tainacan;
- Blocos de Metadados e Seções do Item (a partir da versão 0.19.2), descritos abaixo;
- Lista de Itens Relacionados do Tainacan (a partir da versão 1.0), descrito abaixo;
- Variações do bloco Loop de consulta (a partir da versão 0.20), descritas abaixo.

### Blocos de Metadados e Seções do Item

A partir da versão 0.19.2, um conjunto de blocos permite exibir os metadados de um item em qualquer post ou página, com a mesma organização em [seções](/pt-br/metadata-sections.md) do painel. O bloco principal é o de **Seções de metadados**, que traz a lista de seções do item; dentro dele ficam os blocos de cada seção (com título, descrição e lista de metadados) e de cada metadado. Os blocos principais têm a opção de **sincronizar dinamicamente com o Tainacan**, para que a exibição acompanhe as mudanças de ordem dos metadados feitas no painel.

### Lista de Itens Relacionados do Tainacan

A partir da versão 1.0, este bloco mostra os itens que apontam para o item atual por meio de um [metadado de Relacionamento](/pt-br/metadata.md#relacionamento), ou seja, o caminho inverso do relacionamento. Os itens podem ser exibidos em carrossel, em grade ou em galeria com zoom. Como é um bloco, funciona em qualquer página e também em temas de blocos. A partir da versão 1.4, é possível limitar, na barra lateral do bloco, de quais coleções vêm os itens relacionados.

### Variações do bloco Loop de consulta

A partir da versão 0.20, o bloco nativo do WordPress **Loop de consulta** (Query Loop) ganhou variações prontas para listar Coleções e Itens do Tainacan (e, depois, Taxonomias), com o visual do tema ativo. Elas aparecem na lista de blocos do editor.

## Desativar blocos e variações

A partir da versão 1.1, a [Página de Configurações](/pt-br/settings-page.md) tem uma seção para os blocos do Tainacan. Na opção “Blocos Tainacan ativados” é possível desativar os blocos e as variações do Loop de consulta que não são usados, o que deixa o editor mais leve e a lista de blocos mais simples.

## Opções adicionadas aos blocos de listas

- **Mais metadados e modos de visualização** (a partir da versão 0.21.5): o bloco de lista de itens pode usar os modos de visualização do Tainacan (tabela, fichas, lista, mapa) como layout, exibindo os metadados marcados para aparecer na listagem;
- **Cores de botões e links** (a partir da versão 1.1): na aba de estilos, a seção de cores define fundo e texto de botões e links, como as setas dos carrosséis;
- **Mostrar imagem** (a partir da versão 1.2): a opção passou a valer também nos modos cartões, tabela e lista;
- **“Ordem aleatória”** (a partir da versão 1.5): os blocos de lista dinâmica de itens e de carrossel de itens podem exibir os itens em ordem aleatória.

> Nota: O bloco antigo “Lista de Itens do Tainacan”, desatualizado desde a versão 0.18, foi removido na versão 1.1. Use o bloco “Lista de Itens da Coleção”.

## Alguns conceitos importantes

Antes de começar a explorar os blocos do Tainacan, porém, talvez caiba entender alguns conceitos gerais. A figura abaixo mostra as sessões relacionadas ao seu bloco quando inserido no editor:

![Sessões relacionadas ao bloco no editor](/_assets/images/gutenberg-blocks-sections.png)

1. É a barra superior do seu bloco. Nela costumam ficar configurações como o modo de visualização, alinhamento do bloco, além de opções de deletar, inserir blocos antes ou depois e criar um grupo de blocos;
2. É a região do conteúdo do bloco em si. Ao ser inserido, um bloco do Tainacan mostra aqui a principal configuração a ser feita (geralmente escolher uma fonte dos dados mostrados, como uma coleção). Depois de configurado, o bloco passa a mostrar uma prévia do conteúdo, e essa configuração pode ser refeita pelo botão na barra do bloco (no bloco da figura, “Configure uma busca”);
3. É a barra lateral do editor onde, além das configurações da página ou do post (abas “Página” ou “Post”), estão, na aba “Bloco”, as opções do bloco atualmente ativo. Nela ficam diversos tipos de opções relacionadas ao bloco. Todos os blocos possuem ao final desta sessão uma configuração avançada que permite atribuir classes aos blocos, o que pode ser usado para fazer customizações avançadas com CSS.

![Lista de Possíveis Alinhamentos de Bloco](/_assets/images/gutenberg-blocks-alinhamentos.png ':size=370 :class=alignright')

### Alinhamentos de Bloco

Das configurações mencionadas acima cabe comentar sobre os **alinhamentos de bloco**. Alguns blocos (não só os do Tainacan) oferecem um ou mais dos alinhamentos da figura ao lado.

No geral, um bloco começa com o alinhamento “Nenhum”. As opções são “Nenhum”, “Largura ampla”, “Largura total”, “Alinhar à esquerda”, “Alinhar ao centro” e “Alinhar à direita”, mas nem todo bloco oferece todas: entre os blocos do Tainacan, por exemplo, só a Barra de Busca tem os alinhamentos à esquerda, ao centro e à direita. Ao se selecionar "Alinhar à esquerda" ou "Alinhar à direita", o editor jogará o bloco para aquele lado, usando as opções `float` do CSS. Isso pode funcionar bem caso haja texto fluído ao lado do bloco, **mas também pode deixar seu bloco com pouco espaço**, cabe testar e pré-visualizar o documento para se ter certeza se fica adequado!

Já as duas opções de "Largura ampla" e "Largura total" são úteis para temas que oferecem templates com margem larga e que pode ser extrapolada. A figura a seguir demonstra isso:

![Lista de Possíveis Alinhamentos de Bloco](/_assets/images/gutenberg-wide-alignment.png)

Na figura, o tema limita a largura do corpo de texto com uma margem lateral (o _Tainacan Interface_, por exemplo, limita a largura do post a 1400px). Usando a "Largura ampla" no [Bloco de Carrossel de Itens](#carrossel-de-itens) acima, extrapolamos um pouco a margem do corpo de texto, para dar destaque à ele. Mas podemos ir mais longe. Usando a "Largura total", fazemos com que o [Bloco de Itens da Coleção](#lista-de-itens-da-coleção) logo abaixo, ocupe toda a largura disponível, vazando as margens do post. Este recurso é bastante utilizado para se apresentar destaques visuais na sua página, ou para compor cabeçalhos customizados.

### Templates de Página

Alguns temas oferecem um recurso do WordPress denominado **"Templates de Página"**. São modos de se oferecer diferentes _layouts_ de páginas para um usuário. Por exemplo, pode-se preferir uma página com a barra lateral ao lado, ou sem margem nenhuma. Esta configuração pode ser feita na **Barra Lateral do Editor**, na aba **“Página”** (ou **“Post”**), em geral está entre as últimas opções.

O _Tainacan Interface_ oferece atualmente 3 templates:

- `Default`;
- `Landing`;
- `Landing with Breadcrumb`;

Se você já criou alguma página com ele então já conhece o template `Default`. Este é modelo usadado para páginas e posts e possui sempre, na seguinte ordem:

1. O menu do site;
2. A barra de navegação auxiliar (também conhecida como breadcrumb ou migalha de pão);
3. O banner de cabeçalho, com o nome do repositório;
4. A sessão de cabeçalho da Página, que inclui o título e botões de compartilhar;
5. O conteúdo interno da página - Esta é a parte que é criada via Editor de Blocos, o Gutenberg;
6. O rodapé do site;

Estes elementos podem ser indesejados em algumas situações. Suponhamos que você queira montar uma versão customizada da página inicial do seu repositório. Neste caso, é possível utilizar o template `Landing`, que da lista acime exibe apenas os itens **1**, **5** e **6**. Já o template `Landing with Breadcrumb` adiciona o item **2** à esta lista:

![Exemplos de usos dos templates](/_assets/gifs/gutenberg_page_templates.gif)

### WYSIWYG ou as Diferenças entre Editor e a Página

Idealmente, a experiência de edição deveria ser, como chamamos na computação, **"WYSIWYG"** sigla em inglês para "O que você vê é o que você tem". Em outras palavras, o que é visto no editor de blocos deveria ser equivalente ao que terá na página publicada. Isso é verdade para 99% dos casos, mas vale ressaltar algumas exceções.

Primeiramente, esta simetria entre editor e página depende muito do quão bom foi o suporte oferecido pelo Tema para isto. Em alguns temas, até mesmo a fonte vista no editor será diferente da vista na página. No _Tainacan Interface_ tentamos aplicar o máximo de estilização possível, mas nem tudo sai perfeito. Um exemplo disso são **os alinhamentos e margens**. No editor, existem margens extras entre os elementos, que fazem parte dos blocos. Estas margens são importantes para permitir o manejo dos blocos, mas ao visualizarmos a página, as mesmas não estarão lá. Ao usarmos os alinhamentos "Largura ampla" e "Largura total" podemos achar que cabem X itens em uma linha só da página, mas ao visualizarmos, vemos que há mais espaço, pois no editor, temos **a Barra Lateral do Editor e do próprio Painel Administrativo do WordPress que tomam espaço da tela**. Para se eliminar um pouco este efeito, pode-se usar o editor em Tela Cheia. Por fim, **as cores observadas em elementos como Títulos, Linhas e Links, serão sempre o padrão do tema** no editor (o "Azul Turquesa"), mas ao visualizar no site, estas terão sido substituídas pela cor que foi personalizada para o Tema.

### Novos Blocos

Não tenha medo de procurar por [outros blocos](https://br.wordpress.org/plugins/browse/blocks/ ":ignore") para instalar e testar em suas publicações.

> [!WARNING]
> É importante dizer, porém, que a cada bloco novo, você cria uma dependência para seu site. Se um dia você desinstalar este bloco, aquelas postagens que os utilizaram terão seu conteúdo perdido ou no mínimo desfigurado. Então use com parcimônia!

Eis aqui exemplos de blocos extras que gostamos:

- [Grids - Layout Builder for WordPress](https://wordpress.org/plugins/grids/ ":ignore")

Outra observação importante é que, ao mudar de tema, seus blocos poderão ter uma aparência bem diferente. Ainda é muito recente a chegada do Gutenberg e nem todos os temas oferecem um bom suporte aos seus recursos (como o alinhamento "Largura ampla", por exemplo). Nossos blocos devem funcionar bem nos temas em geral, mas podem haver diferenças de espaçamento, fonte e alinhamentos dependendo dos estilos de página.
