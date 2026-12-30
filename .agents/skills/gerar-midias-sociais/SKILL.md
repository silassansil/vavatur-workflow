---
name: gerar-midias-sociais
description: "Cria folders de viagens para redes sociais no Canva por cópia e edição via MCP, sem geração por IA, preservando a identidade visual da Vavatur e arquivando cada novo design no workspace."
---

# Folders Redes Sociais

Use esta skill quando o usuário pedir um folder, post ou arte de orçamento de viagem para redes sociais.

## Workspace do Canva

- O projeto do Canva é `Artes Vavatur`, ID `FAHefcD_rQ8`.
- A estrutura atual do projeto é:
  - `Gerados`, ID `FAHfPPUApUA`: destino de todos os folders finais criados por esta skill.
  - `Exemplos`, ID `FAHfPNBGwzM`: referências visuais e modelos aprovados.
  - `Logo`, ID `FAHfO5h4Fr0`: logos e assets de identidade da empresa.
- Antes de copiar ou arquivar um design, liste as subpastas de `Artes Vavatur` e use os IDs retornados naquela consulta.
- Antes de copiar, use `list_folder_items` para listar os designs de `Exemplos` e escolha um modelo aprovado. O modelo de referência conhecido é `DAHYfX7z_kg` (“Caldas Novas”); use-o se ainda estiver disponível e for adequado, mas adapte livremente a composição ao orçamento. Edite somente a cópia; nunca altere o original.
- Liste o conteúdo de `Logo` antes de criar e prefira `Logo Nova - Editado` se estiver disponível.

## Campos das chamadas do Canva MCP

- Inclua `user_intent` conciso em cada chamada do Canva, mesmo que apareça como opcional na assinatura. Só envie `model_info` se os valores exatos forem conhecidos; não os adivinhe.
- `list_folder_items`: `folder_id` é obrigatório; `item_types` aceita `folder`, `design` ou `image`. Se houver `continuation`, repasse o token na próxima página com os mesmos filtros.
- `copy_design`: informe o `design_id` do modelo; `page_numbers` é opcional e enumera páginas começando em 1. Se omitido, copia todas as páginas.
- `read_design`: informe `design_id`. `filter.fields` aceita `design_metadata`, `page_metadata`, `design_content`, `thumbnails` e `presenter_notes`. Para abrir a transação, use `open_transaction: true` e inclua `thumbnails`; solicite `design_content` para inspecionar o texto. A resposta fornece o `transaction_id`.
- `edit_design`: informe `transaction_id`; `operations` recebe as operações de edição aceitas pelo schema atual. O MCP expõe esses objetos como tipos internos, então consulte a definição disponível na chamada e não invente nomes ou formatos. `finalize` aceita `commit`, `cancel` ou `keep_open`; só use `commit` depois da aprovação da prévia.
- `resize_design`: exige `design_id` e `design_type`. Para tamanho personalizado, use `{type: "custom", width: 1080, height: 1350}`. A ferramenta cria outro design e deixa a origem intacta; continue com o `design_id` retornado. Prefira um modelo já no tamanho final para evitar cópias intermediárias.
- `upload_asset_from_url`: informe `name` e uma URL pública HTTPS em `url`, ou um `asset_file` com `download_url` e `file_id`. `create_upload_url` recebe `user_intent`; depois envie os bytes em um POST único para `uploadUrl`, com `Content-Type: application/octet-stream`.
- `move_item_to_folder`: informe `item_id` e `to_folder_id`.

## Fluxo

