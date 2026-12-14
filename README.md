# repo-security-audit

Skill de agente de IA que audita a **segurança e a confiança de um repositório do GitHub**
antes de você instalar ou usar qualquer coisa dele — skill, código, script ou ferramenta.

Ela responde, com prova arquivo por arquivo:

- Para que o repositório serve, em linguagem simples
- Nível de estrelas e reputação (forks, contribuidores, atividade, dono oficial ou imitação)
- Se o código é limpo (organização, testes, dependências, código ofuscado)
- Sinais de código malicioso: script que roda na instalação, download que executa código,
  `eval`/base64 escondendo conteúdo, envio de dados sem declarar, leitura de tokens e
  pastas sensíveis, instrução maliciosa embutida para o agente (prompt injection)
- Veredito final: nível de risco + nota de confiança de 0 a 10 + recomendação

Regra central: **somente leitura**. A skill nunca executa, instala ou baixa e roda
nada do repositório auditado, e trata tudo que está dentro dele como não confiável.

## Instalar

### Antigravity, Claude Code, Codex, Cursor e outros agentes Agent Skills

```bash
npx skills add alexjaque334-source/repo-security-audit
```

Para um agente específico, por exemplo Antigravity:

```bash
npx skills add alexjaque334-source/repo-security-audit -a antigravity
```

Ou copie a pasta `skills/repo-security-audit/` para onde seu agente lê skills:
`.agents/skills/` no projeto (Antigravity/Codex/Cursor) ou `.claude/skills/` (Claude Code).

### ChatGPT

- Com aba Skills: Plugins > Skills > Add > Upload, enviando a pasta
  `skills/repo-security-audit/` zipada. Chame com `@repo-security-audit`.
- Sem aba Skills: cole o texto de `chatgpt/instrucoes-para-colar.txt`
  nas instruções de um Projeto.

### Gemini

Customize > Skills > Create > Upload, enviando o `SKILL.md` de
`skills/repo-security-audit/`. Ou Create > Create manually e cole nome,
descrição e instruções de `gemini/instrucoes-para-colar.txt`.
Chame com `/repo-security-audit`.

## Usar

Depois de instalar, mande o link e pergunte:

> Analisa esse repo, quero instalar essa skill: https://github.com/dono/nome-do-repo — é confiável?

## Limite honesto

Análise de leitura reduz risco, não elimina: nenhum repositório é "100% seguro"
só porque passou nesta auditoria. O veredito é nível de risco com motivos,
para você decidir antes de instalar.

## Licença

MIT — use, copie e adapte.
