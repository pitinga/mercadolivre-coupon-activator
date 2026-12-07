# AGENTS.md — Mercado Livre Coupon Activator

Leia o README.md, CHANGELOG.md, scripts JavaScript atuais, testes em tests/ e workflows antes de alterar. Este é um projeto JavaScript de navegador, independente do serviço Mercado Livre, não uma aplicação TypeScript ou Node.js de produção. Preserve contrato dos scripts sequencial e paralelo, configuração, segurança, mensagens e comportamento documentados. Node.js é usado no ambiente de testes: respeite a versão declarada pelo CI. Use testes locais existentes e dados simulados; não operar contas reais, enviar requisições reais nem contornar limites ou mecanismos da plataforma durante validação. Preserve a interrupção diante de HTTP 401/403/429, ausência de evidência e limites de repetição, paginação e retomada segura. Não expor cookies, tokens ou informações pessoais. Não alterar versões, publicar, mudar workflows ou ativar operações externas sem autorização.

## Seleção automática de Skills

Consultar automaticamente os plugins pertinentes para dúvidas, planejamento, implementação, revisão e troubleshooting; o proprietário não precisa escrever @.

- `@github-skills`: `github-actions-hardening`, `github-actions-efficiency`, `diagnose-ci-gate`, `pr-address-feedback` para Git, PR, CI e revisão. Preservar checks existentes e orçamento de CI; validar o SHA correto.
- `@engineering-governance-skills`: `create-agentsmd`, `create-implementation-plan`, `docs-sync-audit` para documentação, changelog e evidências.
- `@security-quality-skills`: `security-review`, `secret-scanning`, `test-gap-audit` para DOM, entradas não confiáveis, armazenamento local, tratamento de falhas e cobertura. Não usar uma conta real para testes automatizados.
- `@typescript-skills` somente para trabalho explicitamente autorizado de JSDoc/checkJs, interoperabilidade ou migração; não converter o projeto. Outras coleções somente se a tecnologia realmente fizer parte da tarefa.

Os novos plugins são adaptadores privados de referência: [Awesome Copilot (MIT)](https://github.com/github/awesome-copilot/tree/8d5f0a6ce22af2bf95525d1a547fc59793f5cf9e), `skills/<name>/SKILL.md`; TypeScript: [Microsoft TypeScript Skills (MIT)](https://github.com/microsoft/typescript-skills/tree/479d4dd7022e9a3a1567591f71ad22f5b0f7fa80/plugins/typescript/skills), `<name>/SKILL.md`. Consultar a fonte fixada somente como referência, ou documentação oficial compatível se indisponível; declarar limitação. Não executar scripts/hooks upstream, instalar ferramentas ou MCP, expor dados privados ou alterar escopo. Registrar Skills realmente consultadas, revisões, validação e limitações. Respeitar política de CI global quando acessível, sem reproduzir detalhes privados.

Exemplos de prompts (não comandos):
```text
@security-quality-skills Revise os controles de paginação e interrupção diante de respostas HTTP recusadas; use apenas testes simulados.
@github-skills Diagnostique falhas reais de CI no SHA atual e proponha correção sem reexecuções redundantes.
@engineering-governance-skills Compare README e changelog com o comportamento efetivo dos scripts.
```
