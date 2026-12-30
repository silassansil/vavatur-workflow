# Vavatur Workflow

## Contexto do projeto

Este repositório reúne workflows da Vavatur no Notion, no Canva e em HTML/CSS local. Antes de executar uma tarefa da Vavatur, consulte o `README.md` e leia a skill correspondente em `.agents/skills/`.

## Escolha da skill

- Clientes, leads, contatos, acompanhamento ou consulta de CRM: use `.agents/skills/gerenciar-crm/SKILL.md`.
- Pesquisa, cadastro ou consulta de preços: use `.agents/skills/gerenciar-orcamentos/SKILL.md`.
- Folder, post ou arte de viagem para redes sociais: use `.agents/skills/gerar-midias-sociais/SKILL.md` e gere HTML/CSS editável em `artes/gerados/`.
- Se uma tarefa combinar orçamento e arte, siga as duas skills. O cadastro do orçamento e a criação da arte são ações separadas.

## Integrações

O `.codex/config.toml` configura os MCPs do Notion e do Canva. Consulte os dados atuais nesses serviços antes de responder perguntas sobre registros, preços, designs ou conteúdo que possa ter mudado. A skill de artes gera HTML/CSS localmente e não depende do Canva MCP. Se um serviço necessário não estiver acessível, informe isso e siga as instruções de autenticação do `README.md`.

## Regras de operação

- Siga os campos, validações e etapas de cada skill; não invente dados ausentes.
- Para gravar ou atualizar dados no Notion, peça confirmação explícita conforme a skill correspondente.
- Em consultas, não altere registros.
- Para artes, respeite a identidade visual e as regras de conteúdo da skill. Revise a prévia visual e mantenha o HTML e os assets em `artes/gerados/`.
- Responda em português brasileiro, salvo pedido diferente.
