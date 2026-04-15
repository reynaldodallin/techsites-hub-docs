# PROMPT-15 — CONTINUIDADE DE SESSÃO: Retomar Trabalho em Nova Sessão do Max

**Agente:** Max Computer (Perplexity Computer)
**Data de criação:** 2026-04-19
**Versão:** 1.0
**Categoria:** Gestão de Sessão — Produtividade

---

## 🎯 OBJETIVO

Permitir que o Max retome qualquer trabalho em andamento numa nova sessão, sem precisar redigitar contexto, credenciais ou histórico. Este prompt é o ponto de partida quando os tokens acabam no meio de uma tarefa e precisa continuar em nova conversa.

---

## 📋 COMO USAR ESTE PROMPT

1. Abrir nova sessão do Max Computer (Perplexity)
2. Colar o bloco de contexto preenchido abaixo como primeira mensagem
3. O Max lê, processa e continua exatamente de onde parou

**Formato da mensagem de abertura:**
```
Continuar trabalho da sessão anterior. Contexto abaixo:
[COLAR BLOCO PREENCHIDO]
```

---

## 📋 CREDENCIAIS PADRÃO (sempre disponíveis)

| Item | Valor |
|---|---|
| CF Account ID | `{{CF_ACCOUNT_ID}}` |
| CF Pages/Workers Token | `{{CF_PAGES_TOKEN}}` |
| CF DNS Token | `{{CF_DNS_TOKEN}}` |
| GitHub Token | `{{GITHUB_TOKEN}}` |
| GitHub Owner | `reynaldodallin` |
| Pexels API Key | `{{PEXELS_API_KEY}}` |
| Email | `webbrasil.org@gmail.com` |

---

## 📝 BLOCO DE CONTEXTO — PREENCHER ANTES DE NOVA SESSÃO

Preencher este bloco ao final de cada sessão (antes dos tokens acabarem):

```markdown
## CONTEXTO DA SESSÃO ANTERIOR
**Data/hora da sessão anterior:** YYYY-MM-DD HH:MM
**Tarefa principal:** [descrever em 1–2 frases o que estava sendo feito]

### Estado atual do projeto
- **Projeto:** [nome do site / directory / feature]
- **Repo GitHub:** reynaldodallin/NOME-DO-REPO
- **CF Pages project:** NOME-DO-PROJETO
- **URL de preview:** https://NOME-DO-PROJETO.pages.dev
- **URL de produção:** https://SUBDOMINIO.DOMINIO (se já deployado)

### O que foi feito nesta sessão
1. [passo concluído 1]
2. [passo concluído 2]
3. [passo concluído 3]
...

### Próximos passos (em ordem)
1. [próximo passo imediato — ser específico]
2. [segundo passo]
3. [terceiro passo]
...

### Arquivos relevantes no workspace
- `/home/user/workspace/ARQUIVO.md` — [para que serve]
- `/tmp/SCRIPT.py` — [para que serve]
- `/home/user/workspace/hub-docs/prompts/PROMPT-XX.md` — [referência]

### Problemas encontrados / decisões tomadas
- [problema 1 e como foi resolvido ou por que foi pausado]
- [decisão de design tomada e motivo]

### Referências no GitHub
- Último commit: `git log --oneline -5` do repo NOME-DO-REPO
- Branch atual: main (ou feature/NOME-BRANCH)

### Referências no GDrive (se houver)
- Pasta: TechSites-Hub-Docs/[subpasta]
- Arquivo: [nome do arquivo e para que serve]

### Prompt de engenharia ativo nesta tarefa
[Link ou nome do prompt que estava sendo seguido, ex.: PROMPT-NOVO-DIRECTORY.md]

### Regras críticas a lembrar
- NUNCA criar CSS, JS ou HTML do zero — sempre usar templates existentes
- SE QUEBRAR: reconstruir em paralelo (NUNCA consertar in-place)
- Sites originais no GitHub em pastas nomeadas — consultar sempre
```

---

## 📐 PASSOS — COMO MAX RETOMA O TRABALHO

### PASSO 1 — Ler e confirmar o contexto

Ao receber o bloco preenchido, Max deve:
1. Ler e confirmar o contexto
2. Verificar o estado dos arquivos citados no workspace
3. Verificar o último commit do repo GitHub
4. Identificar exatamente o próximo passo

```bash
# Verificar estado do workspace
ls /home/user/workspace/hub-docs/prompts/
cat /home/user/workspace/ARQUIVO-RELEVANTE.md 2>/dev/null || echo "Arquivo não encontrado"

# Verificar último commit do repo
curl -s "https://api.github.com/repos/reynaldodallin/NOME-DO-REPO/commits?per_page=3" \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  | python3 -c "import sys,json; [print(c['sha'][:8], c['commit']['message']) for c in json.load(sys.stdin)]"

# Verificar estado do CF Pages project
curl -s "https://api.cloudflare.com/client/v4/accounts/{{CF_ACCOUNT_ID}}/pages/projects/NOME-DO-PROJETO" \
  -H "Authorization: Bearer {{CF_PAGES_TOKEN}}" \
  | python3 -c "import sys,json; d=json.load(sys.stdin)['result']; print(d['name'], '|', d['latest_deployment']['status'] if d.get('latest_deployment') else 'sem deploy')"
```

