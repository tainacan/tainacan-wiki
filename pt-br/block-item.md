# Blocos do Item

Os blocos do item são blocos relacionados ao envio ou exibição de um único item. Atualmente, existem 2 blocos com este perfil:

1. A [Galeria de Mídia do Item](#galeria-de-midias-do-item)
2. O [Formulário de Submissão de Itens](#formulário-de-submissão-de-itens)

---

## Galeria de Mídias do Item

[Lançado na versão 0.19](https://tainacan.org/?p=10616 ":ignore"), este bloco busca oferecer uma maneira de se exibir as mídias do item em qualquer página ou post, da mesma maneira que estas são exibidas em uma página de item em temas que oferecem suporte ao Tainacan. É em resumo, uma galeria com o Documento principal e os Anexos do item, exibidos em um carrossel e com recursos de zoom e navegação.

### Configurações Iniciais do Bloco

Logo ao se inserir o bloco, é necessário selecionar qual item será mostrado. Para isso, escolha primeiro a coleção onde será procurado e em seguida o item em si. Quando selecionado, o bloco irá carregar a galeria de mídias. Para evitar que este bloco pese demais a edição, seus recursos de navegação do carrossel e de lightbox com zoom estão desabilitados no editor. Para vê-los em ação, é necessário publicar ou pré-visualizar a página.

![Configurando o bloco de galeria de mídias do item](/_assets/gifs/blocks-item-gallery-1.gif)

### Configurações do Bloco

No painel lateral do editor de blocos, é possível ver uma série de configurações que permitem modificar a aparência e comportamento da galeria. Veja a seguir detalhes sobre algumas destas opções.

![Configurando opções do bloco de galeria de mídias do item](/_assets/gifs/blocks-item-gallery-2.gif)

<!-- tabs:start -->

#### ** Origem da Mídia do Item **

Aqui é decidido se o bloco deverá mostrar o Documento, os Anexos ou os dois juntos. Desse modo, é possível ter mais de um bloco deste inserido na página caso você queira exibir estes elementos de formas diferentes.

#### ** Elementos do Layout **

A galeria de mídias pode funcionar de diferentes modos. Se configurada para exibir somente o carrossel de miniaturas, o clique nestes abrirá o lightbox. Se configurada para exibir ambos o slider principal e o carrossel de miniaturas, então as miniaturas servirão de apoio para a navegação do slider principal, enquanto o clique neste é que abrirá o ligthbox. Caso seus arquivos sejam primariamente documentos como PDFs ou áudio e não faça sentido haver um lightbox com zoom para sua galeria, é possível desabilitar o recurso nesta seção.

#### ** Configurações do Slider Principal **

Aqui podem ser configuradas:

- O tamanho das Setas de navegação do slider principal;
- A altura máxima do slider principal (em relação ao tamanho da tela);
- A largura máxima do slider principal (em relação ao tamanho da área onde está inserido o bloco);
- A opção de não se mostrar o nome do arquivo no slider;
- A opção de não se mostrar a legenda do arquivo no slider;
- A opção de não se mostrar a descrição do arquivo no slider;
- A exibição ou não do botão de download da mídia;

#### ** Configurações do Carrossel de Miniaturas **

Aqui podem ser configuradas:

- A largura máxima do carrossel de miniaturas (em relação ao tamanho da área onde está inserido o bloco);
- A largura dos items do carrossel de miniaturas;
- A opção de não se mostrar o nome do arquivo no carrossel;
- A opção de não se mostrar a legenda do arquivo no carrossel;
- A opção de não se mostrar a descrição do arquivo no carrossel;

#### ** Configurações do Lightbox **

Aqui podem ser configurados:

- O padrão de cor do lightbox onde será mostrado o zoom da imagem (claro ou escuro);
- A opção de não se mostrar o nome do arquivo no lightbox;
- A opção de não se mostrar a legenda do arquivo no lightbox;
- A opção de não se mostrar a descrição do arquivo no lightbox;

<!-- tabs:end -->

### Novidades da galeria

- **Tamanho e recorte das miniaturas** (a partir da versão 0.21.5): a galeria pode carregar as imagens sem recorte ou em outros tamanhos, com a opção “Miniaturas com altura fixa”. Nas páginas públicas do tema, isso depende das configurações do tema (como as do plugin de integração com o Blocksy);
- **Tela cheia em documentos de URL** (a partir da versão 1.3): com a opção “Permitir tela cheia em iframe forçado”, documentos do tipo URL exibidos em iframe podem ser abertos em tela cheia;
- **Capa do PDF no lugar do leitor** (a partir da versão 1.4): a opção “Mostrar a capa do PDF ao invés do leitor embutido” exibe uma imagem de prévia do PDF, em vez de carregar o leitor na página;
- **Botão “Expandir”** (a partir da versão 1.4): aparece ao lado do botão de download e abre a imagem ou a capa do PDF no visualizador ampliado. Vídeos, áudios e conteúdos incorporados mantêm os próprios controles;
- **Layout das miniaturas** (a partir da versão 1.4): nas configurações de miniaturas, a opção “Layout” oferece Carrossel (padrão), Grade ou Lista. Vale também para o bloco de galeria de itens.

## Formulário de Submissão de Itens

Na versão 0.17 do Tainacan, um novo recurso de submissão de itens foi apresentado, que é possível graças a este bloco e algumas configurações feitas na coleção. Para entender o funcionamento dele, recomendamos a leitura da página que trata do assunto como um todo: [Submissão de Itens](/pt-br/item-submission).
