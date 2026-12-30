---
name: folders-redes-sociais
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
- Antes de criar ou arquivar um design, liste as subpastas do projeto `Artes Vavatur` e use os IDs retornados naquele momento caso tenham mudado.
- Todo design novo criado para este fluxo deve ser movido para `Gerados` com `move_item_to_folder`.
- Use um design aprovado de `Exemplos` como ponto de partida para `copy_design`. O modelo de referência atual é `DAHYfX7z_kg` (“Caldas Novas”); escolha-o quando for adequado, mas adapte livremente a composição ao orçamento. Edite somente a cópia; nunca altere o original.
- Liste o conteúdo de `Logo` antes de criar para detectar novas versões. A pasta tinha `MAHfO2vvzQE` (“Logo Nova - Editado”) e `MAHfOyDtwaY` (“Logo Nova”); prefira a versão editada quando ela continuar disponível.

## Fluxo

1. Entenda o orçamento e identifique destino, datas, origem, passageiros, hotel, inclusões, valores e condições. Quando o preço vier do banco de orçamentos, use também a skill `orcamento` para consultar os registros válidos e escolher a opção mais barata compatível com os passageiros.
2. Se faltar informação essencial para o preço, pergunte antes de montar a arte. Não invente origem, datas, idade do adolescente, validade ou inclusões.
3. Pesquise fotos reais do hotel ou complexo ofertado. Priorize o site oficial do hotel/grupo e fontes públicas com licença ou permissão clara. Não use imagem gerada por IA quando o usuário pediu foto real. Se a imagem for de terceiro, registre a fonte e a licença na resposta ou no material quando couber.
4. Faça upload das fotos escolhidas e da logo para o Canva quando ainda não estiverem disponíveis como assets.
5. Sempre escolha o modelo aprovado mais adequado em `Exemplos` e crie uma cópia editável com `copy_design`. O modelo serve como base, não como grade rígida: a composição pode ser adaptada ao orçamento e às prioridades de leitura. Nunca comece uma arte do zero com geradores do Canva.
6. Abra a cópia com `read_design` usando `open_transaction: true` e use o `transaction_id` retornado para editar via `edit_design`. Substitua os textos e as mídias do modelo pelos dados do orçamento e pelos assets reais aprovados. Use `resize_design` pelo MCP se precisar ajustar o formato para 1080×1350. Faça todas as alterações na cópia e preserve o design original.
7. Não use Canva AI nem ferramentas de geração de conteúdo. Não chame `create_design`, `generate_image`, `create_video` ou outro gerador do Canva. Para imagens e vídeos, pesquise mídias reais com licença ou autorização adequada e importe-as como assets pelo MCP. O fluxo obrigatório é copiar o modelo e editar a cópia via MCP; se essa via falhar, pare e informe o usuário, sem trocar para geração por IA.
8. Apresente a prévia das alterações e obtenha aprovação explícita antes de salvar. Após a aprovação, finalize a transação com `edit_design` usando `finalize: "commit"`; depois confira texto e dimensões com `read_design`.
9. Mova o novo design para `Gerados` com `move_item_to_folder` e confirme que aparece na pasta.
10. Entregue o link editável ou de visualização, o resumo dos dados usados e, quando relevante, a fonte das mídias. Informe que o modelo original permaneceu intacto.

## Regras de conteúdo

- Use português brasileiro e formatação monetária brasileira.
- Quando a condição estiver confirmada no orçamento ou com o fornecedor, destaque o preço parcelado no formato `10x de R$ 499,00`, em vez do valor total cheio. Mostre apenas essa forma de preço; não exiba o valor total, o valor por pessoa ou o detalhamento das parcelas.
- Não invente quantidade de parcelas, valor de cada parcela, juros ou ausência de juros. Calcule o valor da parcela a partir do total somente se o orçamento confirmar a quantidade de parcelas, parcelas iguais e que não há acréscimos. Se não houver condição parcelada confirmada, obtenha essa informação com o usuário ou fornecedor antes de incluir preço na arte; não substitua pelo valor cheio.
- Use somente branco (`#FFFFFF`), azul Vavatur (`#025B78`) e amarelo Vavatur (`#F9D51D`) nos elementos gráficos e tipográficos. Os tons foram extraídos da logo `Logo Nova - Editado`; o amarelo da logo tem gradiente, e `#F9D51D` é seu tom amarelo mais recorrente. Distribua as três cores com contraste e legibilidade, sem acrescentar outras cores à paleta. Mantenha fotos reais em suas cores naturais.
- Inclua em todas as artes, uma única vez e em um rodapé legível, estas informações institucionais: `Faça sua reserva 31 99259-5671`; `@vavaturturismo`; `Cotação sujeita à disponibilidade e alteração de preço; sem garantia de cabine`. É permitido reorganizar, quebrar em linhas e ajustar o tamanho do rodapé para caber na composição; não omita nem reescreva o telefone, o Instagram ou o aviso.
- Evite repetir qualquer informação. Cada dado aparece uma única vez na arte, mesmo que isso exija remover texto de apoio, selo ou rodapé redundante.
- Priorize poucos dados de alto impacto para leitura rápida: destino ou experiência, período/duração, parcela confirmada, até alguns itens inclusos que sejam bons diferenciais e chamada para ação. Omita detalhes secundários que não ajudem a pessoa a decidir ou entrar em contato.
- Não detalhe tarifas, taxas, seguro, bebidas ou outros componentes do preço, nem apresente valores por pessoa ou por categoria de passageiro.
- Se o orçamento informar o que está incluso, destaque esses itens em uma seção curta, por exemplo pacote de bebidas, acesso a parques, transporte ou refeições. Só apresente como incluso aquilo que o orçamento confirmar; não confunda opcionais ou itens cobrados à parte com inclusões.
- Mostre o número correto de diárias e as inclusões reais do orçamento.
- Não salve um novo orçamento no Notion sem confirmação explícita do usuário; criar o folder e salvar o design no workspace são ações separadas.
