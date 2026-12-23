# Interoperabilidade (OAI-PMH)

O **OAI-PMH** (Protocolo da Iniciativa de Arquivos Abertos para Coleta de Metadados) é um padrão usado por agregadores, bibliotecas e repositórios para coletar metadados de outros acervos. Com ele, um serviço externo consegue ler os itens públicos do seu repositório Tainacan sem acessar o painel.

A partir da versão 1.2, o suporte do Tainacan ao protocolo foi refeito.

## Endereço

O ponto de acesso (endpoint) fica na API REST do site:

```
https://seusite.org/wp-json/tainacan/v2/oai/
```

## Verbos disponíveis

Cada pedido ao endpoint usa um verbo, passado no parâmetro `verb`:

| Verbo | O que retorna |
|-------|---------------|
| `?verb=Identify` | Informações sobre o repositório |
| `?verb=ListMetadataFormats` | Os formatos de metadados disponíveis |
| `?verb=ListSets` | Os conjuntos (sets) em que os registros estão agrupados |
| `?verb=ListRecords` | Os registros (itens) com seus metadados |
| `?verb=GetRecord` | Um registro específico |

Exemplo: `https://seusite.org/wp-json/tainacan/v2/oai/?verb=Identify`

> Nota: Não há opção para ligar ou desligar o OAI-PMH na Página de Configurações. A resposta de `?verb=Identify` mostra o e-mail do administrador do site (o definido nas configurações gerais do WordPress). Se esse endereço não deve ficar público, troque-o por um e-mail institucional antes de divulgar o endpoint.

## Formato dos metadados

Os registros são entregues no formato `oai_dc` (Dublin Core simples), seguindo o **mapeamento para Dublin Core** configurado em cada coleção. Por isso, para que os metadados saiam corretamente, mapeie os metadados da coleção para o Dublin Core nas configurações dos [metadados](/pt-br/metadata.md).

> Nota: Antes de informar o endereço a um agregador, abra `?verb=ListRecords&metadataPrefix=oai_dc` no navegador para conferir quais itens e metadados estão sendo expostos.

## Importar de outro repositório

O caminho inverso, trazer para o Tainacan os registros de outro repositório OAI-PMH, é feito pelo importador OAI-PMH, em Repositório → Importadores. Veja [Importador OAI-PMH](/pt-br/importers.md#importador-oai-pmh).

![Importadores disponíveis, com o OAI-PMH marcado](_assets/images/oai-pmh-acesso-importador.png)

![Tela do Importador OAI-PMH, com os campos Link do URL de origem, Coleção Destino e Registros a serem importados](_assets/images/oai-pmh-importador.png)
