---
name: gerenciar-orcamentos
description: Cadastra e consulta no Notion o banco “Orçamentos Rápidos | Vavatur”, com preços pesquisados de rodoviário, aéreo, cruzeiro e outros serviços. Use quando o usuário enviar dados de uma cotação para salvar ou perguntar sobre preços já pesquisados.
---

# Orçamentos Rápidos | Vavatur

Este é um banco de referência de preços pesquisados pela Nathalia para dar noção de preço a clientes de baixa prioridade. Os registros não têm vínculo com cliente.

- Workspace Notion: `Notion de Nathalia kezia`
- Página pai: `VAVATUR 2027 | Reestruturação`
- Banco: <https://app.notion.com/p/446f01089d9c8131ba02c39e194c136e>
- Data source: `collection://446f0108-9d9c-81f9-946e-000bcebf82c7`

Use o MCP do Notion configurado neste projeto. Se o banco não for encontrado, verifique a identidade/workspace retornado pelo MCP antes de concluir que o banco não existe; peça ao usuário para autenticar ou reconectar o servidor Notion.

## Campos

| Campo | Tipo | Regra |
|---|---|---|
| Orçamento | título | `<Tipo> <Origem> → <Destino> (<passageiros> pax)`; exemplo: `Aéreo SP → Porto Seguro (2 pax)` |
| Tipo | select | Rodoviário nacional, Aéreo nacional, Aéreo internacional, Cruzeiro, Hospedagem, Pacote ou Outro |
| Origem / Destino | texto | Preencher somente quando informado ou claramente extraído |
| Data de ida / Data de volta | data | Deixar a volta vazia em viagens só de ida |
| Passageiros | número | Casal = 2 |
| Valor total | número | Salvar como número puro, sem `R$` |
| Valor por pessoa | número | Se só um valor aparecer, calcular o outro dividindo o total pelos passageiros |
| Fornecedor | texto | Empresa, companhia aérea, armador ou site |
| Condição de pagamento | fórmula | Campo calculado pelo Notion a partir de `Detalhes`; consultar e apresentar separadamente quando houver condição explícita |
| Detalhes | texto | Horários, conexões, cabine, bagagem, noites, inclusões, condições de pagamento e demais observações. Preserve aqui a condição de pagamento para alimentar o campo calculado |
| Data da pesquisa | data | Usar hoje por padrão |
| Validade | data | Obrigatória; nunca salvar sem ela |

## Cadastrar um orçamento

1. Extraia os dados do conteúdo fornecido. Para imagens, use a ferramenta de visualização disponível; para PDFs e documentos, use as ferramentas locais apropriadas para extrair texto. Identifique a condição de pagamento separadamente e mantenha o texto explícito em `Detalhes`; não invente campos ausentes.
2. Se houver várias opções no mesmo material, trate cada opção como um registro separado. Mostre todas juntas na confirmação e peça a validade de cada uma, salvo se o usuário confirmar uma validade comum.
3. Sempre pergunte a validade (“Até quando vale esse orçamento?”), exceto quando ela estiver explícita no material. Quando estiver explícita, confirme a data interpretada.
   - Se o usuário não souber, peça uma estimativa (“até o fim do dia”, “por 7 dias”) e converta-a para uma data absoluta.
   - Se a validade ultrapassar a data de ida, avise e sugira limitar a validade à data de ida.
4. Pergunte em uma única mensagem somente os campos essenciais que estiverem faltando: tipo, origem, destino, datas, passageiros, valores e validade.
5. Antes de criar qualquer página, mostre todos os campos que serão salvos, inclusive `Validade`, e peça confirmação explícita. O usuário pode corrigir ou acrescentar informações; nesse caso, atualize o resumo e peça confirmação novamente.
   - Informações sem campo próprio devem ir para `Detalhes`, preservando o que já foi extraído e acrescentando itens curtos.
   - Só crie depois de uma confirmação inequívoca, como “sim” ou “pode salvar”.
