---
name: gerar-midias-sociais
description: "Cria folders e posts de viagem em HTML/CSS para redes sociais, com composição profissional, fotos reais e identidade visual da Vavatur."
---

# Folders para redes sociais | Vavatur

Use esta skill quando a pessoa pedir um folder, post ou arte de viagem para redes sociais. Crie a composição em HTML/CSS editável e mantenha o arquivo-fonte para os ajustes solicitados na conversa.

## Direção visual

- Dê destaque ao título e à foto ampla. Agrupe período, duração e ocupação em uma faixa de leitura rápida. Quando houver várias paradas, mostre o itinerário em uma linha com os nomes na ordem da viagem. Organize os detalhes e as inclusões em seções com títulos curtos. Mantenha parcela, condição de pagamento e validade juntas. Use um rodapé amarelo com texto azul para a reserva.
- Restrinja a paleta gráfica ao azul Vavatur (`#025B78`), amarelo (`#FFC800`) e branco (`#FFFFFF`). Dê ao azul e ao amarelo áreas visíveis e combine as duas cores nos mesmos blocos, como uma faixa azul com rótulo amarelo, um bloco amarelo com texto azul ou um bloco azul com valor em amarelo. Use branco para texto de apoio sobre azul e para separar seções. Preserve as cores naturais da foto.
- Use cantos arredondados consistentes em etiquetas e blocos de conteúdo, em tamanho generoso como no exemplo, sem arredondar cada elemento individualmente. Use uma ou duas famílias tipográficas, com pesos e tamanhos bem definidos. Garanta contraste e legibilidade em celular. Evite excesso de caixa alta, sombras pesadas, contornos, gradientes, cartões repetidos, ícones e emojis decorativos.
- Use uma grade de alinhamento e espaçamentos consistentes para manter cabeçalho, foto, detalhes e rodapé próximos. Ajuste a altura das seções ao conteúdo e distribua os dados em colunas quando houver espaço para leitura. Se uma seção ficar vazia, reorganize os blocos vizinhos ou ajuste a altura da foto. Reserve espaço entre grupos e nas margens, evitando faixas grandes sem conteúdo e cartões com altura sobrando.
- Toda arte deve incluir uma foto real do destino, hotel, navio ou experiência, originalmente baixada da internet. Antes de baixar outra, procure em `artes/assets/` uma imagem já obtida que corresponda à oferta, tenha resolução e enquadramento adequados e possa ser reutilizada conforme as restrições registradas. Se houver uma adequada, reutilize-a; se não, pesquise e baixe outra. Priorize canais oficiais do fornecedor, hotel ou órgão de turismo; registre URL e restrições de uso. Imagens enviadas pelo usuário podem ser complementares, mas não substituem a foto obtida da internet. Não use imagem gerada por IA nem uma imagem genérica como se fosse o local anunciado.
- A imagem de referência fornece somente direção visual; não copie dela dados, preço, itinerário, inclusões ou promessas. Use apenas informações confirmadas para a oferta atual e siga sempre as regras de conteúdo desta skill.
- Use a logo oficial em `artes/assets/logo.png`. Copie-a para `assets/Logo.png` no projeto da arte; preserve o arquivo original, as proporções e as cores, sem recortar, recolorir ou redesenhar. Inclua-a uma vez na composição quando permanecer legível no tamanho final.
- Se não houver imagem adequada em `artes/assets/` e não for possível baixar uma foto real apropriada da internet, não entregue a arte como final nem substitua a foto por um placeholder ou imagem enviada pelo usuário. Explique que a imagem online obrigatória não pôde ser obtida e aguarde uma fonte acessível para concluir.

## Dados e preço

