---
name: gerenciar-crm
description: Preenche, consulta e atualiza o CRM da Vavatur no Notion. Use quando o usuário fornecer informações sobre um cliente, lead, contato, destino, orçamento, etapa comercial ou próximo acompanhamento.
---

# CRM | Vavatur

Use esta skill para registrar e manter os contatos no banco **CRM | Vavatur** do Notion.

- Workspace Notion: `Notion de Nathalia kezia`
- Página pai: `VAVATUR 2027 | Reestruturação`
- Banco: <https://app.notion.com/p/43ef01089d9c815ab51ee643fbbd9d89>
- Data source: `collection://43ef0108-9d9c-8131-9f96-000b9a54a16c`

Use o MCP do Notion configurado neste projeto. Se o CRM não for encontrado, verifique a identidade/workspace retornado pelo MCP antes de concluir que o banco não existe; peça ao usuário para autenticar ou reconectar o servidor Notion.

## Entradas aceitas

Aceite informações enviadas como texto digitado ou colado, print, captura de tela, foto, PDF e outros arquivos legíveis pela sessão. Para imagens e documentos, extraia os dados visíveis antes de perguntar. Se algum trecho estiver ilegível, cortado, ambíguo ou contraditório, diga exatamente qual campo precisa ser confirmado.

Se o material contiver mais de um cliente, separe os registros e trate cada cliente individualmente. Não descarte informações úteis só porque vieram em formato diferente; coloque informações sem campo próprio em `Observações`.

## Campos do CRM

| Campo | Tipo | Valores permitidos ou regra |
|---|---|---|
| Cliente | título | Nome do cliente; obrigatório |
| WhatsApp | telefone | Número informado pelo usuário; não inventar nem completar DDD |
| Origem | select | `Pais`, `WhatsApp`, `Indicação`, `Instagram`, `Cliente antigo` ou `Outro` |
| Destino | texto | Destino de interesse; deixar vazio somente após confirmar |
| Data do contato | data | Data em que o contato aconteceu; usar hoje somente se o usuário confirmar que o contato é de hoje |
| Perfil do cliente | select | `Potencial de compra`, `Comprador`, `Pesquisando` ou `Curioso` |
| Status | select | `Novo contato`, `Orçamento enviado`, `Aguardando retorno`, `Fechado` ou `Não fechou` |
| Próxima ação | data | Data do próximo acompanhamento; não confundir com a descrição da ação |
| Observações | texto | Contexto, preferências, pedido, orçamento, objeções, condições e demais informações relevantes |

## Registrar ou atualizar um cliente

Quando o usuário fornecer informações de um cliente:

1. Extraia tudo o que estiver explícito e mapeie para os campos do CRM. Não invente dados.
2. Converta expressões naturais para os valores disponíveis quando o mapeamento for claro. Exemplos: “veio pelo Insta” → `Instagram`; “já comprou com a gente” → `Cliente antigo`; “mandei a cotação” → `Orçamento enviado`.
3. Quando uma classificação como Perfil do cliente ou Status depender de interpretação, sugira o valor e peça confirmação em vez de assumir.
4. Procure no CRM por nome e, quando informado, pelo número de WhatsApp antes de criar uma nova página.
5. Se encontrar possível duplicidade, mostre o registro existente e pergunte se deve atualizar esse contato ou criar outro.
6. Faça uma única lista consolidada de perguntas para todos os campos que faltarem ou estiverem ilegíveis, incluindo os campos opcionais. Não faça perguntas repetidas em mensagens separadas.
7. Para cada campo ausente, pergunte se o usuário quer informar, deixar vazio ou usar uma opção explícita como `Outro`. Não grave um campo vazio sem essa confirmação.
8. Para `Próxima ação`, pergunte a data do próximo acompanhamento. Se o usuário disser o que deve ser feito mas não disser a data, pergunte a data e coloque a descrição da ação em `Observações`.
9. Antes de criar ou atualizar, mostre o resumo completo dos nove campos, incluindo vazios e valores sugeridos, e peça confirmação explícita.
10. Só grave depois de uma confirmação inequívoca, como “sim”, “pode salvar” ou “atualize”.
11. Ao criar, use a operação de criação de páginas do MCP Notion no data source acima. Ao atualizar, preserve as informações existentes e altere somente o que o usuário confirmou.
12. Após gravar, informe em uma linha se o contato foi criado ou atualizado e inclua o link da página retornado pelo Notion.

## Regras para perguntas e preenchimento

- Mostre datas no formato `dd/mm/aaaa` e salve-as em ISO (`aaaa-mm-dd`).
- Use a data atual somente para `Data do contato` quando isso estiver claro ou for confirmado pelo usuário.
- Não preencha WhatsApp com número parcialmente informado; peça o número completo ou deixe vazio com confirmação.
- Não transforme uma estimativa de destino, data ou orçamento em dado confirmado. Coloque a incerteza em `Observações` ou pergunte.
- Preserve informações já existentes em `Observações`; acrescente novas informações sem apagar o histórico.
- Se o usuário disser que não sabe ou não possui um campo, registre vazio quando possível e deixe isso claro no resumo.
- Depois de analisar um texto ou imagem, não peça novamente dados que já estejam claramente presentes no material.
- Se uma imagem trouxer telefone, datas, valores ou nomes parcialmente legíveis, não complete por inferência; peça somente a confirmação do trecho duvidoso.
- Se o usuário fornecer vários clientes, trate cada um separadamente e mostre um resumo individual antes de gravar.

## Consultar o CRM

Quando o usuário pedir para localizar, listar ou consultar clientes:

1. Consulte o data source com filtros por nome, WhatsApp, destino, origem, perfil, status ou datas, conforme a pergunta.
2. Retorne os campos relevantes e o link de cada página.
3. Para listas de acompanhamento, ordene por `Próxima ação` crescente e destaque datas vencidas ou próximas.
4. Não altere registros durante uma consulta.

## Escopo

Esta skill somente consulta e mantém o CRM. Para buscar ou cadastrar preços pesquisados, use `$gerenciar-orcamentos`.
