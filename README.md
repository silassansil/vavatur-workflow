# Vavatur Workflow

Skills do Codex para a operação da Vavatur no Notion e no Canva, com geração local de artes em HTML/CSS.

## Configuração

1. Abra o Codex nesta pasta; a configuração dos MCPs está em `.codex/config.toml`.
2. Autentique o Notion com `codex mcp login notion` quando solicitado e escolha o workspace **"Notion de Nathalia kezia"**. O Canva MCP permanece configurado para tarefas que precisem dele; a skill de artes agora gera HTML/CSS localmente.
3. As skills locais ficam em `.agents/skills` e podem ser acionadas com `$gerenciar-crm`, `$gerenciar-orcamentos` ou `$gerar-midias-sociais`.

A conta precisa ter acesso de edição à página **VAVATUR 2027 | Reestruturação** no Notion.

## Skills

| Skill | O que faz |
|---|---|
| Codex `$gerenciar-crm` | Preenche, consulta e atualiza o banco **CRM \| Vavatur** no Notion, perguntando pelos campos faltantes e pedindo confirmação antes de gravar. |
| Codex `$gerenciar-orcamentos` | Cadastra (a partir de prints, PDFs, textos ou arquivos) e consulta o banco **Orçamentos Rápidos \| Vavatur**: referência de preços para clientes de baixa prioridade. Sempre pede a validade e confirmação antes de salvar; ignora orçamentos vencidos nas consultas. |
| Codex `$gerar-midias-sociais` | Cria folders de viagem editáveis em HTML/CSS e salva os projetos em `artes/gerados/`. Usa fotos reais e somente branco (`#FFFFFF`), azul Vavatur (`#025B78`) e amarelo Vavatur (`#FFC800`) nos elementos gráficos. Toda arte inclui o rodapé: **Faça sua reserva 31 99259-5671**, **@vavaturturismo** e **Cotação sujeita à disponibilidade e alteração de preço**. |
