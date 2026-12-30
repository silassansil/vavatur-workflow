---
name: orcamentos-rapidos
description: Cadastra e consulta o banco "Orçamentos Rápidos | Vavatur" no Notion (preços pesquisados de rodoviário, aéreo, cruzeiro etc., sem vínculo com cliente). Use quando o usuário enviar print ou dados de um orçamento/cotação para salvar, ou perguntar sobre preços já pesquisados ("quanto está um casal para Porto Seguro?").
---

# Orçamentos Rápidos | Vavatur

Banco de referência de preços pesquisados pela Nathalia, usado para dar noção de preço a clientes de baixa prioridade. **Não tem vínculo com cliente.**

- Workspace Notion: "Notion de Nathalia kezia"
- Página pai: VAVATUR 2027 | Reestruturação
- Banco: https://app.notion.com/p/446f01089d9c8131ba02c39e194c136e
- Data source: `collection://446f0108-9d9c-81f9-946e-000bcebf82c7`

Se o Notion não encontrar o banco, o MCP pode estar conectado ao workspace errado (`notion-get-self` mostra qual). Peça para reconectar via `/mcp`.

## Campos

| Campo | Tipo | Observação |
|---|---|---|
| Orçamento | título | Curto e padronizado: `<Tipo> <Origem> → <Destino> (<passageiros> pax)`. Ex.: `Aéreo SP → Porto Seguro (2 pax)` |
| Tipo | select | Rodoviário nacional, Aéreo nacional, Aéreo internacional, Cruzeiro, Hospedagem, Pacote, Outro |
| Origem / Destino | texto | |
| Data de ida / Data de volta | data | Só ida: deixar a volta vazia |
| Passageiros | número | Casal = 2 |
| Valor total | número (R$) | |
| Valor por pessoa | número (R$) | Se só um dos valores aparecer, calcular o outro (total ÷ passageiros) |
| Fornecedor | texto | Empresa, companhia aérea, armador, site |
| Detalhes | texto | Horários, conexões, cabine, bagagem, noites, inclusões e qualquer informação extra (ex.: pagamento, se o usuário mencionar) |
| Data da pesquisa | data | Dia em que o preço foi visto. Padrão: hoje |
| **Validade** | data | **Campo mais importante. Obrigatório.** |

## Cadastrar um orçamento

1. Extraia os campos do material enviado. Não invente nada que não esteja lá. O material pode chegar como:
   - **Print/imagem** colado no chat ou caminho de arquivo (.png, .jpg): leia com `Read`.
   - **PDF**: leia com `Read` (use `pages` se tiver mais de 10 páginas).
   - **Texto** digitado ou colado, e arquivos .txt, .csv ou .html: leia direto.
   - **Word, Excel e outros formatos** (.docx, .xlsx etc.): converta para texto antes de ler (ex.: `textutil -convert txt -stdout <arquivo>` para .docx no macOS). Se não der para ler, peça um print ou PDF.
   - **Vários orçamentos no mesmo material** (ex.: PDF com 3 opções): trate cada um como um registro separado. Mostre todos juntos na confirmação, numerados, e pergunte a validade de cada um (ou se é a mesma para todos).
2. **Sempre pergunte a validade** ("Até quando vale esse orçamento?"), mesmo que o resto esteja completo. Só dispense a pergunta se a validade estiver explícita no material (ex.: "válido até 05/01"). Nesse caso, confirme a data lida.
   - Se o usuário não souber, pergunte uma data estimada (ex.: "até o fim do dia", "7 dias") e converta para data absoluta. Não salve sem Validade.
   - Se a validade cair depois da Data de ida, avise e sugira limitar a validade à data de ida (o orçamento não serve depois do embarque).
3. Pergunte só o que for essencial e faltar (tipo, destino, datas, passageiros, valor). Agrupe tudo em uma única mensagem.
4. **Antes de criar, SEMPRE mostre todos os campos que serão salvos (incluindo Validade) e peça confirmação explícita.** Nunca cadastre sem essa confirmação, nem que o usuário tenha pedido para "salvar" no início. Termine a mensagem convidando a corrigir ou acrescentar informações.
   - O usuário pode corrigir campos ou passar informações extras. Atualize o resumo e peça confirmação de novo.
   - Informação extra que não tenha campo próprio (observações, preferências, condições especiais, links, qualquer contexto) vai para **Detalhes**. Mantenha o que já estava em Detalhes e acrescente, em itens curtos.
   - Só crie a página depois de um "sim", "pode salvar" ou equivalente.
5. Crie a página com `notion-create-pages` usando o data source acima. Datas no formato `date:<Campo>:start` (ISO), com `date:<Campo>:is_datetime` = 0. Valores em número puro (sem "R$").
6. Responda com uma linha confirmando e o link da página.

Se o orçamento for igual a um já existente (mesmo tipo, rota, datas, passageiros e fornecedor), avise e pergunte se atualiza o existente em vez de duplicar.

## Consultar preços

Quando a pergunta for sobre preços ("quanto está...", "tem algo para..."):

1. Busque no banco com `notion-query-data-sources`, filtrando por Tipo, Destino, Origem, datas e Passageiros conforme a pergunta.
2. **Ignore orçamentos vencidos** (Validade anterior a hoje). Não os use na resposta nem os mencione, a menos que o usuário peça histórico.
3. Responda com valor total e por pessoa, fornecedor, datas, validade e principais detalhes. Se houver vários, ordene do mais barato ao mais caro ou do mais recente ao mais antigo, o que fizer mais sentido para a pergunta.
4. Se só houver orçamento com passageiros diferentes do pedido, use o valor por pessoa como referência e deixe claro que é estimativa.
5. Se não houver nada válido, diga isso e ofereça cadastrar um novo.
6. Sempre informe a validade na resposta, para ela não passar um preço vencido ao cliente.

## Orçamentos vencidos

Por padrão, apenas ignore. Só exclua se o usuário pedir limpeza. Nesse caso, liste os vencidos, confirme e use `notion-delete-pages` apenas nos confirmados.
