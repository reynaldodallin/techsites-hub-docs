# PROMPT-DEPLOY-CF-PAGES.md
## Deploy de Projeto no Cloudflare Pages + GitHub

**Objetivo:** Realizar deploy de qualquer projeto estático ou de Workers no Cloudflare Pages, versionado no GitHub, com domínio customizado configurado.

---

## Credenciais

```
CF Account ID:        {{CF_ACCOUNT_ID}}
CF Pages Token:       {{CF_PAGES_TOKEN}}
CF DNS Token:         {{CF_DNS_TOKEN}}
GitHub Token:         {{GITHUB_TOKEN}}
GitHub Owner:         reynaldodallin
```

---

## Pré-requisitos

- Node.js 18+ instalado
- `npx` disponível (vem com npm)
- Projeto já gerado e pronto para deploy (nunca criar HTML/CSS/JS do zero)
- Nome do projeto Cloudflare Pages definido (use o slug do site)
- Diretório de trabalho: pasta raiz do projeto a ser deployado

---

## Regra Crítica

> **NUNCA criar CSS, JS ou HTML do zero.**  
> Este prompt assume que o projeto já foi gerado via `build.py` ou `batch-build.py`.  
> Se o deploy falhar, investigue os logs e corrija a origem — NUNCA edite arquivos de output manualmente.

---

## Passos Detalhados

### 1. Definir variáveis do projeto

```bash
PROJETO="nome-do-projeto"           # ex: bella-vista-sp (sem espaços, lowercase)
DOMINIO="dominio.fond.coffee"       # domínio customizado (opcional)
BRANCH="main"
```

### 2. Exportar credenciais

```bash
export CLOUDFLARE_API_TOKEN="{{CF_PAGES_TOKEN}}"
export CLOUDFLARE_ACCOUNT_ID="{{CF_ACCOUNT_ID}}"
```

### 3. Verificar o conteúdo do projeto antes do deploy

```bash
ls -la                          # confirmar que index.html existe na raiz
find . -name "*.html" | wc -l  # contar páginas HTML
du -sh .                        # verificar tamanho total (limite CF Pages: 25MB/deploy)
```

> **Limite CF Pages:** 20.000 arquivos por deploy, 25MB por arquivo, 25MB total comprimido.  
> Se exceder, revise o processo de build para otimizar assets.

### 4. Criar projeto no CF Pages (apenas primeira vez)

```bash
npx wrangler pages project create "$PROJETO" --production-branch="$BRANCH"
```

Se o projeto já existir, este passo retorna erro — ignore e prossiga para o passo 5.

### 5. Executar o deploy

```bash
npx wrangler pages deploy . \
  --project-name="$PROJETO" \
  --branch="$BRANCH" \
  --commit-message="deploy: $(date +%Y-%m-%d\ %H:%M)"
```

**Saída esperada:**

```
✨ Uploading... (42 files)
✨ Success! Uploaded 42 files (3.2s)
✨ Deployment complete! Take a peek over at https://<hash>.$PROJETO.pages.dev
```

Anote a URL de preview gerada.

### 6. Verificar o deploy via API

```bash
# Listar deployments recentes
curl -s -X GET \
  -H "Authorization: Bearer {{CF_PAGES_TOKEN}}" \
  "https://api.cloudflare.com/client/v4/accounts/{{CF_ACCOUNT_ID}}/pages/projects/$PROJETO/deployments" \
  | python3 -c "
import sys, json
data = json.load(sys.stdin)
for d in data['result'][:3]:
    print(d['id'], d['environment'], d['deployment_trigger']['metadata']['branch'], d['latest_stage']['status'])
"
```

Status esperado: `success`

### 7. Push para GitHub

```bash
# Configurar git (se necessário)
git config user.email "techsites@ai.build"
git config user.name "TechSites A.I."

# Verificar se o remote já existe
git remote -v

# Se não existir, criar repositório e configurar remote
curl -X POST \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/user/repos \
  -d "{\"name\":\"$PROJETO\",\"private\":false,\"description\":\"TechSites: $PROJETO\"}"

git remote add origin \
  https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/$PROJETO.git

# Commit e push
git add -A
git commit -m "deploy: site $PROJETO — $(date +%Y-%m-%d)"
git push -u origin $BRANCH
```

### 8. Configurar domínio customizado no CF Pages

```bash
# Vincular domínio ao projeto
curl -X POST \
  -H "Authorization: Bearer {{CF_PAGES_TOKEN}}" \
  -H "Content-Type: application/json" \
  "https://api.cloudflare.com/client/v4/accounts/{{CF_ACCOUNT_ID}}/pages/projects/$PROJETO/domains" \
  -d "{\"name\": \"$DOMINIO\"}"
```

### 9. Verificar o domínio customizado

```bash
# Aguardar propagação DNS (pode levar até 5 minutos)
for i in 1 2 3 4 5; do
  echo "Tentativa $i..."
  curl -s -o /dev/null -w "%{http_code}" "https://$DOMINIO" && break
  sleep 60
done
```

### 10. Rollback (se necessário)

```bash
# Listar deployments para identificar o ID anterior
curl -s \
  -H "Authorization: Bearer {{CF_PAGES_TOKEN}}" \
  "https://api.cloudflare.com/client/v4/accounts/{{CF_ACCOUNT_ID}}/pages/projects/$PROJETO/deployments" \
  | python3 -c "import sys,json; [print(d['id'], d['created_on']) for d in json.load(sys.stdin)['result'][:5]]"

# Promover deployment anterior para produção
DEPLOY_ID="ID_DO_DEPLOYMENT_ANTERIOR"
curl -X POST \
  -H "Authorization: Bearer {{CF_PAGES_TOKEN}}" \
  "https://api.cloudflare.com/client/v4/accounts/{{CF_ACCOUNT_ID}}/pages/projects/$PROJETO/deployments/$DEPLOY_ID/rollback"
```

---

## Resultado Esperado

- Projeto visível em `https://dash.cloudflare.com/{{CF_ACCOUNT_ID}}/pages`
- URL de produção: `https://$PROJETO.pages.dev` retornando HTTP 200
- Domínio customizado `https://$DOMINIO` com SSL ativo
- Repositório GitHub atualizado em `github.com/reynaldodallin/$PROJETO`
- Histórico de deployments visível no dashboard CF Pages

---

## Checklist de Validação

- [ ] `index.html` presente na raiz do projeto antes do deploy
- [ ] `wrangler pages deploy` retornou `✨ Success!`
- [ ] URL `https://$PROJETO.pages.dev` retorna HTTP 200
- [ ] URL `https://$DOMINIO` retorna HTTP 200 com SSL
- [ ] Deployment listado na API com status `success`
- [ ] Push GitHub confirmado (`git log --oneline -1`)
- [ ] Nenhum arquivo acima de 25MB no projeto
- [ ] Console do browser sem erros 404 em assets críticos
- [ ] Em caso de erro: rollback executado e validado
