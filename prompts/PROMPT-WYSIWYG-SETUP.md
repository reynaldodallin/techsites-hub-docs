# PROMPT-WYSIWYG-SETUP.md
## Configurar/Atualizar Editor WYSIWYG em Qualquer Site TechSites

**Objetivo:** Integrar ou atualizar o editor WYSIWYG em um site TechSites usando o Cloudflare Worker `techsites-editor-api-production`. O sistema usa o endpoint `/api/save-template`, SHA-256 hashing para integridade, auto-detecção de `SITE_ID` e integração com N8N para automações.

---

## Credenciais

```
CF Account ID:        {{CF_ACCOUNT_ID}}
CF Pages Token:       {{CF_PAGES_TOKEN}}
CF DNS Token:         {{CF_DNS_TOKEN}}
GitHub Token:         {{GITHUB_TOKEN}}
GitHub Owner:         reynaldodallin
CF Worker:            techsites-editor-api-production
Worker Endpoint:      /api/save-template
```

---

## Arquitetura do Editor WYSIWYG

```
Browser (Editor UI)
    │
    ▼ POST /api/save-template
CF Worker (techsites-editor-api-production)
    │── Valida SHA-256 do payload
    │── Detecta SITE_ID automaticamente (via header Origin ou parâmetro)
    │── Salva template no GitHub via API
    │── Dispara webhook N8N (opcional)
    ▼
GitHub Repo → CF Pages (auto-deploy via webhook)
```

---

## Pré-requisitos

- Site já deployado no CF Pages com repositório GitHub
- CF Worker `techsites-editor-api-production` ativo (verificar no dashboard)
- N8N acessível para receber webhooks (se integração habilitada)
- `SITE_ID` do site (geralmente o slug do projeto CF Pages)
- Variáveis definidas:
  ```bash
  SITE_ID="bella-vista-sp"
  REPO="bella-vista-sp"
  SITE_URL="https://bellavista.fond.coffee"
  WORKER_URL="https://techsites-editor-api-production.CONTA.workers.dev"
  ```

---

## Regra Crítica

> **NUNCA criar o editor do zero.**  
> Use o snippet de integração padrão do Worker v2 abaixo.  
> Se o editor apresentar comportamento incorreto, recrie a integração em branch separada e substitua após validação — NUNCA edite arquivos de editor em produção diretamente.

---

## Passos Detalhados

### 1. Verificar se o Worker está ativo

```bash
curl -s -X GET \
  -H "Authorization: Bearer {{CF_PAGES_TOKEN}}" \
  "https://api.cloudflare.com/client/v4/accounts/{{CF_ACCOUNT_ID}}/workers/scripts" \
  | python3 -c "
import sys, json
scripts = json.load(sys.stdin).get('result', [])
for s in scripts:
    if 'editor-api' in s.get('id',''):
        print('Worker ativo:', s['id'], '| Modified:', s.get('modified_on','?'))
"
```

Se o Worker não estiver listado, notifique o repositório de Workers antes de prosseguir.

### 2. Adicionar o snippet de integração WYSIWYG ao site

Adicione ao `<head>` de **todas** as páginas que devem ter editor (copie exatamente):

```html
<!-- TechSites WYSIWYG Editor v2 — NÃO MODIFICAR -->
<script>
(function() {
  var SITE_ID = "{{SITE_ID}}";  // substituir pelo slug real
  var WORKER_URL = "{{WORKER_URL}}";

  // Auto-detectar modo edição via query string ?edit=1
  if (new URLSearchParams(window.location.search).get('edit') !== '1') return;

  // Carregar editor dinamicamente
  var s = document.createElement('script');
  s.src = WORKER_URL + '/editor-bundle.js?site=' + encodeURIComponent(SITE_ID);
  s.async = true;
  document.head.appendChild(s);

  // Expor configuração global
  window.__TECHSITES_EDITOR__ = {
    siteId: SITE_ID,
    workerUrl: WORKER_URL,
    saveEndpoint: WORKER_URL + '/api/save-template',
    githubOwner: 'reynaldodallin',
    githubRepo: SITE_ID,
    githubBranch: 'main'
  };
})();
</script>
```

Substitua `{{SITE_ID}}` e `{{WORKER_URL}}` pelos valores reais antes de fazer commit.

### 3. Implementar SHA-256 no cliente

O Worker valida a integridade do payload via SHA-256. O editor já inclui isso no bundle, mas para chamadas manuais:

