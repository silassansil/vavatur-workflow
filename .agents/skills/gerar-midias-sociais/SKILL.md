---
name: gerar-midias-sociais
description: "Cria folders e posts de viagem em HTML/CSS para redes sociais, com composição profissional, fotos reais e identidade visual da Vavatur."
---

# Folders para redes sociais | Vavatur

Use esta skill quando a pessoa pedir um folder, post ou arte de viagem para redes sociais. Crie a composição em HTML/CSS editável e mantenha o arquivo-fonte para os ajustes solicitados na conversa.

## Direção visual

- A arte deve parecer uma peça profissional de turismo, com hierarquia clara e leitura rápida em tela pequena. Use como referência visual o exemplo fornecido pelo usuário: composição vertical em faixas, cabeçalho com logo e título, fotografia ampla, etiquetas sobre a imagem, faixa de rota, blocos arredondados de detalhes/preço e rodapé colorido. Inspire-se nessa linguagem sem copiar literalmente a arte ou seus textos.
- Dê protagonismo ao destino e à fotografia. Como ponto de partida, organize o conteúdo nesta ordem: logo e tipo da viagem junto ao título/destino; rota e data curta; foto principal ampla; etiquetas pequenas para duração, datas ou passageiros sobre a base da foto quando confirmados; faixa de rota quando acrescentar clareza; detalhes confirmados e preço permitido em blocos lado a lado ou empilhados; rodapé institucional. Omita as partes para as quais não haja dados úteis e adapte a composição ao conteúdo, sem apertar tudo para seguir um molde.
- Use a paleta Vavatur: branco (`#FFFFFF`), azul (`#025B78`) e amarelo (`#FFC800`) nos elementos gráficos, mantendo a fotografia em suas cores naturais. O azul pode aparecer como fundo azul-claro usando uma transparência do próprio azul da marca. Use amarelo para destaques e blocos curtos; azul para faixas e áreas de contraste; branco para respiro e legibilidade. Não introduza outro tom de azul nem cores adicionais na composição.
- Use cantos arredondados consistentes em etiquetas e blocos de conteúdo, em tamanho generoso como no exemplo, sem arredondar cada elemento individualmente. Use uma ou duas famílias tipográficas, com pesos e tamanhos bem definidos. Garanta contraste e legibilidade em celular. Evite excesso de caixa alta, sombras pesadas, contornos, gradientes, cartões repetidos, ícones e emojis decorativos.
- Crie uma composição específica para a oferta e para a foto disponível. Use alinhamento, escala tipográfica, recortes e espaço negativo para criar interesse; não aplique mecanicamente o mesmo arranjo em todas as artes.
- Toda arte deve incluir uma foto real do destino, hotel, navio ou experiência, originalmente baixada da internet. Antes de baixar outra, procure em `artes/assets/` uma imagem já obtida que corresponda à oferta, tenha resolução e enquadramento adequados e possa ser reutilizada conforme as restrições registradas. Se houver uma adequada, reutilize-a; se não, pesquise e baixe outra. Priorize canais oficiais do fornecedor, hotel ou órgão de turismo; registre URL e restrições de uso. Imagens enviadas pelo usuário podem ser complementares, mas não substituem a foto obtida da internet. Não use imagem gerada por IA nem uma imagem genérica como se fosse o local anunciado.
- A imagem de referência fornece somente direção visual; não copie dela dados, preço, itinerário, inclusões ou promessas. Use apenas informações confirmadas para a oferta atual e siga sempre as regras de conteúdo desta skill.
- Use a logo oficial em `artes/logo/Logo.png`. Copie-a para `assets/Logo.png` no projeto da arte; preserve o arquivo original, as proporções e as cores, sem recortar, recolorir ou redesenhar. Inclua-a uma vez na composição quando permanecer legível no tamanho final.
- Se não houver imagem adequada em `artes/assets/` e não for possível baixar uma foto real apropriada da internet, não entregue a arte como final nem substitua a foto por um placeholder ou imagem enviada pelo usuário. Explique que a imagem online obrigatória não pôde ser obtida e aguarde uma fonte acessível para concluir.
- Mostre poucos dados de alto impacto: destino ou experiência, período ou duração, preço permitido pelas regras abaixo e diferenciais confirmados. Não tente encaixar todo o orçamento na arte.

