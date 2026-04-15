# WYSIWYG Editor — Guia Completo
### TechSites A.I. · Versão 2.0 · Documentação Técnica Interna

---

## Índice

1. [Visão Geral do Sistema WYSIWYG](#1-visão-geral-do-sistema-wysiwyg)
2. [Arquitetura Técnica](#2-arquitetura-técnica)
3. [Como Funciona o Editor Inline](#3-como-funciona-o-editor-inline)
4. [Fluxo de Edição Completo](#4-fluxo-de-edição-completo)
5. [Persistência: Worker → Hash → Upload → GitHub](#5-persistência-worker--hash--upload--github)
6. [Integração com N8N Workflows](#6-integração-com-n8n-workflows)
7. [Auto-detecção de SITE_ID](#7-auto-detecção-de-site_id)
8. [Limitações Conhecidas e Workarounds](#8-limitações-conhecidas-e-workarounds)
9. [Troubleshooting Comum](#9-troubleshooting-comum)
10. [Roadmap de Melhorias](#10-roadmap-de-melhorias)

---

## 1. Visão Geral do Sistema WYSIWYG

O editor WYSIWYG da TechSites A.I. é uma solução de edição inline que permite modificar o conteúdo de sites estáticos hospedados no Cloudflare Pages diretamente no navegador, sem necessidade de acesso ao repositório GitHub ou ao painel do Cloudflare.

### Princípios de design

| Princípio | Descrição |
|---|---|
| **Zero-friction** | O editor é carregado sobre a página existente; não há painel separado |
| **Stateless** | O Worker não mantém estado; cada requisição é autossuficiente |
| **Git-first** | Toda persistência passa pelo GitHub, garantindo versionamento |
| **Idempotente** | Salvar o mesmo conteúdo duas vezes não cria commits duplicados |

### Versões

- **v1.0** — Editor básico com contenteditable, sem auto-detecção de SITE_ID, endpoint fixo.
- **v2.0 (atual)** — CF Worker v2, auto-detecção de SITE_ID, suporte a múltiplos endpoints por contexto, SHA-256 para uploads no Pages Direct Upload.

---

## 2. Arquitetura Técnica

### 2.1 Componentes principais

```
Navegador (Editor JS)
        │
        │  POST /api/save-template (JSON: { siteId, html, path })
        ▼
CF Worker v2  ←─── techsites-editor-api-production
        │
        ├── Valida payload e SITE_ID
        ├── Gera SHA-256 hash do arquivo
        ├── Pages Direct Upload (CF API)
        └── Commit via GitHub API
                │
                ▼
        GitHub Repo  →  CF Pages Build  →  Site ao vivo
```

### 2.2 CF Worker v2 — techsites-editor-api-production

O Worker é o núcleo da plataforma. Ele recebe as requisições do editor no navegador, processa o HTML, realiza o upload direto para o Cloudflare Pages e registra a mudança no GitHub.

**Worker name:** `techsites-editor-api-production`

**Endpoint principal:** `POST /api/save-template`

**Variáveis de ambiente obrigatórias:**

| Variável | Tipo | Finalidade |
|---|---|---|
| `CF_API_TOKEN` | Secret | Autenticação na CF REST API para Pages Direct Upload |
| `GITHUB_TOKEN` | Secret | Autenticação na GitHub API para commits automáticos |
| `CF_ACCOUNT_ID` | Plain text | ID da conta Cloudflare onde os Pages Projects estão criados |

> **Atenção:** `CF_API_TOKEN` precisa da permissão `Cloudflare Pages: Edit` no escopo da conta correta. Um token com permissão apenas de zona não funciona.

### 2.3 Endpoints por contexto

O sistema opera em dois contextos distintos, com endpoints diferentes:

| Contexto | Endpoint | Quando usar |
|---|---|---|
| Produção / Sites ao vivo | `https://techsites.ai/api/save-template` | Editor carregado diretamente no site final |
| Automação / N8N | `https://n8n.xbest.cloud/webhook/save-template` | Workflows automatizados, scripts, integrações |

A lógica de seleção do endpoint está no editor JS (v2.0) e é feita via detecção do `window.location.hostname`. Sites servidos por `techsites.ai` e seus subdomínios usam o endpoint de produção; qualquer outro hostname (localhost, ambientes de staging, chamadas via N8N) usa o webhook N8N.

### 2.4 Fluxo de dados resumido

```
1. Editor captura mudança no DOM
2. Serializa outerHTML da página inteira
3. POST para /api/save-template com { siteId, filePath, htmlContent }
4. Worker valida token de sessão
5. Worker computa SHA-256 do arquivo
6. Worker chama CF Pages Direct Upload API
7. Worker chama GitHub API (create/update file)
8. Resposta 200 OK com { deploymentId, commitSha }
```

---

## 3. Como Funciona o Editor Inline

### 3.1 Carregamento do editor

O editor é injetado na página via `<script>` tag adicionada ao `<head>` do template durante a criação do site. O script verifica a presença de um cookie de sessão (`ts_editor_session`) antes de ativar as funcionalidades de edição.

```html
<!-- Adicionado automaticamente pelo sistema de templates -->
<script src="https://techsites.ai/editor/v2/loader.js" defer></script>
```

### 3.2 Contenteditable

Ao entrar no modo de edição, o editor percorre o DOM e adiciona `contenteditable="true"` nos elementos elegíveis:

- Tags de texto: `<p>`, `<h1>`–`<h6>`, `<span>`, `<li>`, `<td>`, `<th>`
- Atributos especiais: `<a href>` (edição de URL via modal separado), `<img>` (substituição via file picker)

Elementos excluídos da edição inline:
- `<script>`, `<style>`, `<meta>`, elementos com `data-editor-locked="true"`
- Elementos dentro de `<nav>` (editados via modal de navegação separado)

### 3.3 Toolbar flutuante

Quando o usuário seleciona texto dentro de um elemento `contenteditable`, uma toolbar flutuante é posicionada acima da seleção usando `Selection.getRangeAt(0).getBoundingClientRect()`.

**Ações disponíveis na toolbar:**

| Botão | Comando | Observação |
|---|---|---|
| **B** | `document.execCommand('bold')` | Adiciona `<strong>` |
| *I* | `document.execCommand('italic')` | Adiciona `<em>` |
| Link | Modal de URL | Substitui seleção por `<a href>` |
| Cor | Color picker | Inline style `color:` |
| Limpar | `removeFormat` | Remove toda formatação da seleção |

> **Nota v2.0:** `document.execCommand` é tecnicamente depreciado, mas permanece funcional em todos os navegadores modernos. A migração para a Selection API nativa está no roadmap.

### 3.4 Seleção de elementos (Element Picker)

O Element Picker é ativado pelo botão de lupa na barra lateral do editor. Com ele ativo:

1. O cursor muda para `crosshair`
2. Um `mousemove` listener destaca o elemento sob o cursor com borda pontilhada
3. Ao clicar, o elemento é selecionado e o painel de propriedades é aberto
4. No painel é possível editar classes CSS, atributos e conteúdo

O picker é desativado automaticamente após a seleção ou ao pressionar `Esc`.

---

## 4. Fluxo de Edição Completo

### 4.1 Estados do editor

```
INATIVO  ──(login)──►  ATIVO  ──(editar elemento)──►  EDITANDO
                         │                                  │
                         │◄──────────(cancelar)────────────┘
                         │
                     (salvar)
                         │
                         ▼
                     SALVANDO  ──(sucesso)──►  SALVO
                                 (erro)──►  ERRO
```

### 4.2 Captura de mudanças

O editor mantém um `MutationObserver` na raiz do `<body>`:

```javascript
const observer = new MutationObserver((mutations) => {
  mutations.forEach(mutation => {
    if (mutation.type === 'characterData' || mutation.type === 'childList') {
      markDirty(mutation.target);
    }
  });
});

observer.observe(document.body, {
  childList: true,
  subtree: true,
  characterData: true,
  attributes: true,
  attributeFilter: ['href', 'src', 'class', 'style']
});
```

O estado "dirty" (modificado) é rastreado por elemento. Apenas os elementos marcados como dirty são incluídos no diff enviado ao servidor — mas o payload final ainda é o HTML completo da página para garantir consistência.

### 4.3 Serialização do HTML

Antes do envio, o editor executa uma rotina de limpeza:

1. Remove todos os atributos `contenteditable` do DOM
2. Remove a barra lateral do editor (`#ts-editor-sidebar`)
3. Remove a toolbar flutuante (`#ts-editor-toolbar`)
4. Remove event listeners de edição (não serializados pelo browser)
5. Serializa via `document.documentElement.outerHTML`
6. Reaplica o estado do editor após serializar (o DOM ao vivo não é afetado)

### 4.4 POST /api/save-template

**Request:**

```http
POST /api/save-template
Content-Type: application/json
Authorization: Bearer <ts_editor_session_token>

{
  "siteId": "dubai-coffee-rebuild",
  "filePath": "listings/al-serkal-coffee.html",
  "htmlContent": "<!DOCTYPE html>...",
  "commitMessage": "Editor: update al-serkal-coffee.html"
}
```

**Response (sucesso):**

```json
{
  "ok": true,
  "deploymentId": "abc123def456",
  "commitSha": "7a3f9c2e...",
  "pagesUrl": "https://dubai-coffee-rebuild.pages.dev"
}
```

**Response (erro):**

```json
{
  "ok": false,
  "error": "INVALID_SITE_ID",
  "message": "Site ID não encontrado na conta configurada."
}
```

---

## 5. Persistência: Worker → Hash → Upload → GitHub

### 5.1 Geração do SHA-256 para Pages Direct Upload

O Cloudflare Pages Direct Upload exige um hash único por arquivo para deduplicação. O Worker v2 usa a seguinte fórmula:

```
fileHash = SHA256( base64encode(fileContent) + extensionWithoutDot )[:32]
```

**Exemplo prático:**

```javascript
// No Worker (Cloudflare Workers runtime)
async function computeFileHash(content, extension) {
  const input = btoa(content) + extension.replace('.', '');
  const encoder = new TextEncoder();
  const data = encoder.encode(input);
  const hashBuffer = await crypto.subtle.digest('SHA-256', data);
  const hashArray = Array.from(new Uint8Array(hashBuffer));
  const hashHex = hashArray.map(b => b.toString(16).padStart(2, '0')).join('');
  return hashHex.slice(0, 32); // Primeiros 32 caracteres
}

// Uso:
const hash = await computeFileHash(htmlContent, 'html');
// Resultado: "3d2a1f8e9c4b7a5e0d6f2c1e8a4b7f9d"
```

> **Por que os primeiros 32 caracteres?** O CF Pages Direct Upload aceita hashes de até 32 caracteres hex. Usar os primeiros 32 do SHA-256 completo (64 chars) é suficiente para evitar colisões na prática, dado o volume de arquivos típico por projeto.

### 5.2 Pages Direct Upload

```javascript
// Sequência de chamadas à CF API
const uploadUrl = await cfApi.createUploadUrl(projectName, filePath, fileHash);
await fetch(uploadUrl, { method: 'PUT', body: htmlContent });
await cfApi.deployPages(projectName, deploymentId);
```

### 5.3 Commit no GitHub

Após o upload, o Worker registra a mudança no GitHub usando a [Contents API](https://docs.github.com/en/rest/repos/contents):

```javascript
// Se o arquivo já existe, precisa do SHA atual do blob
const existing = await githubApi.getFile(repo, filePath);
const blobSha = existing?.sha;

await githubApi.putFile(repo, filePath, {
  message: commitMessage,
  content: btoa(htmlContent), // Base64
  sha: blobSha // undefined para arquivos novos
});
```

O GitHub e o Cloudflare Pages ficam sincronizados após cada save. O CF Pages build automático (webhook do GitHub) fica desabilitado nos projetos gerenciados pelo editor — o deploy é feito pelo Direct Upload.

---

## 6. Integração com N8N Workflows

### 6.1 Webhook endpoint

```
POST https://n8n.xbest.cloud/webhook/save-template
```

Este endpoint aceita o mesmo payload do endpoint de produção e é usado para:

- **Automação em lote:** atualizar múltiplas páginas em sequência via workflow N8N
- **Integrações externas:** receber dados de formulários, CRMs, ou planilhas e publicar no site
- **Agendamentos:** atualizar conteúdo dinâmico (preços, horários, disponibilidade) em horários programados

### 6.2 Autenticação no webhook N8N

O webhook N8N usa um token fixo por workspace, definido como variável de ambiente no N8N (`TECHSITES_WEBHOOK_TOKEN`). O token é enviado no header:

```http
X-Webhook-Token: <token>
```

### 6.3 Exemplo de workflow N8N

```
[Trigger: Cron 09:00]
        │
[HTTP Request: GET Google Sheets API]
        │
[Code: formatar dados para htmlContent]
        │
[HTTP Request: POST n8n.xbest.cloud/webhook/save-template]
        │
[IF: response.ok === true]
   ├─ TRUE → [Slack: "Deploy concluído"]
   └─ FALSE → [Email: "Erro no deploy - verificar logs"]
```

### 6.4 Diferença de comportamento entre endpoints

| Comportamento | `/api/save-template` | `/webhook/save-template` |
|---|---|---|
| Autenticação | Cookie de sessão do editor | X-Webhook-Token header |
| Rate limit | 10 req/min por sessão | 60 req/min por token |
| Logs | CF Workers Logs | N8N Execution History |
| Retry automático | Não | Sim (3 tentativas, backoff exponencial) |

---

## 7. Auto-detecção de SITE_ID

### 7.1 Como funciona

O editor v2.0 detecta automaticamente o `SITE_ID` do site em que está carregado. A lógica de detecção segue esta ordem de prioridade:

1. **Meta tag explícita** (mais confiável):
   ```html
   <meta name="ts-site-id" content="dubai-coffee-rebuild">
   ```

2. **Data attribute no `<body>`:**
   ```html
   <body data-site-id="dubai-coffee-rebuild">
   ```

3. **Variável global JavaScript:**
   ```javascript
   window.TS_SITE_ID = 'dubai-coffee-rebuild';
   ```

4. **Inferência por hostname:** O editor mapeia o hostname atual para um `SITE_ID` usando uma tabela de lookup buscada de `https://techsites.ai/api/sites-map`. Este é o método menos confiável pois depende de conectividade externa.

5. **Fallback:** Se nenhum método funcionar, o editor exibe um modal pedindo que o usuário informe o SITE_ID manualmente.

### 7.2 Adicionar meta tag ao template

Para garantir detecção confiável, adicione ao `<head>` de todos os templates:

```html
<meta name="ts-site-id" content="NOME-DO-PROJETO-CF-PAGES">
```

O valor deve ser exatamente o nome do projeto no Cloudflare Pages (ex: `dubai-coffee-rebuild`, `milan-restaurants-rebuild`).

### 7.3 Verificar SITE_ID no console

```javascript
// No DevTools do navegador, com o editor ativo:
console.log(window.__TS_EDITOR__.siteId);
// Output: "dubai-coffee-rebuild"
```

---

## 8. Limitações Conhecidas e Workarounds

### 8.1 Tamanho máximo do payload

O CF Worker tem limite de 100 MB por requisição. Páginas com imagens inline (base64 no HTML) podem exceder esse limite.

**Workaround:** Não usar imagens base64 inline. Todas as imagens devem referenciar URLs externas (`/assets/images/` ou CDN).

### 8.2 Edição de CSS e JS

O editor v2.0 **não suporta edição de arquivos CSS ou JS** — apenas HTML. Alterações de estilo precisam ser feitas via atributos `style` inline nos elementos (toolbar de cor) ou diretamente no GitHub.

**Workaround planejado:** Editor de CSS inline no v2.1 (ver Roadmap).

### 8.3 Conflito de edições simultâneas

Dois usuários editando o mesmo arquivo ao mesmo tempo resultarão em conflito de commit no GitHub (erro 409 na GitHub API).

**Workaround atual:** O Worker retorna erro com mensagem `COMMIT_CONFLICT`. O segundo editor deve recarregar a página e refazer a edição. Não há merge automático.

### 8.4 Páginas com iframes

O editor não penetra o boundary do `<iframe>`. Conteúdo dentro de iframes não é editável.

### 8.5 Fontes do Google Fonts no editor

O editor carrega em um contexto onde o CORS pode bloquear requests para `fonts.googleapis.com` em alguns browsers no modo de edição local (file://). Em produção (HTTPS), não há problemas.

### 8.6 Deploy com cache do CF Pages

Após o Pages Direct Upload, o novo conteúdo pode levar até 60 segundos para propagar em todos os data centers da Cloudflare devido ao cache de borda.

**Workaround:** Adicionar `?v=timestamp` na URL para forçar bypass do cache durante QA.

---

## 9. Troubleshooting Comum

### 9.1 "401 Unauthorized" ao salvar

**Causa:** Cookie de sessão `ts_editor_session` expirado ou ausente.

**Solução:**
1. Abrir `https://techsites.ai/login`
2. Fazer login novamente
3. Voltar ao site e tentar salvar

### 9.2 "404 Site Not Found" ao salvar

**Causa:** `SITE_ID` detectado não existe como projeto no CF Pages da conta configurada.

**Diagnóstico:**
```javascript
console.log(window.__TS_EDITOR__.siteId);
// Verificar se o valor bate com o nome do projeto no CF Dashboard
```

**Solução:** Corrigir a meta tag `ts-site-id` no template.

### 9.3 Editor não aparece na página

**Causas possíveis:**
1. Cookie de sessão ausente (não logado)
2. Script do editor bloqueado por CSP (Content Security Policy)
3. Erro de JavaScript no carregamento do loader

**Diagnóstico:** Verificar o console do DevTools por erros. Verificar o Network tab para confirmar que `loader.js` foi carregado (status 200).

**Solução CSP:** Adicionar `https://techsites.ai` na diretiva `script-src` do header CSP.

### 9.4 Conteúdo salvo não aparece no site

**Passo a passo de diagnóstico:**
1. Verificar resposta da API: `response.ok === true`?
2. Verificar se `deploymentId` está presente na resposta
3. Acessar o CF Pages Dashboard → ver se há deployment recente
4. Verificar o GitHub repo → ver se há commit recente
5. Aguardar 60 segundos e recarregar com Ctrl+Shift+R

### 9.5 Erro "HASH_MISMATCH" no Worker

**Causa:** O algoritmo de hash no cliente (se calculado localmente) diverge do hash calculado no Worker.

**Solução:** Não calcular o hash no cliente. Enviar apenas o `htmlContent` e deixar o Worker calcular o hash internamente.

### 9.6 Toolbar não aparece ao selecionar texto

**Causa:** O elemento selecionado tem `user-select: none` no CSS, ou o event listener de `selectionchange` está bloqueado por outro script na página.

**Diagnóstico:**
```javascript
document.addEventListener('selectionchange', () => {
  console.log(document.getSelection().toString());
});
```

**Solução:** Remover `user-select: none` dos elementos editáveis, ou garantir que o script do editor seja carregado por último (mover `<script>` para antes do `</body>`).

### 9.7 Worker retorna 503

**Causa:** O Worker excedeu o CPU time limit (50ms em planos Free, 30s em planos Paid).

**Solução:** Verificar se o HTML enviado não é excessivamente grande (> 1 MB de texto puro). Dividir páginas muito grandes em componentes.

---

## 10. Roadmap de Melhorias

### v2.1 — Previsto

- [ ] **Editor de CSS inline:** Painel lateral para editar variáveis CSS (`--primary-color`, `--font-size-base`, etc.) sem tocar em arquivos `.css`
- [ ] **Undo/Redo:** Histórico de edições local com `Ctrl+Z` / `Ctrl+Y`, até 50 estados
- [ ] **Preview modo mobile:** Botão para simular viewport 375px dentro do editor
- [ ] **Auto-save:** Salvar automaticamente a cada 30 segundos se houver mudanças (dirty state)

### v2.2 — Planejado

- [ ] **Edição colaborativa:** Lock de arquivo por sessão (heartbeat a cada 10s) para evitar conflitos
- [ ] **Diff visual:** Mostrar o que mudou antes de confirmar o save
- [ ] **Rollback:** Interface para reverter para qualquer commit anterior do GitHub
- [ ] **Media library:** Browser de imagens das assets do projeto com upload direto

### v3.0 — Conceito

- [ ] **Block editor:** Substituir contenteditable puro por sistema de blocos (semelhante ao Gutenberg), mantendo compatibilidade com HTML estático
- [ ] **AI suggestions:** Integração com LLM para sugerir melhorias de copy ao editar texto
- [ ] **Multi-page edit:** Editar um componente (ex: footer) e propagar a mudança para todas as páginas do site em um único save
- [ ] **Migração de execCommand:** Substituir `document.execCommand` pela Selection API e `insertHTML` nativo

---

## Apêndice A — Variáveis de Ambiente do Worker

```toml
# wrangler.toml (versão sanitizada — sem valores reais)
name = "techsites-editor-api-production"
main = "src/index.js"
compatibility_date = "2024-01-01"

[vars]
CF_ACCOUNT_ID = "sua-account-id-aqui"

[[secrets]]
# Configurar via: wrangler secret put CF_API_TOKEN
# Configurar via: wrangler secret put GITHUB_TOKEN
```

## Apêndice B — Estrutura do Payload Completo

```typescript
interface SaveTemplatePayload {
  siteId: string;           // Nome do projeto CF Pages
  filePath: string;         // Caminho relativo do arquivo (ex: "index.html")
  htmlContent: string;      // HTML completo serializado
  commitMessage?: string;   // Opcional; default: "Editor: update {filePath}"
  branch?: string;          // Opcional; default: "main"
}

interface SaveTemplateResponse {
  ok: boolean;
  deploymentId?: string;    // ID do deployment no CF Pages
  commitSha?: string;       // SHA do commit no GitHub
  pagesUrl?: string;        // URL do deployment (*.pages.dev)
  error?: string;           // Código de erro (se ok: false)
  message?: string;         // Mensagem legível (se ok: false)
}
```

## Apêndice C — Códigos de Erro

| Código | HTTP Status | Descrição |
|---|---|---|
| `INVALID_TOKEN` | 401 | Token de sessão inválido ou expirado |
| `INVALID_SITE_ID` | 404 | SITE_ID não encontrado na conta CF |
| `PAYLOAD_TOO_LARGE` | 413 | HTML > 100 MB |
| `COMMIT_CONFLICT` | 409 | Conflito de commit no GitHub |
| `HASH_MISMATCH` | 422 | Hash do arquivo não confere |
| `CF_API_ERROR` | 502 | Erro na CF Pages API (upstream) |
| `GITHUB_API_ERROR` | 502 | Erro na GitHub API (upstream) |
| `WORKER_TIMEOUT` | 503 | Worker excedeu CPU time limit |

---

*Documentação interna TechSites A.I. · Não distribuir externamente.*
