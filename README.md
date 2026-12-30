# Vavatur Workflow

Skill do Codex para a operação da Vavatur, integrada ao Notion.

## Configuração

1. Abra o Codex nesta pasta; a configuração do MCP está em `.codex/config.toml`.
2. Autentique o servidor com `codex mcp login notion` quando solicitado e escolha o workspace **"Notion de Nathalia kezia"**.
3. A skill fica em `.agents/skills/orcamento` e pode ser acionada com `$orcamento`.

A conta precisa ter acesso de edição à página **VAVATUR 2027 | Reestruturação** no Notion.

## Skills

| Skill | O que faz |
|---|---|
| Codex `$orcamento` | Cadastra (a partir de prints, PDFs, textos ou arquivos) e consulta o banco **Orçamentos Rápidos \| Vavatur**: referência de preços para clientes de baixa prioridade. Sempre pede a validade e confirmação antes de salvar; ignora orçamentos vencidos nas consultas. |
| Codex `$crm` | Preenche, consulta e atualiza o banco **CRM \| Vavatur** no Notion, perguntando pelos campos faltantes e pedindo confirmação antes de gravar. |
