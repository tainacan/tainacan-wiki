# Busca e Busca Avançada

As listas de itens do Tainacan, tanto no painel administrativo quanto nas páginas públicas e no bloco de [Busca Facetada](/pt-br/blocks-items.md), oferecem três formas de encontrar itens, que podem ser combinadas:

- A **busca textual**, pelo campo de busca acima da lista;
- A **busca avançada**, que monta critérios com metadados específicos;
- Os **[filtros](/pt-br/filters.md)**, configurados para cada coleção ou para o repositório.

## Busca textual

Digite um termo no campo de busca e pressione Enter. Por padrão, o Tainacan procura o termo no título, na descrição e em todos os metadados textuais dos itens. Esse comportamento pode ser ajustado na [Página de Configurações](/pt-br/settings-page.md), na seção “Busca e desempenho”, e é explicado em detalhes em [Mecanismo de Busca](/pt-br/search-engine.md).

![Campo de busca da lista de itens, com o termo “gato” digitado](_assets/images/busca-campo-de-busca.png)

### Frase inteira ou cada palavra

- A partir da versão 0.19.2, a busca textual procura a **frase inteira** digitada. Ao buscar `casa de farinha`, por exemplo, só aparecem itens com essa sequência exata de palavras.
- A partir da versão 1.3, a opção **“Pesquisar cada palavra separadamente por padrão”**, em Configurações → Busca e desempenho, faz a busca considerar cada palavra separadamente: aparecem os itens que tenham qualquer uma delas. Mesmo com essa opção ativa, colocar o termo entre aspas (`"casa de farinha"`) busca a frase exata.

### Pesquise enquanto você digita

Com a opção **“Pesquise enquanto você digita”** ativa em Configurações → Busca e desempenho, os resultados são atualizados enquanto o termo é digitado, sem precisar pressionar Enter. Termos com menos de dois caracteres só são buscados com Enter. A opção vem desligada.

![Lista de itens já filtrada enquanto o termo é digitado](_assets/images/busca-pesquise-enquanto-digita.png)

### Ordenação por relevância

A partir da versão 1.5, enquanto houver um termo no campo de busca e nenhuma outra ordenação tiver sido escolhida, os resultados são ordenados por **relevância**, e a opção “Relevância” aparece na ordenação da lista. A ordem é:

1. Frase inteira no título;
2. Todas as palavras no título;
3. Qualquer uma das palavras no título;
4. Frase na descrição;
5. Os demais resultados, por data de criação.

Esse comportamento vem ativado e pode ser desligado em Configurações → Busca e desempenho, na opção “Ordenar resultados de busca textual por relevância”. A escolha automática da relevância não é salva como preferência de ordenação do usuário.

### Busca no conteúdo dos documentos

Quando a opção “Extração de conteúdo PDF” está ativa nas Configurações, o texto extraído dos documentos PDF também entra na busca textual. Veja [Indexação de PDF](/pt-br/indexing-pdf.md).

## Busca avançada

A busca avançada permite combinar critérios sobre metadados específicos, como “Autor contém Silva” e “Data é posterior a 1950”.

1. Na lista de itens, clique em “Busca avançada”, ao lado do campo de busca;
2. Escolha um metadado, um operador de comparação e o valor buscado;
3. Para incluir mais critérios, clique em “Adicionar outro critério de busca”;

![Busca avançada aberta, com o critério Câmera, Contém, Canon](_assets/images/busca-avancada.png)
4. Clique em “Aplicar” para ver os resultados. Os critérios continuam visíveis no painel da busca avançada, onde podem ser alterados ou removidos. No painel administrativo, “Fechar busca” desfaz a busca avançada.

![Resultado da busca avançada, com o critério no painel acima da lista](_assets/images/busca-avancada-resultado.png)

### Operadores “Possui valor” e “Não possui valor”

A partir da versão 1.0.1, além de comparar valores (igual, contém, maior que etc.), é possível usar os operadores **“Possui valor”** e **“Não possui valor”**. Eles encontram os itens que têm, ou que não têm, algum valor preenchido em um metadado. São úteis para revisar a catalogação, por exemplo, para listar os itens que ainda estão sem data.

### Quais metadados aparecem na busca avançada

Cada metadado tem a opção **“Oferecer na busca avançada”**, na sua tela de edição (veja [Metadados](/pt-br/metadata.md)). A partir da versão 1.0, ela permite escolher quais metadados aparecem na busca avançada. A partir da versão 1.3, ela tem três valores:

- **“Por padrão”**: o metadado já aparece como critério, pronto para preencher, quando a busca avançada é aberta;
- **“Opcional”**: o metadado fica disponível na lista para ser escolhido. É o valor padrão;
- **“Nunca”**: o metadado não aparece na busca avançada.

Critérios predefinidos que ficarem vazios não são aplicados. Abrir e fechar a busca avançada sem preencher nada não altera os resultados.

> Nota: Metadados compostos não aparecem na busca avançada, apenas os seus metadados filhos.

> Nota: A busca avançada pode ser escondida por função de usuário (veja [Aparência do Admin](/pt-br/admin-appearance.md)) e, no bloco de Busca Facetada, pela opção “Esconder a busca avançada”.