```javascript
// Gerar SHA-256 do conteúdo antes de enviar
async function hashContent(content) {
  const encoder = new TextEncoder();
  const data = encoder.encode(content);
  const hashBuffer = await crypto.subtle.digest('SHA-256', data);
  const hashArray = Array.from(new Uint8Array(hashBuffer));
  return hashArray.map(b => b.toString(16).padStart(2, '0')).join('');
}

// Salvar template via Worker
async function saveTemplate(pagePath, htmlContent) {
  const hash = await hashContent(htmlContent);
  const response = await fetch(window.__TECHSITES_EDITOR__.saveEndpoint, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-Site-ID': window.__TECHSITES_EDITOR__.siteId,
      'X-Content-Hash': hash
    },
    body: JSON.stringify({
      site_id: window.__TECHSITES_EDITOR__.siteId,
      page_path: pagePath,    // ex: "index.html" ou "sobre/index.html"
      content: htmlContent,
      hash: hash
    })
  });
  return response.json();
}
```

### 4. Testar o endpoint do Worker

```bash
# Gerar hash SHA-256 do conteúdo de teste
CONTENT='<h1>Teste WYSIWYG</h1><p>Conteúdo editado via editor.</p>'
HASH=$(echo -n "$CONTENT" | sha256sum | awk '{print $1}')

curl -X POST "$WORKER_URL/api/save-template" \
  -H "Content-Type: application/json" \
  -H "X-Site-ID: $SITE_ID" \
  -H "X-Content-Hash: $HASH" \
  -d "{
    \"site_id\": \"$SITE_ID\",
    \"page_path\": \"test-wysiwyg.html\",
    \"content\": \"$CONTENT\",
    \"hash\": \"$HASH\"
  }"

# Resposta esperada:
# {"success": true, "commit_sha": "abc123...", "deployed": true}
```

### 5. Configurar webhook N8N (opcional)

```bash
# Adicionar variável de ambiente N8N_WEBHOOK_URL ao Worker
curl -X PUT \
  -H "Authorization: Bearer {{CF_PAGES_TOKEN}}" \
  -H "Content-Type: application/json" \
  "https://api.cloudflare.com/client/v4/accounts/{{CF_ACCOUNT_ID}}/workers/scripts/techsites-editor-api-production/secrets" \
  -d "{
    \"name\": \"N8N_WEBHOOK_URL_${SITE_ID//-/_}\",
    \"text\": \"https://n8n.saas.tips/webhook/editor-save\",
    \"type\": \"secret_text\"
  }"
```

O Worker dispara um POST para o webhook N8N após cada save bem-sucedido com:

```json
{
  "event": "template_saved",
  "site_id": "{{SITE_ID}}",
  "page_path": "index.html",
  "commit_sha": "abc123...",
  "timestamp": "2025-01-15T12:00:00Z"
}
```

### 6. Ativar o editor em produção

```bash
# Commit do snippet de integração
cd $REPO
git add -A
git commit -m "feat: WYSIWYG editor v2 integration — $SITE_ID"
git push origin main

# Deploy via CF Pages
export CLOUDFLARE_API_TOKEN="{{CF_PAGES_TOKEN}}"
export CLOUDFLARE_ACCOUNT_ID="{{CF_ACCOUNT_ID}}"
npx wrangler pages deploy . --project-name="$SITE_ID"
```

### 7. Validar o editor em produção

```bash
# Acessar o site em modo edição
echo "Acesse: $SITE_URL?edit=1"

# Verificar se o bundle do editor carrega (HTTP 200)
curl -s -o /dev/null -w "%{http_code}" "$WORKER_URL/editor-bundle.js?site=$SITE_ID"
# Esperado: 200
```

---

## Resultado Esperado

- Snippet WYSIWYG presente no `<head>` de todas as páginas editáveis
- Editor carrega ao acessar `$SITE_URL?edit=1`
- POST para `/api/save-template` retorna `{"success": true}`
- Edições salvas commitam automaticamente no GitHub
- CF Pages redeploy disparado automaticamente após cada save
- Webhook N8N ativo (se configurado), recebendo eventos

---

## Checklist de Validação

- [ ] Worker `techsites-editor-api-production` listado e ativo na API CF
- [ ] Snippet inserido no `<head>` com `SITE_ID` e `WORKER_URL` corretos
- [ ] `$SITE_URL?edit=1` carrega o editor sem erros no console
- [ ] `editor-bundle.js` retorna HTTP 200
- [ ] POST para `/api/save-template` com SHA-256 válido retorna `success: true`
- [ ] Commit aparece no GitHub após salvar via editor
- [ ] CF Pages redeploy disparado automaticamente
- [ ] N8N recebeu o webhook (verificar log de execuções no N8N)
- [ ] Editor não carrega sem `?edit=1` (não expor em produção pública)
- [ ] SHA-256 incorreto retorna erro 400 (validação funcionando)