### PASSO 2 — Confirmar o ponto de retomada com o usuário

Antes de continuar, Max deve apresentar:
- Resumo do que foi feito
- O próximo passo identificado
- Qualquer ambiguidade encontrada

**Exemplo de resposta do Max:**
```
Contexto da sessão anterior lido. Resumo:
- Projeto: tokyo.places.guide (directory Tóquio)
- Feito: repo clonado, 20 listings em data.js, imagens baixadas
- Próximo: substituições i18n nos HTMLs (PASSO 5 do PROMPT-EXPANSAO-GLOBAL.md)
- Ambiguidade: qual moeda usar? JPY ou USD?

Prossigo com o PASSO 5 usando JPY. Confirmar?
```

### PASSO 3 — Executar a continuação

Retomar exatamente do próximo passo listado, seguindo o prompt de engenharia ativo.

---

## 🔄 BOAS PRÁTICAS PARA GESTÃO DE TOKENS

### Quando salvar o contexto (antes dos tokens acabarem)
- A cada 3–5 passos concluídos, salvar estado no workspace:
  ```bash
  echo "## Estado $(date '+%Y-%m-%d %H:%M')\nFeito: ...\nPróximo: ..." \
    >> /home/user/workspace/hub-docs/logs/sessao-log.md
  ```
- Sempre que terminar um passo crítico (deploy, push, DNS)
- Ao perceber que restam ~20% de tokens na sessão

### Estrutura de pastas para rastreio de sessões
```
/home/user/workspace/hub-docs/
├── logs/
│   ├── sessao-log.md          ← log de cada sessão
│   ├── backups.log            ← log de backups realizados
│   └── manutencao.log         ← log de fixes
├── prompts/                   ← todos os prompts de engenharia
└── descritivos/               ← documentação corporativa
```

### Como redigir o "próximo passo" de forma que Max entenda rapidamente
- Ser específico: "PASSO 5 do PROMPT-EXPANSAO-GLOBAL.md — substituições sed nos HTMLs"
- Incluir o arquivo exato: "editar `/tmp/tokyo-rebuild/assets/js/app.js` linha ~42"
- Incluir o comando exato se possível: `find . -name "*.html" -exec sed -i 's/Dubai/Tokyo/g' {} \;`

---

## ✅ RESULTADO ESPERADO

- Nova sessão começa exatamente do ponto de parada
- Zero tempo perdido reescrevendo contexto
- Max não repete passos já feitos
- Progresso documentado no log de sessão

---

## 🔎 CHECKLIST DE RETOMADA

- [ ] Bloco de contexto preenchido e colado na nova sessão
- [ ] Max confirmou o contexto e o próximo passo
- [ ] Credenciais padrão disponíveis (listadas acima neste prompt)
- [ ] Arquivos do workspace verificados e acessíveis
- [ ] Último commit do GitHub verificado
- [ ] CF Pages project verificado
- [ ] Nenhum passo duplicado (Max não refaz o que já foi feito)
- [ ] Regras críticas (NUNCA do zero, rebuild paralelo) relembradas

---

## 📌 REFERÊNCIAS RÁPIDAS — DOCUMENTOS PRINCIPAIS

| Documento | Localização | Para que serve |
|---|---|---|
| Blueprint TechSites V3 | GitHub `reynaldodallin/techsites-hub-docs/docs/` | Arquitetura geral |
| Template Master Manual V4.1 | GitHub `reynaldodallin/template-master-directory/` | Build de sites portfolio |
| PROMPT-NOVO-DIRECTORY.md | `hub-docs/prompts/PROMPT-NOVO-DIRECTORY.md` | Criar novo directory |
| PROMPT-EXPANSAO-GLOBAL.md | `hub-docs/prompts/PROMPT-EXPANSAO-GLOBAL.md` | Clonar para nova cidade |
| PROMPT-MANUTENCAO-FIX.md | `hub-docs/prompts/PROMPT-MANUTENCAO-FIX.md` | Fix de sites existentes |
| PROMPT-QA-TESTING.md | `hub-docs/prompts/PROMPT-QA-TESTING.md` | QA com Playwright |
| PROMPT-BACKUP-RESTORE.md | `hub-docs/prompts/PROMPT-BACKUP-RESTORE.md` | Backup no GDrive |
| Descritivo Ecossistema | `hub-docs/descritivos/` | Visão geral das unidades de negócio |

*Todos os prompts e documentação em: `reynaldodallin/techsites-hub-docs` no GitHub*