1. Entenda o orçamento e identifique destino, datas, origem, passageiros, hotel, inclusões, valores e condições. Quando o preço vier do banco de orçamentos, use também a skill `gerenciar-orcamentos` para consultar os registros válidos e escolher a opção mais barata compatível com os passageiros.
2. Se faltar informação essencial para o preço, pergunte antes de montar a arte. Não invente origem, datas, idade do adolescente, validade ou inclusões.
3. Confira as dimensões do modelo com `read_design` e escolha um modelo 1080×1350. Crie a cópia editável com `copy_design`. Se precisar mudar o tamanho, use `resize_design` no modelo como cópia de trabalho, siga o `design_id` retornado e não chame também `copy_design`. O modelo serve como base, não como grade rígida: adapte a composição ao orçamento e às prioridades de leitura.
4. Pesquise fotos reais do hotel ou complexo ofertado. Priorize o site oficial do hotel/grupo e fontes públicas com licença ou permissão clara. Não substitua uma foto real solicitada por imagem gerada por IA. Registre a fonte e a licença da mídia de terceiros na resposta ou no material quando couber.
5. Faça upload via MCP das fotos e da logo que ainda não estiverem disponíveis como assets, usando `upload_asset_from_url` para URLs públicas ou `create_upload_url` para arquivos acessíveis localmente.
6. Abra a cópia de trabalho com `read_design`, usando `open_transaction: true` e `filter.fields` com `thumbnails` e `design_content`. Use o `transaction_id` retornado para editar via `edit_design`. Substitua os textos e as mídias do modelo pelos dados do orçamento e pelos assets reais aprovados.
7. Não use Canva AI nem ferramentas de geração de conteúdo. Não chame `create_design`, `generate_image`, `create_video` ou outro gerador do Canva. O fluxo obrigatório é copiar o modelo e editar a cópia via MCP; se essa via falhar, pare e informe o usuário, sem trocar para geração por IA.
8. Apresente a prévia das alterações e obtenha aprovação explícita antes de salvar. Após a aprovação, finalize a transação com `edit_design` usando `finalize: "commit"`; depois confira texto e dimensões com `read_design`.
9. Mova o novo design para `Gerados` com `move_item_to_folder` e confirme que aparece na pasta.
10. Entregue o link editável ou de visualização, o resumo dos dados usados e, quando relevante, a fonte das mídias.

## Regras de conteúdo

- Use português brasileiro e formatação monetária brasileira.
- Quando a condição estiver confirmada no orçamento ou com o fornecedor, destaque o preço parcelado no formato `10x de R$ 499,00`, em vez do valor total cheio. Mostre apenas essa forma de preço; não exiba o valor total, o valor por pessoa ou o detalhamento das parcelas.
- Não invente quantidade de parcelas, valor de cada parcela, juros ou ausência de juros. Calcule o valor da parcela a partir do total somente se o orçamento confirmar a quantidade de parcelas, parcelas iguais e que não há acréscimos. Se não houver condição parcelada confirmada, obtenha essa informação com o usuário ou fornecedor antes de incluir preço na arte; não substitua pelo valor cheio.
- Use somente branco (`#FFFFFF`), azul Vavatur (`#025B78`) e amarelo Vavatur (`#F9D51D`) nos elementos gráficos e tipográficos. Os tons foram extraídos da logo `Logo Nova - Editado`; o amarelo da logo tem gradiente, e `#F9D51D` é seu tom amarelo mais recorrente. Distribua as três cores com contraste e legibilidade, sem acrescentar outras cores à paleta. Mantenha fotos reais em suas cores naturais.
- Inclua em todas as artes, uma única vez e em um rodapé legível, estas informações institucionais: `Faça sua reserva 31 99259-5671`; `@vavaturturismo`; `Cotação sujeita à disponibilidade e alteração de preço; sem garantia de cabine`. É permitido reorganizar, quebrar em linhas e ajustar o tamanho do rodapé para caber na composição; não omita nem reescreva o telefone, o Instagram ou o aviso.
- Não repita dados da oferta em títulos, selos ou textos de apoio. O rodapé institucional obrigatório permanece uma vez; não duplique telefone, Instagram ou chamada de reserva em outra área.
- Priorize poucos dados de alto impacto para leitura rápida: destino ou experiência, período/duração, parcela confirmada e diferenciais inclusos. O rodapé obrigatório já contém a chamada para reserva; não acrescente outra CTA redundante.
- Não detalhe tarifas, taxas, seguro, bebidas ou outros componentes do preço, nem apresente valores por pessoa ou por categoria de passageiro.
- Mostre o número correto de diárias e destaque somente inclusões confirmadas, em uma seção curta. Não confunda opcionais ou itens cobrados à parte com inclusões.
- Não salve um novo orçamento no Notion sem confirmação explícita do usuário; criar o folder e salvar o design no workspace são ações separadas.