## Dados e preço

1. Extraia do pedido e dos documentos disponíveis destino, origem quando relevante, datas, duração, passageiros, hospedagem, inclusões, preço, condição de pagamento e validade. Não invente nem transforme estimativas em fatos.
2. Se a oferta vier do banco de orçamentos, use também `$gerenciar-orcamentos` para consultar o registro válido compatível com a viagem. O cadastro de orçamento e a criação da arte são ações separadas.
3. Pergunte em uma única mensagem pelos dados essenciais ausentes. Não invente origem, datas, idade de adolescente, validade, inclusões ou condição de pagamento.
4. Só destaque preço parcelado quando a condição estiver confirmada no orçamento ou pelo fornecedor. Mostre somente no formato confirmado, por exemplo `10x de R$ 499,00`; não mostre o valor total, o preço por pessoa ou o detalhamento das parcelas. Calcule parcelas somente se estiverem confirmadas a quantidade, igualdade e ausência de acréscimos.
5. Se não houver condição parcelada confirmada, não inclua preço na arte; pergunte ao usuário ou ao fornecedor pela condição antes de exibir um preço.
6. Mostre o número correto de diárias e apenas inclusões confirmadas. Não apresente tarifas, taxas, seguro, bebidas, opcionais ou componentes cobrados à parte como inclusões. Não detalhe preço por categoria de passageiro.

## Composição e arquivos

1. Escolha a proporção adequada ao canal. Se não for especificado e fizer sentido para a oferta, use feed vertical 4:5 (`1080 × 1350 px`). Use story vertical 9:16 (`1080 × 1920 px`) quando solicitado. Mantenha o conteúdo importante dentro de margens seguras.
2. Construa a arte como um artboard de dimensões fixas em HTML/CSS, sem navegação, controles de aplicativo ou conteúdo fora da peça. Organize cabeçalho, foto, faixas, etiquetas, blocos arredondados e rodapé com CSS Grid/Flexbox e tipografia escalável; não posicione elementos às cegas com coordenadas arbitrárias.
3. Salve o projeto em `artes/gerados/<slug-da-oferta>/index.html`. Mantenha fotos baixadas da internet na biblioteca compartilhada `artes/assets/`, com nomes descritivos que não sobrescrevam arquivos existentes. Registre em `artes/assets/sources.md` o nome do arquivo, destino ou assunto, URL de origem, data do download e restrições declaradas. Em cada projeto, registre em `sources.md` o asset reutilizado ou baixado e sua fonte. Referencie a foto na página com caminho local relativo, por exemplo `../../assets/<arquivo>`, e copie `artes/logo/Logo.png` para `assets/Logo.png` no projeto. Se já existir uma pasta para a mesma oferta, edite o HTML existente para preservar a continuidade dos ajustes; não crie cópias numeradas a cada revisão.
4. Não use Canva, Canva MCP, ferramentas de geração de imagem nem editores visuais remotos para compor a arte. O HTML/CSS é a fonte editável.
5. Abra a página em um navegador ou ferramenta de prévia disponível e confira a peça nas dimensões escolhidas. Revise corte e foco da fotografia, quebras de linha, sobreposições, margens, contraste, legibilidade e rodapé. Ajuste o HTML antes de entregar. Se não for possível renderizar uma prévia, informe isso claramente e entregue o HTML sem afirmar que a revisão visual foi feita.
6. Quando a renderização estiver disponível, salve uma prévia PNG do artboard junto ao HTML. Entregue o link para o HTML, a prévia e as fontes das fotos.

## Conteúdo obrigatório

- Inclua exatamente uma vez, em um rodapé legível, estas informações: `Faça sua reserva 31 99259-5671`; `@vavaturturismo`; `Cotação sujeita à disponibilidade e alteração de preço`.
- Não repita telefone, Instagram, chamada de reserva ou dados da oferta em selos, títulos e textos de apoio. O rodapé já é a chamada para reserva; não acrescente outra CTA redundante.
- Use português brasileiro e formatação monetária brasileira.
- Preserve o aviso de disponibilidade e alteração de preço no rodapé. Não prometa preço, vaga, cabine ou disponibilidade.
- Não crie nem atualize um orçamento no Notion sem confirmação explícita. Criar ou revisar o HTML não autoriza cadastrar dados no Notion.