1. Extraia do pedido e dos documentos disponíveis destino, origem quando relevante, datas, duração, passageiros, hospedagem, inclusões, preço, condição de pagamento e validade. Não invente nem transforme estimativas em fatos.
2. Se a oferta vier do banco de orçamentos, use também `$gerenciar-orcamentos` para consultar o registro válido compatível com a viagem. O cadastro de orçamento e a criação da arte são ações separadas.
3. Pergunte em uma única mensagem pelos dados essenciais ausentes. Não invente origem, datas, idade de adolescente, validade, inclusões ou condição de pagamento.
4. Só destaque preço parcelado quando a condição estiver confirmada no orçamento ou pelo fornecedor. Mostre somente no formato confirmado, por exemplo `10x de R$ 499,00`; não mostre o valor total, o preço por pessoa ou o detalhamento das parcelas. Calcule parcelas somente se estiverem confirmadas a quantidade, igualdade e ausência de acréscimos.
5. Se não houver condição parcelada confirmada, não inclua preço na arte; pergunte ao usuário ou ao fornecedor pela condição antes de exibir um preço.
6. Inclua os dados confirmados que ajudam o cliente a avaliar a oferta. Conforme o tipo de viagem, mostre origem e destino, datas e duração, passageiros, paradas e horários relevantes, hotel ou navio, categoria de quarto ou cabine, regime de refeições, transporte, bagagem, passeios, inclusões, condições de pagamento e validade. Identifique claramente o que está incluído e o que é opcional ou cobrado à parte. Siga as regras de preço acima.
7. Agrupe informações relacionadas em blocos como `Roteiro`, `Hospedagem` ou `O que inclui`, usando rótulos curtos e listas. Antes de retirar um dado relevante por falta de espaço, ajuste a proporção da foto, a distribuição em colunas e os espaçamentos. Mantenha o texto legível em tela pequena.

## Composição e arquivos

1. Escolha a proporção adequada ao canal. Se não for especificado e fizer sentido para a oferta, use feed vertical 4:5 (`1080 × 1350 px`). Use story vertical 9:16 (`1080 × 1920 px`) quando solicitado. Mantenha o conteúdo importante dentro de margens seguras.
2. Construa a arte como um artboard de dimensões fixas em HTML/CSS, sem navegação, controles de aplicativo ou conteúdo fora da peça. Organize cabeçalho, foto, faixas, etiquetas, blocos arredondados e rodapé com CSS Grid/Flexbox e tipografia escalável; não posicione elementos às cegas com coordenadas arbitrárias.
3. Salve o projeto em `artes/gerados/<slug-da-oferta>/index.html`. Mantenha fotos baixadas da internet na biblioteca compartilhada `artes/assets/`, com nomes descritivos que não sobrescrevam arquivos existentes. Registre em `artes/assets/sources.md` o nome do arquivo, destino ou assunto, URL de origem, data do download e restrições declaradas. Em cada projeto, registre em `sources.md` o asset reutilizado ou baixado e sua fonte. Referencie a foto na página com caminho local relativo, por exemplo `../../assets/<arquivo>`, e a cópia local da logo como `assets/Logo.png`. Se já existir uma pasta para a mesma oferta, edite o HTML existente para preservar a continuidade dos ajustes; não crie cópias numeradas a cada revisão.
4. Não use Canva, Canva MCP, ferramentas de geração de imagem nem editores visuais remotos para compor a arte. O HTML/CSS é a fonte editável.
5. Abra a página em um navegador ou ferramenta de prévia disponível e confira a peça nas dimensões escolhidas e em escala de celular. Revise a presença de azul e amarelo nos blocos, áreas vazias, completude dos dados relevantes, corte da foto, quebras de linha, contraste e legibilidade do rodapé. Ajuste o HTML antes de entregar. Se a prévia estiver indisponível, entregue o HTML e informe que a revisão visual está pendente.
6. Quando a renderização estiver disponível, salve uma prévia PNG do artboard junto ao HTML. Entregue o link para o HTML, a prévia e as fontes das fotos.

## Conteúdo obrigatório

- Inclua exatamente uma vez, em um rodapé legível, estas informações: `Faça sua reserva 31 99259-5671`; `@vavaturturismo`; `Cotação sujeita à disponibilidade e alteração de preço`.
- Não repita telefone, Instagram, chamada de reserva ou dados da oferta em selos, títulos e textos de apoio. O rodapé já é a chamada para reserva; não acrescente outra CTA redundante.
- Use português brasileiro e formatação monetária brasileira.
- Preserve o aviso de disponibilidade e alteração de preço no rodapé. Não prometa preço, vaga, cabine ou disponibilidade.
- Não crie nem atualize um orçamento no Notion sem confirmação explícita. Criar ou revisar o HTML não autoriza cadastrar dados no Notion.
