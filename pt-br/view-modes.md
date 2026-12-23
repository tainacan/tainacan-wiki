# Modos de Visualização

Os **modos de visualização** definem como uma lista de itens é exibida: em tabela, em cartões, em mosaico, em um mapa etc. Eles estão disponíveis nas listas de itens do painel administrativo, nas páginas públicas de coleções e do repositório e no bloco de [Busca Facetada](/pt-br/blocks-items.md). O visitante pode trocar de modo pelo seletor que fica acima da lista.

![Menu “Visualização” aberto na lista de itens do painel, com os modos disponíveis](_assets/images/modos-de-visualizacao-menu.png)

## Modos disponíveis

| Modo | Como exibe os itens |
|------|---------------------|
| **Tabela** | Uma linha por item, com os metadados em colunas |
| **Cartões** | Cartões com miniatura, título, descrição e alguns metadados |
| **Fichas** | Fichas com a miniatura e a lista de metadados exibidos |
| **Lista** | Uma lista com miniatura e metadados |
| **Miniaturas** | Uma grade de miniaturas, com o título de cada item |
| **Masonry** | Miniaturas em colunas, mantendo a proporção de cada imagem, como um mural |
| **Mosaico** | Miniaturas em faixas justificadas, com alturas que se ajustam para preencher cada linha. Funciona melhor com imagens na horizontal (a partir da versão 0.21.7) |
| **Mapa** | Os itens marcados em um mapa, a partir de um metadado de [GeoCoordenada](/pt-br/metadata.md#geocoordenada-geolocalização) (a partir da versão 0.20) |
| **Slides** | Itens em tela cheia, um de cada vez, mostrando o documento do item, como uma apresentação de slides |

Lista de itens no modo Cartões:

![Lista de itens no modo Cartões](_assets/images/modo-cartoes.png)

Lista de itens no modo Mosaico:

![Lista de itens no modo Mosaico](_assets/images/modo-mosaico.png)

Temas e plugins podem registrar outros modos. O plugin [Modos de Visualização Extras](/pt-br/plugin-extra-view-modes.md), por exemplo, oferece modos adicionais.

> Nota: A partir da versão 0.21.7, o modo “Mosaico” passou a fazer parte do Tainacan. Quem usava o modo mosaico experimental do plugin de modos extras continua com os links antigos funcionando.

## Escolher os modos de uma coleção

O painel administrativo tem os seus próprios modos, como Tabela, Cartões, Miniaturas e Mosaico. O modo “Slides”, de tela cheia, é só das páginas públicas. Para as páginas públicas:

1. Acesse as configurações da coleção;
2. Em “Opções da lista de itens”, no campo “Modos de visualização dos itens na lista pública”, marque em “Modos de visualização ativados” os modos que o visitante poderá usar;
3. Escolha o modo marcado como “Padrão”, que abre primeiro;
4. Clique em “Concluir”.

Para as listas do repositório e de termos, os modos padrão são definidos na [Página de Configurações](/pt-br/settings-page.md), na seção “Opções padrão da lista de itens no tema”.

## Modo Mapa

Para que o modo Mapa mostre os itens:

- A coleção precisa ter pelo menos um metadado do tipo GeoCoordenada ativo;
- Esse metadado deve estar configurado com “Por padrão” em “Exibir na listagem”, ou ser escolhido no botão de metadados, na barra de busca;
- No site público, o modo Mapa precisa estar habilitado nas configurações da coleção.

Itens sem localização aparecem esmaecidos na lista lateral. Os resultados são paginados, e a quantidade de itens por página pode ser ajustada abaixo da lista.

## Metadados exibidos

Os modos que mostram metadados (Tabela, Fichas, Cartões etc.) usam a configuração “Exibir na listagem” de cada [metadado](/pt-br/metadata.md). Outros metadados podem ser escolhidos no botão acima da lista: “Metadados mostrados”, nas páginas públicas, e “Metadados”, no painel administrativo. No painel, esse botão fica desativado nos modos Cartões e Mosaico, que mostram sempre os mesmos campos.

## Carregamento das imagens (BlurHash)

Enquanto as miniaturas carregam, os modos Masonry e Mosaico mostram uma prévia borrada de cada imagem (técnica chamada BlurHash). Em coleções muito grandes, isso pode deixar a lista mais lenta. A partir da versão 1.4, é possível desativar o recurso definindo a constante `TAINACAN_DISABLE_BLURHASH` como `true` no arquivo `wp-config.php`.
