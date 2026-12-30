# Vavatur Workflow

Skills do Claude Code para a operação da Vavatur, integradas ao Notion.

## Configuração

1. Abra o Claude Code nesta pasta e aprove o MCP `notion` quando solicitado (definido em `.mcp.json`).
2. Rode `/mcp`, selecione **notion** e autentique, escolhendo o workspace **"Notion de Nathalia kezia"**.
3. Sua conta precisa ter acesso de edição à página **VAVATUR 2027 | Reestruturação** no Notion.

## Skills

| Skill | O que faz |
|---|---|
| `/orcamentos-rapidos` | Cadastra (a partir de prints, PDFs, textos ou arquivos) e consulta o banco **Orçamentos Rápidos \| Vavatur**: referência de preços para clientes de baixa prioridade. Sempre pede a validade e confirmação antes de salvar; ignora orçamentos vencidos nas consultas. |