6. Antes de criar, verifique se já existe um registro com o mesmo tipo, rota, datas, passageiros e fornecedor. Se existir, informe a possível duplicidade e pergunte se deve atualizar o existente ou criar outro.
7. Crie a página usando a operação de criação de páginas do MCP Notion, no data source acima. Para datas, use as propriedades de data no formato ISO e marque `is_datetime` como falso. Para números, use valores numéricos sem moeda formatada. `Condição de pagamento` é uma fórmula do Notion: não a envie como propriedade de criação ou atualização; ela é calculada a partir da condição registrada em `Detalhes`. Antes de criar, confira se a fórmula reconhece a condição nova; se não reconhecer, atualize a fórmula preservando as regras existentes para que a coluna mostre o texto explícito.
8. Após criar, responda com uma linha confirmando o cadastro e o link da página retornado pelo Notion.

## Consultar preços

Quando o usuário perguntar “quanto está”, “tem algo para” ou equivalente:

1. Consulte o data source com a operação de consulta do MCP Notion, filtrando por tipo, destino, origem, datas e passageiros conforme a pergunta. Inclua `Condição de pagamento` e `Detalhes` entre as propriedades lidas. Se o MCP retornar uma referência de fórmula em vez do texto calculado, extraia a condição explícita de `Detalhes` e não mostre a referência.
2. Ignore registros cuja `Validade` seja anterior a hoje. Não os mencione, salvo se o usuário pedir histórico ou vencidos.
3. Responda com valor total e por pessoa, fornecedor, datas, validade, condição de pagamento e os principais detalhes. Ordene pelo menor preço ou pela opção mais recente, conforme fizer sentido.
4. Se só houver registros para quantidade diferente de passageiros, use o valor por pessoa como estimativa e deixe isso explícito.
5. Se não houver orçamento válido, informe isso e ofereça cadastrar um novo.
6. Sempre informe a validade para evitar que um preço vencido seja repassado ao cliente.

## Gerar mensagem para WhatsApp

Quando o usuário pedir uma “mensagem”, “texto para o cliente” ou equivalente sobre o orçamento em contexto:

1. Use o orçamento que estiver sendo discutido. Se houver mais de um orçamento em contexto e o usuário não indicar qual, pergunte qual deve ser usado.
2. Gere somente uma mensagem pronta para copiar e colar; não envie pelo WhatsApp e não peça confirmação para gerar.
3. Inclua todos os dados disponíveis: tipo de serviço, origem, destino, datas, passageiros, valor total, valor por pessoa, fornecedor, condição de pagamento, validade e todos os detalhes relevantes.
4. Formate valores em reais (`R$ 1.234,56`) e datas no formato brasileiro (`dd/mm/aaaa`).
5. Use emojis com moderação e formatação compatível com o WhatsApp, como `*negrito*`, listas com `•` e quebras de linha. Não use tabelas Markdown.
6. Não invente informações. Campos ausentes devem ser omitidos, e não preenchidos com suposições.
7. Preserve avisos importantes, como disponibilidade, ausência de bagagem, condições de pagamento, taxas e falta de garantia de preço ou cabine.
8. Informe claramente a validade do orçamento e, quando aplicável, que valores e disponibilidade estão sujeitos a alteração.
9. Apresente a condição no campo próprio da mensagem e evite repeti-la no bloco de detalhes.

Modelo preferencial:

```text
*✈️ Orçamento de viagem — [destino]*

Olá! Segue o orçamento solicitado 😊

📍 *Origem:* [origem]
📍 *Destino:* [destino]
📅 *Datas:* [ida] a [volta]
👥 *Passageiros:* [quantidade]
🏷️ *Tipo:* [tipo]
🏢 *Fornecedor:* [fornecedor]

💰 *Valor total:* [valor total]
👤 *Valor por pessoa:* [valor por pessoa]
💳 *Condição de pagamento:* [condição]

📝 *Detalhes:*
• [detalhes disponíveis]

⏳ *Validade:* [data]

Fico à disposição para qualquer dúvida! 😊
```

## Orçamentos vencidos

Por padrão, apenas ignore-os nas consultas. Só faça limpeza quando o usuário pedir: liste os registros vencidos, peça confirmação explícita e use a operação de exclusão do MCP Notion somente nos registros confirmados.
